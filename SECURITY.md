# Security

This repository holds Homebrew package definitions. Each one names a version, the downloads for that version, and a checksum for each download. The software itself lives in each tool's own repository, linked from the [README](README.md).

## Reporting a problem

Report a problem with a package definition here, such as a wrong download address or checksum, through [a private vulnerability report](https://github.com/katalystng/homebrew-public/security/advisories/new). Please keep it out of public issues until it is fixed.

Report a vulnerability in a tool itself to that tool's repository.

## What Homebrew checks

Homebrew compares each download against the checksum in its package definition and stops the install when they differ.
