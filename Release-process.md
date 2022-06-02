Instructions assume a correctly configured development environment.

# Preparation

1. Update the version in the `package.json` file
   1. Be sure to run `npm install` and commit the updated `package-lock.json` file as well!
1. Update `CHANGELOG.md` (review the commit history).
1. Push all commits on `main` and check all builds pass.

# Releasing

1. Build the package: `npm run build`
1. Login to npm: `npm login --scope=@draftable`
1. Upload the new release: `npm publish`

Consult the [internal documentation](https://draftable.atlassian.net/wiki/spaces/Products/pages/1068498945/Client+Libraries) (Draftable employees only) for credentials suitable for publishing.

# Post-release

1. Add a new Git tag corresponding to the release.
1. Fast-forward the `stable` branch to match `main`.
1. Update any internal repositories to use the new version.