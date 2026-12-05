+++
title = "Ideas for a TypeScript compiler with a sound type system"
date = "2026-12-05T12:57:16+09:00"
draft = false
tags = ["typescript", "compiler", "type-system"]
+++

TypeScript's type system is not sound. This is a deliberate design choice: the TypeScript Design Goals[^design-goals] list applying a sound or "provably correct" type system as a non-goal, and instead aim to strike a balance between correctness and productivity. This design lets TypeScript handle loosely typed values returned by JavaScript libraries and external APIs, while improving development efficiency through early detection of type errors.

On the other hand, because its typing is unsound, it is difficult to use TypeScript's type information for compiler optimization. Based on a survey of prior work, this article sets out the design principles of a compiler that takes TypeScript as input and generates fast binaries using a sound type system.

<!--more-->

## TypeScript types do not guarantee runtime values

Consider the following code.

```typescript
function add(a: number, b: number): number {
  return a + b
}

const a = "8" as any as number
const b = 2
const c = add(a, b)
console.log(c, typeof c)
```

The type of `add` states that it takes two numbers and returns a number. If the values passed at runtime were guaranteed to follow this type, `a + b` could be compiled to a numeric addition instruction.

However, TypeScript's types are removed when the code is converted to JavaScript. Type assertions with `as` are removed in the same way, and values are not checked at runtime[^handbook]. As a result, the string `"8"` is assigned to `a`. When this code is run with Deno, `a + b` is evaluated as string concatenation, and `c` becomes the string `"82"`.

```console
$ deno run example.ts
82 string
```

Therefore, `add` cannot be compiled to a numeric addition instruction.

`as` is not the only place where types and runtime values can diverge. In JavaScript, reading an element outside the bounds of an array returns `undefined`. TypeScript, however, types element access on `number[]` as `number` when the `noUncheckedIndexedAccess` option is disabled. This option is not enabled by `strict`[^tsconfig].

```typescript
const xs: number[] = []
const n: number = xs[0] // passes type checking, but the value of n is undefined
```

Thus, TypeScript's types cannot be used directly as a basis for optimization.

## Motivation

This led me to want to build a compiler that takes TypeScript as input and generates fast binaries using a sound type system. I am particularly interested in how much of TypeScript's convenience and compatibility with existing code can be preserved.

## Prior work

I surveyed how three ahead-of-time compilers for TypeScript or JavaScript, Porffor, Perry, and Static Hermes, handle type information.

### Porffor

[Porffor](https://github.com/CanadaHonk/porffor) is an ahead-of-time compiler that translates JavaScript to C and produces native binaries. It has a feature that uses TypeScript type annotations as hints to the compiler[^porffor-types], and this feature is enabled by default[^porffor-prefs]. When the input file has a `.ts` extension, Porffor parses the type annotations and uses them for optimization. Porffor itself does not perform type checking.

Running the `add` example with Porffor printed the number `1850`. Replacing `"8"` with `"hello"` still printed `1850`, so the output is unrelated to the contents of the string. Disabling the use of type annotations produces `82 string`, the same as Deno. These results show that Porffor generates code on the assumption that type annotations match runtime values, and produces results that differ from JavaScript when they do not.

### Perry

[Perry](https://github.com/PerryTS/perry) is a compiler that compiles TypeScript to native binaries. Perry's documentation explicitly states that a declared TypeScript type alone does not prove the runtime representation of a value[^perry-evidence]. Instead of type annotations, Perry uses type inference from literals and operations, and data-flow analysis across modules[^perry-type-system]. Only where it can prove a type does it treat values as native numbers or pointers rather than in a generic representation that includes information indicating the type.

In other words, Perry does perform type-based optimization, but the basis for it is the compiler's own analysis rather than TypeScript's type annotations. Compiling and running the `add` example with Perry prints `82 string`, the same as Deno.

### Static Hermes

Static Hermes is an extension of the JavaScript engine [Hermes](https://github.com/facebook/hermes) that adds static typing and compilation to native code. The typed mode, which uses type annotations, is under development, and the Hermes README states that it is not yet ready for use[^hermes-readme]. The typed mode targets Flow type syntax; TypeScript type syntax is converted to Flow syntax before processing.

Static Hermes strengthens the semantics of the language so that types hold at runtime[^hermes-typed].

- Array index accesses are bounds-checked, and an out-of-bounds access throws an exception.
- Where a value of type `any`, or a value obtained from an unannotated function, is assigned to a typed variable, a checked cast (a runtime type check) is inserted. If the value is not of the expected type, an exception is thrown.
- A value of an object type cannot have properties other than those declared in the type.
- Class types are distinguished by name. Two classes with the same properties are not compatible if their names differ.

Because it performs sound typing and generates optimized code based on types, Static Hermes is the closest to what I am aiming for.

Currently, the typed mode for TypeScript syntax does not support `as` expressions, and code containing array types could not be compiled either. I therefore wrote the same code in Flow syntax to check its behavior.

```javascript
function add(a: number, b: number): number {
  return a + b;
}

const a: number = ("8": any);
const b = 2;
const c = add(a, b);
print(c, typeof c);
```

```console
$ shermes -typed -exec example.js
Uncaught TypeError: Checked cast failed
    at global (native)
```

Out-of-bounds array access behaves as follows.

```javascript
function get(arr: number[], i: number): number {
  return arr[i] || 0;
}
const xs: number[] = [1, 2, 3];
print(get(xs, 1));
print(get(xs, 10));
```

```console
$ shermes -typed -exec oob.js
2
Uncaught RangeError: array load index out of range
    at global (native)
```

In JavaScript, `get(xs, 10)` returns `0`, but in the typed mode of Static Hermes it throws a `RangeError`.

### Research

Safe TypeScript and StrongScript are research projects that make TypeScript's types hold at runtime. Safe TypeScript[^safets] guarantees soundness through static checks stricter than TypeScript's and runtime checks inserted into the emitted JavaScript. StrongScript[^strongscript] adds concrete types, which guarantee the type of a value, to TypeScript and uses them for optimization in a modified V8. Both check downcasts at runtime.

## Design principles

Based on the above, I set the following principles for the compiler.

### Maintain soundness

To generate binaries based on types, the types must correctly describe runtime values. I therefore make the type system sound.

### Preserve the runtime semantics of JavaScript

To avoid changing the behavior of existing code, the runtime semantics of JavaScript are not changed. For example, an out-of-bounds array access returns `undefined` instead of throwing an exception. If it threw an exception, as in the typed mode of Static Hermes, code that relies on `undefined` being returned, such as `array[idx] || 0`, would no longer behave as intended.

To reconcile this with soundness, array element access is typed as `T | undefined`. This is the same typing as TypeScript with `noUncheckedIndexedAccess` enabled.

However, even with `noUncheckedIndexedAccess` enabled, cases where arrays with holes (sparse arrays) cause types and values to diverge are not detected. The following code passes TypeScript's type checking with `strict` and `noUncheckedIndexedAccess` enabled, but at runtime `undefined` is assigned to `x` and `sum` becomes `NaN`. The handling of arrays with holes needs to be considered separately.

```typescript
const a: number[] = []
a[2] = 1
let sum = 0
for (const x of a) {
  sum += x // x has type number, but its values are undefined, undefined, 1 in that order
}
console.log(sum) // NaN
```

### Check type assertions at runtime

As described at the beginning, a TypeScript type assertion (`as`) changes the type of an expression without checking the type of the value, and is removed when the code is converted to JavaScript. This behavior is incompatible with soundness. This compiler therefore checks the type of the value at runtime for type assertions with `as`, and throws an exception if the check fails. Users write type assertions intentionally, and the code after an assertion is written on the assumption that the value has the asserted type. I therefore think it is appropriate to throw an exception as soon as it becomes clear that this assumption does not hold. This approach is the same as the checked cast of Static Hermes.

In the example at the beginning, an exception is thrown when `"8" as any as number` is evaluated.

Since `as` is not JavaScript syntax, this change does not alter the runtime semantics of the parts written in JavaScript syntax. However, when the runtime type of a value does not match the type specified in a type assertion, the result differs from that of the JavaScript generated by `tsc`.

### Do not support features that hinder optimization

Features that clearly hinder the generation of optimized code, such as `eval` and modifying the prototypes of built-in objects, are not supported.

### No gradual typing

The compiler does not perform gradual typing and does not consider interoperation with JavaScript libraries.

## Conclusion

Adopting these principles makes the language I build closer to a statically typed language with TypeScript syntax. Even so, I think existing TypeScript code that does not depend on JavaScript libraries can be compiled with few changes.

## References

[^design-goals]: [TypeScript Design Goals](https://github.com/microsoft/TypeScript/wiki/TypeScript-Design-Goals)
[^handbook]: [TypeScript Handbook: Everyday Types (Type Assertions)](https://www.typescriptlang.org/docs/handbook/2/everyday-types.html#type-assertions)
[^tsconfig]: [TSConfig Reference: strict](https://www.typescriptlang.org/tsconfig/#strict)
[^porffor-types]: [Porffor: Type annotations for performance](https://honk.foo/porffor-types)
[^porffor-prefs]: [Porffor: compiler/prefs.js](https://github.com/CanadaHonk/porffor/blob/09fd45a0898e845950c883cbe124c1d7b883f96e/compiler/prefs.js)
[^perry-evidence]: [Perry: Local binding type evidence](https://github.com/PerryTS/perry/blob/72bdf9b88fec8b70138d22ff5362aaa3f9d296b7/docs/src/internals/local-binding-type-evidence.md)
[^perry-type-system]: [Perry: Type System](https://github.com/PerryTS/perry/blob/72bdf9b88fec8b70138d22ff5362aaa3f9d296b7/docs/src/language/type-system.md)
[^hermes-readme]: [Hermes: README](https://github.com/facebook/hermes/blob/d29121c17a44b8cc24db753dbf7f89576b18179a/README.md)
[^hermes-typed]: [Hermes: Typed Language](https://github.com/facebook/hermes/blob/d29121c17a44b8cc24db753dbf7f89576b18179a/doc/TypedLanguage.md)
[^safets]: Aseem Rastogi, Nikhil Swamy, Cédric Fournet, Gavin Bierman, Panagiotis Vekris. [Safe & Efficient Gradual Typing for TypeScript](https://doi.org/10.1145/2676726.2676971). POPL 2015.
[^strongscript]: Gregor Richards, Francesco Zappa Nardelli, Jan Vitek. [Concrete Types for TypeScript](https://doi.org/10.4230/LIPIcs.ECOOP.2015.76). ECOOP 2015.
