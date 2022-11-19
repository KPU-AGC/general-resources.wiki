## Introduction
This document is intended to provide the guidelines for working on lab scripts using GitHub. 

## Table of Contents
* [Repositories and Organization](https://github.com/KPU-AGC/general-scripts/wiki/General-Guidelines-for-Working-in-GitHub-(draft)#repositories-and-organization)
* [Commits Management](https://github.com/KPU-AGC/general-scripts/wiki/General-Guidelines-for-Working-in-GitHub-(draft)#commits-management)
* [Branch Management](https://github.com/KPU-AGC/general-scripts/wiki/General-Guidelines-for-Working-in-GitHub-(draft)#branch-management)
* [Handling Pull Requests](https://github.com/KPU-AGC/general-scripts/wiki/General-Guidelines-for-Working-in-GitHub-(draft)#branch-management)


## Repositories and Organization
All repositories related to the AGC will be owned by KPU-AGC organization on GitHub. There are three broad categories of repositories that exist:
1. **General scripts** - this repository contains scripts that may be used across several projects, and often pertain to routine processes that need to be done on the raw data coming from our lab instruments. Examples include Sanger sequencing processing.
2. **Project-related scripts** - these repositories contain scripts that are used only in the context of one project.
3. **Large-scope scripts/software** - these repositories are for packages and modules, extending past the scope of single scripts.


## Commits Management
Commits should follow the Conventional Commits style guide. In summary, commit messages should be structured like the following:
```
<type>[optional scope]: <description>
 
[optional body]
 
[optional footer(s)]
```

**Type** indicates what class of changes the commit is making. Examples of some types include: 
1. feat: addition of a new feature
2. fix: fixing a bug
3. chore: tasks that do not directly affect how the code operates (e.g., commenting, changes to variable names)


**Scope** is an optional field that describes where the changes to the codebase have been made.

Commenting on commits: if you have feedback or additional changes that you would like to make, create a comment on the most recent commit or the relevant commit. To access the comment, click the bell icon to get a list of all unread comments and mentions. 
 
When staging changes for commits, try to organize your commits so that they focus on one task at a time. Bundling several different changes into one commit can be hard to keep track of, unless the changes are interconnected. 

## Branch Management
Direct commits to main are not permitted outside of exceptional cases. All commits to the main branch must be handled by pull requests from branches. 
 
Branches should be focused on accomplishing a single goal.
 
Branch names should be all lower-case and separated by dashes for readability. 

## Handling Pull Requests
Something about code review is somewhat recommended but use your judgement for what is deemed necessary for review. It's nice to have a sober second thought.

Pull request descriptions do not have to follow the Conventional Commits guideline. However, they must provide a summary of what the pull request's purpose is.

When merging a pull request into the main branch, leave the title and description of the merge to the default. 

## Changelog
* 1.0.0 (August 26 2022): Initial draft of document.