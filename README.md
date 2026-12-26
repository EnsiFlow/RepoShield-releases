# RepoShield releases

Public build sandbox for RepoShield. The source code lives in the
private `EnsiFlow/RepoShield` repository; this repo only contains
the GitHub Actions workflows that check out the private source with
a fine-grained read-only token (`PRIVATE_REPO_TOKEN`) and publish
compiled binaries (Linux + Android) as releases here.

Minutes are billed to this public repository (unlimited on the free
plan), not to the private one. No source code is stored here.
