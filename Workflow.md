# Tools

In this organization we mainly use the following tools:

- Linux computer
- ROS OS [http://www.ros.org/](http://www.ros.org/)
- Python 2.7, 4 spaces PEP8 compliant
- Git VCS

# Git workflow

We follow the following steps to integrate a feature in our releases:

1. Create an issue with a proper description (template is generated automatically).
2. Assign the right person to the issue. If the assigned person is yourself, continue.
3. Create a new branch according to a proper name scheme (see further). Use `git branch BRANCH_NAME` to create a new branch from the `dev` branch. Now enter your new branch using `git checkout BRANCH_NAME`.
4. Apply your changes to fix your issue on this branch. Use `git add FILES`, `git commit -m "MSG"`, `git push origin BRANCH_NAME` several times to keep track of your progress on the issue in your separate branch.
5. When you're ready, create a Pull Request and let someone review your code. As soon as your code has been approved, your Pull Request will be merged in the `dev` branch.

:warning: The `master` branch is protected by Github, only releases are pushed to this branch by the repository administrators. Only use this branch for releases, never branch off of this branch to develop a feature!

## Naming scheme
- **Feature**: `feature/ISSUE-X`
- **Bug**: `bug/ISSUE-X`
- **Releases**: `release/ISSUE-X`

Where X relates to the number of the issue.