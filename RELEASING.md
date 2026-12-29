# Releasing

Maintainer instructions for releasing `github.com/RadixILS-Dev/typesafe-sdk-go`,
written so an AI agent can follow them end to end. Contributors don't need this;
see [`CONTRIBUTING.md`](CONTRIBUTING.md).

Release notes live only on the
[GitHub releases page](https://github.com/RadixILS-Dev/typesafe-sdk-go/releases).
There is no `CHANGELOG.md`, and none should be added.

A release needs only the maintainer's existing `git` push access and `gh`
login. It never needs `TYPESAFE_API_KEY`, and no key, token, or internal URL
belongs in a commit, tag, or release note.

Steps 1–4 are local or easily undone. **Get the maintainer's go-ahead before
step 5**: once the Go module proxy has fetched a version, it is cached
permanently, so a pushed tag cannot be taken back.

## 1. Survey what changed

```sh
git fetch --tags origin
git switch main && git pull --ff-only
PREV="$(git describe --tags --abbrev=0 origin/main)"
git log --oneline "$PREV"..origin/main
git diff --stat "$PREV"..origin/main
gh pr list --state merged --search "merged:>=$(git log -1 --format=%cs "$PREV")" \
  --json number,title,author,url
gh release view "$PREV"
```

The date search can return pull requests merged on the same day but before
`$PREV`; keep only the ones whose merge commits appear in the `git log` output.
Read each pull request's description and diff, not just its title. The notes
describe behavior changes, so you need to know what callers will see.

## 2. Pick the version

Use semantic versioning. While the module is at v0:

- **Patch** (`v0.1.0` → `v0.1.1`): bug fixes and docs, no exported API changes.
- **Minor** (`v0.1.1` → `v0.2.0`): new exported API, or any breaking change.

Ask the maintainer when the category is unclear. Never move to v1 or later
without being told to; v2 and later also require changing the module path.

## 3. Bump `Version`

Set `Version` in `config.go` to the new version without the `v`, for example
`"0.1.1"`. The client sends it in the `User-Agent` and `X-TypeSafe-SDK` headers,
and CI's `Release tag matches Version` job fails any tag that doesn't match it.

Look for copies of the previous version in docs and update them too:

```sh
git grep -nF "${PREV#v}"
```

## 4. Check, commit, and push `main`

Run the checks from `CONTRIBUTING.md` against exactly what will be committed.
Maintainer checkouts often hold untracked work in progress, such as new example
directories, that `./...` would pick up, so run the checks in a scratch worktree:

```sh
WT="$(mktemp -d)/wt"
git worktree add --detach "$WT" HEAD
git diff | git -C "$WT" apply   # carry over uncommitted edits
(cd "$WT" \
  && gofmt -l . \
  && go mod tidy && git status --porcelain go.mod go.sum \
  && go vet ./... \
  && go build ./... \
  && go run honnef.co/go/tools/cmd/staticcheck@latest ./... \
  && go test -race -cover ./...)
git worktree remove --force "$WT"
```

`gofmt -l` and `git status --porcelain` must print nothing; they exit 0 either
way, so read their output. Use `go run …staticcheck@latest` rather than an
installed `staticcheck`, which fails with `export data version` errors if it was
built with an older Go.

Stage only the files you changed (never `git add -A`), commit with the message
`Prepare vX.Y.Z release`, then run `git push origin main` and wait for CI on
`main` to pass.

## 5. Tag

Only with the maintainer's go-ahead:

```sh
VERSION="$(sed -n 's/^[[:space:]]*Version[[:space:]]*=[[:space:]]*"\(.*\)".*/\1/p' config.go | head -1)"
git tag -a "v$VERSION" -m "v$VERSION"
git push origin "v$VERSION"
```

Push the tag by name, not with `--tags` or `--follow-tags`, so that no stray
local tags are published.

## 6. Watch CI on the tag

```sh
gh run list --limit 4 --json databaseId,headBranch,status,conclusion
gh run watch <run-id> --exit-status
gh run view <run-id> --json conclusion,jobs \
  -q '.conclusion, (.jobs[] | "  \(.name): \(.conclusion)")'
```

Every job must succeed, including `Release tag matches Version`. Don't pipe
`gh run watch` into another command and then read `$?`, which reports the last
command in the pipe. Don't publish the release until this run is green.

## 7. Write the release notes

Draft the notes in a temporary file outside the repository and show them to the
maintainer before publishing. Use this shape, keeping only the sections that
have entries:

~~~markdown
One or two sentences: what kind of release this is and whether upgrading needs
any code change.

```sh
go get github.com/RadixILS-Dev/typesafe-sdk-go@vX.Y.Z
```

## Breaking changes
## Features
## Bug fixes
## Docs

## New contributors

- @login made their first contribution in #N. Thank you!

**Full changelog**: https://github.com/RadixILS-Dev/typesafe-sdk-go/compare/vPREV...vX.Y.Z
~~~

- Start each entry with a bold one-line summary and the pull request number.
  Follow it with what used to happen, what happens now, and anything callers
  must change. Name exported identifiers and quote exact error strings.
- Leave out changes that users of the module can't see, such as CI and GitHub
  Actions dependency bumps.
- Credit outside contributors (not maintainers or bots) under **New
  contributors** for their first pull request, and inline (`thanks @login`) for
  later ones. Writing `@login` notifies that person, which is intended here; don't
  write `@` before anything else.

`gh release view v0.1.1` shows a finished example.

## 8. Publish

```sh
gh release create "v$VERSION" --verify-tag --title "v$VERSION" --latest \
  --notes-file <path-to-notes>
```

`--verify-tag` makes `gh` fail instead of creating the tag itself if step 5
didn't push it.

## 9. Confirm the module resolves

From outside this module, so that the proxy is queried and not the local
checkout:

```sh
(cd "$(mktemp -d)" && GOPROXY=https://proxy.golang.org \
  go list -m "github.com/RadixILS-Dev/typesafe-sdk-go@v$VERSION")
```

## If something goes wrong

- **Never delete, move, or re-push a tag that has been pushed.** The proxy and
  checksum database have already recorded it, and changing it breaks builds for
  anyone who fetched it. Fix forward with the next patch release.
- If a released version is harmful, ask the maintainer about adding a `retract`
  directive to `go.mod` in the next release, for example
  `retract v0.1.2 // returns wrong labels`.
- Release notes can be corrected at any time with
  `gh release edit "v$VERSION" --notes-file <path-to-notes>`.
