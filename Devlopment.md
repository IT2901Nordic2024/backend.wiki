# Branches
About the different branch types and how they should be treated / used during  the development process.

## The main branch 
The main branch is the branch that at any point contains production code. This branch is primarely updated at the end of each sprint by merging the development branch into it. 


## The development branch 
The devlopment branch contains the latest, most up to date, accepted version of the project. The code pushed to this branch comes from branches that solve specific issues, fixes and so on. Before any code gets pushed to the development branch it:
- Has successfully passed all tests set up for the repository
- Has successfully passed manual inspection by a developer not involved in the development of that code
- Is well commented

## Issue branches
Issue branches are branches created from issues. They serve as development environments for coders to solve the issue from which they were created. When it is assumed that the code in the branch solves the issue a pull request is issued by one of the devlopers of that branch. As stated before, the check of that pull request is done by someone who was not involved in the development of the code within that branch. 

### Naming issue branches
In general issue branches follow the following naming convention

_Issuenumber-whatever-your-issue-is-called_

For example: Ex. 23-create-login-page


## Other branches
Any devloper may create a branch to experiment with a feature or something else. To make it obvious that the branch is used for experimental purposes the branch should contain "experimental" (without the "") in its name. Once the branch is not needed anymore it should be removed / deleted as soon as possible.  

# Commit messages
About the way one should write their commit messages.

## Useful git commands
![image](https://github.com/IT2901Nordic2024/backend/assets/60772537/0f9f9a22-060b-42ed-b6a4-0e360d9ae323)

## Tyes of commits
* feat: The new feature you're adding to a particular application
* fix: A bug fix
* style: Feature and updates related to styling
* refactor: Refactoring a specific section of the codebase
* test: Everything related to testing
* docs: Everything related to documentation
* chore: Regular code maintenance.[ You can also use emojis to represent commit types]


## How to write good commit messages
1. A commit message should have a subject and a body. (See git commit description)
1. There should be a blank line between the subject and the body.
1. The subject should be 50 characters or less.
1. Specify the issue to which the commit belongs / which it resolves in brackets and precede the issue number with a #
1. Specify the type of commit (See “Commit types”) in the subject.
1. Do NOT end the subject line with a period (.)
1. The body should contain a more detailed explanatory text, if necessary.
1. The text in the body should explain what changes you have made and why you have made them.
1. Do NOT expect the reader to know or understand what the original problem was, ensure you add it.
1. Use the imperative mood “Fix bug” do NOT write “Fixed bug”or “Fixes bug” !
1. Use a capital letter at the beginning of the subject and at the binning of each paragraph.
1. If relevant:At the end of the body write the co-author (Co-Authored-By:)


**Remember**: The language should be in imperative
- Write: “Add test for logIn”
- Do not write: “Added test for logIn”


### Examples
#### Subject example
A subject (or header) should look something like this:
- [#10] setup: Setup basic structure of the project

#### Full example
[#23] feat: Add user authentication functionality

- Implement user registration and login endpoints
- Integrate JWT authentication for secure user authentication
- Enhance error handling for authentication-related issues
- Update documentation in README.md to include instructions for authentication usage

Co-Authored-By: John Doe <johndoe@example.com>


