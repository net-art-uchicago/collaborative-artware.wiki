# Agile/Scrum Workflow

As a product/software development methodology, Agile, Scrum and other "flavors" of these workflows are specifically designed for commercial (often startups) projects, which have a different set of concerns than we do as Internet artists working on Artware. That said there's a lot we can learn and borrow from. So we'll be adapting some of the core principles and implementing our own "light" version. Agile/Scrum have their own "lingo", and you can reference a glossary of these terms on [scrum.org](https://www.scrum.org/resources/scrum-glossary), but I've done my best to define any Scrum vocabulary I'm using as I reference them below.

## Sprint Planning

Rather than developing a project all in one go (like the "waterfall" method), Scrum splits the development into phases called "<a href="https://en.wikipedia.org/wiki/Scrum_(software_development)#Sprint">sprints</a>", these can be as short as one week or as long as a month (in my experience they average closer to 1-2 weeks in length). A sprint begins with a sprint planning meeting where the team decides what they'll be working on that week in the form of a "[user story](https://en.wikipedia.org/wiki/User_story)" which are descriptions of the particular feature/functionality the team will be working on during that sprint. These should always be written from the perspective of the user and essentially explain what we should be able to do in the app when the sprint is complete, for example:

> The user will be able to move their avatar across the virtual computer lab using either their arrow keys or the wasd keys. When they approach a computer they should be prompted to "log on" via a pop-up/modal, if they choose to log on the app should redirect them to the desktop-app view.

Each group should create a "Kanban Board" by clicking the green "New project" button in the [Projects](https://github.com/net-art-uchicago/collaborative-artware/projects) tab of the class repo. The user story (or stories) should be articulated in the project's description. Use the "Example Sprint Board" as a reference for the various columns you should create. Note that the first column, "To Do", is generated from the "To Do" template and has the "New added" check boxed selected in the automation feature. This ensures that any tasks created as Issues and added to this project will automatically show up in this column.

It's worth mentioning that these columns are very common, but by no means the only way to setup a kanban board (aka scrum board or sprint board). Different projects have different needs and thus different stages. The most important thing is that the columns reflect all the various stages a task might go through in that particular project. Ours is a fairly minimal board, in practice these tend to have twice as many columns (if not more).

During the sprint planning meeting the group should define only as many user stories as they can reasonably accomplish during the period of time of that sprint (again, one or two weeks). If the story is simple enough it can become a single "task", but a story might also consist of a few different tasks.

## Task Creation

There's lots of different ways to go about creating your tasks and all sorts of methods for determining what the right number of tasks per sprint are as well as how to determine the difficultly of any given task, often involving complicated [scoring/point systems](https://en.wikipedia.org/wiki/Planning_poker). We're not going to be going that deep into Scrum. For the purposes of this class, the most important thing is to simply parse out what sort of functionality and/or assets (images, fonts, audio files, etc) will need to be written/created in order to achieve the goal set by the user story. This is an opportunity to practice systems/modular thinking. We might not get it right the first sprint, but the goal is to get better at breaking down a story into it's prerequisite tasks as the quarter goes on. If I spot a particular task I feel is too broad I'll make a note of it and help split it up into more modular/smaller tasks.

You should collectively create your group's tasks during the sprint planning session by creating new "Issues" in the [Issues](https://github.com/net-art-uchicago/collaborative-artware/issues) tab of the class repo, assigning the task (ie. issue) to the artist/developer that's going to work on that task and adding it to the corresponding project (created in the last step). The task description should explain which user story this task is a part of (you could copy+paste any related user story text from the project) as well as which component/part of that story is going to be accomplished by completing this task. The Issue page becomes the place where any conversation related to this particular task can be had by leaving comments which can include code suggestions, ideas and @mentions (Issue pages have a wysiwyg editor but can also be directly written in [markdown](https://www.markdownguide.org/getting-started/)).


## Working on Tasks

Throughout your development you should be moving the task across the scrum/kanban board in your Project/sprint page so that it properly reflects the current state of that task. This allows everyone in your group (and in the class) to keep track of how the entire project's going at a bird's eye view.

1. When you start working on a task you should move that task on the project's Kandan board from the "To Do" column and into the "In Progress" column.

2. If at any point you feel stuck, maybe because there's a bug you can't seem to figure out or maybe because you've hit a conceptual impasse or creative wall, move your task into the "Blocked" column and leave a comment on that task's Issue page explaining what exactly you're struggling with. Make sure to tag me (@nbriz) as well as 1 or more of your group members (or anyone else in the class you think might have some insight) so that we can be notified and help you brainstorm a solution. When a plan has been made move the task back into the "In Progress" column.

3. When you've completed your task and have pushed your code and opened a PR (see [Git Workflow](https://github.com/net-art-uchicago/collaborative-artware/wiki/git-workflow) for more details on that) move your task to the "Code Review" column. It should remain there throughout the duration of your code review.

4. Once the code review is complete and your PR has been merged into the class repo you should move your task over into the "done" column.

5. Go back to step 1 and repeat the process with the next task.
