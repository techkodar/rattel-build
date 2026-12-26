# rattel-build

Builds the Docker image for the private `techkodar/rattel-api` repository and
pushes it to Docker Hub, and keeps a nightly encrypted copy of the production
database.

Why this repository exists: GitHub Actions is free on public repositories and
metered on private ones. The API's own workflows are paused while the account's
billing is sorted out, so this small public repository does the two jobs that
cannot wait: the image Altare runs, and the nightly database copy.

Nothing about the product lives here. The API is checked out at build time with
a token held in this repository's secrets, and the database dump is encrypted
with a passphrase held in the same place before it is uploaded, so a public
artifact is a bag of bytes to anyone without the key.

- `build.yml` - on demand or on a push here: build `techkodar/rattel-api` at
  `main` and push `mohamed536/rattel-api:latest` plus a tag for the commit.
- `backup.yml` - every night at 02:17 UTC: dump the database over TLS, check it
  is not empty, encrypt it, and keep it for 30 days.
