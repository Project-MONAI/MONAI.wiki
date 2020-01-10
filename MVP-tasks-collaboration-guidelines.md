### submitting pull requests
All codebase changes to the master branch must be done via pull requests.

1. Create a new ticket or take a known ticket from [the issue list](https://github.com/Project-MONAI/MONAI/issues).
1. Check if there's already a branch dedicated to the task. 
1. If the task has not been taken, [create a new branch](https://help.github.com/en/desktop/contributing-to-projects/creating-a-branch-for-your-work) named `[ticket_id]-[task_name]`. For example, branch name `19-ci-pipeline-setup` corresponds to [issue #19](https://github.com/Project-MONAI/MONAI/issues/19).
1. Make changes to the branch ([please use detailed commit messages if possible](https://chris.beams.io/posts/git-commit/)).
1. [Create a new pull request](https://help.github.com/en/desktop/contributing-to-projects/creating-a-pull-request) from the task branch to the master branch, with detailed descriptions of the purpose of this pull request.
1. Check [the CI/CD status of the pull request](https://github.com/Project-MONAI/MONAI/actions), make sure all CI/CD tests passed.
1. Waiting for reviews.
1. If there are reviews, (within 24 hours) make point-to-point responses, make further code changes if needed.
1. Reviewer and contributor may have discussions back and forth until all comments addressed.
1. Waiting for the pull request to be merged.

(Currently, coding-style is checked by [these flake8 commands](https://github.com/Project-MONAI/MONAI/blob/master/.github/workflows/pythonapp.yml#L22-L27), using [a flake8 configuration](https://github.com/Project-MONAI/MONAI/blob/master/.flake8) similar to the pytorch project's.)

### reviewing pull requests
All review comments should be specific, constructive, "actionable".
1. Check [the CI/CD status of the pull request](https://github.com/Project-MONAI/MONAI/actions), make sure all CI/CD tests passed before reviewing (contact the branch owner if needed).
1. Read carefully the descriptions of the pull request and the files changed.
1. Write comments if needed.
1. Make in-line comments to specific code segments, [request for changes](https://help.github.com/en/github/collaborating-with-issues-and-pull-requests/about-pull-request-reviews) if needed.
1. Review any further code changes until all comments addressed by the contributors.
1. Merge the pull request to the master branch (ideally within 48 hours since the opening of the pull request).
1. Close the corresponding task ticket on [the issue list](https://github.com/Project-MONAI/MONAI/issues).