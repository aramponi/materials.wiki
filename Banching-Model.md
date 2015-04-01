## Branching workflow

There are 4 main repositories, representing the different parts of the application (services, web, common parts). Each hold 1 main branch with an infinite lifetime:

* master

The master branch correspond to the next production step. The source code of the HEAD of master should always reflects a production-ready state. It should build without errors and tests should all run. Each master tag is a given release, a milestone in the life of the project. Tags are maintained by the release manager. Each commit automatically build on jenkins and, if no test or build errors (that shouldn't be), it is released on the CI environments. The release manager give its go/nogo to deliver it on production, since CI version is OK.

On semantic versioned-projects, on each milestone, the release version should be incremented by the release manager.

### Master rules

* Master must be stable, all unit tests must pass before pushing on it
* Never merge distant master (origin/master) in local master. Always rebase.
* Rebase frequently to reduce the number of conflicts
* Never force push, never rewrite history once it has been pushed (git commit --amend for instance)
* Feature toggle new unachieved features on master
* Work on a branch when dependencies are not met and rebase regularly (non-standard method, should not be generalized). Once the branch is ready, rebase it to master before pushing on master

### Bugs / Hot fixes

#### Scenario 1 (non critical bug, production can wait till next release)
Bugs are fixed on master and released to prod within the normal sprint cycle. This is the standard method.
#### Scenario 2 (critical bug, production is burning)
Bugs are fixed on master and released as soon as possible by the release manager, even if the sprint isn't finished or unachieved functionalities are delivered (feature toggle).

## Feature Toggle

To toggle a feature is to create a switch to inactivate/hide given features of code in the final result. Unused and incomplete code is then released without consequences for the end user and it ensure continous delivery. It is also used to deprecate and clean old features of an application by switching it off before removing old useless code.

## Commit Guidelines

* use the imperative, present tense: "change" not "changed" nor "changes"
* don't capitalize first letter
* no dot (.) at the end
* code changes with test changes. New code should always come with tests
* differentiate style commits from other commits, the history is then more readable

## Pair review

Pair review is important. Restrictive, it is a security belt for each developer. Each team developer has a status, commonly given by the lead developer, that progress with experience and trust: 

- New developers must pair review all their commits. Commits are pushable on master by the moment another developer validate it.
- Developers that are not new anymore can push on master without pull request. Their work can be checked at any moment by another developer and they can do the same to any other one.

Each developer can request a review whenever it want.

To ask for a pair review, branch your code, name your branch to be understandable, and prefer snake-case. Then, create a Pull Request and add a trigramme in its understandable name (commonly Work In Progress (WIP), Ready For Review (RFR), deprecated (DEPR – which generally mean that the branch is too late in its commits pull and rebase or the featured is abandoned but some commits should be kept).

## Commit rythm

To ensure continous development and delivery, local work shouldn't exceed one day before being pushed back to master. If you're quite unsure of your work, ask for a pair review and push your code on a branch.

Branch shouldn't live more than one week. If it is not the case, ensure feature toggle and push on master.

