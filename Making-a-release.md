Copy this code of this page into an issue to get checkboxes.

## Prepare

- [x] Review and close as many open bugs as possible
- [x] Review and resolve as many TODO list items as possible.
- [x] Consider upgrading Go version (search for `Go Version`)
- [x] Update VERSION file
- [x] Run `../scripts/go-work-sync.sh` and `../scripts/go-mod-tidy.sh`
- [x] Rerun all tests locally until they pass
- [x] Make a PR against `develop` -- make sure all remote tests pass
- [x] update CHANGES.md and (if needed) MIGRATION.md
- [x] Choose a **Short Name** for the release from here: https://github.com/TrueBlocks/trueblocks-manage/issues/85
  - v3.0.0-release Greene - GoLang SDK Alpha

## Core

- [x] Merge the PR into the `develop` branch
- [x] Create a PR from `develop` to `master` - make sure all tests pass
- [ ] Merge `develop` into `master`
- [ ] Make sure docker version builds with the new master branch
- [ ] Tag the new master (see "Tagging" below). This will cause the docker version to publish to DockerHub.
- [ ] Check GitHub to see that develop is up to date with master
- [ ] Check that docker hub built. Update the scripts in docker/scripts that need to reference new version.
- [ ] Remove any un-needed branches

## Make a release (use Release Name - Short Name for title)

- [ ] Choose a release name (see Milestone / Release Names - https://github.com/TrueBlocks/trueblocks-manage/issues/85)
- [ ] Notes should include thank you to anyone who made a PR
- [ ] Notes should include a list of closed and opened bugs

## Tagging

```[bash]
    git checkout master && \
        git pull && \
        git tag v0.VERSION.0-beta && \
        git push --tags && \
        git checkout develop && \
        git merge master && \
        git push
```

## Docs

- [ ] Check out develop branch link.
- [ ] Compare docs/content repo against ./docs/contents in core.
- [ ] Update the docs by regenerating openapi doc and hugo website
- [ ] Push develop branch and make a PR against main
- [ ] Merge develop to master
- [ ] Tag and Release main
- [ ] Check in discord that the build succeeded.
- [ ] Merge main back in to develop. Check the branches agree on GitHub.
- [ ] Make the release

## Explorer

- [ ] Update to use the new SDK
- [ ] Make sure it works by opening a few addresses
- [ ] Merge develop to master
- [ ] Tag and Release
- [ ] Make the release

## Docker / dAppNode

- [ ] Update to use the new release of core (make update-1 and edit the version)
- [ ] Build locally (make build)
- [ ] Publish the image to docker (make publish)
- [ ] Update to use the new docker release (make update-2 and edit the version)
- [ ] Stand up docker compose -f docker-compose.yml -f docker-compose.local.yml up 
- [ ] Test locally ./scripts/chifra.sh blocks 12
- [ ] Build locally (make build) (again? do it twice?)
- [ ] Publish the image to docker (make publish)
- [ ] Use the image in docker-compose.yaml (search for UPDATE_DOCKER_BUILD_VERSION)
- [ ] Merge develop to master
- [ ] Tag and Release
- [ ] Make the release

## Repos

- [ ] trueblocks-core
- [ ] trueblocks-docs
- [ ] trueblocks-sdk
- [ ] trueblocks-explorer
- [ ] trueblocks-docker
- [ ] trueblocks-unchained
- [ ] trueblocks-sen
- [ ] trueblocks-snap
- [ ] trueblocks-stack
