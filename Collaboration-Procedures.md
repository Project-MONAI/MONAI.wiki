### submitting pull requests
All code changes to the master branch must be done via pull requests.

1. Create a new ticket or take a known ticket from [the issue list](https://github.com/Project-MONAI/MONAI/issues).
1. Check if there's already a branch dedicated to the task. 
1. If the task has not been taken, [create a new branch](https://help.github.com/en/desktop/contributing-to-projects/creating-a-branch-for-your-work) named `[ticket_id]-[task_name]`. For example, branch name `19-ci-pipeline-setup` corresponds to [issue #19](https://github.com/Project-MONAI/MONAI/issues/19).
Ideally, the new branch should be based on the latest `master` branch.
1. Make changes to the branch ([please use detailed commit messages if possible](https://chris.beams.io/posts/git-commit/)). If the changes introduce new features, make sure that you write unit tests.
1. [Create a new pull request](https://help.github.com/en/desktop/contributing-to-projects/creating-a-pull-request) from the task branch to the master branch, with detailed descriptions of the purpose of this pull request.
1. Check [the CI/CD status of the pull request](https://github.com/Project-MONAI/MONAI/actions), make sure all CI/CD tests passed.
1. Wait for reviews.
1. If there are reviews, (within 24 hours) make point-to-point responses, make further code changes if needed.
1. Reviewer and contributor may have discussions back and forth until all comments addressed.
1. Wait for the pull request to be merged.

- _Coding-style_ is checked by [these flake8 commands](https://github.com/Project-MONAI/MONAI/blob/master/.github/workflows/pythonapp.yml#L22-L27), using [a flake8 configuration](https://github.com/Project-MONAI/MONAI/blob/master/.flake8) similar to those of pytorch project.
- _License information_: all source files should start with this paragraph:
```
# Copyright 2020 MONAI Consortium
# Licensed under the Apache License, Version 2.0 (the "License");
# you may not use this file except in compliance with the License.
# You may obtain a copy of the License at
#     http://www.apache.org/licenses/LICENSE-2.0
# Unless required by applicable law or agreed to in writing, software
# distributed under the License is distributed on an "AS IS" BASIS,
# WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
# See the License for the specific language governing permissions and
# limitations under the License.

```

### reviewing pull requests
All review comments should be specific, constructive, "actionable".
1. Check [the CI/CD status of the pull request](https://github.com/Project-MONAI/MONAI/actions), make sure all CI/CD tests passed before reviewing (contact the branch owner if needed).
1. Read carefully the descriptions of the pull request and the files changed.
1. Write comments if needed.
1. Make in-line comments to specific code segments, [request for changes](https://help.github.com/en/github/collaborating-with-issues-and-pull-requests/about-pull-request-reviews) if needed.
1. Review any further code changes until all comments addressed by the contributors.
1. Merge the pull request to the master branch (ideally within 48 hours since the opening of the pull request).
1. Close the corresponding task ticket on [the issue list](https://github.com/Project-MONAI/MONAI/issues).