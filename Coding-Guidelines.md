## Names
1. Use PascalCase for type names.
2. Use PascalCase for enum values.
3. Use camelCase for function names.
4. Use camelCase for properties, fields and local variables.
5. Do not use "_" as a prefix for private properties.
6. Use whole words in names when possible.

## Components 
1. One file per logical component.

## Types
1. Do not export types/functions unless you need to share it across components.
2. Within a file, type definitions should come first.

## `null` and `undefined`
1. Use **null**. Do not use undefined.

## Comments
1. Use JSDoc style comments for functions, interfaces, enums, and classes.

## Strings
1. Use double quotes for strings.

## General Constructs
1. Do not use `for..in` statements; instead, use `x.forEach`, `x.forEachKey` and `x.forEachValue`. Be aware of their slightly different semantics.
2. Try to use `x.forEach`, `x.map`, and `x.filter` instead of loops when it is not strongly inconvenient.

## Style

1. Use the K&R style for curly braces.
2. Use arrow functions over anonymous function expressions.
3. Only surround arrow function parameters when necessary. <br />For example, `(x) => x + x` is wrong but the following are correct:
   1. `x => x + x`
   2. `(x, y) => x + y`
   3. `<T>(x: T, y: T) => x === y`
4. Always surround loop and conditional bodies with curly braces, unless the body only has one line. Always start the body on a new line.
5. Open curly braces always go on the same line as whatever necessitates them.
6. Parenthesized constructs should have no surrounding whitespace. <br />A single space follows commas, colons, and semicolons in those constructs. For example:
   1. `for (let i = 0, n = str.length; i < 10; i++) { }`
   2. `if (x < 10) { }`
   3. `function f(x: number, y: string): void { }`
7. Use a single declaration per variable statement <br />(i.e. use `let x = 1; let y = 2;` over `let x = 1, y = 2;`).
8. `else` goes on the same line from the closing curly brace.
9. Use 4 spaces per indentation.
10. Apply a line break after any class declaration.
