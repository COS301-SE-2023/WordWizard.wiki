# Our Git Branching strategy

The branching strategy that we are using is known as Gitflow Workflow. It's a popular branching model that provides a robust framework for managing larger projects. The Gitflow Workflow uses two main branches, master and development, and several supporting branches to help manage feature development, releases, and hotfixes.
Here's an overview of the branches used in Gitflow Workflow:

1) Master branch - this branch represents the stable version of the codebase that is suitable for production deployment. You should not commit directly to this branch, instead, all changes should come from pull requests.

2) Develop branch - this branch represents the current state of development and should contain the most recent features and bug fixes that are not yet ready for production deployment.

3) Feature branches - each new feature or bugfix should have its branch, created off of Development. Once the feature is complete, it should be merged back into Development through a pull request.

4) Release branches - when the develop branch is stable and ready for deployment, you can create a new release branch to prepare for a new release. This branch should only contain bug fixes and documentation changes. Once the release is ready, it should merge into the master and develop. (We will use this for demos)

5) Hotfix branches - if a critical bug is discovered in production, you can create a hotfix branch off the master to address the issue. Once the hotfix is complete, it should be merged back into the master and Develop branches.

When a pull request is made the Team Lead and the lead of the section of work it covers have to accept it. E.g. If a feature for the front end is implemented and a PR is created the Team Lead needs to accept and confirm the PR for it to be merged. This ensures that the quality of code that is pushed is maintained and the chances for bugs to slip in are reduced.
Using this branching strategy will help us keep a clean and organised codebase, with different branches dedicated to different stages of development.

