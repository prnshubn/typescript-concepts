# TypeScript concepts

Short TypeScript examples, one folder per concept. Each file is a standalone program.

| Folder | Concept |
| ------ | ------- |
| `hello-world` | The first program |
| `data-types` | Primitive types, arrays, tuples, enums and `any` |
| `functions` | Functions |
| `classes` | Classes, and inheritance in `classes/inheritance` |
| `interfaces` | Interfaces and `implements` |

## Run

Needs Node. Compile one file at a time (the examples share global names, so compiling them together fails), then run the output:

```sh
npx -p typescript tsc --strict false concepts/classes/class.ts
node concepts/classes/class.js
```

`--strict false` is needed because a few examples leave parameters untyped, which the newest TypeScript flags by default. The compiled `.js` files are not tracked.
