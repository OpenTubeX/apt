# OpenTubeX APT repository

Signed OpenTubeX packages for Debian and Ubuntu on `amd64` and `arm64`, served
from [apt.opentubex.org](https://apt.opentubex.org).

## Install

[apt.opentubex.org](https://apt.opentubex.org) has the setup commands, including
how to switch to nightly builds.

## Channels

| Suite     | Contents                                                 |
| --------- | -------------------------------------------------------- |
| `stable`  | The latest release                                       |
| `nightly` | The latest nightly, or the latest release if it is newer |

Each suite has its own signed metadata, so `stable` never offers a nightly
package.

## Publishing

When a release or nightly in
[OpenTubeX/OpenTubeX](https://github.com/OpenTubeX/OpenTubeX) has uploaded its
packages, it sends this repository an `opentubex-release` or `opentubex-nightly`
dispatch with the tag. The **Publish APT repository** workflow then:

1. finds the latest release and the latest nightly;
2. downloads their `amd64` and `arm64` `.deb` files and checks their package
   names and architectures;
3. builds and signs the `stable` and `nightly` suites;
4. deploys them with the landing page to GitHub Pages.

You can also run the workflow manually. Without a `releaseTag` it publishes the
latest release and nightly.

## Landing page

The landing page is in `static/`. `style.css`, `site.js`, `mark.svg`, and
`fonts/` are the same in every OpenTubeX package repository, so copy changes to
them to the others.

## Maintainer setup

- The `APT_GPG_PRIVATE_KEY` and `APT_GPG_PASSPHRASE` secrets hold the
  repository signing key (`apt@opentubex.org`), which expires on 2029-07-20.
  Users trust only the key they downloaded, so publish a new key on the landing
  page before signing with it.
- GitHub Pages uses GitHub Actions as its source, with `apt.opentubex.org` as
  the custom domain. Its DNS `CNAME` record points to `opentubex.github.io`.
- The `PUSH_TOKEN` secret in OpenTubeX/OpenTubeX needs write access to this
  repository to send the dispatches.
- The weekly **Token expiry** workflow opens an issue in OpenTubeX/OpenTubeX
  when the signing key expires within 30 days or stops working.
