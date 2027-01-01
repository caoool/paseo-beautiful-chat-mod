# GitHub releases

Paseo installs this fork from Git. Each release points to the tested source revision.
The plugin's preparation command uses the committed lockfile on the daemon host.

## Checks

Branch pushes and pull requests run the [CI workflow](../.github/workflows/ci.yml) on
Node.js 22, 24 and 26. It checks the manifest and entry points, runs the same
`npm ci --include=dev` step as a Git install, then type-checks and runs the unit tests.
The Node.js 24 job also runs the Smart grouping browser test in Chrome with a pinned esbuild version.
These checks leave Paseo's installed plugins untouched.

## Cut a release

1. Update the version in `package.json` and `package-lock.json` together. For a patch
   release, run `npm version patch --no-git-tag-version` and review the diff.
2. Commit the version change on the fork's `main` branch and wait for CI to pass.
3. From the same clean commit, push the matching tag to `caoool/paseo-beautiful-chat-mod`.

   ```sh
   tag="v$(node -p "require('./package.json').version")"
   git tag -a "$tag" -m "Paseo Beautiful Chat Mod $tag"
   git push origin "refs/tags/$tag"
   ```

The [release workflow](../.github/workflows/release.yml) accepts stable `vMAJOR.MINOR.PATCH`
tags on this fork. It runs CI again and checks that the tag matches the package version.
Only the final job can write a GitHub release. It verifies the tag still points to the
tested commit and includes the exact Git installation command in the release notes.
The built-in GitHub token is sufficient. For a transient error, rerun the failed jobs
from Actions. For a code change, cut a new version.
