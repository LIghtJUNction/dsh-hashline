# Contributing to dsh-hashline

Maintain the DSH plugin's immutable revision + line-hash edit contract. This is a local-host file tool, not a remote filesystem or a sandbox.

## Local verification

Use Node.js 24+ and the compatible DSH 0.2.1-rc.2 environment. In this standalone repository run:

```sh
npm ci --ignore-scripts
npm run check
```

The same monorepo workspace check is documented in README. It runs typechecks, real offline ToolRuntime/Node fixtures and a build. Use a temporary test workspace; do not test on personal repositories or remote models. Publishing a package or installing into a running user profile is separate from review.

## Review evidence

Include the file revision, anchors, operation, expected bytes and actual result using small synthetic files. Exercise stale revisions, LF/CRLF and end-of-file behavior, invalid paths, symlinks/hardlinks, binary rejection, bounds and cancellation when relevant. Preserve atomic replacement and existing permission behavior; do not claim race-free containment or sandbox isolation beyond documented guarantees. Preserve UPSTREAM.md/NOTICE attribution and distinguish independent implementation from upstream parity.


## Contribution workflow

Use the account-level shared issue and PR templates and submit one focused branch from the default branch. Search existing discussions, state the problem and reproduction, list actual checks and unverified behavior, and keep unrelated changes out of the review. Security-sensitive information belongs in private vulnerability reporting if enabled, or a private maintainer contact; omit credentials and private content.

Contributions must be yours to submit and compatible with the existing [MIT license](LICENSE). Preserve all applicable notices. Human and AI-assisted contributions follow the same evidence and review standard.
