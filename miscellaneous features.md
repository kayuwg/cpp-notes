# Types

## Fixed-wdith integer types:

`(u)int8(16/32/64)_t`

Fastest/smallest int type with at least the given width:

`(u)int_fast8(16/32/64)_t`, `(u)int_least8(16/32/64)_t`

`(u)intmax_t`

`(u)intptr_t`



## Character types:

old: `wchar_t`, platform-specific

`char16_t`, `char32_t`

literals:

```cpp
u8"Text is UTF-8"
u"Text is UTF-16"
U"Text is UTF-32"
```

C++20: `char8_t`

```cpp
char8_t utf8_str[] = u8"\u0123";
```



## C++17: std::byte \<cstddef\>

The new std::byte type provides a standard way of representing data as a byte. Benefits of using std::byte over char or unsigned char is that it is not a character type, and is also not an arithmetic type; while the only operator overloads available are bitwise operations.

```cpp
std::byte b {0xFF};
int i = std::to_integer<int>(b); // 0xFF
```



## auto keyword

almost always auto

explicitly typed initializer idiom: 

```cpp
auto val = static_cast<float>(func(x)); // func returns double
```

DRY principle: don't repeat yorself

auto does not work for arrays

Edge case: auto with proxy type, e.g. vector\<bool\>

More precisely, template argument deduction is used in declarations of variables, when deducing the meaning of the auto specifier from the variable's initializer. The parameter P is obtained as follows: in T, the declared type of the variable that includes auto, every occurrence of auto is replaced with an imaginary type template parameter U or, if the initialization is copy-list-initialization, with std::initializer\_list\<U\>.



### C++11: decltype

```cpp
auto product(const T &t, const U &u) -> decltype (t * u)
```

decltype:

1) If the argument is an unparenthesized id-expression or an unparenthesized class member access expression, then decltype yields the type of the entity named by this expression.

2) If the argument is any other expression of type T, and

  a) if the value category of expression is xvalue, then decltype yields T&&;

  b) if the value category of expression is lvalue, then decltype yields T&;

  c) if the value category of expression is prvalue, then decltype yields T.



### C++14: decltype(auto): employ decltype type deduction

```cpp
int& y1 = y;
auto y2 = y1; // int
decltype(auto) y3 = y1; // int&
```



### C++14: Generalized function return type deduction

No trailing return type. If there is more than one return statement, they must agree.

recall auto employs template type deduction rules: discards references, const, volatile from expression's type (which can then be decorated on auto)

```cpp
// Return type is `int`.
auto f(const int& i) {
 return i;
}
recall decltype(auto) employs decltype type deduction
// Return type is `const int&`.
decltype(auto) g(const int& i) {
 return i;
}
```



## C++17: Class Template Argument Deduction (CTAD)

```
pair<long, long>(100, 200) -> pair(100L, 200L)
```



## nullptr

Useful for overloaded function taking `long`/`char *`

Singleton of type `nullptr_t`, implicitly convertion to any pointer type



## enum



### Scoped enums, aka enum classes

Old C enum problems: enumerator names leak into enclosing scope, can't be forward-declared (enum how\_done;), convert indiscriminately (no warnings converting to double), no way to specify underlying integral type

enum class how\_done \{ rare, med\_rare, medium, well, burnt \};

No implicit conversions

```cpp
auto val3 = static_cast<int>(how_done::medium); // ok
```

Underlying type (scoped or unscoped):

- if omitted, smallest type but at least int

- if supplied, compiler checks all values actually fit

```cpp
enum class how_done: int16_t { ... }
```

To forward declare unscoped enum, need to give underlying type.



### C++17: Direct list initialization of enums

```cpp
enum byte : unsigned char {};
byte b {0}; // OK
byte c {-1}; // ERROR
```



### C++20: using enum

```cpp
enum class rgba_color_channel { red, green, blue, alpha };
switch (my_channel) {
  using enum rgba_color_channel;
  case red:   return "red";
  case green: return "green";
  case blue:  return "blue";
  case alpha: return "alpha";
}
```



## PODType: deprecated in C++20

-\> TrivialType, ScalarType, StandardLayoutType



## LiteralType

A type that can qualify as constexpr. Such types:

- scalar type;

- reference type;

- an array of literal type

- a class that satisfies

  - has a constexpr destructor (since C++20)

  - one of

    - a type with at least one constexpr (possibly template) constructor that is not a copy or move constructor

    - some other shit



# Exception (noexcept)

`throw()` exception specification deprecated C++11, obsolete in C++17:

```cpp
int fn(int n) throw(std::bad_alloc, std::invalid_argument) {}
```

violations are only detected at runtime: whenever an exception is thrown and the search for a handler encounters the outermost block of a non-throwing function, the function `std::terminate` is called

empty `throw()` is the only actually used



## noexcept

Difference from `throw()`? `throw()` will clean up local objects when violated. `noexcept` won't bother.

Conditional noexcept: `noexcept(compile-time-boolean)`

- `noexcept` is the same as `noexcept(true)`

noexcept operator:

```cpp
if (noexcept(foo())) { .. } // does not call foo
```

Implicitly noexcept: destructor, various forms of operator delete()

- destructor should not throw exception: otherwise undefined behavior



## C++17: noexcept is part of function type





# Template enhancement



## Template alias:

```cpp
template<typename T>
using setGT = std::set<T, std::greater<T>>;
```

Can be used for non-template:

```cpp
typedef void  (*voidfunc)(); // old
using voidfunc = void(*)(); // new
```



## C++14: Variable templates

```cpp
template<typename T>
constexpr T pi = T(3.1415926535897932385); // instantiate with pi<T>
```



## Variadic templates:

```cpp
// base
template<typename T>
T sum(T n) { return n; }
// general
template<typename T, typename... Args> // Args are types. in general, Args can be empty
T sum(T n, Args... rest) { // "parameter pack"
  return n + sum(rest...); // expanded with comma
}
```

Number of items in pack: `sizeof...(rest)`, `sizeof... rest`, `sizeof...(Args)`

Problem: return type is always the first argument's type



### C++14: Generalized function return type deduction

```cpp
template<typename T, typename... Args>
auto sum(T n, Args... rest) { // no trailing return type
  return n + sum(rest...);
}
```



### C++17: Fold expressions

```cpp
// no recursion
template<typename... Args>
auto sum(Args... rest) {
  return (... + rest); // uniary left fold
}
```

- (... op e): unary left fold: ((e1 op e2) op ...) op eN

- (init op ... op e): binary left fold, both op must be the same

- (e op ...): unary right fold: e1 op (... op (eN-1 op eN))

- (e op ... op init): binary right fold

Only `&&`, `||`, and `,` (comma operator) have default initial values



# Class Design

## C++17: Inline variables

Allow global variables to be defined entirely in header files, relaxing One Definition Rule (ODR):

```cpp
// header file
inline int x { f() };
```



### In-class non-const static member (especially useful for template)

old:

```cpp 
class MyClass { static size_t count; }
size_t MyClass::count = 0;
```

new:

```cpp 
class MyClass { inline static size_t count {0}; }
```



## delete

member: 

```cpp
T &operator=(const T&) = delete;
```

any function: 

```cpp
void doSomething(long) = delete; // reject certain argument types
```

Reject all argument types except one:

```cpp
template<typename T> void process_double(T) = delete;
void process_double(double param) { ... }
```

Reject template:

```cpp
template<typename T> void processPtr(T *t) { ... }
template<> void processPtr<void>(void *) = delete;
```

 

### default

```cpp
virtual ~Base() {}
Widget(Widget &&) noexcept = default; // use the compiler generated version
```



### override, final:

method: 

```cpp
void ff(int) override final;
```

class:

```cpp
class Derived final : public Base { ... };
```



### Delegating constructor

```cpp
FluxCapacitor(double c) : FluxCapacitor(complex<double>(c)) {}
```



### Default member initializers

```cpp
class FluxCapacitor {
  FluxCapacitor(std::complex<double> c) : capacity{c} {}
  FluxCapacitor() = default;
private:
  std::complex<double> capacity {100};
  int id { nextId++ };
  inline static int nextId {0}; // recall inline static data member
};
```

The default initializer applies only when a constructor does not initialize it.



### "Inherited" constructors:

```cpp
class RedBlackFluxCapacitor : public Flux Capacitor {
public:
  using FluxCapacitor::FluxCapacitor;
};
```

They are not really inherited; they just call base class constructors and do not create additional derived class overloads.

When using inherited constructors, any derived class members with constructors will be default constructed.

Default, copy, and move constructors cannot be inherited.



### explicit

With explicit conversion operators, implict conversion will not happen, with one exception:

`explicit operator bool ()` permits "contextual conversions":

the controlling expression of `if`, `while`, `for`; the operands of the built-in logical operators `!`, `&&` and `||`; the first operand of the conditional operator `?:`; the predicate in a static\_assert declaration; the expression in a noexcept specifier

In general, avoid conversion operators except `explict operator bool`. 



### C++20: explicit(bool)

Conditionally select at compile-time whether a constructor is made explicit or not

- `explicit(true)` is the same as specifying explicit.

```cpp
struct foo {
  // Specify non-integral types (strings, floats, etc.) require explicit construction.
  template <typename T>
  explicit(!std::is_integral_v<T>) foo(T) {}
};
```



### Reference qualified member functions

C++ gotcha: temporaries of class type can be modified

```cpp
if (s1 + s2 = s3) // silently fails
Val &operator=(const Val &sv) &; // apply only to lvalues
Val &operator=(const Val &sv) &&; // apply only to rvalues
```

Note: unlike cv-qualification, ref-qualification does not change the properties of the this pointer: within an rvalue ref-qualified function, `*this` remains an lvalue expression.







# Syntatic enhancement



## Initializer list:

Def: An aggregate is an array, class, or struct. 

struct vs class:

- default public/private memeber 

- default public/private inheritance



old:

```cpp
int vals[] = {10, 100};
Point p1 = {100, 100};
```

std::initializer\_list (both a language feature and library feature):

```cpp
std::vector<int> v {10, 100}; // vector(initializer_list<T>)
v = {10, 50}; // vector &operator=(initializer_list<T>)
v.insert(end(v), {40, 50});
for (auto i : { 2, 3, 5, 7 })
```

Initializer lists are a non-deduced context: a literal initializer list is never accepted as a function template argument whose type needs to be deduced by the compiler, if parameter type is not std::initializer\_list, a reference to one (possibly cv-qualified), or a reference to an array (since C++17):

```cpp
template<typename T>
void f(T param) { ... };
f({10, 20, 30, 40}); // compiler error
auto list = {10, 20, 30, 40};
f(list); // OK, T == initializer_list<int>
constructors accepting an initializer_list are preferred over ones that don't (advice: avoid such overloading)
vector<int> v(10, 20); // size=10, each=20
vector<int> v{10, 20}; // [10, 20]
```



## Uniform initialization:

old:

```cpp
int *pi1 = new int(10);
int *pi2 = new int;
int *pi3 = new int(); // initialized to 0

int v1(10);
int v2;
int v3(); // function declaration. if it can be compiled as object or as function declaration, rule says function declaration
int foo(bar); // bar can be object or type
```



"Uniform initialization"

- prevention of narowing (any loss of information) applies when braces are used instead of parentheses for initialization

- no equivalent in assignment

```cpp
double x = 3.14;
int n{x}; // error: no narrowing
int i{5.5}; // error 
double x2 {n}; // platform specific, might be error! potential loss of information
```

### Breaking change:

```cpp
struct S {int i, int j};
S s4 = {5, 10.5}; // OK in old C++, error in modern C++
```



### C++17 breaking change: `auto` + brace initialization

C++11/14: type deduced by `auto` is initializer list:

```cpp
auto b {10}; // b is initializer_list<int>
auto d = {10}; // same
```

C++17: 

- direct initialization (no =) and a single braced initializer deduces the type of the initializer

- direct initializer with \> 1 value is an ERROR

- copy initialization (with =) always deduces initializer\_list

Most compilers are now applying C++17 rule even compiling with C++11/14



### C++20: Designated initializers

Each designator must name a direct non-static data member of T, and all designators used in the expression must appear in the same order as the data members of T.

Any member fields that are not explicitly listed in the designated initializer list are default-initialized.

```cpp
struct A {
  int x;
  int y;
  int z = 123;
};
A a {.x = 1, .z = 2}; 
```



## Lambda

Closure is the object created from lambda expression

`[=, &var1, ..]`

`[&, var1, ..]`

The current object (`*this`) can be implicitly captured if either capture default is present. If implicitly captured, it is always captured by reference (i.e. this pointer), even if the capture default is =. The implicit capture of `*this` when the capture default is = is deprecated (since C++20). New way is `[=, this]`, `[&, this]`, or by value e.g. `[=, *this]`.

No objects having static storage can be captured.

No data members of any kind can be captured.

Capturing happens when the lambda expression is evaluated. They are data members of the closure type. Further changes to these variables won't affect the lambda's captured values.

By default, captured variables are const. To allow modifying, `[..](..) mutable {}`, but discouraged, as it would change the data members of closure class.



### C++14: generic lambda:

```cpp
[](const auto &p1) { ... }
```

### C++14: Lambda deduced return type

Deduced if not specified; if multiple return statements, must be the same type; otherwise void.

A lambda taking no function arguments may be written with the argument list omitted



### C++14: Generalized lambda capture 

Captured objects can have their own names and initialization

```cpp
[uptr = std::move(uptr)] {}
```



### C++17: Copy capture \*this by value

```cpp
[*this]{}
```



### C++20: Template syntax for lambdas

```cpp
auto f = []<typename T>(std::vector<T> v) {
  // ...
};
```



### C++20: Lambda capture of parameter pack

```cpp
template <typename... Args>
auto f(Args&&... args){
    // BY VALUE:
    return [...args = std::forward<Args>(args)] {
        // ...
    };
    // BY REFERENCE:
    return [&...args = std::forward<Args>(args)] {
        // ...
    };
}
```



## C++17: Selection statements with initializer

```cpp
if (std::lock_guard<std::mutex> lk(mx); v.empty()) {
  v.push_back(val);
}
Foo gadget(args);
switch (auto s = gadget.status()) {
  case OK: gadget.zip(); break;
  case Bad: throw BadFoo(s.message());
}
// vs.
switch (Foo gadget(args); auto s = gadget.status()) {
  case OK: gadget.zip(); break;
  case Bad: throw BadFoo(s.message());
}
```



## C++20: Range-based for loop with initializer

```cpp
for (auto v = std::vector{1, 2, 3}; auto& e : v) {
  std::cout << e;
}
```



## C++14: 0b1111, 0xdead'beef, 1'000'000'000



## C++14: std::string literal: "Hello"s



## Raw string literals:

`R"(...)"`

```cpp
std::string t { R"(backslash: "\",
single quote: "'")" }; // backslash: \"\\\",\nsingle quote: \"'\"
```

If sequence `)"` is needed in the literal, escape by `R"xyz(...)xyz"`, where `xyz` is an identifier



## User-defined literals

convention: underscore prefix (standard library will use no prefix)

UDL function must be non-member

```cpp
constexpr Distance operator "" _km(long double km) {
  return Distance{Distance::Dummy{}, static_cast<double>(km) * .621371};
}
```



### Cooked vs Raw UDLs allowed signatures

Cooked:

- (unsigned long long) for all integrals // for negative, need separate unary operator-

- (long double) for all floating point

- (const char \*, size\_t) for strings

- (char) for characters

Raw:

- (const char \*)



## static

C:

```c
int aGlobal; // external linkage
```

File scope static gives names internal linkage (hides those names from other TU's):

```c
static int invisible; // internal linkage
```

Block scope static give local objects static storage:

```cpp
void aFunction() {
  int local; // automatic stoage
  static int callCount; // static storage, but name is still block scope
  int *n = new int{32}; // that memory has not stroage class, because it has no name
}
```

C++98 deprecated file scope static for objects, should instead use anonymous namespace, where members have external linkage but can't be accessed from other files. for obscure reasons about templates

```cpp
namespace {
  int secret = 42;
}
```

C++11 undeprecated file scope static. Now, members of anonymous namespaces have internal linkage. Now always use file scope static.



## Inline namespace

```cpp
namespace bdsoft {
  namespace v1_0 { .. } // old
  inline namespace v2_0 { // current
    // everything behaves as if declared directly in namespace bdsoft
    int abc; // bdsoft::abc or bdsoft::v2_0::abc
  }
  namespace v3_0 { .. } //experimental
}
```



## C++17: Nested namespace (bad name!)

Add things to existing namespace:

old:

```cpp
namespace bdsoft {
  namespace v1_0 { .. }
  inline namespace v2_0 { .. }
}
```

new:

```cpp
namespace bdsoft::v1_0 { .. }
inline namespace bdsoft::v2_0 { .. }
```



## C++17: removed register, ++ on bool (-- never supported), trigraph





# Containers and Utilities



## C++14: non member cbegin/cend/rbegin/rend/crbegin/crend



## tuple, tie

```cpp
auto t = make_tuple(42, 2.23, "xyz");
std::get<1>(t) // 2.23. index must be compile-time constant
std::get<double>(t) // 2.23, only works if type unique in tuple
int a; string b;
std::tie(a, std::ignore, b) = t; // tie creates a tuple of lvalue references to arguments provided
// for initialization C++17 structural binding should be used instead of std::tie
```



## std::function

Class template that can be specialized on any function signature

argument, return type conversions are supported

```cpp
fn = str_length; fn(s); // regular function
fn = &std::string::length; fn(s); // member function
fn = [](const std::string &s) { .. }; fn(s); // lambda
```



## std::array

```cpp
void fn(std::array<int, 5> a); // pass array by value
```

### C++20: std::to\_array

```cpp
std::to_array("foo"); // returns `std::array<char, 4>`
std::to_array<int>({1, 2, 3}); // returns `std::array<int, 3>`
```



## std::forward\_list: single linked list



## std::vector::emplace\_back



## std::map/unordered\_map::insert\_or\_assign



## C++17: maps/sets::extract

```
node_type extract( const_iterator position );
node_type extract( const Key& k );
```

Unlinks the node that contains the element and returns a node handle that owns it. No elements are copied or moved, only the internal pointers of the container nodes are repointed (rebalancing may occur, as with erase())

```cpp
std::map<int, string> src {{1, "one"}, {2, "two"}, {3, "buckle my shoe"}};
std::map<int, string> dst {{3, "three"}};
dst.insert(src.extract(src.find(1))); // Cheap remove and insert of { 1, "one" } from `src` to `dst`.
dst.insert(src.extract(2)); // Cheap remove and insert of { 2, "two" } from `src` to `dst`.
// dst == { { 1, "one" }, { 2, "two" }, { 3, "three" } };
```



## C++20: maps/sets::contains

```cpp
std::map<int, char> map {{1, 'a'}, {2, 'b'}};
map.contains(2); // true
```



## C++17: std::string\_view

A non-owning reference to a string. Useful for providing an abstraction on top of strings (e.g. for parsing).

```cpp
std::string_view cppstr {"foo"};
// Wide strings.
std::wstring_view wcstr_v {L"baz"};
// Character arrays.
char array[3] = {'b', 'a', 'r'};
std::string_view array_v(array, std::size(array));
std::string str {"   trim me"};
std::string_view v {str};
v.remove_prefix(std::min(v.find_first_not_of(" "), v.size()));
str; //  == "   trim me"
v; // == "trim me"
```



## C++20: string::starts\_with, ends\_with

Strings (and string views) now have the starts\_with and ends\_with member functions to check if a string starts or ends with the given string.

```cpp
std::string str = "foobar";
str.starts_with("foo"); // true
str.ends_with("baz"); // false
```



## C++20: std::span

The class template span describes an object that can refer to a contiguous sequence of objects with the first element of the sequence at position zero. 

A span can either have a static extent, in which case the number of elements in the sequence is known at compile-time and encoded in the type, or a dynamic extent. Fixed-sized spans benefit from bounds-checking.

A non-owning type (i.e. a "reference-type" rather than a "value type"): It never allocates nor deallocates anything and does not keep smart pointers alive.

Don't use a span in code that could just take any pair of start & end iterators (like std::sort, std::find\_if, std::copy and other templated functions from \<algorithm\>). A span has stricter requirements than a pair of iterators or a range: element contiguity and presence of the elements in memory.



## C++17: execution policies for algorithms

- sequenced\_policy (std::execution::seq) // default

- unsequenced\_policy (std::execution::unseq) // using vectorized instructions

- parallel\_policy (std::execution::par) // multithreading

- parallel\_unsequenced\_policy (std::execution::par\_unseq) // both



## C++17: new libraries: filesystem, optional, any, variant



## C++17: GCD and LCM \<numeric\>

```cpp
const int p = 9;
const int q = 3;
std::gcd(p, q); // == 3
std::lcm(p, q); // == 9
```



## C++20: std::midpoint \<numeric\>

```cpp
Calculate the midpoint of two integers safely (without overflow).
std::midpoint(1, 3); // == 2
```



## C++20: \<bit\>

```cpp
// only for unsigned integral type:
std::popcount(0b1111'0000u); // 4
std::has_single_bit(32U); // true; checks if a number is an integral power of 2
std::bit_ceil(41U); // 64
std::bit_floor(41U); // 32
```



## C++20: \<numbers\>

```cpp
std::numbers::pi; // 3.14159...
std::numbers::e; // 2.71828...
```



## C++17: Prefix sum algorithms \<numeric\>

```cpp
const std::array<int, 3> a{ 1, 2, 3 };
std::inclusive_scan(std::cbegin(a), std::cend(a),
    std::ostream_iterator<int>{ std::cout, " " }, std::plus<>{}); // 1 3 6
std::exclusive_scan(std::cbegin(a), std::cend(a),
    std::ostream_iterator<int>{ std::cout, " " }, 0, std::plus<>{}); // 0 1 3
```



## std::quoted: add/remove quote and escape/unescape characters \<iomanip\>

```cpp
ss << std::quoted(in); // in == a"b, ss.str() == "a\"b"
ss >> std::quoted(out); // out == a"b
```



## std::ref, std::cref \<functional\>

Used to create object of type std::reference\_wrapper that holds reference of val. Used in cases when usual reference passing using & does not compile or & is dropped due to type deduction. std::cref - const reference

```cpp
void update(int &data) { data = 15; }
// This doesn't compile as the data value is copied when its reference is expected.
// std::thread t1(update, data); 
std::thread t1(update, std::ref(data)); // ok
```



## C++17: std::invoke, std::apply

## C++17: std::not\_fn

## std::copy\_if(std::cbegin(v), std::cend(v), ostream\_it, std::not\_fn(is\_even));





# Compilation enhancement



## extern template (not relevant after C++20 modules)

template processing: Two-phase name lookup. In second phase, generate actual code on specialization

export keyword in C++98, obsolete in C++11, recycled in C++20 modules

```cpp
#include <vector>
#include <widget>
extern template class vector<widget>; // don't generate code here, it's already generated elsewhere
// other file
template class vector<widget>; // generate code for all member functions for this class here
```



## Attributes

Telling compiler, replacing #pragma, \_\_attribute\_\_, \_\_declspec, etc. can be used for funcitons, classes, typedefs, enums, variables, non-static data members, template complete specializations, (C++17) namespaces

### C++11: `[[noreturn]]`

### C++14: `[[deprecated]]`, `[[deprecated("messages")]]`

### C++17: `[[fallthrough]]`, `[[nodiscard]]`, `[[maybe_unused]]`

`[[fallthrough]]` annotating case in switch. 

`[[nodiscard]]` annotating a function, meaning return value shouldn't be ignored by caller; annotating a class (`class [[nodiscard]] Foo {}`), any function that returns an instance of that class will be nodiscard

`[[maybe_unused]]` annotating a variable or function parameter

### C++20: `[[likely]]`, `[[unlikely]]`

`[[likely]]` and `[[unlikely]]` provide hints to the optimizer that the labelled statement has a high probability of being executed.

```cpp
switch (n) {
case 1: // ... break;
[[likely]] case 2:  // ... break; // n == 2 is considered to be arbitrarily more likely than any other value of n
}
```

If one of the likely/unlikely attributes appears after the right parenthesis of an if-statement, it indicates that the branch is likely/unlikely to have its substatement (body) executed.

```cpp
if (random > 0) [[likely]] {
  // body of if statement
}
```

It can also be applied to the substatement (body) of an iteration statement.

```cpp
while (unlikely_truthy_condition) [[unlikely]] {
  // body of while statement
}
```



## C++17: Order of evaluation is guaranteed to be a before b:

`a.b, a->b, a->*b, a(b1, b2, b3), b @= a, a[b], a << b, a >> b`

