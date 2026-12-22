# Nesra Skills

This repository holds reusable Agent Skills under `skills/<name>/`. `CLAUDE.md` is a symlink to this file.

## Generated files

Write scratch output, evidence, and captures under the ignored `.scratch/` directory. Commit only files the repository keeps on purpose.

## Pull requests

Branch from `origin/main` and open pull requests against `main`.

### Screenshots and recordings

Docs and skill changes need an image only when a visual helps reviewers understand the change.

Never commit screenshots, recordings, or other pull request media to this repository. Committed media stays in git history forever and piles up in `pr-*/` directories, so `.gitignore` blocks `.scratch/`, `.audit/`, `/pr-*/`, `/docs/pr-assets/`, `/captures/`, and `/outputs/`.

Upload pull request media as GitHub attachments instead:

1. Save captures under the ignored `.scratch/pr-media/<branch>/` directory.
2. Reference each file by relative path in the pull request body, for example `![Date picker presets](./.scratch/pr-media/my-branch/1-after.png)`.
3. Run `gh pr create --attach <file>` or `gh pr edit <pr> --attach <file>` from the repository root (requires GitHub CLI 2.106 or later). The CLI uploads each file and rewrites the matching path to a `https://github.com/user-attachments/...` URL. Paths in a `--body-file` resolve from that file's directory first, then the working directory.
4. Open the rendered pull request description and confirm that no `./.scratch/` path remains.

Keep captures free of cookies, credentials, signed URLs, and private payloads.
