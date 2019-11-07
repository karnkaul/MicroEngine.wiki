## File Format
Rules describing the format for all text files, including newly created ones; enforced by `.editor-config` (IDE/editor must support it natively/via plugins):
1. `\n` end-of-line (not `\r\n`)
1. `\t` indentation (not spaces)
1. ASCII/UTF-8 encoding

## C++ Code Format
There are quite a few rules, enforced via `.clang-format`, though most are left to default. Regularly run `clang-format` on newly written code to auto-format it based on the project's rules.

### Custom Standards
These are not enforced by any ruleset, but are conventions that must be followed throughout the codebase.

#### Comments
Comments are generally *discouraged* and should only be present to address the "**why**" about something not intuitive/obvious; the **what** and **how** is inferrable from the code (and if it is not, make it so - self-documenting).
API functions may be prefaced by a comment describing intended usage / expected side-effects, above the declaration (definition for template functions), for IDEs to display on hover/call.

#### Variables
Variable names are in `camelCase` and describe what they represent; this *includes* function objects and lambdas. The use of `_` is discouraged except for prefixes.
Prefixes:
* Scope:
	* Local variables: none
	* Struct members: none
	* Static variables: `s_`
	* Global variables: `g_`
	* Class members: `m_`
* Group:
	* Booleans: `b` (`bQuitting`, `m_bIsDone`)
	* Optionals: `o`
	* (Raw) Pointers: `p`
	* `std::unique_ptr`: `u`
	* Handles : `h`

#### Functions
Function names are in `PascalCase` and describe what they do/what they return. Forms:
```
<return-type> <name>(<args>)
s32 Foo(Bar bar)

auto <name>(<args>) -> <return-type>
auto Foo(Bar bar) -> s32
```
Lambdas / closures:
```
[<capture-list>](<args>) -> <return-type>
[&](Bar bar) -> s32
```

#### Types
Type names are in `PascalCase` and describe an instance of the type.

`struct`:
* Used to group/pass/store data
* Can contain convenience member functions
* Should not be involved in inheritance

`class`:
* Used to perform a complicated task / manage one or more resources
* (Base classes) Should explicitly define *tors in cpp files (including move semantics)
* Should inherit from `NoCopy` / contain a non-copiable member (like `unique_ptr`) if applicable
* Multiple inheritance is forbidden

Forward-declare types when possible to minimise includes in headers.

#### Const Correctness
* Unless an variable needs to modify the object it's aliased to, it should be `const` (even if the received object isn't)
* Unless a member function modifies member variables, it should be be a `const` member function

#### Return Value Optimisation
* If a function creates a temporary object to be returned, just return the object, the [compiler will elide the copy](https://en.cppreference.com/w/cpp/language/copy_elision); it is *more expensive* to `std::move` a returning temporary!

### STL Usage
In general, usage of STL is highly recommended over building custom data structures / algorithms. (`MicroEngine` can afford to liberally use STL because it is not a library; usage is self-contained within one application.)

#### Strings
C++ provides wrappers to deal with `char*` buffers:
* `std::string` is the default class to use, it will not even allocate on the heap for small strings. However, it *is* a heavy object, so:
	* If a function only needs to look at a string, use `const string&` or `string_view` as the argument
	* If a function needs to take ownership of a string, use `string` as the argument, and `std::move(temp)` at call sites where a copy can be avoided
* `std::string_view` is a lightweight object that can be passed around like a `const char*` but also provides utility member functions (like `string`). Keep in mind that a `string_view` *does not* own any of the data it is "viewing", so be careful about storing them

#### Containers
* `std::vector<T>` is the default container and it is extremely performant (except in certain cases); don't use anything else unless there's a good reason for it
* `std::unordered_map<K, V>` is an efficient and performant "dictionary": use it when you need to map unique keys to values

#### Smart Pointers
The core concept behind smart pointers is "ownership": the code needs to be architected around what objects own what other objects, instead of "who calls `delete` on this pointer". 

* Single-owners: By default, an object on the heap/free-store should only have one owner: that owner is responsible for the lifetime of the object (though other parts of the code may request its destruction). `std::unique_ptr<T>` models that perfectly, and also comes with in-built constraints, eg, throws compile errors on attempts to copy a `unique_ptr` / an object containing one.

* Multiple-owners: In some cases an object may have multiple owners - ie, needs to be kept alive as long as the last owner still needs to use it. `std::shared_ptr<T>` and `std::weak_ptr<T>` model this together: a `weak_ptr` must first be "locked" and upgraded to a `shared_ptr`, which maintains a reference count for the object it is managing. Each `shared_ptr` copy will increment the reference count, and each destructor will decrement it; once the count is 0, `~shared_ptr()` will destroy the owned object and free the memory. This is used for `Input` registration: the token that is returned is a `shared_ptr`, while `Input` keeps a `weak_ptr` itself; this way it can discard all stale `weak_ptr`s before issuing callbacks.

#### Algorithms
The `<algorithm>` header provides many useful utilities that operate seamlessly on STL types and containers:
* `find`
* `find_if`
* `sort`
* `for_each`
* `remove_if`
* `partition`
