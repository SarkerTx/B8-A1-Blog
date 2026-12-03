# How TypeScript Compiles Code and the Role of `tsconfig.json`

## Introduction

Web browsers and Node.js do not understand TypeScript directly—they only run plain JavaScript. So, how does our TypeScript code actually work? TypeScript uses two helpful tools behind the scenes and one main rulebook called `tsconfig.json` to turn our code into JavaScript safely.

![How TypeScript compiles to JavaScript](./ts-workflow.png)

## Detailed Explanation with Code Examples

If you look at the diagram above, writing a `.ts` file sets off two simple steps:

1. **Instant Feedback While Typing:** As you write code, the **TypeScript LSP** watches your file and shows red lines right away if you make a type mistake.
2. **Turning `.ts` into `.js` (`tsc`):** When you build your project using the **TypeScript CLI** (`tsc`), it checks all your types and removes them, creating a clean `.js` file that the Browser or Node.js can run.

Think of `tsconfig.json` as a **shared rulebook** for both the LSP and the CLI. It tells TypeScript which files to check, how strict to be, and where to save the final JavaScript files.

**1. Your TypeScript Code (`index.ts`):**

```typescript
function greetUser(name: string): string {
  return "Hello, " + name;
}
console.log(greetUser("Rahim"));
```

**2. Your Rulebook (`tsconfig.json`):**

```json
{
  "compilerOptions": {
    "target": "ES2022",
    "outDir": "./dist",
    "strict": true
  }
}
```

**3. Final JavaScript Output (`dist/index.js`):**

```javascript
function greetUser(name) {
  return "Hello, " + name;
}
console.log(greetUser("Rahim"));
```

Here, `tsc` checks that `"Rahim"` is a `string`, removes `: string`, and saves the runnable JavaScript inside the `dist` folder.

## Conclusion

In short, `tsc` catches mistakes early and translates TypeScript into clean JavaScript for browsers and Node.js. With `tsconfig.json` acting as your project's rulebook, your code stays safe, organized, and ready to run anywhere.