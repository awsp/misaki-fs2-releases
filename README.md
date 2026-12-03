# Misaki FS releases

Builds of Misaki FS, a Mac app for keeping cards of the files you care about. The app updates itself from the
releases here; this repo holds only the builds and the update feed (`appcast.xml`).

## Installing (once on each Mac)

1. Download the latest `Misaki-FS-x.y.z.zip` from [Releases](../../releases/latest).
2. Unzip it and put `Misaki FS.app` wherever you keep it.
3. It isn't notarized by Apple, so take it out of quarantine in Terminal:

   ```sh
   xattr -dr com.apple.quarantine "/path/to/Misaki FS.app"
   ```

4. Open it. From then on, new versions install themselves where it is (Misaki FS › Check for Updates… looks now).

Needs macOS 26 or later.
