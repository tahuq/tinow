# sadat

Source licence header checker: sadat makes sure each file in a repository carries the notice your project requires, and adds it where absent.

## Why it matters

Files get copied between projects. A notice at the top is how the next person knows the terms, and legal reviewers tend to ask about every file that lacks one. Adding them by hand before a release is dull work that goes wrong in small ways.

## Setting up

Create `sadat.yml`:

```yaml
holder: Example Cooperative
spdx: Apache-2.0
style:
  "*.go": slash
  "*.py": hash
  "*.css": block
ignore:
  - third_party/
  - "*.pb.go"
```

## Checking

```sh
sadat check
```

```
cmd/serve.go        no header
web/app.css         SPDX says MIT, project uses Apache-2.0
tools/gen.py        header below line 20
third_party/        skipped
612 files, 3 need attention
```

The second finding is the one to read slowly. A different identifier may mean the file came from elsewhere and must keep its own terms. sadat will never overwrite an existing notice.

## Adding

```sh
sadat add --dry-run
sadat add
```

Headers are placed after lines that must stay first: a shebang, a Python encoding comment, an XML declaration or a Go build constraint. Original line endings are preserved, so the diff shows only the new lines.

## Year handling

By default no year is written, which avoids an annual round of meaningless commits. If your policy demands one, `--year git` takes it from the first commit that introduced each file.

## Installing

Ruby 3.2 and `gem build`. No runtime gems. It lists candidate files through `git ls-files`, so anything untracked or ignored is left alone.

## Useful flags

| Flag | Effect |
|---|---|
| `--staged` | look only at files about to be committed |
| `--template notice.txt` | use your own wording |
| `--summary` | count identifiers across the tree |
| `--fail-on foreign` | also fail for licences that differ |

`--summary` is a quick way to discover that a folder you believed was yours contains somebody else's code.

## Exit codes

0 all files comply, 1 something needs work, 2 configuration error.

## Not legal advice

The tool matches text. It does not judge whether two licences can be combined, whether attribution files are complete or whether you have the right to relicense anything. Files with no comment syntax, such as JSON and images, are listed under `cannot annotate`; cover them with a repository level statement instead.

## Rolling it out

On an old repository, introduce the check in two steps. First run `add` in one commit that contains nothing else, and tell the team, so nobody has to untangle headers from real edits during review. Then turn on `check` in the pipeline. Record that commit in the file that `git blame` uses to skip bulk changes, which keeps line history pointing at the people who wrote the code.

Generated files deserve an entry under `ignore`, because their generator will erase the header on the next run.

Vendored code is the exception to everything above. Leave its notices exactly as the authors wrote them, and record where each copy came from in a short file beside it.
