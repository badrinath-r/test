# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this repository is

A small git practice repository with plain text files only. There is no code, build, lint or test step.

- `test.txt`: empty placeholder.
- `test1.txt`: one line ("created first file").
- `test2.txt`: a short prose description of Bangalore (Bengaluru).

Remote: `origin` → `https://github.com/badrinath-r/test.git`, default branch `main`.

## Notes

- `CLAUDE.local.md` holds personal instructions and is ignored via `.gitignore`; keep it out of commits.
- The repo is checked out on Windows and Git converts LF to CRLF in the working copy. Expect the
  "LF will be replaced by CRLF" warning on `git diff` / `git add`; it is not an error.
- This folder sits inside a larger workspace (`../`) next to unrelated repos (`../strata`, `../pythoin_test`) and a
  root `Dockerfile`. Changes here should stay inside this repo.
