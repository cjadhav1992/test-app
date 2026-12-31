# Quiz CLI

An interactive command-line quiz game for learning and testing programming knowledge. Choose a category, select the number of questions, answer in the terminal, and review your results. The application uses Node.js ES modules and built-in APIs.

## Features

- Interactive category and question-count selection.
- Multiple-choice quiz flow and a results summary.
- Option to play another round without restarting.
- Questions loaded from JSON data.
- Terminal input and color helpers implemented in the application source.
- Demonstrates JavaScript concepts including ES modules, async/await, promises, file-system operations, classes, array methods, destructuring, template literals, and error handling.

## Requirements

- Node.js 18 or later.
- npm (included with Node.js).

No third-party runtime dependencies are declared in `package.json`.

## Setup

The repository includes the main entry point and `package.json` at its root, and also includes `test-app.zip`, which contains the application’s local modules and question data. Extract the archive before running: the entry point imports files from `src/` and reads `data/questions.json` relative to itself.

```sh
git clone https://github.com/cjadhav1992/test-app.git
cd test-app
unzip -o test-app.zip
cd test-app
```

The archive contains the runnable project directory, also named `test-app`. If your extraction tool places it elsewhere, change to the directory containing `package.json`, `index.js`, `src/`, and `data/`.

No `npm install` is needed for the current project because `package.json` declares no external dependencies.

## Run

From the extracted application directory:

```sh
npm start
```

This is equivalent to:

```sh
node index.js
```

Use the terminal prompts to choose a category and question count, then enter the number of your chosen answer. After the results are displayed, answer the play-again prompt to continue or exit.

## Scripts

| Command | Description |
| --- | --- |
| `npm start` | Starts the interactive quiz (`node index.js`). |
| `npm test` | Runs Node’s built-in test runner (`node --test`). The archive does not include dedicated test files. |

## Configuration and quiz data

There are no environment variables or external services. Categories and question content are stored in `data/questions.json` within the extracted application directory. `index.js` loads that file relative to its own location.

## Project structure

Repository root:

```text
test-app/
├── index.js        # Entry point (also included in the application archive)
├── package.json    # Package metadata, scripts, and Node.js engine requirement
├── test-app.zip    # Complete application source and question-data archive
└── .DS_Store       # macOS Finder metadata; not needed to run the app
```

Runnable application directory contained in the archive:

```text
test-app/
├── index.js
├── package.json
├── data/
│   └── questions.json  # Quiz categories and questions
└── src/
    ├── colors.js       # Terminal color/style helpers
    ├── input.js        # Interactive terminal input helpers
    └── quiz.js         # Quiz behavior and results
```

## Development and testing

The package is named `quiz-cli`, version `1.0.0`, is configured as an ES module package, and declares a minimum Node.js version of `18.0.0`. Its entry point coordinates question loading, category selection, question selection, quiz execution, and the replay loop. The `Quiz` class, input prompts, and color helpers are separated into the `src/` modules.

Run the available test command from the extracted application directory:

```sh
npm test
```

The package defines this command as `node --test`; no test files are included in the archive.

## Contributing

Contributions are welcome. Keep the interactive terminal flow usable, maintain compatibility with Node.js 18+, and include or update tests when changing behavior. Run `npm test` before submitting a pull request.

## License

The `package.json` metadata declares the MIT license. A separate `LICENSE` file is not included in the repository file listing.
