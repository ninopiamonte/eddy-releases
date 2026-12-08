# Eddy downloads

Release binaries for [Eddy](https://github.com/ninopiamonte/eddy), a native macOS
app for saving and browsing X bookmarks.

## Download

**[Eddy.dmg](https://github.com/ninopiamonte/eddy-releases/releases/latest/download/Eddy.dmg)**

Requires macOS 26 or later (Apple Silicon).

The app is not notarized by Apple. On first launch, right-click **Eddy** → **Open**,
or run:

```sh
xattr -dr com.apple.quarantine /Applications/Eddy.app
```

After that Eddy updates itself; this repository only holds the download and the
update feed (`appcast.xml`). There is no source code here.
