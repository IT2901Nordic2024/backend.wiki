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




