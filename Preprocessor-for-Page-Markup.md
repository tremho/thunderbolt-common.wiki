
## Using the pre-processor

When composing page markup, there are occasionally instances where you might want to have different markup for different situations that you can define.

_Note: Preprocessor operations for Component markup is not currently supported_

This is where the preprocessor comes in. Use it to conditionally emit sections of markup depending upon conditionals.  Define values that may be used to test as conditionals, or to embed within the emitted line code.

#### Declaring a preprocessor statement

Preprocessor statements are enclosed within an XML-style comment, like this:

    <!-- #if desktop -->
    <!-- #define Mode=Release -->
    <!-- #else -->
    <!-- #define Mode=Development -->
    <!-- #end if -->

It is important that each preprocessor line be contained within its own comment wrapper (`<!-- -->`). Multi-line comments containing preprocessor directives is unsupported.

#### Case-sensitivity
Preprocessor directives themselves are not case sensitive.  That is, `#define`, `#DEFINE`, and `#Define` are all equivalent, as are `#if` and `#IF`.

_Tokens_ and their _referenced values_, however, __are__ case-sensitive.  Thus, `#define COLOR=GREEN`  is not the same as `#define color=green`

#### Reserved tokens
The following tokens are reserved and should not be used when defining custom values.  
Each of these tokens are semi-case insensitive, meaning, for example, `DESKTOP`, `desktop`, and `Desktop` are all reserved, but something like `dEskToP` is not.

- `DESKTOP` - used as in `<!-- #if desktop -->`  Evaluates true if output is destined for Desktop applications
- `MOBILE` - used as in `<!-- #if mobile -->`  Evaluates true if output is destined for Nativescript mobile export
- `TRUE` - used as in `<!-- #if true -->` May be useful for troubleshooting. Always evaluates true.
- `FALSE` - used as in `<!-- #if false -->` May be useful for troubleshooting. Always evaluates false.

#### Conditional code by target

A common use of the preprocessor is to target markup code to either desktop or mobile separately.

    <!-- #if desktop -->
    <simple-label text="This appears only for desktop"/>
    <!-- #else -->
    <simple-label text="This appears only for mobile"/>
    
    <!--- #if false -->
    <... all the markup here will be ignored...>
    <!-- #end if -->


#### Define a value

You may define values you later use to compare to or embed into emitted lines using the `#define` statement.

Use a single `=` character to assign a value to the token name. Do not use quotes unless you wish these to be part of the value.

    <!-- #define FOO=foobar -->

#### Conditionals using defined values

You may test defined values for matches as a conditional test, like so

    <!-- #if FOO==foobar -->
      <simple-label text="the foobar case goes here"/>
    <!-- #else if FOO=baz -->
      <simple-label text="the baz case goes here"/>
    <!-- #else -->
      <simple-label text="all other cases go here"/>
    <!-- #end if -->

The use of the double-equals (`==`)is important here.  

_Inequality_ is also supported, using `!=`:

    <!-- #if FOO!=foobar -->
      <simple-label text="this is not foobar"/>
    <!-- #end if -->

There may be spaces around the `==` or `!=` operators to separate the token and test value better, if you like.

#### Emitting defined values in markup

You can create a value of _substitution text_ (aka "macro") that is emitted into the emitted markup by defining a token with a value and referencing that token with #{name} in your code.

For example:

    <!-- #define Color=green -->
    <simple-text text="example of embedding" color="#{Color}"/>

will result in the output: 

    <simple-text text="example of embedding" color="green"/>

##### Null handling

An undefined token will return an empty string (""), but of course without the quotes.
To test for an undefined value, simply do not include a value to test. Example:  `<!-- #if Unknown== -->` returns true if `Unknown` is not defined.

##### Redefinition

Token values can be redefined. A previously defined value will change if a new #define statement declares it with a new value.
A token can be reset by `<!-- #define Token= -->`, which effectively sets the value of _Token_ to nothing.

#### Table of recognized preprocessor directives

-------
| directive                 | description                                                                                              |
| ---------                 | -----------                                                                                             |
| #if desktop               | evaluates `true` when output is targeted to desktop project, `false` when exporting to Nativescript.     |
| #if mobile                | evaluates `true` when output is targeted to Nativescript export, `false` for desktop.                    |
| #if true                  | always evaluates `true` |
| #if false                 | always evaluates `false` |
| #if _token_ == _value_     | evaluates `true` if the previously defined token _token_ has the value _value_ |
| #if _token_ != _value_     | evaluates `true` if the previously defined token _token_ does _not_ represent the value _value_ | 
| #else                     | evaluates `true` if the previous `#if` statement evaluated to `false`, and vice-versa |
| #else if <br/> #elseif    | considers a subsequent `if` evaluation if the preceding was false, within the original `end if` block |
| #end if <br/> #endif      | ends an `#if`/`#else`/`#else if` block. |
| #define _token_ = _value_ | Assigns the value _value_ to be represented by the token name _token_. |
| #{_token_}                | Finds a previously defined token named _token_ and the value for that token is substituted in its place |
-------
