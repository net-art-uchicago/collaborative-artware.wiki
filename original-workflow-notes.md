# Development Process (overview)

When we've finished the design phase of a client project (site maps, user flow, wireframes, graphic designs, etc.)  it's now time to begin the development process, what follows is one example of how this process can be structured when working with a small (~3-9) team of developers:

  - [Setup/Design the Project](#repo)
    1. [Create the Project](#project)
    2. [Create Repo README](#readme)
    3. [Create DDD Wiki](#ddd)

  - [Develop the Project](#flow)
    - [Scrum Process](#scrum)
    - [Git Workflow](#git)
    - [Coding Style](#style)
    - [Code Reviews](#review)

  - [Deploy the Project](#deploy)

## <a name="repo"></a> Setup/Design

#### <a name="project"></a> 1. Create the Project

Each new repository should start with 2 branches which will never be deleted: `develop` and `main`. Only production ready code should ever be pushed to `main`, where as the `develop` branch always reflects the latest (think nightly build) version of our project. This means that `develop` should always be set as the default branch. In the project's "Settings" tab, choose the "Repository" sub-menu, then expand the "Default Branch" section and choose `develop`.

Every client project should consist of as few repos as possible, ideally just one. That said, while this is possible for certain types of projects some projects will inevitably need more than one repo. There is a balance, we want to strike, we want to separate concerns while also minimizing project fragmentation. Below is a set of criteria to use when determining whether to split a project out into more than one repo:

- **when required for scaling**: some projects will have components which need to scale differently, for example we might have a client side portion of a web app deployed on one type of host (like a CDN) while the server side code scales dynamically on another type (like AWS or Digital Ocean).
- **when required for deployment**: similar to the last one, occasionally parts of a project will need to be deployed in different contexts, for example a mobile app might have a cloud database/API deployed on a server while the native app itself is distributed through an app store.
- **when required by a framework**: occasionally a framework will require the creation of a repo separate from other parts of the project. Although, there are times when a framework might require the opposite, keeping things in a single repo where they might otherwise have been separated (say for example keeping server and client side code in the same repo of a Nuxt app).
- **when required by release schedule**: if there are portions of a project that have drastically different release schedules these parts might need to be separated out into separate repos to facilitate this.

When a client project requires the creation of several repos (different Projects on GitLab) then something like **GitLab Group** or **GitHub organization** could be created with the related Projects inside.



#### <a name="readme"></a> 2. Create Repo README

[ [**EXAMPLE DOC**](repo_readme.md) ]

In the GitLab/GitHub Project's repository (the code base) there should always be a `README.md` in the root directory which should include the following information:

- **Description**: A brief description explaining what this project is and what/who it's for.
- **Tested On**: A table describing what platforms the project has been tested on (Mac, Win, Linux? Chrome, Firefox? Mobile? etc.)
- **Setup**: Any instructions, including any credentials (or info on how to acquire them, see section below)
- **Run**: Instructions for how to Run the project (including any hardware requirements and/or environment/project dependencies)
- **Development Notes**: Most projects will likely also require additional development notes specific to it. If there's something you had to figure out to get things running properly or common bugs associated with the project, these should be detailed in this section.

This README should be created as soon as the Project is created and should initially include the "Description", once development begins the additional sections can be created. It's important that we keep the README updated as a project develops. Anytime something changes relating to the "Setup" and "Run" we should immediately update the README, similarly every time the app is tested on a different platform/environment the "Tested On" section should be updated. Anything out of the ordinary which comes up during development should be noted in the "Development Notes" section.

#### <a name="ddd"></a> 3. Create DDD Wiki

"Documentation Driven Design" or "Documentation Driven Development" (DDD) is the practice of writing the documentation for your code before development. For more information on *why* we should write documentation first as well as one example approach for this process see the additional [**Documentation Driven Development**](documentation_driven_development.md) notes.


## <a name="flow"></a> Development

#### <a name="scrum"></a> Scrum

[ [**DETAILS DOC**](scrum_process.md) ]

Below is a pretty lightweight version of Scrum I've used on many projects. Scrum is an "Agile" based iterative process for managing product development. You could use software like [Jira](https://www.atlassian.com/software/jira) to track tasks and issues in accordance with our Scrum process which can be tightly integrated with a Git Workflow, but GitHub also provides some basic utilities for managing an Agile project.

Scrum and Agile have their own "lingo", refer to this [Scrum Glossary](https://www.scrum.org/resources/scrum-glossary) for definitions of some of the terms used below.

At the start of the project the *Product Owner* will populate the backlog with the *User Stories* and present these to the team in a *Start Work* meeting. From there we begin an iterative *sprint* process. Each sprint should last roughly 2 weeks (give or take) and consists of the following stages:

1. Sprint Planning Meeting
  - Product Owner and Dev Team decide which User Stories should be included in this sprint
  - Dev Team breaks down User Stories into tasks (using DDD Wiki) to be included in the Sprint Backlog

2. the Sprint
  - Devs create feature branches for each task, create Pull Requests (aka Merge Requests) to generate code reviews which eventually merge into develop.
  - Dev Team holds daily scrum *stand up* meetings
  - Devs move tasks along the columns of the board (ie. Jira Scrum Board or GitHub Project Kanban Board)

3. Sprint Ends
  - A new release branch with newly completed features is created and deployed to staging for client testing
  - *Sprint Review* meeting is held to discuss progress made this sprint
  - *Sprint Retrospective* is held to discuss how process is working


#### <a name="git"></a> Git Workflow

[ [**DETAILS DOC**](git_workflow.md) ]

The Git Workflow (detailed in the doc linked above) I typically use on commercial projects, uses a variation of [Semantic Versioning](https://semver.org/), and follows the general principles of the "[Git Feature Branch Workflow](https://www.atlassian.com/git/tutorials/comparing-workflows/feature-branch-workflow)" (which is also largely inspired by the "[successful Git branching model](https://nvie.com/posts/a-successful-git-branching-model/)" by Vincent Driessen). In this workflow there are two branches which exist for the entire lifetime of a project:

- **main**: Always named `main` (formerly "master"), this is for production ready code only. Any time code is pushed to main this should (by definition) be a new version (which will be marked with a "tag"). If this project involves deploying code to a server, this branch should be deployed on production.

- **develop**: Always named `develop`, this is the default branch and includes all the latest code, think of it as the "nightly build." If this project involves deploying code to a server, this branch should be deployed on the dev server for internal testing.

There are three additional branch categories which are created for specific purposes and deleted when complete:

- **feature branches**: Feature branches should be named after the Jira task or GitHub Issues task they are implementing (ex `x-component-21`). A feature branch should always be derived from the `develop` branch and when it's completed should be merged back into the `develop` branch via a "Pull Request" (PR) aka "Merge Request" (MR). When the PR has been reviewed and merged into `develop`, the feature branch should be deleted. See "[Working on a Feature](git_workflow.md#fb)" example for more details.

- **release branches**: Release branches should be named with it's specific version, ex `release-1.4.0`. A release branch should always be derived from the `develop` branch when a sprint is complete and new features are ready for testing. If this project involves deploying code to a server, this branch should be deployed onto a staging server for internal and client testing. If bugs are found during testing these should be addressed in commits to this `release-*` branch, and can be continuously merged back into `develop`. When testing is complete the `release-*` branch should be merged back into the `develop` branch as well as the `main` branch (as this is now a new release) via a PR. When the PR has been reviewed and merged into both branches, the `release-*` branch should be deleted. See "[Working on a Release](git_workflow.md#rb)" example for more details.

- **hotfix branches**: When we discover a bug in production we fix it by creating a hotfix branch, which should be named after the corresponding GitHub Issue or Jira ticket like `hotfix-component-48`. A hotfix branch should always be derived from the `main` branch. When it's fixed/completed it should be merged back into the `main` branch (with a new version number) as well as the `develop` branch so that it too benefits from the bug fix (there may be merge conflicts here). As always, this should be done via a PR. When the PR has been reviewed and merged into both branches, the `hotfix-*` branch should be deleted. See "[Working on a Hotfix](git_workflow.md#hb)" example for more details.


#### <a name="style"></a> Coding Style

"Programming style, also known as code style, is a set of rules or guidelines used when writing the source code for a computer program. It is often claimed that following a particular programming style will help programmers read and understand source code conforming to the style, and help to avoid introducing errors." ([wikipeida](https://en.wikipedia.org/wiki/Programming_style)) There are lots of opinions on the Internet regarding what the "best" JavaScript coding style is ([this article](https://codeburst.io/5-javascript-style-guides-including-airbnb-github-google-88cbc6b2b7aa) covers some of the more popular styles) but we'll be using the [StandardJS](https://standardjs.com/) coding style. You can download a CLI tool for linting JS files to check if they conform to the style, but I would suggest instead installing a StandardJS [linter-plugin](https://standardjs.com/index.html#are-there-text-editor-plugins) to your code editor so that it's easier to maintain the style as you're working on your code (rather than making edits/fixes afterwards).


#### <a name="review"></a> Code Reviews

[ [**DETAILS DOC**](code_review.md) ]

Anytime a feature branch needs to merge into develop as well as anytime a release or hotfix branch need to be merged into develop and main, you should [create a Pull Request](https://docs.github.com/en/github/collaborating-with-issues-and-pull-requests/creating-a-pull-request) (GitHub) or [Merge Request](https://docs.gitlab.com/ee/gitlab-basics/add-merge-request.html) (GitLab) which will automatically create a Code Review page. Below is the general code review process. You can [watch this video](https://www.youtube.com/watch?v=9Nmo9b9GEKM) to see an example of what Code Reviews looks like on GitLab.

  1. When a developer finishes working on (and tests) a feature branch (or release, or hotifx) which they feel is ready to merge into develop, they should push the branch up to GitHub/GitLab (ex: `git push -u origin release-1.4.0`) and create a new PR (or MR).

  2. While creating a PR make sure to assign the appropriate team members as reviewers. Refer to the [Assigning Reviewers](code_review.md) section of the Code Review doc.

  3. At this point the developer may notice that there are Merge Conflicts, this is the first thing the developer should address (simple conflicts can be addressed directly on GitHub/GitLab, don't forget to pull changes locally if you do)

  4. The assignees review the code, leaving any high level feedback in the comments of the PR page and any detailed feedback in specific files as line comments. Reviewers should reference the [Code Review Checklist](code_review.md) when reviewing code in a PR.

  5. The developer then addresses the feedback by making any necessary changes. Pushing changes up to GitLab will automatically update the PR page, it's then up to the reviewer to mark their comments as resolved if that is the case, or leave additional comments if other changes are necessary.

  6. Once all the comments are resolved it's up to the reviewer to merge the request.


## <a name="deploy"></a> Deployment
- *...TBD... CI/CD?*
- *...TBD... Critical Test Plans?*
- *...TBD... Blue/Green Deployment?*
