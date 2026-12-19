# aniki-dl

The downloader library of Onii Mediaworks' software: OniiDroid, Enginehost and the Onii Rainbow
desktop programs fetch what they fetch through it.

**aniki-dl is an independent project derived from [aria2](https://github.com/aria2/aria2).** It
starts from aria2 1.37.0 and is modified and maintained by Onii Mediaworks; it is meant to move
further from upstream over time. It is **not** aria2, and it is not made, reviewed, supported or
endorsed by the aria2 project or its authors. Its behaviour, its bugs and its security problems are
ours. **Do not report problems with aniki-dl to aria2.** Report them here.

## Credit

All of the download engine here is the work of aria2's authors, led by Tatsuhiro Tsujikawa
([AUTHORS](../AUTHORS)), who made something good and gave it away under the GPL. This repository keeps
aria2's history, authors and license. Upstream's own README is kept as
[README.rst](../README.rst). See [NOTICE](../NOTICE).

## What is different

Every change is a commit on the `develop` branch since `release-1.37.0`
(`git log release-1.37.0..develop`). Today:

- `--byte-range=START-END`: one download as a range of a remote HTTP(S) file.

- `--upload-method=PUT|POST` with `--upload-file=PATH`: send a raw HTTP(S) request body.

See the [API specification](../docs/API.md) for library, command and RPC behavior.

## Branches

- `develop`: the default branch. Builds and tests run in CI.
- `droidtop`: retained for existing references.
- `master`: a mirror of upstream's `master`, never changed here.

## Licence

GPL-2.0-or-later, with the OpenSSL linking exception in [LICENSE.OpenSSL](../LICENSE.OpenSSL), as
aria2. See [COPYING](../COPYING) and [NOTICE](../NOTICE).
