While cppreference is good, sometimes the syntax guides are still vague, and some terms used may be copied directly from standard and not defined in a cppreference page.

While C++ standard is good, statements frequently refer to terms defined in later/earlier chapter/sections, making reading experience non-linear.

This document is mostly an extraction and reordering of C++ Draft N4950 (final draft of C++23) Clause 13 Templates, relevant subclauses of other clauses, and relevant cppreference pages. The aim is to provide a linear introduction to templates, with terms mostly defined before used.



# template declaration

A template is a C++ entity that defines a family of classes, functions, or variables, an alias for a family of types, or a concept.

```
template-declaration:
  template-head declaration
  template-head concept-definition
template-head:
  template < template-parameter-list > requires-clause(opt)
template-parameter-list:
  template-parameter
  template-parameter-list , template-parameter
```



# template parameter

There are three forms of template-parameter: type, non-type and template. 

```
template-parameter:
  type-parameter // type or template
  parameter-declaration // non-type
type-parameter:
  type-parameter-key ...(opt) identifier(opt)
  type-parameter-key identifier(opt) = type-id
  type-constraint ...(opt) identifier(opt)
  type-constraint identifier(opt) = type-id
  template-head type-parameter-key ...(opt) identifier(opt)
  template-head type-parameter-key identifier(opt) = id-expression
type-parameter-key:
  class
  typename
```

There is no semantic difference between class and typename in a type-parameter-key.

If a template-parameter is a type-parameter with an ellipsis prior to its optional identifier or is a parameter-declaration that declares a pack (9.3.4.6), then the template-parameter is a template parameter pack (13.7.4).

A template parameter pack that is a parameter-declaration whose type contains one or more unexpanded packs is a pack expansion. Similarly, a template parameter pack that is a type-parameter with a template-parameter-list (i.e. when the type-parameter further contains a template-head) containing one or more unexpanded packs is a pack expansion.

A default template-argument is a template-argument (13.4) specified after = in a template-parameter. A default template-argument may be specified for any kind of template-parameter (type, non-type, template). If a template-parameter of a class template, variable template, or alias template has a default template argument, each subsequent template-parameter shall either have a default template-argument supplied or be a template parameter pack. A template parameter pack of a function template shall not be followed by another template parameter unless that template parameter can be deduced from the parameter-type-list (9.3.4.6) of the function template or has a default argument (13.10.3). 

A template-parameter of a template template-parameter is permitted to have a default template-argument. When such default arguments are specified, they apply to the template template-parameter in the scope of the template template-parameter:

```cpp
template <template <class TT = float> class T>
```

A template parameter pack that is a pack expansion shall not expand a template parameter pack declared in the same template-parameter-list:

```cpp
template <class... T, T... Values> // error
```

A non-type template-parameter shall have one of the following (possibly cv-qualified) types:

- a structural type. 

A structural type is one of the following:

  - a scalar type, or

  - an lvalue reference type, or

  - a literal class type with the following properties:

    - all base classes and non-static data members are public and non-mutable and

    - the types of all bases classes and non-static data members are structural types or (possibly multidimensional) array thereof.

- a type that contains a placeholder type.

```
placeholder-type-specifier:
  type-constraint(opt) auto
  type-constraint(opt) decltype ( auto )
```

A placeholder-type-specifier designates a placeholder type that will be replaced later by deduction from an initializer.

```cpp
template <auto... seq> struct A{};
```

- a placeholder for a deduced class type. See class template argument deduction for definition.

```cpp
template<std::array arr> struct A {}; // std::array is a placeholder for a deduced class type
```

An id-expression naming a non-type template-parameter of class type T denotes a static storage duration object of type const T, known as a template parameter object, whose value is that of the corresponding template argument after it has been converted to the type of the template-parameter. All such template parameters in the program of the same type with the same value denote the same template parameter object. A non-type template-parameter of type “array of T” or of function type T is adjusted to be of type “pointer to T”.

If an id-expression names a non-type non-reference template-parameter, then it is a prvalue if it has non-class type. Otherwise, if it is of class type T, it is an lvalue and has type const T.



# template argument

```
template-argument-list:
  template-argument ...(opt)
  template-argument-list , template-argument ...(opt)
template-argument:
  constant-expression
  type-id
  id-expression
```

In a template-argument, an ambiguity between a type-id and an expression is resolved to a type-id, regardless of the form of the corresponding template-parameter.

There are three forms of template-argument, corresponding to the three forms of template-parameter: type, non-type and template.

A template-argument for a template-parameter which is a type shall be a type-id.

A template-argument for a non-type template-parameter shall be a converted constant expression (7.7) of the type of the template-parameter.

If the type T of a template-parameter (13.2) contains a placeholder type (9.2.9.6) or a placeholder for a deduced class type (9.2.9.7), the type of the parameter is the type deduced for the variable x in the invented declaration

```cpp
T x = template-argument;
```

A template-argument for a template template-parameter shall be the name of a class template or an alias template, expressed as id-expression. 

Terminology: The template argument list of a template-head is a template argument list in which the n-th template argument has the value of the n-th template parameter of the template-head.



# class template

A template can be declared within a class or class template; such a template is called a member template.

A member template of a class template that is defined outside of its class template definition shall be specified with a template-head equivalent to that of the class template followed by a template-head equivalent to that of the member template:

```cpp
template<class T> struct string { template<class T2> int compare(const T2&); };
template<class T> template<class T2> int string<T>::compare(const T2& s) {}
```

A member function of a class template may be defined outside of the class template definition in which it is declared.

```cpp
template<class T> T& Array<T>::operator[](int i) { ... }
```



# function template

It is possible to overload function templates.

```cpp
template<class T> void f(T);
template<class T> void f(T*);
template<class T> void f();
template<int I> void f();
```

When an expression that references a template parameter is used in the function parameter list or the return type in the declaration of a function template, the expression that references the template parameter is part of the signature of the function template.

```cpp
template <int I, int J> A<I+J> f(A<I>, A<J>); // #1
template <int K, int L> A<K+L> f(A<K>, A<L>); // same as #1
template <int I, int J> A<I-J> f(A<I>, A<J>); // different from #1
```



# primary template

A primary template declaration is one in which the name of the template is not followed by a template-argument-list. 

Terminology: The template argument list of a primary template is the template argument list of its template-head (13.4).



# partial specialization

A template declaration in which the name of the template is followed by a template-argument-list is a partial specialization (13.7.6) of the template named in the declaration, which shall be a class or variable template. [Note: No such thing as partial specialization of a function template]

A declaration of the primary template shall precede any partial specialization of that template. A partial specialization may be declared in any scope in which the corresponding primary template may be defined.

Terminology: The template argument list of a partial specialization is the template-argument-list following the name of the template.

```cpp
template<class T1, class T2, int I> class A { }; // primary template
template<class T1, class T2, int I> class A<T1*, T2, I> { };
template<class T> class A<int, T*, 5> { };
```

Within the argument list of a partial specialization, the following restrictions apply:

- The type of a template parameter corresponding to a specialized non-type argument shall not be dependent on a parameter of the partial specialization.

```cpp
template <class T, T t> struct C {};
template <class T> struct C<T, 1>; // error
```

- The partial specialization shall be more specialized than the primary template (13.7.6.3). See partial specialization part II.

- The template parameter list of a partial specialization shall not contain default template argument values.

- An argument shall not contain an unexpanded pack. If an argument is a pack expansion (13.7.4), it shall be the last argument in the template argument list.

Members of partial specializations are not related to the members of the primary template.

```cpp
template<class T, int I> struct A { void f(); };
template<class T> struct A<T, 0> { void g(); };
A<int, 0> a; a.f(); // error: 'struct A<int, 0>' has no member named 'f'
```



# explicit specialization

An explicit specialization declaration is introduced by template\<\>. 

```
explicit-specialization:
  template < > declaration
```

In an explicit specialization declaration for a variable template, a class template, a member of a class template, or a class member template, the variable or class that is explicitly specialized shall be specified with a simple-template-id. In the explicit specialization declaration for a function template or a member function template, the function or member function explicitly specialized may be specified using a template-id:

```
simple-template-id:
  template-name < template-argument-list(opt) >
template-id:
  simple-template-id
  operator-function-id < template-argument-list(opt) >
  literal-operator-id < template-argument-list(opt) >
template-name:
  identifier
```

The definition of an explicitly specialized class is unrelated to the definition of a generated specialization. That is, its members need not have the same names, types, etc. as the members of a generated specialization. 

Members of an explicitly specialized class template are defined in the same manner as members of normal classes, and not using the template\<\> syntax:

```cpp
template<class T> struct A { struct B { }; template<class U> struct C { }; };
template<> struct A<int> { void f(int); };
A<int> a; a.B; // error: 'struct A<int>' has no member named 'B'
void A<int>::f(int) { /* ... */ } // template<> not used 
```

However, template\<\> is used in defining a member of an explicitly specialized member class template that is specialized as a class template:

```cpp
template<> template<class U> struct A<char>::C { void f(); };
template<> template<class U> void A<char>::C<U>::f() { /* ... */ }
```

A trailing template-argument can be left unspecified in the template-id naming an explicit function template specialization provided it can be deduced (13.10.3.7):

```cpp
template<class T> void sort(Array<T>& v);
template<> void sort(Array<int>&);
```

Explicit specialization of a member of a partial specialization is declared the same way as an explicit specialization of the primary template.

An explicit specialization of a constrained template is required to satisfy that template’s associated constraints (13.5.3).

Whether an explicit specialization of a function or variable template is inline, constexpr, constinit, or consteval is determined by the explicit specialization and is independent of those properties of the template. Similarly, attributes appearing in the declaration of a template have no effect on an explicit specialization of that template.



# instantiation, specialization

The act of instantiating a function, a variable, a class, a member of a class template, or a member template is referred to as template instantiation. A function instantiated from a function template is called an instantiated function; a class instantiated from a class template is called an instantiated class, etc. 

A specialization is a class, variable, function, or class member that is either instantiated (13.9.2) from a templated entity or is an explicit specialization (13.9.4) of a templated entity.

An instantiated template specialization can be either implicitly instantiated (13.9.2) for a given argument list or be explicitly instantiated (13.9.3).



# implicit instantiation

A template specialization E is a declared specialization if there is a reachable explicit instantiation definition (13.9.3) or explicit specialization declaration (13.9.4) for E, or if there is a reachable explicit instantiation declaration for E and E is not

- an inline function,

- declared with a type deduced from its initializer or return value (9.2.9.6),

- a potentially-constant variable (7.7), or

- a specialization of a templated class

Unless a class template specialization is a declared specialization, the class template specialization is implicitly instantiated when the specialization is referenced in a context that requires a completely-defined object type or when the completeness of the class type affects the semantics of the program. Similar for member of a templated class, function template specialization, variable template specialization.

A member or a member template of a class template may be explicitly specialized for a given implicit instantiation of the class template, even if the member or member template is defined in the class template definition. The explicit specialization declaration shall not explicitly specialize a class member template if its enclosing class templates are not explicitly specialized as well.

```cpp
template<class T> struct A { void f(T); template<class X1> void g1(T, X1); }
template<> void A<int>::f(int);
template<> template<> void A<int>::g1(int, char); // X1 deduced as char
```



# explicit instantiation

There are two forms of explicit instantiation: an explicit instantiation definition and an explicit instantiation declaration. An explicit instantiation declaration begins with the extern keyword.

```
explicit-instantiation:
  extern(opt) template declaration
```

Example:

```cpp
template<typename T> T var = {};
template float var<float>; // explicit instantiation
```

A trailing template-argument can be left unspecified in an explicit instantiation of a function template specialization or of a member function template specialization provided it can be deduced (13.10.3.7). If all template arguments can be deduced, the empty template argument list \<\> may be omitted.

```cpp
template<class T> void sort(Array<T>& v) { /* ... */ }
template void sort<>(Array<int>&); // or just sort(Array<int>&)
```

For a given set of template arguments, if an explicit instantiation of a template appears after a declaration of an explicit specialization for that template, the explicit instantiation has no effect.



# dependent name

Inside a template, some constructs have semantics which may differ from one instantiation to another. Such a construct depends on the template parameters. In particular, types and expressions may depend on the type and/or value of template parameters (as determined by the template arguments) and this determines the context for name lookup for certain names. 

An expression may be type-dependent (that is, its type may depend on a template parameter) or value-dependent (that is, its value when evaluated as a constant expression (7.7) may depend on a template parameter).

The actual rules are complicated. Teaser:

https://stackoverflow.com/questions/610245/where-and-why-do-i-have-to-put-the-template-and-typename-keywords/613132#613132

Read also the C++11 answer.



# template argument deduction

Template arguments can be deduced in several different contexts, but in each case a type that is specified in terms of template parameters (call it P) is compared with an actual type (call it A).

In some cases, there will be a set of corresponding types P and A. Type deduction is done independently for each P/A pair, and the deduced template argument values are then combined. If type deduction cannot be done for any P/A pair, or if for any pair the deduction leads to more than one possible set of deduced values, or if different pairs yield different deduced values, or if any template argument remains neither deduced nor explicitly specified, template argument deduction fails.

In general, the deduction process attempts to find template argument values (a type for a type parameter, a value for a non-type parameter, or a template for a template parameter) that will make P, after substitution of the deduced values (call it the deduced A) identical to A (after the type A is transformed as described above). However, there are three cases that allow a difference:

- If the original P is a reference type, the deduced A (i.e., the type referred to by the reference) can be more cv-qualified than the transformed A.

- The transformed A can be another pointer or pointer-to-member type that can be converted to the deduced A via a function pointer conversion (7.3.14) and/or qualification conversion (7.3.6).

- If P is a class and P has the form simple-template-id, then the transformed A can be a derived class D of the deduced A. Likewise, if P is a pointer to a class of the form simple-template-id, the transformed A can be a pointer to a derived class D pointed to by the deduced A. However, if there is a class C that is a (direct or indirect) base class of D and derived (directly or indirectly) from a class B and that would be a valid deduced A, the deduced A cannot be B or pointer to B, respectively.

These alternatives are considered only if type deduction would otherwise fail. If they yield more than one possible deduced A, the type deduction fails.

Deduction process, in this order: 

If removing references and cv-qualifiers from P gives std::initializer\_list\<P′\> or P′[N] for some P′ and N and the argument is a non-empty initializer list, then deduction is performed instead for each element of the initializer list independently.

If P is not a reference type:

- If A is an array type, the pointer type produced by the array-to-pointer standard conversion (7.3.3) is used in place of A for type deduction; otherwise,

- If A is a function type, the pointer type produced by the function-to-pointer standard conversion (7.3.4) is used in place of A for type deduction; otherwise,

- If A is a cv-qualified type, the top-level cv-qualifiers of A’s type are ignored for type deduction.

If P is a cv-qualified type, the top-level cv-qualifiers of P’s type are ignored for type deduction.

If P is a reference type, the type referred to by P is used for type deduction.

A forwarding reference is an rvalue reference to a cv-unqualified template parameter that does not represent a template parameter of a class template (during class template argument deduction (12.2.2.9)). If P is a forwarding reference and the argument is an lvalue, the type “lvalue reference to A” is used in place of A for type deduction.

A template type argument T, a template template argument TT, or a template non-type argument i can be deduced if P and A have one of the following forms (\_opt means optional):

- cv\_opt T

- T\*

- T&

- T&&

- T\_opt[i\_opt]

- T\_opt(T\_opt) noexcept(i\_opt)

- T\_opt T\_opt::\*

- TT\_opt\<T\>

- TT\_opt\<i\>

- TT\_opt\<TT\>

- TT\_opt\<\>

where

- T\_opt represents a type or parameter-type-list that either satisfies these rules recursively, is a non-deduced context in P or A, or is the same non-dependent type in P and A,

- TT\_opt represents either a class template or a template template parameter,

- i\_opt represents an expression that either is an i, is value-dependent in P or A, or has the same constant value in P and A, and

- noexcept(i\_opt) represents an exception specification (14.5) in which the (possibly-implicit, see 9.3.4.6) noexcept-specifier’s operand satisfies the rules for an i\_opt above.

Template arguments cannot be deduced from function arguments involving constructs other than the ones specified above.

If P has a form that contains \<T\> or \<i\>, then each argument Pi of the respective template argument list of P is compared with the corresponding argument Ai of the corresponding template argument list of A.

Template argument deduction involving parameter packs (13.7.4) can deduce zero or more arguments for each parameter pack.

The template-argument corresponding to a template template-parameter is deduced from the type of the template-argument of a class template specialization used in the argument list of a function call.

```cpp
template <template <class T> class X> void f(A<X>) { }
template<class T> struct B { };
A<B> ab; f(ab); // calls f(A<B>)
```

When the value of the argument corresponding to a non-type template parameter P that is declared with a dependent type is deduced from an expression, the template parameters in the type of P are deduced from the type of the value.

```cpp
template<long n> struct A { };
template<typename T> struct C;
template<typename T, T n> struct C<A<n>> {  using Q = T; };
using R = C<A<2>>::Q; // OK; T was deduced as long from the template argument value in the type A<2>
```

If a template parameter is used only in non-deduced contexts and is not explicitly specified, template argument deduction fails.

The non-deduced contexts are:

- The nested-name-specifier of a type that was specified using a qualified-id

```
nested-name-specifier:
  ::
  type-name ::
  namespace-name ::
  decltype-specifier ::
  nested-name-specifier identifier ::
  nested-name-specifier template(opt) simple-template-id ::
```

```cpp
template<typename T> void good(std::vector<T> x, typename identity<T>::type value = 1);
```

- The expression of a decltype-specifier

```cpp
template<typename T> void f(decltype(*std::declval<T>()) arg);
```

- A non-type template argument or an array bound in which a subexpression references a template parameter.

```cpp
template<std::size_t N> void f(std::array<int, 2 * N> a);
```

- A template parameter used in the parameter type of a function parameter that has a default argument that is being used in the call for which argument deduction is being done.

```cpp
template<typename T, typename F> void f(const std::vector<T>& v, const F& comp = std::less<T>());
std::vector<std::string> v(3);
f(v);
```

- A function parameter for which the associated argument is an overload set (12.3), and one or more of the following apply:

  - more than one function matches the function parameter type (resulting in an ambiguous deduction), or

  - no function matches the function parameter type, or

  - the overload set supplied as an argument contains one or more function templates.

- A function parameter for which the associated argument is an initializer list (9.4.5) but the parameter does not have a type for which deduction from an initializer list is specified (13.10.3.2).

```cpp
template<class T> void g(T);
g({1,2,3});
```

When a type name is specified in a way that includes a non-deduced context, all of the types that comprise that type name are also non-deduced. However, a compound type can include both deduced and non-deduced types.

```cpp
A<T>::B<T2> // both T and T2 are non-deduced
A<I+J>::X<T> // I, J, and T are non-deduced
```

- If the template argument list of P contains a pack expansion that is not the last template argument, the entire template argument list is a non-deduced context.



# partial ordering of function templates

Two sets of types are used to determine the partial ordering. For each of the templates involved there is the original function type and the transformed function type.

To produce the transformed template, for each type, non-type, or template template parameter (including template parameter packs (13.7.4) thereof) synthesize a unique type, value, or class template respectively and substitute it for each occurrence of that parameter in the function type of the template. The type replacing the placeholder in the type of the value synthesized for a non-type template parameter is also a unique synthesized type.

Read https://stackoverflow.com/questions/17005985/what-is-the-partial-ordering-procedure-in-template-deduction

Each function template M that is a member function is considered to have a new first parameter of type X(M), described below, inserted in its function parameter list. If exactly one of the function templates was considered by overload resolution via a rewritten candidate (12.2.2.3) with a reversed order of parameters, then the order of the function parameters in its transformed template is reversed. For a function template M with cv-qualifiers cv that is a member of a class A:

- The type X(M) is “rvalue reference to cv A” if the optional ref-qualifier of M is && or if M has no ref-qualifier and the positionally-corresponding parameter of the other transformed template has rvalue reference type; if this determination depends recursively upon whether X(M) is an rvalue reference type, it is not considered to have rvalue reference type.

- Otherwise, X(M) is “lvalue reference to cv A”.

The deduction process uses the transformed type as the argument template and the original type of the other template as the parameter template. 

The types used to determine the ordering depend on the context in which the partial ordering is done:

- In the context of a function call, the types used are those function parameter types for which the function call has arguments. Default arguments are not considered to be arguments in this context; they only become arguments after a function has been selected.

- In the context of a call to a conversion function, the return types of the conversion function templates are used.

- In other contexts (13.7.7.3) the function template’s function type is used.

Each type nominated above from the parameter template and the corresponding type from the argument template are used as the types of P and A.

Before the partial ordering is done, certain transformations are performed on the types used for partial ordering:

- If P is a reference type, P is replaced by the type referred to.

- If A is a reference type, A is replaced by the type referred to.

If both P and A were reference types (before being replaced with the type referred to above), determine which of the two types (if any) is more cv-qualified than the other; otherwise the types are considered to be equally cv-qualified for partial ordering purposes. The result of this determination will be used below.

Using the resulting types P and A, the deduction is then done. If deduction succeeds for a given type, the type from the argument template is considered to be at least as specialized as the type from the parameter template.

If, for a given type, the types are identical after the transformations above and both P and A were reference types (before being replaced with the type referred to above):

- if the type from the argument template was an lvalue reference and the type from the parameter template was not, the parameter type is not considered to be at least as specialized as the argument type; otherwise,

- if the type from the argument template is more cv-qualified than the type from the parameter template (as described above), the parameter type is not considered to be at least as specialized as the argument type.

If Ai was originally a function parameter pack:

- if P does not contain a function parameter type corresponding to Ai then Ai is ignored;

- otherwise, if Pi is not a function parameter pack, template argument deduction fails.

```cpp
template<class T, class... U> void f(T*, U...) { } // #1
template<class T> void f(T) { } // #2
template void f(int*); // selects #1
```

This process is done twice for each type involved in the partial ordering comparison: once using the transformed template-1 as the argument template and template-2 as the parameter template and again using the transformed template-2 as the argument template and template-1 as the parameter template.

Function template F is at least as specialized as function template G if, for each pair of types used to determine the ordering, the type from F is at least as specialized as the type from G. F is more specialized than G if F is at least as specialized as G and G is not at least as specialized as F.



# function templates in overload resolution

It is possible to overload function templates so that two different function template specializations have the same type. Such specializations are distinct functions and do not violate the one-definition rule (6.3).

If a function template or a member function template specialization is used in a way that involves overload resolution, a declaration of the specialization is implicitly instantiated (13.10.4).

When a call of a function or function template is written (explicitly, or implicitly using the operator notation), template argument deduction (13.10.3) and checking of any explicit template arguments (13.4) are performed for each function template to find the template argument values (if any) that can be used with that function template to instantiate a function template specialization that can be invoked with the call arguments or, for conversion function templates, that can convert to the required type. 

For each function template, if the argument deduction and checking succeeds, the template-arguments (deduced and/or explicit) are used to synthesize the declaration of a single function template specialization which is added to the candidate functions set to be used in overload resolution.

If, for a given function template, argument deduction fails or the synthesized function template specialization would be ill-formed, no such function is added to the set of candidate functions for that template. 

The complete set of candidate functions includes all the synthesized declarations and all of the non-template functions found by name lookup. The synthesized declarations are treated like any other functions in the remainder of overload resolution, except as explicitly noted in 12.2.4.

Only the signature of a function template specialization is needed to enter the specialization in a set of candidate functions. Therefore only the function template declaration is needed to resolve a call for which a template specialization is a candidate.



# template argument part II

Only primary templates are considered when matching the template template argument with the corresponding parameter.

Any partial specializations (13.7.6) associated with the primary template are considered when a specialization based on the template template-parameter is instantiated:

```cpp
template<class T> class A { int x; };// primary template
template<class T> class A<T*> { long x; };// partial specialization
template<template<class U> class V> class C { V<int> y; V<int*> z; };
C<A> c; 
c.y.x; // V<int> within C<A> uses the primary template, so c.y.x has type int
c.z.x; // V<int*> within C<A> uses the partial specialization, so c.z.x has type long
```

A template-argument matches a template template-parameter P when P is at least as specialized as the template-argument A. In this comparison, if P is unconstrained, the constraints on A are not considered.

A template template-parameter P is at least as specialized as a template template-argument A if, given the following rewrite to two function templates, the function template corresponding to P is at least as specialized as the function template corresponding to A according to the partial ordering rules for function templates (13.7.7.3). Given an invented class template X with the template-head of A (including default arguments and requires-clause, if any):

- Each of the two function templates has the same template parameters and requires-clause (if any), respectively, as P or A.

- Each function template has a single function parameter whose type is a specialization of X with template arguments corresponding to the template parameters from the respective function template where, for each template parameter PP in the template-head of the function template, a corresponding template argument AA is formed. If PP declares a template parameter pack, then AA is the pack expansion PP... (13.7.4); otherwise, AA is the id-expression PP.

If the rewrite produces an invalid type, then P is not at least as specialized as A.



# partial specialization Part II

The partial specialization shall be more specialized than the primary template (13.7.6.3).

A non-type argument is non-specialized if it is the name of a non-type parameter. All other non-type arguments are specialized. 

For two partial specializations, the first is more specialized than the second if, given the following rewrite to two function templates, the first function template is more specialized than the second according to the ordering rules for function templates (13.7.7.3):

- Each of the two function templates has the same template parameters and associated constraints (13.5.3) as the corresponding partial specialization.

- Each function template has a single function parameter whose type is a class template specialization where the template arguments are the corresponding template parameters from the function template for each template argument in the template-argument-list of the simple-template-id of the partial specialization.

A partial specialization matches a given actual template argument list if the template arguments of the partial specialization can be deduced from the actual template argument list (13.10.3), and the deduced template arguments satisfy the associated constraints of the partial specialization, if any (13.5.3).

When a template is used in a context that requires an instantiation of the template, it is necessary to determine whether the instantiation is to be generated using the primary template or one of the partial specializations. This is done by matching the template arguments of the template specialization with the template argument lists of the partial specializations.

- If exactly one matching partial specialization is found, the instantiation is generated from that partial specialization. 

- If more than one matching partial specialization is found, the partial order rules (13.7.6.3) are used to determine whether one of the partial specializations is more specialized than the others. If such a partial specialization exists, the instantiation is generated from that partial specialization; otherwise, the use of the template is ambiguous and the program is ill-formed.

- If no matches are found, the instantiation is generated from the primary template.

An example that shows it's not enough that deduction succeeds but also A have to match the deduced A of the partial specialization - which the standard doesn't say explicitly: https://stackoverflow.com/questions/27687389/how-do-we-use-void-t-for-sfinae



# alias template

A template-declaration in which the declaration is an alias-declaration (9.1) declares the identifier to be an alias template. 

```
alias-declaration:
  using identifier attribute-specifier-seq(opt) = defining-type-id ;
```

When a template-id refers to the specialization of an alias template, it is equivalent to the associated type obtained by substitution of its template-arguments for the template-parameters in the defining-type-id of the alias template.

```cpp
template<class T> using Vec = vector<T, Alloc<T>>;
Vec<int> v; // template-id Vec<int> is the same as vector<int, Alloc<int>> v;
```

The defining-type-id in an alias template declaration shall not refer to the alias template being declared. The type produced by an alias template specialization shall not directly or indirectly make use of that specialization.

Alias templates are never deduced by template argument deduction when deducing a template template parameter.

```cpp
template<template<class> class TT> void f(TT<int>);
f(v); // error: Vec not deduced
```

The type of a lambda-expression appearing in an alias template declaration is different between instantiations of that template.



# class template argument deduction

A deducible template is either a class template or is an alias template whose defining-type-id is of the form

```
typename(opt) nested-name-specifier(opt) template(opt) simple-template-id
```

where the nested-name-specifier (if any) is non-dependent and the template-name of the simple-template-id names a deducible template.

A type-specifier of the form

```
typename(opt) nested-name-specifier(opt) template-name
```

is a placeholder for a deduced class type (9.2.9.7). The nested-name-specifier, if any, shall be non-dependent and the template-name shall name a deducible template.

If a placeholder for a deduced class type appears as a decl-specifier in the decl-specifier-seq of an initializing declaration (9.4) of a variable, the declared type of the variable shall be cv T, where T is the placeholder. The placeholder is replaced by the return type of the function selected by overload resolution for class template deduction (12.2.2.9). 

```cpp
std::pair p(2, 4.5); // std::pair is a placeholder for a deduced class type
```

A placeholder for a deduced class type can also be used in the type-specifier-seq in the new-type-id or type-id of a new-expression (7.6.2.8), as the simple-type-specifier in an explicit type conversion (functional notation) (7.6.1.4), or as the type-specifier in the parameter-declaration of a template-parameter (13.2). A placeholder for a deduced class type shall not appear in any other context.

```cpp
template<class T> struct A { A(T, T); };
auto y = new A{1, 2}; // new-type-id
std::back_insert_iterator(vi2) // explicit type conversion (functional notation)
```

```
deduction-guide:
  explicit-specifier(opt) template-name ( parameter-declaration-clause ) -> simple-template-id ;
```

The same restrictions apply to the parameter-declaration-clause of a deduction guide as in a function declaration (9.3.4.6). The simple-template-id shall name a class template specialization. 

The template-name shall be the same identifier as the template-name of the simple-template-id. 

A deduction-guide shall inhabit the scope to which the corresponding class template belongs and, for a member class template, have the same access. Two deduction guide declarations for the same class template shall not have equivalent parameter-declaration-clauses if either is reachable from the other.

```cpp
template<class T, class D = int> struct S { T data; };
template<class U> S(U) -> S<typename U::type>; // deduction guide
```

Deduction guides are not found by name lookup. Instead, when performing class template argument deduction (12.2.2.9), all reachable deduction guides declared for the class template are considered.

Class template argument deduction. When resolving a placeholder for a deduced class type (9.2.9.7) where the template-name names a primary class template C, a set of functions and function templates, called the guides of C, is formed comprising:

(1) If C is defined, for each constructor of C, a function template with the following properties:

- The template parameters are the template parameters of C followed by the template parameters (including default template arguments) of the constructor, if any.

- The types of the function parameters are those of the constructor.

- The return type is the class template specialization designated by C and template arguments corresponding to the template parameters of C.

(2) If C is not defined or does not declare any constructors, an additional function template derived as above from a hypothetical constructor C().

(3) An additional function template derived as above from a hypothetical constructor C(C), called the copy deduction candidate.

(4) For each deduction-guide, a function or function template with the following properties:

- The template parameters, if any, and function parameters are those of the deduction-guide.

- The return type is the simple-template-id of the deduction-guide

(5) In addition, if C is defined and its definition satisfies the conditions for an aggregate class (9.4.2) with the assumption that any dependent base class has no virtual functions and no virtual base classes, and the initializer is a non-empty braced-init-list or parenthesized expression-list, and there are no deduction-guides for C, the set contains an additional function template, called the aggregate deduction candidate. See class template argument deduction part II.

(6) In addition, if C is defined and inherits constructors from a direct base class denoted in the base-specifier-list by a class-or-decltype B. See class template argument deduction part II.

The arguments of a template A are said to be deducible from a type T if, given a class template

```cpp
template <typename> class AA; 
```

with a single partial specialization whose template parameter list is that of A and whose template argument list is a specialization of A with the template argument list of A (13.8.3.2), AA\<T\> matches the partial specialization.

Initialization and overload resolution are performed (as appropriate for the type of initialization performed) for an object of a hypothetical class type, where the guides of the template named by the placeholder are considered to be the constructors of that class type for the purpose of forming an overload set, and the initializer is provided by the context in which class template argument deduction was performed.

The following exceptions apply:

- The first phase in 12.2.2.8 (considering initializer-list constructors) is omitted if the initializer list consists of a single expression of type cv U, where U is, or is derived from, a specialization of the class template directly or indirectly named by the placeholder.

- During template argument deduction for the aggregate deduction candidate, the number of elements in a trailing parameter pack is only deduced from the number of remaining function arguments if it is not otherwise deduced.

If the function or function template was generated from a constructor or deduction-guide that had an explicit-specifier, each such notional constructor is considered to have that same explicit-specifier. All such notional constructors are considered to be public members of the hypothetical class type.



# constraint, concept

A constraint is a sequence of logical operations and operands that specifies requirements on template arguments. The operands of a logical operation are constraints.

There are two binary logical operations on constraints: conjunction and disjunction. These logical operations have no corresponding C++ syntax. For the purpose of exposition, conjunction is spelled using the symbol ∧ and disjunction is spelled using the symbol ∨. The operands of these operations are called the left and right operands. In the constraint A ∧ B, A is the left operand, and B is the right operand.

There are three different kinds of constraints:

- conjunctions (13.5.2.2),

- disjunctions (13.5.2.2), and

- atomic constraints (13.5.2.3).

A conjunction is a constraint taking two operands. To determine if a conjunction is satisfied, the satisfaction of the first operand is checked. If that is not satisfied, the conjunction is not satisfied. Otherwise, the conjunction is satisfied if and only if the second operand is satisfied.

A disjunction is a constraint taking two operands. To determine if a disjunction is satisfied, the satisfaction of the first operand is checked. If that is satisfied, the disjunction is satisfied. Otherwise, the disjunction is satisfied if and only if the second operand is satisfied.

An atomic constraint is formed from an expression E and a mapping from the template parameters that appear within E to template arguments, called the parameter mapping.

To determine if an atomic constraint is satisfied, the parameter mapping and template arguments are first substituted into its expression. If substitution results in an invalid type or expression, the constraint is not satisfied. Otherwise, the lvalue-to-rvalue conversion (7.3.2) is performed if necessary, and E shall be a constant expression of type bool. The constraint is satisfied if and only if evaluation of E results in true.

If, at different points in the program, the satisfaction result is different for identical atomic constraints and template arguments, the program is ill-formed, no diagnostic required.

Two atomic constraints, e1 and e2, are identical if they are formed from the same appearance of the same expression and if, given a hypothetical template A whose template-parameter-list consists of template-parameters corresponding and equivalent (13.7.7.2) to those mapped by the parameter mappings of the expression, a template-id naming A whose template-arguments are the targets of the parameter mapping of e1 is the same (13.6) as a template-id naming A whose template-arguments are the targets of the parameter mapping of e2.

A concept is a template that defines constraints on its template arguments.

```
concept-definition:
  concept concept-name attribute-specifier-seq(opt) = constraint-expression ;
concept-name:
  identifier
constraint-expression:
  logical-or-expression
```

A concept-definition declares a concept. Its identifier becomes a concept-name referring to that concept within its scope. 

A concept-definition shall inhabit a namespace scope.

A concept shall not have associated constraints (13.5.3).

A concept is not instantiated (13.9). A concept cannot be explicitly instantiated (13.9.3), explicitly specialized (13.9.4), or partially specialized (13.7.6).

The constraint-expression of a concept-definition is an unevaluated operand (7.2.3).

The first declared template parameter of a concept definition is its prototype parameter. A type concept is a concept whose prototype parameter is a type template-parameter.

```cpp
template<typename T> concept C = sizeof(T) > 0;
```

A concept-id is a simple-template-id where the template-name is a concept-name. 

A concept-id is a prvalue of type bool, and does not name a template specialization. 

The normal form of an expression E is a constraint (13.5.2) that is defined as follows:

- The normal form of an expression ( E ) is the normal form of E.

- The normal form of an expression E1 || E2 is the disjunction (13.5.2.2) of the normal forms of E1 and E2.

- The normal form of an expression E1 && E2 is the conjunction of the normal forms of E1 and E2.

- The normal form of a concept-id C\<A1, A2, ..., An\> is the normal form of the constraint-expression of C, after substituting A1, A2, ..., An for C’s respective template parameters in the parameter mappings in each atomic constraint. If any such substitution results in an invalid type or expression, the program is ill-formed; no diagnostic is required.

- The normal form of any other expression E is the atomic constraint whose expression is E and whose parameter mapping is the identity mapping. Note: An atomic constraint's expression E is never a logical and expression (7.6.14) nor a logical or expression. A logical negation expression (7.6.2.2) is an atomic constraint; the negation operator is not treated as a logical operation on constraints.

The process of obtaining the normal form of a constraint-expression is called normalization.

A concept-id evaluates to true if the concept’s normalized constraint-expression (13.5.3) is satisfied (13.5.2) by the specified template arguments and false otherwise. 

Since a constraint-expression is an unevaluated operand, a concept-id appearing in a constraint-expression is not evaluated except as necessary to determine whether the normalized constraints are satisfied.

A template declaration (13.1) or templated function declaration (9.3.4.6) can be constrained by the use of a requires-clause. In order for a constrained template to be instantiated (13.9), its associated constraints (13.5.3) shall be satisfied.

```
requires-clause:
  requires constraint-logical-or-expression
constraint-logical-or-expression:
  constraint-logical-and-expression
  constraint-logical-or-expression || constraint-logical-and-expression
constraint-logical-and-expression:
  primary-expression
  constraint-logical-and-expression && primary-expression
```

```cpp
template<typename T> concept C = true;
template<typename T> requires C<T> void f2(T);
template<typename T> void f3(T) requires C<T>;
```

Constraints can also be associated with a declaration through the use of type-constraints in a templateparameter-list or parameter-type-list.

```
type-constraint:
  nested-name-specifier(opt) concept-name
  nested-name-specifier(opt) concept-name < template-argument-list(opt) >
```

A type-constraint Q that designates a concept C can be used to constrain a contextually-determined type or template type parameter pack T with a constraint-expression E defined as follows. 

If Q is of the form C\<A1, ··· , An\>, then let E′ be C\<T, A1, ··· , An\>. Otherwise, let E′ be C\<T\>. 

If T is not a pack, then E is E′, otherwise E is (E′ && ...). 

This constraint-expression E is called the immediately-declared constraint of Q for T. The concept designated by a type-constraint shall be a type concept (13.7.9).

A type-parameter that starts with a type-constraint introduces the immediately-declared constraint of the type-constraint for the parameter.

```cpp
template<typename T> concept C1 = true;
template<typename... Ts> concept C2 = true;
template<typename T, typename U> concept C3 = true;
template<C1 T> struct s1; // associates C1<T>
template<C1... T> struct s2; // associates (C1<T> && ...)
template<C2... T> struct s3; // associates (C2<T> && ...)
template<C3<int> T> struct s4; // associates C3<T, int>
template<C3<int>... T> struct s5; // associates (C3<T, int> && ...)
```

A declaration’s associated constraints are defined as follows:

- If there are no introduced constraint-expressions, the declaration has no associated constraints.

- Otherwise, if there is a single introduced constraint-expression, the associated constraints are the normal form (13.5.4) of that expression.

- Otherwise, the associated constraints are the normal form of a logical and expression (7.6.14) whose operands are in the following order:

  - the constraint-expression introduced by each type-constraint (13.2) in the declaration’s template-parameter-list, in order of appearance, and

  - constraint-expression introduced by a requires-clause following a template-parameter-list (13.1), and

  - the constraint-expression introduced by each type-constraint in the parameter-type-list of a function declaration, and

  - the constraint-expression introduced by a trailing requires-clause (9.3) of a function declaration

The formation of the associated constraints establishes the order in which constraints are instantiated when checking for satisfaction (13.5.2).

```cpp
template<typename T> concept C1 = true;
template<typename T> concept C2 = sizeof(T) > 0;
template<typename T> requires C1<T> && C2<T> void f5(T);
```

A constraint is in disjunctive normal form when it is a disjunction of clauses where each clause is a conjunction of atomic constraints. For atomic constraints A, B, and C, the disjunctive normal form of the constraint A ∧ (B ∨ C) is (A ∧ B) ∨ (A ∧ C). Its disjunctive clauses are (A ∧ B) and (A ∧ C).

A constraint is in conjunctive normal form when it is a conjunction of clauses where each clause is a disjunction of atomic constraints. For atomic constraints A, B, and C, the constraint A ∧ (B ∨ C) is in conjunctive normal form. Its conjunctive clauses are A and (B ∨ C).

A constraint P subsumes a constraint Q if and only if, for every disjunctive clause Pi in the disjunctive normal form of P, Pi subsumes every conjunctive clause Qj in the conjunctive normal form of Q, where

- a disjunctive clause Pi subsumes a conjunctive clause Qj if and only if there exists an atomic constraint Pia in Pi for which there exists an atomic constraint Qjb in Qj such that Pia subsumes Qjb, and

- an atomic constraint A subsumes another atomic constraint B if and only if A and B are identical using the rules described in 13.5.2.3.

Example: Let A and B be atomic constraints (13.5.2.3). The constraint A∧B subsumes A, but A does not subsume A ∧ B. The constraint A subsumes A ∨ B, but A ∨ B does not subsume A. Also note that every constraint subsumes itself. 

The subsumption relation defines a partial ordering on constraints. 

A declaration D1 is at least as constrained as a declaration D2 if

- D1 and D2 are both constrained declarations and D1’s associated constraints subsume those of D2; or

- D2 has no associated constraints.

A declaration D1 is more constrained than another declaration D2 when D1 is at least as constrained as D2, and D2 is not at least as constrained as D1.

This partial ordering is used to determine (more constrained is more specialized)

- the best viable candidate of non-template functions (12.2.4),

- the address of a non-template function (12.3),

- the matching of template template arguments (13.4.4),

- the partial ordering of class template specializations (13.7.6.3), and

- the partial ordering of function templates (13.7.7.3).



# requires expression

A requires-expression is a prvalue of type bool whose value is described below.

```
requires-expression:
  requires requirement-parameter-list(opt) requirement-body
requirement-parameter-list:
  ( parameter-declaration-clause )
requirement-body:
  { requirement-seq }
requirement-seq:
  requirement
  requirement requirement-seq
requirement:
  simple-requirement
  type-requirement
  compound-requirement
  nested-requirement
```

A requires-expression may introduce local parameters using a parameter-declaration-clause (9.3.4.6). A local parameter of a requires-expression shall not have a default argument. These parameters have no linkage, storage, or lifetime; they are only used as notation for the purpose of defining requirements. The parameterdeclaration-clause of a requirement-parameter-list shall not terminate with an ellipsis.

The substitution of template arguments into a requires-expression may result in the formation of invalid types or expressions in its requirements or the violation of the semantic constraints of those requirements. In such cases, the requires-expression evaluates to false; it does not cause the program to be ill-formed. The substitution and semantic constraint checking proceeds in lexical order and stops when a condition that determines the result of the requires-expression is encountered. If substitution (if any) and semantic constraint checking succeed, the requires-expression evaluates to true. 

If a requires-expression contains invalid types or expressions in its requirements, and it does not appear within the declaration of a templated entity, then the program is ill-formed. If the substitution of template arguments into a requirement would always result in a substitution failure, the program is ill-formed; no diagnostic required.

```
simple-requirement:
  expression ;
```

A simple-requirement asserts the validity of an expression.

A requirement that starts with a requires token is never interpreted as a simple-requirement. This simplifies distinguishing between a simple-requirement and a nested-requirement.

```cpp
template<typename T> concept C = requires (T a, T b) { a + b; };
```

```
type-requirement:
  typename nested-name-specifier(opt) type-name ;
```

A type-requirement that names a class template specialization does not require that type to be complete (6.8.1).

```cpp
template<typename T> concept C = requires { typename T::inner; typename S<T>; };
```

```
compound-requirement:
  { expression } noexcept(opt) return-type-requirement(opt) ;
return-type-requirement:
  -> type-constraint
```

A compound-requirement asserts properties of the expression E. Substitution of template arguments (if any) and verification of semantic properties proceed in the following order:

- Substitution of template arguments (if any) into the expression is performed.

- If the noexcept specifier is present, E shall not be a potentially-throwing expression (14.5).

- If the return-type-requirement is present, then:

  - Substitution of template arguments (if any) into the return-type-requirement is performed.

  - The immediately-declared constraint (13.2) of the type-constraint for decltype((E)) shall be satisfied.

```cpp
template<typename T> concept C2 = requires(T x) {
  {*x} -> std::same_as<typename T::inner>;
};
```

```
nested-requirement:
  requires constraint-expression ;
```

A nested-requirement can be used to specify additional constraints in terms of local parameters. The constraint-expression shall be satisfied (13.5.3) by the substituted template arguments, if any.

Substitution of template arguments into a nested-requirement does not result in substitution into the constraint-expression other than as specified in 13.5.2.

```cpp
template<typename U> concept C = sizeof(U) == 1;
template<typename T> concept D = requires (T t) {
  requires C<decltype (+t)>;
}; // D<T> is satisfied if sizeof(decltype (+t)) == 1
```



# class template argument deduction part II

Aggregate deduction candidate. Let x1, . . . , xn be the elements of the initializer-list or designated-initializer-list of the braced-init-list, or of the expression-list. For each xi, let ei be the corresponding aggregate element of C or of one of its (possibly recursive) subaggregates that would be initialized by xi (9.4.2) if

- brace elision is not considered for any aggregate element that has

  - a dependent non-array type,

  - an array type with a value-dependent bound, or

  - an array type with a dependent array element type and xi is a string literal; and

- each non-trailing aggregate element that is a pack expansion is assumed to correspond to no elements of the initializer list, and

- a trailing aggregate element that is a pack expansion is assumed to correspond to all remaining elements of the initializer list (if any).

If there is no such aggregate element ei for any xi, the aggregate deduction candidate is not added to the set.

The aggregate deduction candidate is derived as above from a hypothetical constructor C(T1, . . . , Tn), where

- if ei is of array type and xi is a braced-init-list, Ti is an rvalue reference to the declared type of ei, and

- if ei is of array type and xi is a string-literal, Ti is an lvalue reference to the const-qualified declared type of ei, and

- otherwise, Ti is the declared type of ei,

except that additional parameter packs of the form Pj... are inserted into the parameter list in their original aggregate element position corresponding to each non-trailing aggregate element of type Pj that was skipped because it was a parameter pack, and the trailing sequence of parameters corresponding to a trailing aggregate element that is a pack expansion (if any) is replaced by a single parameter of the form Tn....

```cpp
template <typename T> struct S { T x; T y; };
template <typename T> struct C { S<T> s; T t; };
template <typename T> struct D { S<int> s; T t; };
C c2 = {1, 2, 3}; // error: deduction failed
C c3 = {{1u, 2u}, 3}; // OK, deduces C<int>
D d2 = {1, 2, 3}; // OK, braces elided, deduces D<int>
```

Deduction for alias templates. When resolving a placeholder for a deduced class type (9.2.9.3) where the template-name names an alias template A, the guides of A are the set of functions or function templates formed as follows. For each function or function template f in the guides of the template named by the simple-template-id of the defining-type-id, the template arguments of the return type of f are deduced from the defining-type-id of A according to the process in template argument deduction with the exception that deduction does not fail if not all template arguments are deduced. 

If deduction fails for another reason, proceed with an empty set of deduced template arguments. 

```cpp
template <class T, class U> struct C { C(T, U); }; // #1
template<class T, class U> C(T, U) -> C<T, std::type_identity_t<U>>; // #2
template<class V> using A = C<V *, V *>;
template<std::integral W> using B = A<W>;
// Possible exposition-only implementation:
// The following concept ensures a specialization of A is deduced.
template <class> class AA;
template <class V> class AA<A<V>> { };
template <class T> concept deduces_A = requires { sizeof(AA<T>); };
// The following concept ensures a specialization of B is deduced.
template <class> class BB;
template <class V> class BB<B<V>> { };
template <class T> concept deduces_B = requires { sizeof(BB<T>); };
// f1 is formed from the constructor #1 of C, generating the following function template
template<class T, class U> auto f1(T, U) -> C<T, U>;
// f2 is formed from the deduction-guide #2 of C
template<class T, class U> auto f2(T, U) -> C<T, std::type_identity_t<U>>;
```

Let g denote the result of substituting these deductions into f. If substitution succeeds, form a function or function template f’ with the following properties and add it to the set of guides of A:

- The function type of f’ is the function type of g.

- If f is a function template, f’ is a function template whose template parameter list consists of all the template parameters of A (including their default template arguments) that appear in the above deductions or (recursively) in their default template arguments, followed by the template parameters of f that were not deduced (including their default template arguments), otherwise f’ is not a function template.

- The associated constraints (13.5.3) are the conjunction of the associated constraints of g and a constraint that is satisfied if and only if the arguments of A are deducible (see below) from the return type.

- If f is a copy deduction candidate, then f’ is considered to be so as well.

- If f was generated from a deduction-guide (13.7.2.3), then f’ is considered to be so as well.

- The explicit-specifier of f’ is the explicit-specifier of g (if any).

```cpp
// Deducing arguments for C<T, U> from C<V *, V*> deduces T as V * and U as V *;
// f1’ is obtained by transforming f1 as described by the above procedure.
template<class V> requires deduces_A<C<V *, V *>> 
auto f1_prime(V *, V*) -> C<V *, V *>;
// Deducing arguments for C<T, std::type_identity_t<U>> from C<V *, V*> deduces T as V *;
// f2’ is obtained by transforming f2 as described by the above procedure.
template<class V, class U>
requires deduces_A<C<V *, std::type_identity_t<U>>>
auto f2_prime(V *, U) -> C<V *, std::type_identity_t<U>>;
// The guides for B derived from the above f1’ and f2’ for A are as follows:
template<std::integral W> requires deduces_A<C<W *, W *>> && deduces_B<C<W *, W *>>
auto f1_prime_for_B(W *, W *) -> C<W *, W *>;
template<std::integral W, class U>
requires deduces_A<C<W *, std::type_identity_t<U>>> && deduces_B<C<W *, std::type_identity_t<U>>>
auto f2_prime_for_B(W *, U) -> C<W *, std::type_identity_t<U>>;
int i{};
double d{};
A a1(&i, &i); // deduces A<int>
A a2(i, i); // error: cannot deduce V * from i
A a3(&i, &d); // error: #1: cannot deduce (V*, V*) from (int *, double *)
// #2: cannot deduce A<V> from C<int *, double *>
B b1(&i, &i); // deduces B<int>
B b2(&d, &d); // error: cannot deduce B<W> from C<double *, double *>
```

Resuming the list for the guides of C:

(6)[C++23?] In addition, if C is defined and inherits constructors (9.9) from a direct base class denoted in the base-specifier-list by a class-or-decltype B, let A be an alias template whose template parameter list is that of C and whose defining-type-id is B. If A is a deducible template (9.2.9.3), the set contains the guides of A with the return type R of each guide replaced with typename CC\<R\>::type given a class template

```cpp
template <typename> class CC;
```

whose primary template is not defined and with a single partial specialization

```cpp
template<template-parameter-list of C> CC<B<template argument list of C>> { using type = C<template argument list of C>; }; 
```





# equivalent, functionally equivalent

Defined in 13.7.7.2.

https://en.cppreference.com/w/cpp/language/function\_template

If the validity or meaning of the program depends on whether two constructs are equivalent, and they are functionally equivalent but not equivalent, the program is ill-formed, no diagnostic required.

```cpp
// ill-formed, no diagnostic required
template <int I> void f(A<I>, A<I+10>);
template <int I> void f(A<I>, A<I+1+2+3+4>);
```

When determining whether a given introduced constraint-expression C1 of a declaration in an instantiated specialization of a templated class is equivalent (13.7.7.2) to the corresponding constraint-expression C2 of a declaration outside the class body, C1 is instantiated. If the instantiation results in an invalid expression, the constraint-expressions are not equivalent. This can happen when determining which member template is specialized by an explicit specialization declaration. 

```cpp
template <class T> concept C = true;
template <class T> struct A {
  template <class U> U f(U) requires C<typename T::type>; // #1
  template <class U> U f(U) requires C<T>; // #2
};
template <> template <class U>
U A<int>::f(U u) requires C<int> { return u; } // OK, specializes #2
```

A logical negation expression (7.6.2.2) is an atomic constraint; the negation operator is not treated as a logical operation on constraints. As a result, distinct negation constraint-expressions that are equivalent under 13.7.7.2 do not subsume one another under 13.5.5. Furthermore, if substitution to determine whether an atomic constraint is satisfied (13.5.2.3) encounters a substitution failure, the constraint is not satisfied, regardless of the presence of a negation operator.