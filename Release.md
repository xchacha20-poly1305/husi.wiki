## Release Channels

Husi adopts a multi-channel release strategy: Stable, Beta, and Nightly Build.

## Stable Version

Generally, this version only backports fixes and minor, non-disruptive changes from the Beta version. Using this version means you will face significant migration challenges when the next minor version is released.

## Beta Version

This version generally keeps up with the latest sing-box beta updates. It will also include major refactoring of operational logic. Using this version means encountering a lot of bugs (once awarded the title: "Screen Full of Bugs"). Please don't hesitate to provide feedback!

## Nightly Build

Builds are generated for every commit with debugging enabled. This means it may log additional information, result in a larger package size, and have poorer performance. It is recommended to use this version only when: a developer asks you to test if a bug is fixed after you've reported it, or you find a particular commit introduces a change you are very interested in and want to try it immediately.

This version's package name has an additional `.debug` suffix, does not conflict with the main version, and can be installed without signing.
