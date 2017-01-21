The following steps should be executed when ready to release a new version to production.

# Perform user acceptance testing in staging environment

Complete user acceptance testing in the staging environment before releasing to production.

# Bump version

Ensure you are on the `develop` branch:

```
$ git checkout develop
```

Bump the package version by running the command:

```
$ npm version <type> -m "Bump version to %s"
```

where `<type>` is the version segment to bump (e.g. `major`, `minor`, etc.).

Push the new version commit and tag:

```
$ git push && git push --tags
```

# Release to production

Ensure you are on the `master` branch:

```
$ git checkout master
```

Release the new version to production by merging the `develop` branch to `master`:

```
$ git merge --no-ff develop
```