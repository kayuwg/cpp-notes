# Rvalue reference



```cpp
void foo(int &&rr) {}
int &&rr = 1;
foo(rr); // error, rr is lvalue
```

Whenever a reference is bound to a temporary object or to a subobject thereof, the lifetime of the temporary object is extended to match the lifetime of the reference.



## Reference collapsing

"lvalue reference are infectious":

T & & -\> T&

T && & -\> T&

T & && -\> T&

T && && -\> T&&





# Casting

old style cast -\> four types of new casts:

static\_cast, const\_cast, dynamic\_cast, reinterpret\_cast

As with all cast expressions, the result is:

- an lvalue if target-type is an lvalue reference type or an rvalue reference to function type(since C++11);

- an xvalue if target-type is an rvalue reference to object type (since C++11);

- a prvalue otherwise



## static\_cast

Converts between types using a combination of implicit and user-defined conversions. Except that such conversions cannot cast away constness (or volatility).

1) unsafe (but faster) downcast. If the object expression refers or points to is actually a base class subobject of an object of type D, the result refers to the enclosing object of type D. Otherwise, the behavior is undefined. A common pattern is to have a dynamic\_cast in debug, but to use a faster static\_cast in the corresponding release code.

2) If target-type is an rvalue reference type, static\_cast converts any lvalue(since C++17) expression to xvalue referring to the same object as the expression, or to its base sub-object (depending on target-type). This type of static\_cast is used to implement move semantics in std::move.

3) If there is an implicit conversion sequence from expression to target-type, or if overload resolution for a direct initialization of an object or reference of type target-type from expression would find at least one viable function, then static\_cast\<target-type\>(expression) returns the imaginary variable Temp initialized as if by target-type Temp(expression);, which may involve implicit conversions, a call to the constructor of target-type or a call to a user-defined conversion operator.

8) A value of integer or enumeration type can be converted to any complete enumeration type. 



## dynamic\_cast

Safely converts pointers and references to classes up, down, and sideways along the inheritance hierarchy. Except that such conversions cannot cast away constness (or volatility). Has some requirements on target-type and expression.

2) If the value of expression is the null pointer value, the result is the null pointer value of type target-type.

4) If expression is a pointer to a polymorphic type, and target-type is a pointer to void, the result is a pointer to the most derived object pointed or referenced by expression.

5) If expression is a pointer or reference to a polymorphic type Base, and target-type is a pointer or reference to the type Derived a runtime check is performed:

  a) The most derived object pointed/identified by expression is examined. If, in that object, expression points/refers to a public base of Derived, and if only one object of Derived type is derived from the subobject pointed/identified by expression, then the result of the cast points/refers to that Derived object. (This is known as a "downcast".)

  b) Otherwise, if expression points/refers to a public base of the most derived object, and, simultaneously, the most derived object has an unambiguous public base class of type Derived, the result of the cast points/refers to that Derived (This is known as a "sidecast".)

  c) Otherwise, the runtime check fails. If the dynamic\_cast is used on pointers, the null pointer value of type target-type is returned. If it was used on references, the exception std::bad\_cast is thrown.



## reinterpret\_cast

Primarily a compile-time directive which instructs the compiler to treat expression as if it had the type target-type. Performing a class member access on the glvalue obtained through a reinterpret\_cast is undefined behavior. 

2) A pointer can be converted to any integral type large enough to hold all values of its type (e.g. to std::uintptr\_t).

3) A value of any integral or enumeration type can be converted to a pointer type. A pointer converted to an integer of sufficient size and back to the same pointer type is guaranteed to have its original value. The round-trip conversion in the opposite direction is not guaranteed; the same pointer may have multiple integer representations.



## const\_cast

Converts between types with different cv-qualification. const\_cast makes it possible to form a reference or pointer to non-const type that is actually referring to a const object or a reference or pointer to non-volatile type that is actually referring to a volatile object. Modifying a const object through a non-const access path and referring to a volatile object through a non-volatile glvalue results in undefined behavior.

1) For two similar types T1 and T2, a prvalue of type T1 may be converted to T2 if, considering the qualification-decompositions of both types, each P1\_i is the same as P2\_i for all i. The result refers to the original entity.





# Perfect forwarding



## Template argument deduction

Happens in:

1. template parameter type deduction

2. auto variable type deduction (Note: the meaning of decltype(auto) placeholder in variable and function declarations does not use template argument deduction.)



## Forwarding reference (aka Universal reference) in template argument deduction:

cv-unqualified &&

Behave as either lvalue or rvalue references:

```cpp
auto &&x = 3.14; // x is rvalue ref
double pi { 3.14 };
auto &&y = pi; // y is lvalue ref
template<typename T>
void f(T &&val); // val can have lvalue OR rvalue type
f(3.14); // f(double &&);
f(x); // f(double &&);
f(pi); // f(double &);
```



### Template argument deduction rules (from cppreference)

Before deduction begins, the following adjustments to P and A are made:

1\) If P is not a reference type,

  ..

  c) otherwise, if A is a cv-qualified type, the top-level cv-qualifiers are ignored for deduction

  [Note: Reference types cannot be cv-qualified at the top level]

2\) If P is a cv-qualified type, the top-level cv-qualifiers are ignored for deduction.

3\) If P is a reference type, the referenced type is used for deduction.

\*4\) If P is an rvalue reference to a cv-unqualified template parameter (so-called forwarding reference), and the corresponding function call argument is an lvalue, the type lvalue reference to A is used in place of A for deduction



## Perfect forwarding

```cpp
template<class T>
void wrapper(T&& arg) {
    // arg is always lvalue
    foo(static_cast<T&&>(arg)); // Forward as lvalue or as rvalue, depending on T
}
```

Instead of `static_cast<T&&>`, we can use `std::forward<T>`:

```cpp
template< class T >
using remove_reference_t = typename remove_reference<T>::type;
constexpr T&& forward( std::remove_reference_t<T>& t ) noexcept { return static_cast<T&&>(t); }
// in case we pass not exactly the argument but some rvalue into forward, like arg.get()
constexpr T&& forward( std::remove_reference_t<T>&& t ) noexcept { return static_cast<T&&>(t); } 
```

Usage:

```cpp
template<class T>
void wrapper(T&& arg) {
    // arg is always lvalue
    foo(std::forward<T>(arg)); // Forward as lvalue or as rvalue, depending on T
}
```

Note: 

0. In `forward`'s signature, `t` cannot be a forwarding reference, because `arg`, be it lvalue reference or rvalue reference, is always an lvalue, and so deduced type is always lvalue reference.

1. The nested-name-specifier (everything to the left of the scope resolution operator ::\) of a type is a non-deduced context, so `typename remove_reference<T>` does not participate in template argument deduction and we need to explicitly specify `T` when instantiating forward.

2. Since we explictly instantiated `forward`, no deduction is done in `forward`. Type `std::remove_reference_t<T>&&` in static\_cast is just ordinary rvalue reference and not forwarding reference. To be able to take lvalue as well, we need the first overload, which static\_cast it to a lvalue reference if `T` is a lvalue reference (recall reference collapsing) or a rvalue reference otherwise.



## Perfect forwarding with variadic templates

```cpp
template<typename T, typename... Arg>
T *make_and_log(Args&&... args) {
  log(typeid(T).name());
  return new T{std::forward<Args>(args)...};
}
```





# Move semantics



Must do stealing. Can't move from const.

The move constructor is typically called when an object is initialized (by direct-initialization or copy-initialization) from xvalue of the same type, including initialization, function argument passing, and function return. When the initializer is a prvalue, the move constructor call is never made due to guarenteed copy elision since C++17 (see below).



## std::move

`std::move` is just static\_cast to rvalue reference. static\_cast to rvalue reference expression and a function call with return type rvalue reference are xvalue expressions.

```cpp
template< class T >
using remove_reference_t = typename remove_reference<T>::type;
std::remove_reference_t<T>&& move( T&& t ) {
  return static_cast<std::remove_reference_t<T>&&>(t);
}
```



## Rule of 3/5/0

You either define none, all of the first 3, or all 5 of the following:

- Destructor

- Copy constructor

- Copy assignment

- Move constructor

- Move assignment

If you define any of the 5, no move constructor/assignment will be generated for you.



### Idiom: Rule of Four (and a half) with copy-and-swap

One value assignment (no separate copy/move assignment), one swap (the half)

swap: 

```cpp
friend void swap(S& a, S& b);
```

assignment operator:

```cpp
S& operator=(S s)  { swap(*this, s); return *this; } // note signature: by value!!!
```

move constructor:

```cpp
S(S&& s) : S{} { swap(*this, s); }
```





# Copy elision



## Non-mandatory copy/move(since C++11) elision

Under the following circumstances, the compilers are permitted, but not required to omit the copy and move(since C++11) construction of class objects even if the copy/move(since C++11) constructor and the destructor have observable side-effects. This is an optimization: even when it takes place and the copy/move(since C++11) constructor is not called, it still must be present and accessible (as if no optimization happened at all)

- In a return statement, when the operand is the name of a non-volatile object with automatic storage duration, which isn't a function parameter or a catch clause parameter, and which is of the same class type (ignoring cv-qualification) as the function return type. This variant of copy elision is known as NRVO, "named return value optimization."

- In a throw-expression, ...

- In a catch clause, the argument as if caught by reference

- In coroutines, copy/move of the parameter into coroutine state(since C++20)

When copy elision occurs, the implementation treats the source and target of the omitted copy/move(since C++11) operation as simply two different ways of referring to the same object, and the destruction of that object occurs at the later of the times when the two objects would have been destroyed without the optimization (except that, if the parameter of the selected constructor is an rvalue reference to object type, the destruction occurs when the target would have been destroyed)(since C++11).



## C++17: Prvalue semantics (Guaranteed copy elision)

```cpp
class Val {
public:
  Val(int); // direct constructor
  Val(const Val &); // copy constructor
}
Val v(100); // direct
Val v = Val(100); // Before C++17, possibly 1 direct + 1 copy ctor calls.
```

Since C++17, a prvalue is not materialized until needed, and then it is constructed directly into the storage of its final destination. This sometimes means that even when the language syntax visually suggests a copy/move (e.g. copy initialization), no copy/move is performed — which means the type need not have an accessible copy/move constructor at all. 

This rule does not specify an optimization, and the Standard does not formally describe it as "copy elision" (because nothing is being elided). Instead, the C++17 core language specification of prvalues and temporaries is fundamentally different from that of earlier C++ revisions: there is no longer a temporary to copy/move from. Another way to describe C++17 mechanics is "unmaterialized value passing" or "deferred temporary materialization"

Examples:

- Initializing the returned object in a return statement, when the operand is a prvalue of the same class type (ignoring cv-qualification) as the function return type (URVO, now no longer considered a form of copy elision)

- In the initialization of an object, when the initializer expression is a prvalue of the same class type (ignoring cv-qualification) as the variable type









# Thread

threads are launched by instantiating `std::thread`

```cpp
std::thread t{callable, arg1, arg2, ...}; // variadic template with perfect forwarding
```

## Joinability

When a thread's callable entity begins to run, the thread object is considered joinable (t.joinable() -\> true)

Invoking join() on a thread object blocks the caller until the joined thread terminates. After that, t.joinable() -\> false.

Alternatively, detach(). This is dangerous. Any detached thread remain running at normal program termination time is undefined behavior.

In the destructor of thread, if it's still joinable, then terminate() is immediately called. This eliminates most kinds of undefined behavior.



## Passing arguments by reference

The arguments to the thread constructor are moved or copied by value. If a reference argument needs to be passed to the thread function, it has to be wrapped (e.g., with `std::ref` or `std::cref`). If callable is lambda, variables capture by reference will be by reference. 

Data used by a thread must remain valid as long as the thread might use it. Passing by pointer/reference is dangerous.



## Future and async(): getting data from from thread

```cpp
std::future<Weather> forcast = std::async(launch::async, predict_weather, now() + 96h);
forcast.get(); // blocks until result is ready
std::async(launch::deferred, predict_weather, now() + 96h); // only when result is queried, runs in original thread
```

In thread, uncaught exception calls terminate()

`future<>::get()` emits any exception thrown in the thread



```cpp
switch(forcast.wait_for(400ms)) {
  case future_status::deferred: ...
  case future_status::timeout: ...
  case future_status::ready: ...
}
```



## thread\_local keyword

Data with static storage is by default shared among threads. The initialization of block-scope static objects is guaranteed to be thread-safe.

thread\_local keyword:  To make each thread have its own instance of 

- namespace-scope data

- namespace-scope static data

- block-scope static data

- static data members

Applying `&` (address-of) operator to thread\_local data is a run-time operation 



# Mutex and condition variable



## Mutex

```cpp
std::mutex m; // neither copyable nor movable
```

lock, unlock, try\_lock

+RAII: 

```cpp
std::lock_guard<std::mutex> lock(m); // neither copyable nor movable
```



### Recursive, timed mutex:

`recursive_mutex`: may be re-locked (only in the same thread, of course); counts locking/unlocking, released when unlocked as many times as locked

`timed_mutex`: try\_lock\_for(duration), try\_lock\_until(time\_point)

`recursive_timed_mutex`

+RAII: `std::unique_lock`, optionally defer locking + recursive locking + timed locking + transfer of ownership (movable) + cv



### Shared mutex:

`shared_mutex`, `shared_timed_mutex`: reader/writer lock with timeout support

+RAII: `std::shared_lock`: optionally defer locking, + timed locking + transfer of ownership (movable)

```cpp
std::shared_lock<std::shared_timed_mutex> slk(m); // m.lock_shared();
std::unique_lock<std::shared_timed_mutex> ulk(m); // m.lock();
```



### Holding multiple mutexes:

`std::lock(lock1, lock2, ...)`: a deadlock avoidance alorithm such as try-and-back-off must be used. The objects are locked by an unspecified series of calls to lock, try\_lock, and unlock. 

+RAII: 

```cpp
std::scoped_lock lock(m1, m2); // deadlock avoidance algorithm is used as if by std::lock
```



## Condition variable:

```cpp
std::unique_lock lk{m};
cv.wait(lk, []{ return data_ready; });
```



# Atomics

```cpp
atomic<int> ai {10};
ai.fetch_add(1);
```



# Smart pointers



## std::unique\_ptr

```cpp
std::make_unique<Widget>(10, 2.23); // use make_unique unless customer deleter/brace initialization is needed:
unique_ptr<FILE, decltype(&flose)> fp(fopen("file.txt", "r"), fclose); // custom deleter
```

cost usually the same as a raw pointer, unless custom deleter

Rule of thumb: zero cost if deleter is unstateful lambda



## std::share\_ptr: reference-counted, thread safe

Implementation: a pointer to object; a pointer to the control block 

The control block includes strong and weak reference counts, a pointer to the reference-counted object, and optional custom deleter and allocator. 

```cpp
std::make_shared<Widget>(10, 2.23) // allocate widget AND control block, where control block knows where widget is
```

Casting to shared\_ptr: `std::static_pointer_cast`, `const_pointer_cast`, `dynamic_pointer_cast`

Never create two shared\_ptrs independently that manage the same resource

To prevent this, inherit from `enable_shared_from_this`:

```cpp
class Widget : enable_shared_from_this<Widget> { ... }
std::shared_ptr<Widget> spw{new Widget};
auto y = w.shared_from_this();
```

`shared_from_this` can only be applied to an object that is already being managed by a shared\_ptr. Otherwise UB.



### C++20: std::make\_shared supports arrays

```cpp
auto p = std::make_shared<int[]>(5); // pointer to `int[5]`
// OR
auto p = std::make_shared<int[5]>(); // pointer to `int[5]`
```



## std::weak\_ptr: non-owning pointer

Initialized from shared\_ptr

Does not participate in lifetime management, can detect when their associate resources have been released

Implementation: a pointer to the control block; the stored pointer of the shared\_ptr it was constructed from

Can't be dereferenced

```cpp
wp.expired() // bool
wp.use_count() // strong count. weak count is used only for control-block lifetime management and not exposed
std::share_ptr sp{wp.lock()}; // if weak_ptr is expired, share_ptr is null.
```



Use of different custom deleters affects the type of a unique\_ptr, but not the type of a shared\_ptr.





# Compile-time enhancement (constexpr, consteval, constinit)

Compile-time assertions: static\_assert(condition, "message"), second argument optional since C++17



## Run-time constants vs compile-time constant

`const` can be either: if an object can be initialized at compile time and are integral type or enum, then it is a compile-time constant and might not require any run time storage. 

```cpp
const int someValue = 10; // compile-time constant
int v = someValue;
const int ncValue = v; // run-time constant
```



## constexpr

- object

- function



### constexpr function

Enables compile-time evaluation of functions when they are passed compile-time constant arguments, but they behave as ordinary functions otherwise

```cpp
template<typename T> constexpr T square(const T&x) { return x * x; }
Widget warray[square(SIZE)] ; // OK
```

C++11: body of constexpr functions are essentially limited to a single return expression

C++14: can contain anything that does not have side effects outside the function. Forbidden: goto, try blocks, calling non-constexpr functions

C++20: constexpr virtual functions

constexpr virtual functions can override non-constexpr virtual functions and vice-versa.



### constexpr object

doesn't have to be integral or enums



### C++17: if constexpr (alternative to preprocessor conditionals)

```
if constexpr (compile-time-expression) statement1 else statement2
```

successful branch generates code, the other just syntax checked and then dropped



### C++20: Immediate functions (consteval) 

Similar to constexpr functions, but functions with a consteval specifier must produce a constant

- these are called immediate functions

```cpp
consteval int sqr(int n) {
  return n * n;
}
constexpr int r = sqr(100); // OK
int x = 100;
int r2 = sqr(x); // ERROR: the value of 'x' is not usable in a constant expression
```



### C++20: constinit

The `constinit` specifier requires that a variable must be initialized at compile-time

```cpp
const char* g() { return "dynamic initialization"; }
constexpr const char* f(bool p) { return p ? "constant initializer" : g(); }
constinit const char* c = f(true); // OK
constinit const char* d = f(false); // ERROR: `g` is not constexpr, so `d` cannot be evaluated at compile-time.
```



### C++20: std::is\_constant\_evaluated

Predicate function which is truthy when it is called in a compile-time context.



### C++11: alignof (1 = no alignment, 2, 4, 8, ..), alignas





# Template Metaprogramming (being replaced by concept and constexpr)

Q: How to implement distance for both iterators and pointers?

## 1. express difference type

```cpp
template<typename T> 
struct Iter_traits { using difference_type = T::difference_type; } // primary template
struct Iter_traits<T *> { using difference_type = ptrdiff_t; } // partial specialization
```



## 2. different algorithms based on iterator category

`std::iterator_traits` packages difference\_type along with many other traits that all iterators share

one is iterator\_category:

- input\_iterator\_tag

- output\_iterator\_tag

- forward\_iterator\_tag (derives from input\_iterator\_tag)

- bidirectional\_iterator\_tag (derives from forward\_iterator\_tag)

- random\_access\_iterator\_tag (derives from bidirectional\_iterator\_tag)

How to test iterator category?

### Tag dispatch

```cpp
template<typename Iter>
typename iterator_traits<Iter>::difference_type
distance_helper(Iter s, Iter e, std::input_iterator_tag) { ... }
distance_helper(Iter s, Iter e, std::random_access_iterator_tag) { ... }
distance(Iter start, Iter end) { return distance_helper(start, end, typename iterator_traits<Iter>::iterator_category{}); }
```

### C++17: if constexpr

```cpp
if constexpr (typeid(typename iterator_traits<Iter>::iterator_category) == typeid(std::random_access_iterator_tag)) {
  return end - start;
} else ...
```



## Type traits: two building blocks

1. Traits classes yield characteristics of some type being tested. Specialized from class templates

2.  Coding techniques of various kinds are used to make compile-time decisions about

- possible diagnostics (e.g. static\_assert)

- which code to instantiate (e.g. C++20 concepts, tag dispatch)



## Trait classes main categories



### 1. type predicates

yield true or false

inherit from `std::bool_constant`

provides data member value initialized to true or false, respectively

```cpp
is_integral<long>::value // true
is_same<T1, T2>, is_base_of<T1, T2>
```



### 2. type transformation

yield a type

```cpp
remove_reference<const int &>::type // const int
add_pointer<T>, decay<T>
```



## Coding techniques

Tag dispatch: e.g. perfect forwarding for only a type:

```cpp
template<typename T>
void useVal(T &&val) {
  useValImpl(forward<T>(val), is_same<decay_t<T>, widget>{}); // decay_t = typename decay<T>::type
}
useValImpl(T && val, true_type) { // widget }
useValImpl(T && val, false_type) { // not widget }
```



## Substitution Failure Is Not An Error (SFINAE) approach:

SFINAE doesn't apply for the content of a function template; only invalid types and expressions in the immediate context of the function type and its template parameter types can result in a deduction failure.

`enable_if<boolean-expresion, type>::type` evaluates to type if the expression is true, else an illegal construct

```cpp
template<typename T>
Widget(T t, enable_if_t<is_integral<T>::value, T> = 0) : n{T} {} // second parameter is anonymous "dummy" parameter with default value, so zero cost
```



## C++11: std::declval

```cpp
template< class T >
typename std::add_rvalue_reference<T>::type declval() noexcept;
```

Converts any type T to a reference type, making it possible to use member functions in the operand of the decltype specifier without the need to go through constructors.

```cpp
struct NonDefault {
    NonDefault() = delete;
    int foo() const { return 1; }
};
decltype(std::declval<NonDefault>().foo()) n2 = n1; // type of n2 is int
```



## C++14: std::integer\_sequence: compile-time sequence of integers \<utility\>

```cpp
template< class T, T... Ints > class integer_sequence; 
template< std::size_t... Ints > using index_sequence = std::integer_sequence<std::size_t, Ints...>;
template< class T, T N > using make_integer_sequence = std::integer_sequence<T, /* a sequence 0, 1, 2, ..., N-1 */>; // note this is a type
template< std::size_t N > using make_index_sequence = std::make_integer_sequence<std::size_t, N>; // note this is a type
// convert array into a tuple
template<typename T, std::size_t N, typename Indices = std::make_index_sequence<N>>
auto a2t(const std::array<T, N>& a) { return a2t_impl(a, Indices{}); }
template<typename Array, std::size_t... I>
auto a2t_impl(const Array& a, std::index_sequence<I...>) { return std::make_tuple(a[I]...); }
```





