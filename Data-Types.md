# Data Types
## Numbers
Numbers are built on top of Python's number types and can thus support a combination of arbitrarily-large integers and double-precision floating points. The web level should also support the same, though may deviate from Python-based versions due to the different host language and the necessity to work-around the quirks of JavaScript when running in a browser. Any valid number literal in the interpreter's host language should be properly read. You should not count on consistent results when floating point numbers are involved in any calculation or on any numbers with true division.

## Booleans
Booleans are built on the host language's boolean type. In Scheme, the boolean `#f` is the only false value. All other values, including the boolean `#t` are considered true. Scheme booleans may be inputted either as their canonical `#t` or `#f` representations or as any capitalization of the words "true" or "false". To ease implementation, an interpreter may output booleans as any representation that is valid as input. The Python-based project and staff interpreter will output booleans as True and False while the Dart-based web interpreter will use true and false.

## Symbols
Symbols are used as identifiers in Scheme. Valid symbols consist of only the following characters:

`ABCDEFGHIJKLMNOPQRSTUVWXYZabcdefghijklmnopqrstuvwxyz0123456789!$%&*/:<=>?@^_~+-.`  

All symbols are case-insensitive and should be internally stored with lowercase letters. Symbols must not form a valid integer or floating-point number.

## Strings
Unlike other implementations, 61A Scheme has no concept of characters. Strings are considered primitive data types in their own right. Strings can be entered into the intepreter as a sequence of characters inside double quotes, with certain characters, such as line breaks and double quotes escaped. As a general rule, if a piece of text would be valid as a JSON key, it should work as a string in Scheme. Because the student and staff interpreters have little use for strings, they lack proper support for their manipulation. The web interpreter, which requires strings for JS interop (among other things), has more extensive support, which is described in the web primitives document.

## Pairs and Lists
Pairs are a built-in data structure consisting of two fields, a `car` and a `cdr`. Each of these two fields can contain any Scheme data type, including another pair. Pairs can be constructed by passing the values for the two fields as arguments to `cons`.

`nil` is a special value in Scheme which represents the empty list. It can be inputted by typing nil into the interpreter.

A list is defined as either `nil` or a pair whose `cdr` is another list. This may also be referred to as a well-formed list.

Pairs are displayed in the form `(a . b)` where `a` is the `car` and `b` is the `cdr`. If `b` is nil, it will be omitted along with the preceding dot, so a pair constructed as `(cons 1 nil)` would be displayed as `(1)`. If `b` is another pair, the dot preceding `b` and the parentheses wrapping around it are omitted, so a list constructed as `(cons 1 (cons 2 nil))` would be displayed as `(1 2)`.

## Procedures
Procedures represent some subroutine within a Scheme program. Procedures are first-class in Scheme, meaning that they can be bound to names and passed around just like any other Scheme value.

Procedures can be called on some number of arguments, performing some number of actions and then returning some Scheme value.

A procedure call can be performed with the syntax `(<operator> <operand> ...)`, where `<operator>` is some expression that evaluates to a procedure and each `<operand>` (of which there can be any number, including 0) evaluates to one of the procedure's arguments.

There are several types of procedures. Primitive procedures (or just primitives) are built-in to the interpreter and already bound to names when it is started (though it is still possible for you to rebind these names). The web interpreter includes a few primitives that act more like special forms, as they do not evaluate the argument expressions. A list of the primitives available in each interpreter is available in the Scheme primitives document.

Lambda procedures are defined using the `lambda` special form (see below) and create a new frame whose parent is the frame in which the lambda was defined in when called. The expressions in the lambda's body are than evaluated in this new environment. Mu procedures are similar, but the new frame's parent is the frame in which the `mu` is called, not the frame in which it was created.

The staff and web levels also contain macro procedures, which must be defined with the `define-macro` special form. Macros work similarly to lambdas, except that they pass the argument expressions in the call expression into the macro instead of the evaluated arguments and they then evaluate the expression the macro returns in the calling environment afterwards.

The web level also contains JS procedures, which appear like primitives in Scheme, but actually wrap a JavaScript function. Any time a JS function is returned through JS interop, it will be wrapped as a JS procedure so it can be called like any normal Scheme primitive.

## Promises and Streams
Promises represent the delayed evaluation of an expression in an enviornment. They can be constructed by passing an expression into the `delay` special form. The evaluation of a promise can be forced by passing it into the `force` primitive. The expression of a promise will only ever be evaluated once. The first call of `force` will store the result, which will be immediately returned on subsequent calls of `force` on the same promise.

Promises are used to define _streams_, which are to lists what promises are to regular values. A stream is defined as a pair where the _cdr_ is a promise that evaluates to another stream or `nil`. The `cons-stream` special form and the `cdr-stream` primitive are provided make the construction and manipulation of streams easier. `(cons-stream a b)` is equivalent to `(cons a (delay b))` while `(cdr-stream x)` is equivalent to `(force (cdr x))`.

## Other Types
The web level also contains vectors, which are data structures containing a fixed number of fields, similar to arrays in languages like Java or C, and JS objects, which simply wrap real JavaScript objects received through interop. More information about these is available in the web primitives and JS interop documents, respectively.

