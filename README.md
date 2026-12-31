# Quiz CLI

An interactive command-line quiz game for learning and testing programming knowledge. Choose a category, select how many questions to answer, respond to the prompts, and review your results. The app is implemented in JavaScript as a Node.js ES module.

## Features

- Select a quiz category and question count interactively.
- Answer questions in the terminal and view a results summary.
- Play additional rounds without restarting the process.
- Load quiz questions from JSON data.
- Use terminal input and color helpers imported from local modules.
- Explore JavaScript concepts demonstrated by the entry point, including ES modules, async/await, file-system operations, classes, array methods, destructuring, template literals, and error handling.

## Requirements

- Node.js 18 or later.
- npm, which is included with Node.js.

The package declares no third-party dependencies, so `npm install` is not required by the current `package.json`.

## Get the application files

The repository root contains `index.js`, `package.json`, and `test-app.zip`. The entry point imports modules from `src/` and reads `data/questions.json`; those paths must be present alongside the runnable `index.js`. The ZIP archive is provided with the repository, but its contents are not listed as individual GitHub files.

Clone the repository and extract the archive:

```sh
git clone https://github.com/cjadhav1992/test-app.git
cd test-app
unzip -o test-app.zip
```

After extraction, run the app from the directory containing the runnable `index.js`, `package.json`, `src/`, and `data/`. If the archive extracts into a nested directory, change into that directory before running the commands below.

## Run

```sh
npm start
```

The start script runs `node index.js`. Follow the interactive prompts to choose a category and question count, then enter the number for each answer. At the end of a round, the app asks whether you want to play again.

## Scripts and validation

| Command | Description |
| --- | --- |
| `npm start` | Launch the quiz with `node index.js`. |
| `npm test` | Run Node.js's built-in test runner with `node --test`. |

The repository listing contains no separate test files. The package is configured as an ES module (`"type": "module"`) and specifies `node >=18.0.0`.

## Configuration and question data

The entry point loads `data/questions.json` relative to its own file location and reads categories from the `categories` property. There are no environment-variable settings or external services declared in `package.json`.

The entry point supports these question-count choices: all questions, three questions when the category has at least three, or five questions when it has at least five. For a limited count it uses the first questions in the category's stored order.

## Repository layout

Files visible at the repository root:

```text
.
├── .DS_Store       # macOS Finder metadata; not needed to run the app
├── index.js        # Node.js ES-module entry point
├── package.json    # Package metadata, scripts, and Node.js requirement
└── test-app.zip    # Bundled application files
```

The entry point refers to these supporting paths in the runnable application; the archive's internal file listing is not available from the repository file listing:

```text
src/input.js       # Imported interactive prompt helpers
src/quiz.js        # Imported Quiz class
src/colors.js      # Imported terminal color helpers
 data/questions.json # Quiz categories and questions loaded by index.js
```

## Package metadata

- Package name: `quiz-cli`
- Version: `1.0.0`
- License declared in `package.json`: MIT

A separate `LICENSE` file is not present in the repository's root file listing.
