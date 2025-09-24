# Entities

The entities of a C++ program are values, objects, references, structured bindings(since C++17), functions, enumerators, types, class members, templates, template specializations, parameter packs(since C++11), and namespaces. Preprocessor macros are not C++ entities. 

- References are not objects. Reference types cannot be cv-qualified at the top level; there is no syntax for that in declaration, and if a qualification is added to a typedef-name or decltype specifier,(since C++11) or type template parameter, it is ignored.



# Names and identifiers

An identifier is an arbitrarily long sequence of digits, underscores, lowercase and uppercase Latin letters, and most Unicode characters. Some restrictions apply for it to be a valid identifier.

A name is the use of one of the following to refer to an entity: an identifier, an overloaded operator name in function notation (operator+, operator new), a user-defined conversion function name (operator bool), a user-defined literal operator name (operator ""\_km); (since C++11), a template name followed by its argument list (MyTemplate\<int\>).

Every name is introduced into the program by a declaration. A name used in more than one translation unit may refer to the same or different entities, depending on linkage.

When the compiler encounters an unknown name in a program, it associates it with the declaration that introduced the name by means of name lookup, except for the dependent names in template declarations and definitions.



# Declarations and definitions

Declarations may introduce entities, associate them with names and define their properties. 

The declarations that define all properties required to use an entity are definitions. 

## ODR-use

Informally,

- an object is odr-used if its value is read (unless it is a compile time constant) or written, its address is taken, or a reference is bound to it,

- a reference is odr-used if it is used and its referent is not known at compile time,

- a function is odr-used if a function call to it is made or its address is taken.

If an object, a reference or a function is odr-used, its definition must exist somewhere in the program; a violation of that is usually a link-time error.

A program must contain only one definition of any non-inline function or variable that is odr-used.



# Statements and expressions

Definitions of functions usually include sequences of statements, some of which include expressions, which specify the computations to be performed by the program.

Relationship between declarations and statements:

excerpt from `[gram.stmt]`:

```
statement:
    labeled-statement
    attribute-specifier-seqopt expression-statement
    attribute-specifier-seqopt compound-statement
    attribute-specifier-seqopt selection-statement
    attribute-specifier-seqopt iteration-statement
    attribute-specifier-seqopt jump-statement
    declaration-statement
    attribute-specifier-seqopt try-block

init-statement:
    expression-statement
    simple-declaration

declaration-statement:
    block-declaration
...
```



Note that there are declaration statements in C++, which are declarations, and are statements. Similarly, simple declarations are init statements. Not all declarations are statements though. The grammar of declarations contains things that are not in the list of statements:

excerpt from `[gram.dcl]`:

```
declaration:
    block-declaration
    nodeclspec-function-declaration
    function-definition
    template-declaration
    deduction-guide
    explicit-instantiation
    explicit-specialization
    linkage-specification
    namespace-definition
    empty-declaration
    attribute-declaration

block-declaration:
    simple-declaration
    asm-definition
    namespace-alias-definition
    using-declaration
    using-directive
    static_assert-declaration
    alias-declaration
    opaque-enum-declaration

simple-declaration:
    decl-specifier-seq init-declarator-listopt ;
    attribute-specifier-seq decl-specifier-seq init-declarator-list ;
    attribute-specifier-seqopt decl-specifier-seq ref-qualifieropt [ identifier-list ] initializer ;
```



# Type

Each object, reference, function, expression in C++ is associated with a type, which may be fundamental, compound, or user-defined, complete or incomplete, etc.

- If an expression initially has the type “reference to T” (`[dcl.ref]`, `[dcl.init.ref]`), the type is adjusted to T prior to any further analysis.

An identifier that names a variable, a function, specialization of a concept,(since C++20) or an enumerator can be used as an expression. The result of an expression consisting of just the identifier is the entity named by the identifier. The type of the expression is the same as the type of the entity named, except for special cases of decltype in lambda and non-type template parameter object.



# Value category

Each expression is characterized by two independent properties: a type and a value category. Each expression has some NON-REFERENCE type, and each expression belongs to exactly one of the three primary value categories: prvalue, xvalue, and lvalue:

- lvalue: things you can take address

- rvalue (xvalue, prvalue): things you can't take address

- glvalue (lvalue, xvalue): may be polymorphic



# id-expression

```
id-expression:
  unqualified-id
  qualified-id
```

Identifiers and some other stuff (e.g. operator bool, ~MyClass) are known as unqualified id-expressions.

A qualified id-expression is an unqualified id-expression prepended by a scope resolution operator ::, and optionally, a sequence of any of the following separated by scope resolution operators: a namespace name, a class name, an enumeration name, a decltype specifier denoting a class or enumeration type. (since C++11)



# Aggregate

An aggregate is one of the following types:

- array type

- class type (typically, struct or union), that has 

  - no user-declared constructors

  - no user-provided, inherited, or explicit constructors(since C++11)(until C++20) no user-declared or inherited constructors (since C++20)

  - no private or protected direct(since C++17) non-static data members

  - no virtual base classes(since C++17)

  - no private or protected direct base classes(since C++17)

  - no virtual member functions

The elements of an aggregate are:

- for an array, the array elements in increasing subscript order, or

- for a class, the direct base classes in declaration order, followed by the direct non-static data members that are neither anonymous bit-fields nor members of an anonymous union, in declaration order.



# Class



## Default constructor

Implicitly-declared default constructor: If no user-declared constructors of any kind are provided for a class type, the compiler will always declare a default constructor as an inline public member of its class.

Implicitly-defined default constructor: If the implicitly-declared or explicitly-defaulted default constructor is not defined as deleted(since C++11), it is defined (that is, a function body is generated and compiled) by the compiler if odr-used or needed for constant evaluation(since C++11), and it has the same effect as a user-defined constructor with empty body and empty initializer list.

Trivial default constructor

The default constructor for class T is trivial (i.e. performs no action) if all of the following is true:

- The constructor is not user-provided (i.e., is implicitly-defined or defaulted on its first declaration).

- T has no virtual member functions.

- T has no virtual base classes.

- T has no non-static members with default initializers.(since C++11)

- Every direct base of T has a trivial default constructor.

- Every non-static member of class type (or array thereof) has a trivial default constructor.



## Converting constructor

A constructor that is not declared with the specifier explicit is called a converting constructor. It is said that a converting constructor specifies an implicit conversion from the types of its arguments (if any) to the type of its class

```cpp
struct A
{
    A() { }         // converting constructor (since C++11)  
    A(int) { }      // converting constructor
    A(int, int) { } // converting constructor (since C++11)
};
```



## User-defined conversion function

Conversion function is declared like a non-static member function or member function template with no parameters, no explicit return type, and with the name of the form:

(1) operator conversion-type-id // Declares a user-defined conversion function that participates in all implicit and explicit conversions.

(2) explicit operator conversion-type-id // Declares a user-defined conversion function that participates in direct-initialization and explicit conversions only.

(3) explicit ( expression ) operator conversion-type-id	// Declares a user-defined conversion function that is conditionally explicit. (since C++20)

Regardless of typedef, conversion-type-id cannot represent an array or a function type.



## Pointers in inheritance

When inheritance becomes sufficiently complicated (multiple and/or virtual inheritance are not the only indicators, but they are common ones), raw pointers defined as pointer-to-base and ones defined as pointer-to-derived can hold different bit patterns even when they’re pointing to the same object. When such pointers are compared or assigned to each other, the compiler makes appropriate adjustments so that the operations yield the correct result.

```cpp
Derived *dp = new Derived; // dp = 0x23f38b613e0
Base *bp = dp; // bp = 0x23f38b613f0
bp == dp; // true
```



# Initializations



## Zero-initialization

(1) If T is a scalar type, the object is initialized to the value obtained by explicitly converting the integer literal ​0​ (zero) to T.

(2) If T is a non-union class type:

- all padding bits are initialized to zero bits,

- each non-static data member is zero-initialized,

- each non-virtual base class subobject is zero-initialized, and

if the object is not a base class subobject, each virtual base class subobject is zero-initialized.

(4) If T is array type, each element is zero-initialized.



## Default-initialization

This is the initialization performed when an object is constructed with no initializer.

(1) If T is a (possibly cv-qualified) class type, the constructors are considered and subjected to overload resolution against the empty argument list. The constructor selected (which is one of the default constructors) is called to provide the initial value for the new object;

(2) If T is an array type, every element of the array is default-initialized;

(3) Otherwise: default-initialization of non-class variables with automatic and dynamic storage duration produces objects with indeterminate values; static and thread-local objects get zero initialized.



## Value-initialization

This is the initialization performed when an object is constructed with an empty initializer.

1) if T is a class type with no default constructor or with a user-provided or deleted(since C++11) default constructor, the object is default-initialized;

2) if T is a class type with a default constructor neither user-provided nor deleted(since C++11), the object is zero-initialized and the semantic constraints for default-initialization are checked, and if T has a non-trivial default constructor, the object is default-initialized;

3) if T is an array type, each element of the array is value-initialized;

4) otherwise, the object is zero-initialized.



## List-initialization

### Direct-list-initialization

(1) T object \{ arg1, arg2, ... \};

(2) T \{ arg1, arg2, ... \}

(3) new T \{ arg1, arg2, ... \}

(4) Class \{ T member \{ arg1, arg2, ... \}; \};

(5) Class::Class() : member \{ arg1, arg2, ... \} \{...\}

### Copy-list-initialization

(1) T object = \{ arg1, arg2, ... \};

(2) function (\{ arg1, arg2, ... \})

(3) return \{ arg1, arg2, ... \};

(4) object [\{ arg1, arg2, ... \}]

(5) object = \{ arg1, arg2, ... \}

(6) U (\{ arg1, arg2, ... \}) // functional cast expression

(7) Class \{ T member = \{ arg1, arg2, ... \}; \};

Copy-initialization is less permissive than direct-initialization: explicit constructors are not converting constructors and are NOT CONSIDERED for copy-initialization.

If T is an aggregate class and the braced-init-list, which does not contain a designated initializer list,(since C++20) has a single element of the same or derived type (possibly cv-qualified), the object is initialized from that element (by copy-initialization for copy-list-initialization, or by direct-initialization for direct-list-initialization).

Otherwise, if T is a character array and the braced-init-list has a single element that is an appropriately-typed string literal, the array is initialized from the string literal as usual.

Otherwise, if T is an aggregate type, aggregate initialization is performed.

Otherwise, if the braced-init-list is empty and T is a class type with a default constructor, value-initialization is performed

Otherwise, if T is a specialization of std::initializer\_list, the T object is initialized per List-initializing std::initializer\_list.

Otherwise, the constructors of T are considered, in two phases:

(1) All constructors that take std::initializer\_list as the only argument, or as the first argument if the remaining arguments have default values, are examined, and matched by overload resolution against a single argument of type std::initializer\_list.

(2) If the previous stage does not produce a match, all constructors of T participate in overload resolution against the set of arguments that consists of the elements of the braced-init-list, with the restriction that only non-narrowing conversions are allowed. If this stage produces an explicit constructor as the best match for a copy-list-initialization, compilation fails (note, in simple copy-initialization, explicit constructors are not considered at all).

Otherwise (if T is not a class type), if the braced-init-list has only one element and either T is not a reference type or is a reference type whose referenced type is same as or is a base class of the type of the element, T is direct-initialized (in direct-list-initialization) or copy-initialized (in copy-list-initialization), except that narrowing conversions are not allowed.

Otherwise, if T is a reference type that is not compatible with the type of the element, a prvalue is generated. The prvalue initializes its result object by copy-list-initialization. The prvalue is then used to direct-initialize the reference (this fails if the reference is a non-const lvalue reference). The type of the temporary is the type referenced by T(since C++17), unless T is “reference to array of unknown bound of U”(since C++20)

Otherwise, if the braced-init-list has no elements, T is value-initialized.



## Aggregate initialization (It is a form of list-initialization since C++11)

For each explicitly initialized element:

...

Otherwise, the element is initialized from the corresponding initializer clause of the initializer list. The initialization is direct-initialization if the initializer list is a designated initializer list and the initializer begins with =, otherwise the initialization is copy-initialization:(since C++20)

- If the initializer clause is an expression, implicit conversions are allowed as per copy-initialization, except that narrowing conversions are prohibited(since C++11).

- If the initializer clause is a nested braced-init-list (which is not an expression), list-initialize the corresponding element from that clause, which will(since C++11) recursively apply the rule if the corresponding element is a subaggregate.

For a non-union aggregate, each element that is not an explicitly initialized element is initialized as follows:

- If the element has a default member initializer, the element is initialized from that initializer.(since C++11)

- Otherwise, if the element is not a reference, the element is copy-initialized from an empty initializer list.

- Otherwise, the program is ill-formed.

Brace elision: The braces around the nested initializer lists may be elided (omitted), in which case as many initializer clauses as necessary are used to initialize every member or element of the corresponding subaggregate, and the subsequent initializer clauses are used to initialize the following members of the object. However, if the object has a sub-aggregate without any members (an empty struct, or a struct holding only static members), brace elision is not allowed, and an empty nested list \{\} must be used.





# Initializer list

A std::initializer\_list object is automatically constructed when:

- a braced-init-list is used to list-initialize an object, where the corresponding constructor accepts an std::initializer\_list parameter,

- a braced-init-list is used as the right operand of assignment or as a function call argument, and the corresponding assignment operator/function accepts an std::initializer\_list parameter,

- a braced-init-list is bound to auto, including in a ranged for loop.

std::initializer\_list does not copy the backing array of the corresponding initializer list.

## List-initializing std::initializer\_list

An object of type std::initializer\_list\<E\> is constructed from an initializer list as if the compiler generated and materialized(since C++17) a prvalue of type “array of N const E”, where N is the number of elements in the initializer list; this is called the initializer list’s backing array. Each element of the backing array is copy-initialized with the corresponding element of the initializer list, and the std::initializer\_list\<E\> object is constructed to refer to that array.



# Conversions

## Qualification conversion

Generally speaking:

A prvalue of type pointer to cv-qualified type T can be converted to a prvalue pointer to a more cv-qualified same type T (in other words, constness and volatility can be added).

A prvalue of type pointer to member of cv-qualified type T in class X can be converted to a prvalue pointer to member of more cv-qualified type T in class X.



# User-defined conversion

A user-defined conversion consists of zero or one non-explicit single-argument converting constructor or non-explicit conversion function call.



# Implicit conversion sequences

Three forms of implicit conversion sequences:



## Standard conversion sequence

Consists of the following, in this order:

1) zero or one conversion from the following set:

- lvalue-to-rvalue conversion,

- array-to-pointer conversion, and

- function-to-pointer conversion;

2) zero or one numeric promotion or numeric conversion;

3) zero or one function pointer conversion; (since C++17)

4) zero or one qualification conversion.



## User-defined conversion sequence

Consists of the following, in this order:

1) zero or one standard conversion sequence;

2) zero or one user-defined conversion;

3) zero or one standard conversion sequence (only if a user-defined conversion is used).



## Ellipsis conversion sequences

An ellipsis conversion sequences occurs when an argument in a function call is matched with the ellipsis parameter specification of the function called.





# Overload resolution

In order to compile a function call, the compiler must first perform name lookup, which, for functions, may involve argument-dependent lookup, and for function templates may be followed by template argument deduction.

Overload resolution proceeds through the following steps:

1. Building the set of candidate functions.

2. Trimming the set to only viable functions.

3. Analyzing the set to determine the single best viable function (this may involve ranking of implicit conversion sequences).



## Candidate functions

Before overload resolution begins, the functions selected by name lookup and template argument deduction are combined to form the set of candidate functions.

1) Call to a named function

2) Call to a class object

3) Call to an overloaded operator

4) Initialization by constructor

5) Copy-initialization by conversion

6) Non-class initialization by conversion

7) Reference initialization by conversion

8) List-initialization

When an object of non-aggregate class type T is list-initialized, two-phase overload resolution takes place.

At phase 1, the candidate functions are all initializer-list constructors of T and the argument list for the purpose of overload resolution consists of a single initializer list argument.

If overload resolution fails at phase 1, phase 2 is entered, where the candidate functions are all constructors of T and the argument list for the purpose of overload resolution consists of the individual elements of the initializer list.

If the initializer list is empty and T has a default constructor, phase 1 is skipped.

In copy-list-initialization, if phase 2 selects an explicit constructor, the initialization is ILL-FORMED (AS OPPOSED TO all over copy-initializations where explicit constructors are NOT EVEN CONSIDERED).

9) Additional rules for function template candidates

When a call of a function or function template is written (explicitly, or implicitly using the operator notation), template argument deduction (13.10.3) and checking of any explicit template arguments (13.4) are performed for each function template to find the template argument values (if any) that can be used with that function template to instantiate a function template specialization that can be invoked with the call arguments or, for conversion function templates, that can convert to the required type. 

For each function template, if the argument deduction and checking succeeds, the template-arguments (deduced and/or explicit) are used to synthesize the declaration of a single function template specialization which is added to the candidate functions set to be used in overload resolution. The set of conversions allowed on deduced arguments is limited - see template argument deduction.

If, for a given function template, argument deduction fails or the synthesized function template specialization would be ill-formed, no such function is added to the set of candidate functions for that template. 

The complete set of candidate functions includes all the synthesized declarations and all of the non-template functions found by name lookup. The synthesized declarations are treated like any other functions in the remainder of overload resolution, except as explicitly noted in tie-breaker rules below.

Note that only non-template and primary template overloads participate in overload resolution. The specializations are not overloads and are not considered. Only after the overload resolution selects the best-matching primary function template, its specializations are examined to see if one is a better match.

10) Additional rules for constructor candidates

11) Additional rules for member function candidates



## Viable functions

Given the set of candidate functions, constructed as described above, the next step of overload resolution is examining arguments and parameters to reduce the set to the set of viable functions. To be included in the set of viable functions, the candidate function must satisfy the following:

1-3) #arguments == #parameters, except for ellipsis parameter and appropriate default arguments

4) If the function has an associated constraint, it must be satisfied(since C++20)

5) For every argument there must be at least one implicit conversion sequence that converts it to the corresponding parameter.

User-defined conversions (both converting constructors and user-defined conversion functions) are prohibited from taking part in implicit conversion sequence where it would make it possible to apply more than one user-defined conversion.

6) If any parameter has reference type, reference binding is accounted for at this step: if an rvalue argument corresponds to non-const lvalue reference parameter or an lvalue argument corresponds to rvalue reference parameter, the function is not viable.



## Best viable function

For each pair of viable function F1 and F2, the implicit conversion sequences from the i-th argument to i-th parameter are ranked to determine which one is better (except the first argument, the implicit object argument for static member functions has no effect on the ranking).

F1 is determined to be a better function than F2 if implicit conversions for all arguments of F1 are not worse than the implicit conversions for all arguments of F2, and

1) there is at least one argument of F1 whose implicit conversion is better than the corresponding implicit conversion for that argument of F2

2) or, if not that, (only in context of non-class initialization by conversion), the standard conversion sequence from the return type of F1 to the type being initialized is better than the standard conversion sequence from the return type of F2

3) or, if not that, (only in context of initialization by conversion function for direct reference binding of a reference to function type), the return type of F1 is the same kind of reference (lvalue or rvalue) as the reference being initialized, and the return type of F2 is not(since C++11)

4) or, if not that, F1 is a non-template function while F2 is a template specialization

5) or, if not that, F1 and F2 are both template specializations and F1 is more specialized according to the partial ordering rules for template specializations

6) or, if not that, F1 and F2 are non-template functions with the same parameter-type-lists, and F1 is more constrained than F2 according to the partial ordering of constraints

(since C++20)

7) or, if not that, F1 is a constructor for a class D, F2 is a constructor for a base class B of D, and for all arguments the corresponding parameters of F1 and F2 have the same type:(since C++11)

struct B: A \{ using A::A; B(); \};

B b; // B::B()

8) or, if not that, F2 is a rewritten candidate and F1 is not(since C++20)

9) or, if not that, F1 and F2 are both rewritten candidates, and F2 is a synthesized rewritten candidate with reversed order of parameters and F1 is not(since C++20)

10) or, if not that, F1 is generated from a user-defined deduction-guide and F2 is not(since C++17)

11) or, if not that, F1 is the copy deduction candidate and F2 is not(since C++17)

12) or, if not that, F1 is generated from a non-template constructor and F2 is generated from a constructor template(since C++17)



## Ranking of standard conversion sequence

Each type of standard conversion is assigned one of three ranks:

1) Exact match: no conversion required, lvalue-to-rvalue conversion, qualification conversion, function pointer conversion,(since C++17) user-defined conversion of class type to the same class

2) Promotion: integral promotion, floating-point promotion

3) Conversion: integral conversion, floating-point conversion, floating-integral conversion, pointer conversion, pointer-to-member conversion, boolean conversion, user-defined conversion of a derived class to its base

Binding of a reference parameter directly to the argument expression is either Identity or a derived-to-base Conversion

The rank of the standard conversion sequence is the worst of the ranks of the standard conversions it holds (there may be up to three conversions).



## Ranking of implicit conversion sequences

The argument-parameter implicit conversion sequences considered by overload resolution correspond to implicit conversions used in copy initialization (for non-reference parameters), except that when considering conversion to the implicit object parameter or to the left-hand side of assignment operator, conversions that create temporary objects are not considered.

When a parameter of reference type binds directly (9.4.4) to an argument expression, the implicit conversion sequence is the identity conversion, unless the argument expression has a type that is a derived class of the parameter type, in which case the implicit conversion sequence is a derived-to-base conversion.



1) A standard conversion sequence is always better than a user-defined conversion sequence or an ellipsis conversion sequence.

2) A user-defined conversion sequence is always better than an ellipsis conversion sequence

3) A standard conversion sequence S1 is better than a standard conversion sequence S2 if

a) S1 is a proper subsequence of S2, excluding lvalue transformations. The identity conversion sequence is considered a subsequence of any non-identity conversion

b) or, if not that, the rank of S1 is better than the rank of S2

c) or, if not that, both S1 and S2 are binding to a reference parameter to something other than the implicit object parameter of a ref-qualified member function, and S1 binds an rvalue reference to an rvalue while S2 binds an lvalue reference to an rvalue

e) or, if not that, both S1 and S2 are binding to a reference parameters only different in top-level cv-qualification, and S1's type is less cv-qualified than S2's.

f) Or, if not that, S1 and S2 only differ in qualification conversion, and the result of S1 can be converted to the result of S2 by a qualification conversion.(since C++20)

4) A user-defined conversion sequence U1 is better than a user-defined conversion sequence U2 if they call the same constructor/user-defined conversion function or initialize the same class with aggregate-initialization, and in either case the second standard conversion sequence in U1 is better than the second standard conversion sequence in U2

If there are multiple well-formed implicit conversion sequences converting the argument to the parameter type, the implicit conversion sequence associated with the parameter is defined to be the unique conversion sequence designated the ambiguous conversion sequence. The ambiguous conversion sequence is treated as a user-defined conversion sequence that is indistinguishable from any other user-defined conversion sequence.



## List initialization special rules

In list initialization, the argument is a braced-init-list, which isn't an expression, so the implicit conversion sequence into the parameter type for the purpose of overload resolution is decided by the following special rules (i.e. not by the above Ranking of implicit conversion sequences rules):

1) A list-initialization sequence L1 is better than list-initialization sequence L2 if L1 initializes an std::initializer\_list parameter, while L2 does not.

If not that, determine a single "effective" implicit conversion sequence for the purpose of ranking:

If the parameter type is some aggregate X and the initializer list consists of exactly one element of same or derived class (possibly cv-qualified), the implicit conversion sequence is the one required to convert the element to the parameter type.

Otherwise, if the parameter type is std::initializer\_list\<X\>, and there is a non-narrowing implicit conversion from every element of the initializer list to X, the implicit conversion sequence for the purpose of overload resolution is the worst conversion necessary. If the braced-init-list is empty, the conversion sequence is the identity conversion.

Otherwise, if the parameter type is a non-aggregate class type X, overload resolution picks the constructor C of X to initialize from the argument initializer list

- If C is not an initializer-list constructor and the initializer list has a single element of possibly cv-qualified X, the implicit conversion sequence has Exact Match rank. If the initializer list has a single element of possibly cv-qualified type derived from X, the implicit conversion sequence has Conversion rank. 

- otherwise, the implicit conversion sequence is a user-defined conversion sequence with the second standard conversion sequence an identity conversion.

If multiple constructors are viable but none is better than the others, the implicit conversion sequence is the ambiguous conversion sequence.

Otherwise, if the parameter type is an aggregate which can be initialized from the initializer list according by aggregate initialization, the implicit conversion sequence is a user-defined conversion sequence with the second standard conversion sequence an identity conversion.

Otherwise, if the parameter is a reference, reference initialization rules apply

Otherwise, if the parameter type is not a class and the initializer list has one element, the implicit conversion sequence is the one required to convert the element to the parameter type

Otherwise, if the parameter type is not a class type and if the initializer list has no elements, the implicit conversion sequence is the identity conversion.



Example:

```cpp
void fn(int, int) const{}
void fn(int, double b = 1.0) {}
t.fn(10, 20); // compiler error!
```

nonconst object to const member is a standard conversion (this pointer); an argument implicit conversion is also standard conversion; 



Template: see templates, constraints, concepts

