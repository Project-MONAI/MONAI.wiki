### submitting pull requests
All codebase changes to the master branch must be done via pull requests.

1. Create a new ticket or take a known ticket from [the issue list](https://github.com/Project-MONAI/MONAI/issues).
1. Check if there's already a branch dedicated to the task. 
1. If the task has not been taken, [create a new branch](https://help.github.com/en/desktop/contributing-to-projects/creating-a-branch-for-your-work) named `[ticket_id]-[task-name]`. For example, `19-ci-pipeline-setup` corresponding to [issue #19](https://github.com/Project-MONAI/MONAI/issues/19).
1. Make changes to the branch.
1. [Create a new pull request](https://help.github.com/en/desktop/contributing-to-projects/creating-a-pull-request) from the task branch to the master branch.
1. Check [the CI/CD status of the pull request](https://github.com/Project-MONAI/MONAI/actions), make sure all the tests passed.
1. Waiting for reviews.
1. If there are reviews, (within 24 hours) make point-to-point responses, make further changes if needed.
1. Check [the CI/CD status of the pull request](https://github.com/Project-MONAI/MONAI/actions), make sure all the tests passed.
1. Waiting for the PR to be merged.