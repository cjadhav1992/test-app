# Quiz CLI

An interactive command-line quiz game for learning and testing JavaScript programming knowledge. The package metadata describes a quiz CLI built with Node.js ES modules.

> **Repository status:** The checked-in `index.js` imports `src/input.js`, `src/quiz.js`, and `src/colors.js`, and loads `data/questions.json`. Those paths are not present in the repository file listing on `main` (which contains only `index.js`, `package.json`, `.DS_Store`, and `test-app.zip`). Consequently, the app cannot be confirmed runnable from the tracked files alone; restore or add the missing runtime files before starting it. The ZIP archive was not inspected as source code.

## Requirements

- Node.js 18 or newer (as specified by `package.json`)
- npm, which is distributed with Node.js

## Setup

From the repository root:

```sh
npm install
```

`package.json` declares no package dependencies, so installation is not currently required for third-party packages. The missing local modules and question data are still required by the application.

## Run

From the repository root, after the missing files have been supplied:

```sh
npm start
```

This runs `node index.js`. The entry point is an interactive terminal program: it loads the question data, prompts for a quiz category and question count, runs the quiz, displays results, and asks whether to play again. Exact category names, question content, and scoring behavior are defined in the missing `data/questions.json` and `src/` files and cannot be documented from the tracked source.

## Tests

Run the package's test script from the repository root:

```sh
npm test
```

This invokes `node --test`. No test files appear in the repository listing, so there are currently no checked-in tests to describe or verify.

## Project layout

```text
.
├── index.js       # CLI entry point; handles quiz flow and loads questions
├── package.json   # Package metadata, Node.js engine, and npm scripts
├── src/           # Expected imported application modules; not present in listing
├── data/          # Expected question data; not present in listing
└── test-app.zip   # Archive; contents not inspected
```

## Configuration

There are no environment variables or configuration files declared in `package.json` or referenced in the inspected entry point. The question source is hard-coded as `data/questions.json` relative to `index.js`.

## Implementation notes

The entry point uses Node.js built-in modules and ES module syntax. Its introductory comments identify the project as a learning example for promises and async/await, filesystem operations, terminal input, classes, array methods, destructuring, template literals, and error handling. The imported implementation files are not available in the tracked listing, so details beyond the entry-point flow are not independently verifiable.

## License

`package.json` declares the MIT license. The license text itself was not present in the file listing.
