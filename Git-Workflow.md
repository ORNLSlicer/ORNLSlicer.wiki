We use the Gitflow Workflow for development on Slicer 2. (Vincent Driessen's branching model.)

For a visualization, see [the Git-Flow cheatsheet](https://danielkummer.github.io/git-flow-cheatsheet/).

# Gitflow Workflow

The Gitflow Workflow defines a strict branching model designed around the project releases and clearly separated tasks. This provides a robust framework for managing larger projects. The core idea behind the Feature Branch Workflow is that all feature development should take place in a branch dedicated to that feature instead of the `master` or `dev`  branches. This encapsulation makes it easy for multiple developers to work on a particular feature without disturbing the work of other developers on potentially different tasks. It also means the master branch should always contain a working set of code, which is a huge advantage for continuous integration environments.

Encapsulating feature development also makes it possible to leverage pull requests, which are a way to initiate discussions around a set of changes or code edits. They give other developers the opportunity to review and give feedback on a feature before it gets merged into the main code base. Or, if you get stuck in the middle of a feature, you can open a pull request asking for suggestions from your colleagues. The point is, pull requests make it incredibly easy for your team to comment on each other’s work.

# How it works

## Dev and Master Branches

Instead of a single `master` branch, this workflow uses two branches to record the history of the project. The `master` branch stores the official release history, and `dev` serves as an integration branch for features. It's also convenient to tag all commits in the master branch with a version number.

## Feature and Bugfix Branches

Each new feature should reside in its own branch, which can be pushed to the central repository for backup/collaboration. `feature` branches use `dev` as their parent branch. **Features should never interact directly with `master`.** When a feature is complete, it gets merged back into `dev`. This is done through a pull request.

Bugfix branches work just like features, but they avoid adding in lots of new code or changing functionality of the product. They should be short-lived and small, specific sets of fixes.

## Pull Requests

Upon finishing a feature a pull request should be created. This starts a review process.  A merged version of `dev` and the feature branch will need to be checked if it compiles. If this compiles then they will need to be reviewed by a human. The human reviews can request changes and fixes such as logic errors or bad assumptions.  The review will also apply all listed coding and design principles found on the wiki. Upon completing all the requested changes (or not having any), the feature branch will be merged into `dev` and then pruned.  For now, reviews will happen weekly on Mondays.  This is subject to change based on need.

## Hotfix Branches

Maintenance or `hotfix` branches are used to quickly patch releases. `hotfix` branches can be based on `master`. **This is the only time that a branch can fork off of `master`.** As soon as the fix is complete, it should be merged into both `master` and `dev`, and master should be tagged with an updated version number.

Having a dedicated line of development for critical bug fixes lets your team address issues without interrupting the rest of the workflow or waiting for the next release cycle.

Keep in mind that a `hotfix` should only be used when the bug is critical or is deemed of high / timely importance and needs to be shipped into production as quickly as possible. Other normal fixes or low-importance bugs should be managed as `bugfix` or `feature` branches.  Additionally, keep in mind that forking from master should be used as a final resort only if forking from dev would cause issues.
