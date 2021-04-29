# Git Workflow

## running the server locally

Once you've got the dependencies installed you should be ready to run the server. Anytime you're going to start working on the project you should always start by launching a terminal, `cd` into the project directory, open that project in your preferred editor (some editors have CLI commands for launching that from the terminal, for ex: `atom .` will open the Atom editor with the current directory, ie: `.`, pre-opened), and then run the server: `node server.js`. Once the server is running, open your proffered browser and navigate to `http://localhost:8000` (assuming the server is listening on port 8000) and always make sure to open your browsers developer tools to the JavaScript web console before you get started coding so you can spot bugs/errors soon as they start showing up (and they always do).

From there it's a matter of making incremental changes to your code in your editor and then viewing/testing those changes by refreshing your browser.

## coding style

A "programming style, also known as code style, is a set of rules or guidelines used when writing the source code for a computer program. It is often claimed that following a particular programming style will help programmers read and understand source code conforming to the style, and help to avoid introducing errors." ([wikipeida](https://en.wikipedia.org/wiki/Programming_style)) There are lots of opinions on the Internet regarding what the *best* JavaScript coding style is ([this article](https://codeburst.io/5-javascript-style-guides-including-airbnb-github-google-88cbc6b2b7aa) covers some of the more popular styles if you're curious). We'll be using the [StandardJS](https://standardjs.com/) coding style.

You can reference the most common [rules of this style here](https://standardjs.com/rules.html) but the easiest way to get acquainted with it is to install a [StandardJS plugin](https://standardjs.com/#are-there-text-editor-plugins) for your preferred editor. These plugins will insert red-marks in your code when there's a syntax error as well as whenever you're not conforming to the style.

Alternatively, you can install the standard CLI using npm `npm install standard --global`, the `--global` flag installs it globally on your machine, rather than locally within your project's node_modules folder, which means you'll be able to run `standard` to "lint" (ie: check code formatting) the current directory, or `standard path/to/directory/*.js` to lint a particular directory. If the CLI catches any mistakes it will list the files and line numbers along side the particular rule that was broken in the terminal.

## push to your remote fork (updating your project)

Anytime you make an incremental change to your code, like creating a new function or implementing a new feature, you should commit those changes locally by adding the changed files to your git "stage": `git add filename` (or `git add .` to add any/all changed files in the current directory) and then `git commit -m "a note on what you've changed"` to commit those changes to the current branch's history. There's no set rule on when/how-often to commit your changes, but it's not uncommon to make multiple commits when working on code for a couple of hours. When you're finished working for the day, it's good practice to back-up your updates by pushing them to your remote repo on GitHub by running `git push origin main`, which means *"push" all my most recent commits up to the "main" branch of the remote repo named "origin"*.

## creating a pull request (starting a code review)

When you've completed a task (see [Agile Workflow](https://github.com/net-art-uchicago/collaborative-artware/wiki/agile-workflow)) and you're ready to make a contribution to the class repo navigate to the Pull Request (PR) tab on either the class repo's page or your forked repo's page. Click on the green "New pull request" button and make sure the request is going from the main branch of your fork *into* the main branch of the class repo. The arrow icon between the two conveys the direction of the pull request. Give the pull request a name/title that matches that of the task you've completed and "assign" me (nbriz) as well as one (or more) of the other members of your group as "reviewers".

Once the PR has been opened a page is created in the PR tab where a conversation about your contribution can take place. GitHub's PRs not only allow us to leave comments in markdown (similar to Issues), which is convenient for sharing code snippets as well as comments, but also enables you to reference lines of code from within the files being reviewed (like pull quotes). If I notice anything that needs addressing or changing before your contribution can be merged with the class repo I can start a "review" where I'll point out specific issues or requests including any bugs I find or any code which isn't conforming to the StandardJS coding style.

These code reviews are also a great way for different members of a team to learn from each other and are often used for this purpose. As you review your peer's code, if you notice any programming patterns you're unfamiliar with or functions/methods you've never seen before, leave comments asking about it. It's important to take some time to think about how/why the code base is evolving in any particular direction and not simply check that things are working.

## pulling updates

If there are updates on the class repo that you want to download and include into your local version so that it stays up to date with the progress made by the rest of the class, you can run `git pull upstream main`, which essentially means *"pull" all the most recent commits from the "main" branch of the remote repo named "upstream"* (assuming that's what you named the class repo in the "setup remote upstream" step of your initial [Project Setup](https://github.com/net-art-uchicago/collaborative-artware/wiki/project-setup)).

**NOTE**: because certain aspects of our git workflow are a bit unconventional as a result of the needs of the class, you want to avoid pulling from upstream while you have a PR currently open. It's usually a good idea to pull from upstream *after* the PR has been merged and closed, but **DO NOT** pull from upstream while you have a PR open (this will likely cause your PR to get merged before we've had a chance to finish the code review, which may introduce bugs or other issues into the class repo).
