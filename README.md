# Hive agent build

Builds each release of the Hive PC agent from a commit of its source repository, in GitHub's own runners, and signs the release manifest keyless with Sigstore (the signature names this workflow; each one is recorded in the public Rekor log). The Hive agent on a PC accepts a release only when that signature verifies, so a release cannot be produced outside this workflow. The repository holds no secrets in its files.
