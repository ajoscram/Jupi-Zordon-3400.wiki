## Getting Started

1. Install [a code editor](https://code.visualstudio.com/download)
2. Install [Git](https://git-scm.com/download/win)
3. Install [Node.js](https://nodejs.org/en/download/)
4. Clone the [repo for the project](https://github.com/ajoscram/Jupi-Zordon-3400)
5. Run `npm install` inside the project's root directory
6. Ask other contributors for environment files needed to run the bot

## Node Commands

* `npm install`: Installs all packages declared in `package.json`. Run this when you clone the repo once.
* `npm run dev`: Runs a `nodemon` instance which restarts the server whenever you save a new file.
* `npm run test`: Runs a `nodemon` instance which runs all the tests in the project.

## Git Commands

### Getting the latest version of the code from GitHub

1. `git pull`: Retreives the last version of the code in the repo **for your current branch** 

### Committing changes locally

1. `git add`: Stages all files for committing
2. `git status`: Shows the state of all files inside the directory
3. `git commit -m "message which explains changes"`: Creates a local commit with your changes

### Pushing changes to GitHub

1. `git push`: Pushes every commit made to the default remote repo

To set up GitHub as your default repo **for the branch you're working on**, add `--set-upstream origin develop` at the end of the command the first time you call it.

## Reference

* [`discord.js` documentation](https://discord.js.org/#/docs/main/stable/general/welcome)