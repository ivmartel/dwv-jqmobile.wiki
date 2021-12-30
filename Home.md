Welcome to the dwv-jqmobile wiki!

For now the wiki is used to store unordered notes...

## Release

Prepare:
1. checkout the `master` branch
1. update the version number in `package.json`, `service-worker.js` and `src/applauncher.js`
1. commit and push (`master` branch): this will trigger a CI build and publish to `demo/trunk`

Check the build and publish:
1. check that the CI build is ok
1. create a github release with a tag equal to the version: this will trigger a CI build and publish to `demo/stable`
1. add a zip of the 'demo/stable' folder of the `gh-pages` branch to the release assets

Post steps:
1. checkout the `master` branch
1. update the version number in `package.json`, `service-worker.js` and `src/applauncher.js`
1. commit and push (`master` branch)