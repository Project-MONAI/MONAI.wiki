# Milestone Release Checklist (for the maintainers)

## Release a candidate version
- [ ] Tag and release PYPI version [X.Y.Z]rc[K] following [the contributing guide](https://github.com/Project-MONAI/MONAI/blob/master/CONTRIBUTING.md#release-a-new-version).
- [ ] Make sure all CI pipelines pass.

## Verify the new PyPI release
- [ ] Check [the PyPI page](https://pypi.org/project/monai/0.2.0/) 
- [ ] Test `pip install monai==[X.Y.Z]rc[K]` and run a few MONAI modules locally
- [ ] Test all installation commands mentioned in [the installation guide](https://docs.monai.io/en/latest/installation.html) and [the primary README](https://github.com/Project-MONAI/MONAI/blob/master/README.md).

## Quality assurance for the relevant repos
The new PyPI release candidate should be checked against all the relevant repositories under [`Project-MONAI`](https://github.com/Project-MONAI), for example, [the tutorials repo](https://github.com/Project-MONAI/tutorials):
- [ ] Run all Jupyter notebooks, replace `pip install monai` with `pip install monai==[X.Y.Z]rc[K]`.
- [ ] File new tickets and create new pull requests to address any technical issues.
- [ ] Release a new candidate after addressing all the issues.
- [ ] testing related repositories (per file checklist https://github.com/Project-MONAI/MONAI/discussions/6603)
  - [ ] MONAI unit and integration tests
  - [ ] MONAI tutorial tests
  - [ ] MONAILabel unit and integration tests
  - [ ] MONAI model zoo tests
  - [ ] QA regression tests
  - [ ] MONAI generative models tests (suitable?)

## Prepare documentation
- [ ] Draft a release note [on GitHub](https://github.com/Project-MONAI/MONAI/releases).
- [ ] Draft a release note with a pull request to modify [the CHANGELOG](https://github.com/Project-MONAI/MONAI/blob/master/CHANGELOG.md).
- [ ] Create a pull request to highlight the features of the upcoming release, for example, in [`docs/source/highlights.md`](https://github.com/Project-MONAI/MONAI/blob/master/docs/source/highlights.md).
- [ ] Create a pull request to update [the primary README.md](https://github.com/Project-MONAI/MONAI/blob/master/README.md).
- [ ] Update the `monai.io` website (https://github.com/Project-MONAI/project-monai.github.io).
- [ ] Check all the URLs in `https://monai.io` 
- [ ] Check all the URLs in `https://docs.monai.io`.

## Release a milestone version
- [ ] Tag and release PyPI version [X.Y.Z] following [the contributing guide](https://github.com/Project-MONAI/MONAI/blob/master/CONTRIBUTING.md#release-a-new-version).
- [ ] Check the dockerhub auto-build by running `docker pull projectmonai/monai:X.Y.Z` and `docker run ...`
- [ ] Check jupyter lab/notebook in the docker container
- [ ] Check readme frontpage on dockerhub, pypi
- [ ] Update https://github.com/Project-MONAI/MONAI/blob/dev/CITATION.cff
- [ ] Publish the release note [on GitHub](https://github.com/Project-MONAI/MONAI/releases).
- [ ] Update the weekly-preview tagging https://github.com/Project-MONAI/MONAI/blob/master/.github/workflows/weekly-preview.yml#L32
- [ ] Release the corresponding conda-forge version https://github.com/conda-forge/monai-feedstock

## Revisit the GitHub project tab
- [ ] Update https://github.com/Project-MONAI/MONAI/projects.

## Review the deprecated APIs
- [ ] remove any promised deprecated functionality