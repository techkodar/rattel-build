# rattel-build

Builds the Docker image for the private `techkodar/rattel-api` repository and
pushes it to Docker Hub.

Why this repository exists: GitHub Actions is free on public repositories and
metered on private ones. The API's own workflows are paused while the account's
billing is sorted out, so this small public repository builds the image Altare
runs.

Nothing about the product lives here: the API is checked out at build time with
a token held in this repository's secrets.

- `build.yml` - on demand or on a push here: build `techkodar/rattel-api` at
  `main` and push `mohamed536/rattel-api:latest` plus a tag for the commit.

The nightly database backup was removed from here at the owner's request; it
lives in the API repository and is paused for now.
