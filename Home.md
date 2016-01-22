# Notes for non-concurrent shared pointer

The purpose of the implementation is to provide a way to determine performance implications of thread synchronization in std::shared_ptr.

std::shared_ptr has the following concurrency properties:

* You can manage the lifetime of a shared object concurrently from several threads using different std::shared_ptr instances.
* You cannot share a single std::shared instance between threads without using an external mutex system.


This concurrency comes with a price because any reference count change must be thread synchronized.
If you are managing objects concurrently from several threads then this price is unavoidable and thus acceptable. If you are using a shared_ptr to manage an instance from a single thread, then the price is unnecessary.
Most use cases of shared_ptr that I have come across does not need to manage shared objects concurrently from multiple threads.

Memory invalidation is a CPU function and as such the price is paid by the system and other processes are affected.

To make matters worse, a number of software projects use architectures that pass shared_ptr's by value. Passing a shared_ptr by value change its reference count twice, causing two memory bus invalidations.

shared_ptr_nc is an implementation that is compatible with std::shared_ptr for many use cases. A particular object may only be managed from one thread at a time. A shared_ptr_nc instance may be transferred between threads, but multiple shared_ptr_nc instances for a particular object must all reside on the same thread.

The conclusion of this project is that one should be careful when using shared_ptrs for memory bus reasons. While the actual times are small, one should strive towards architectures that utilize the target hardware optimally.

The following policy should be adopted when using shared pointers:

* Methods that do not need to retain an instance past the function scope should be called with a raw pointer or reference.
* Methods that might need to retain an instance past the function scope should be called with a reference to a const shared_ptr.

One way of thinking of this, is to view a shared_ptr as a combination of an instance and its memory management structure. You only need to pass the entire information when the callee needs to perform operations that affect the memory management information. If the callee only needs to access the instance, then only the instance should be passed. This is an example of maximizing usage by declaring a minimal interface.

Example of how to properly use shared_ptr's when calling methods. 
    typedef int MyObject;

    void Foo(MyObject& object) {
      . . .
    }

    void Bar(const std::shared_ptr<MyObject>& pointer) {
      . . .
    }

    void Baz() {
      MyObjectPtr instance;
      Foo(*instance);
      Bar(instance);
    }

When calling Bar, we want to use a const shared_ptr rather than a straight shared_ptr because we want to ensure that the called function does not release the pointer.

## Comparisons
If we compare usage of std::shared_ptr with shared_ptr_nc, we see that std::shared_ptr performs worse as the concurrency increases.

For 1 thread we have: 

* Time with std::shared_ptr (us): 1.69723
* Time with shared_ptr_nc (us): 0.404006
* Delta (std time / nc time): 420.101

For 39 threads we have: 
* Time with std::shared_ptr (us): 7468.39
* Time with shared_ptr_nc (us): 1570.2
* Delta (std time / nc time): 475.633

If we (temporarily) change shared_ptr_nc to use thread synchronized types, then we get:
One thread:
* Time with std::shared_ptr (us): 1.78442
* Time with shared_ptr_nc (us): 1.75108
* Delta (std time / nc time): 101.904

39 threads:
* Time with std::shared_ptr (us): 7382.23
* Time with shared_ptr_nc (us): 7282.1
* Delta (std time / nc time): 101.375

This shows that memory synchronization is (relatively) slow, and that it causes the non linear delta between std::shared_ptr and shared_ptr_nc.

![Performance of non-concurrent shared ptr vs std::shared_ptr](https://github.com/jsbache/bch/blob/master/docs/shared_ptr_nc/performance_normalized.png)

The figure illustrates the relative performance of a thread synchronized and a non-concurrent implementation of shared pointer.

## Implementation notes

Conceptually a shared/weak pointer architecture operates with three pieces of information:

* A managed, shared instance. This is the instance that the shared pointer should destroy when the last strong reference goes away.
* A number of shared/weak pointer objects that reference the managed instance.
* Shared usage information: number of strong and weak references.


Shared information is placed in a control block which is managed on the heap.

This is illustrated in the following figure

    weak-pointer \
    shared-pointer-> control-block	-> instance
    shared-pointer /

The responsibility of the shared pointer and the weak pointer classes its to ensure that the strong and the weak reference count is properly updated in the control block, when shared/weak pointer instances are created and deleted.
The basic rules are:
* When the last strong pointer goes away, then the shared instance must be deleted.
* When both strong and weak references reach 0, then the control block must be deleted.

The following discusses functionality aspects of shared/weak pointers and describe how this influences the implementation.

### Efficiency

We want the access to the shared instance in the shared pointer to be efficient. We know that when we have a strong pointer, then the managed instance is live (or null). This means that we can make the pointer accessor an inlined member field access without any logic.

### Type promotion

We'd like to ensure that shared pointers have the same flexibility as raw pointers. This means that we should be allowed to use base and sub-classes of the instance type. As an example, if we have two classes Base and Derived, then we should be allowed to do the following:

    shared_ptr<Derived> var1(new Derived);
    shared_ptr<Base> var2(var1);

In this case, we have a single control block with a strong reference count of 2. var1 is a "facet" that points to the Derived v-table of the shared instance. var2 is a "facet" that points to the "Base" v-table of the shared instance. The shared instance is deleted when var1 and var2 goes out of scope.

Due to the efficiency requirement, this means that a shared pointer instance must store its facet. If it did not, we would have to make the pointer accessor in the shared pointer return the v-table for the shared pointer plus a v-table offset matching the desired facet.

If the instance pointers are stored in the shared (and weak) pointers, then one might think that we could omit the instance pointer from the control block. This is not the case due to "symmetry". See next.

### Instance destruction

When a shared instance is deleted, which destructor should we call?
Consider the following:

    struct A { };
    struct B: public A { };

    shared_ptr<A> a(new B);
    shared_ptr<B> b(a);

In this case a and b points to the same instance. The shared pointers have different type information (A and B). If we reset b first, then which destructor should be called?

This is an issue as destructors may not be virtual, and if we call the destructor of A, then we get undefined behavior. The solution is that a shared pointer must "capture" the type at assignment time. It will use that type when destroying the instance. This means that in the example, the order of which a and b are reset is irrelevant as it is the type that is used when a was created that is used.

As an aside, you can transfer an instance to a shared pointer in the constructor and in reset, and both of these mechanisms must capture the assignment type. The assignment type must be stored in shared data, so any shared pointer can access it when the strong reference count goes to 0.

We can't make the control block a template with the assignment type, because this would cause severe use case restrictions. If we did, we would always have to specify two types when we create a shared pointer (shared_ptr<DesiredType, AssignmentType>). The assignment type is somewhat arbitrary and controlled by the caller, not the consumer of the value, so this is a really bad design.

Instead we "type erase" the assignment type from the control block by using an interface + template sub-class. When a control block is created we always instantiate a sub-class that is specific to the assignment type. The control block then becomes a pure virtual base class that can invoke the desired destructor in the base class.

This destruction issue means that one should always use the most derived type when assigning to a shared pointer.
The following can create undefined behavior (if destructors are not virtual);

    std::shared_ptr<A> a1(static_cast<A*>(new B));
    a2.reset(static_cast<A*>(new B));

More commonly the up-cast of the pointer happens previously as in the following pattern:


    B* bPtr = new B;
    ...
    A* aPtr = b;
    std::shared_ptr<A> a(aPtr);

"capture on assignment" can also be seen by looking at the following example:


    std::shared_ptr<A> a(static_cast<A*>(new B));
    std::shared_ptr<B> b = std::static_pointer_cast<B>(a);
    a.reset();
    b.reset();

In this example only the destructor of A is invoked, although the last shared pointer to be released is of type "B*". Again, this is because we assigned an instance of type "A*" in the first constructor.
Welcome to the bch wiki!