# Collaborative Artware
### MAAD 23655 (Spring 2021)

```css
.details {
  where: https://github.com/net-art-uchicago/collaborative-artware;
  when: Thursdays, 09:40 AM - 12:40 PM (synchronous video chats);
  who: Nick Briz (nbriz@uchicago.edu);
}
```

## Course Description

In this course we'll be working together as an open source arts collective. We'll produce an online app which explores the expressive space between software as a tool and software as art. We'll learn the processes and tools that professional creative technologists use when working together to produce "software art" projects. This is an intermediate level coding course with work being predominantly written in JavaScript (server side and client side). While proficiency in JavaScript is not required, it's recommended that students have a background in basic programming concepts (data types, variables, functions, conditions, loops, etc) as this course will build on those to introduce more intermediate level concepts and programming paradigms.

## Learning Goals

- Develop a working knowledge of core web technologies and coding languages with a focus on building web applications (as opposed to web sites) with standard web APIs (as opposed to application frameworks like React, Angular or Vue)

- Foundational understanding of what it means to work collaboratively on online projects including a working knowledge of open-source collaboration tools (specifically Git and GitHub) and methodologies (Agile, Scrum, etc)

## Class Structure

Our primary goal in this course is to create an experimental web based drawing application together as a class. The structure of this course is loosely modeled on the same process a group of creative technologists would follow while working on professional/commercial projects. This means that the specific tasks (assignments) will be determined collectively after we've brainstormed and outlined our goals for the project.

The first couple of weeks this quarter will be predominantly focused on introducing the core concepts and tools required to complete these tasks. This means ensuring everyone has the necessary technical background (familiarity with JavaScript, code editors, browser developer tools and git/GitHub) as well as an understanding of the collaborative open-source development process. The rest of the quarter will be spent working on our assigned tasks. Each student will be working at their own pace and so the number of tasks will vary depending on the student's technical level as well as the difficulty of each particular task.

## Evaluation

Loosely following the processes of development methodologies like Agile and Scrum, students will self-assign tasks from a list we collaboratively create as a class. Students will be expected to move their tasks through the various columns of our project's "kanban" board as they progress through their self-assigned tasks.

A task (ie. an individualized class assignment) is considered submitted when the student opens a "pull request" (PR) and is not considered complete until it gets "merged" into the class "repository" (repo). Evaluations will be conducted in the form of a "code review" on GitHub. Contributions to the class repo will only be merged if/when the assigned task has met the following criteria:

  - the code must accomplish the intended goal (as defined the corresponding GitHub project's task)
  - the code must be as error free as possible (this means any console errors should be addressed before being merged)
  - the code must conform to the [standard JS](https://standardjs.com/) coding style as well as other conventions established in class (indentation, naming conventions, line lengths, etc)
  - any new files created in accomplishing the task must be contained in the proper directory
  - any global variables used (for example p5.js functions and constants) within any JavaScript files must be declared within it's `/* global */` comment at the top of the file
