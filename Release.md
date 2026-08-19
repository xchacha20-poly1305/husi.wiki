## Release Channels

Husi adopts a multi-channel release strategy: Stable and Beta.

### Stable Version

Generally, this version only backports fixes and minor, non-disruptive changes from the Beta version. Using this version means you will face significant migration challenges when the next minor version is released.

### Beta Version

This version generally keeps up with the latest sing-box beta updates. It will also include major refactoring of operational logic. Using this version means encountering a lot of bugs (once awarded the title: "Screen Full of Bugs"). Please don't hesitate to provide feedback!

## Distribution formats

Husi provides different flavor distribution.

### Windows

Provides executable installer and portable package packet by zip. The filename includes `jbr` one is including striped Java runtime, allowing you not installing Java first.

### macOS

> [!CAUTION]
> Without full test!

Provides `.dmg` package.

### Linux

| Extension     | Distribution Ecology |
| ------------- | -------------------- |
| `.deb`        | apt                  |
| `.rpm`        | rpm                  |
| `.pkg.tar.gz` | pacman               |
| `.AppImage`   | Almost Any\*         |

> [!TIP]
> If you need package for other distribution, welcome publish feature request or open merge request!

\*: Still needs glibc. And AppImage version includes JBR, which enables you running without Java runtime.

### Android

Each apk is for specific architecture. And we don't provide fat build.