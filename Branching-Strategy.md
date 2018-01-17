All development should be performed on a feature branch. Ideally the feature branch name would be tied to a specific issue open. Eventually I would like to see us move to Jira - or something similar - but for now Github issues can stand for tickets.

All feature branches will be merged into a branch called development. After  passing QA development can be merged into master. Finally, we will have a branch called release that will only be merged into when a set of work that is going out into production is ready.

All feature branches should be submitted with a pull request (PR )when they are ready to be merged. Github instructions on making a PR can be found here: [Creating a pull request - User Documentation](https://help.github.com/articles/creating-a-pull-request/)