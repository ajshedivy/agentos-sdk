# Releasing @ibm/agentos-sdk

A release is driven by a git tag. Pushing a `v<version>` tag runs
`.github/workflows/publish.yml`, which lints, type-checks, tests, builds and
validates the package, publishes it to npm, and cuts the GitHub release.

## Steps

Start from an up-to-date, clean `main`:

```bash
git checkout main && git pull origin main
```

Run the checks locally. CI runs them too, but a local failure is faster to fix:

```bash
npm run lint && npm run typecheck && npm test && npm run validate
```

Bump the version. `package.json` is the only place the version lives: `VERSION`
in `src/index.ts` (exposed as `client.version` and sent in the `User-Agent`
header) is read from it at build time, and `tests/index.test.ts` checks that
the two match.

```bash
npm version <version> --no-git-tag-version
```

Move the `CHANGELOG.md` entries under `[Unreleased]` to a new version heading.
Then commit, tag and push:

```bash
git add package.json package-lock.json CHANGELOG.md
git commit -m "chore: bump version to <version>"
git tag v<version>
git push origin main
git push origin v<version>
```

The tag push publishes to npm, and a published version cannot be replaced.
Push the tag only when the version is final.

## Verify

```bash
gh run list --workflow=publish.yml --limit 1
gh run watch <run-id> --exit-status
npm view @ibm/agentos-sdk version
gh release view v<version> --json url -q .url
```

## If the workflow fails

- **Failed before "Publish to NPM"**: nothing was published. Fix the problem
  and release the next patch version. Never reuse a version number: npm rejects
  it, and a moved tag does not re-run the workflow cleanly.
- **Published, but no GitHub release**: create it by hand with
  `gh release create v<version> --generate-notes --title v<version>`.
- **Authentication error**: the workflow uses npm trusted publishing when it is
  set up for `ixora-ai/agentos-sdk` and `publish.yml` on npmjs.com, and the
  `NPM_TOKEN` secret otherwise. Check the trusted publisher fields, which are
  case-sensitive, or the token's scope and expiry.

## Versioning

The SDK follows [Semantic Versioning](https://semver.org/). While the version is
0.x.y, a minor bump may include breaking changes and a patch bump must not.
