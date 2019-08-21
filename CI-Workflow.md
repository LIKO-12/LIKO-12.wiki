# Triggers

# Jobs

## Test code:
This job checks LIKO-12's code using `luacheck` and verifies there are no corrupted .lua files.

## Package .love
This job packages LIKO-12 into a universal .love file, with all the unnecessary files removed.

## Package Windows
This job builds LIKO-12 for windows from the .love file, and packs the build into .zip.

## Package Snap
This job builds LIKO-12's snap for ubuntu

## Package AppImage
This job builds LIKO-12's .AppImage for Linux

## Package Android

## Package OS X
This job builds LIKO-12 for OS X, believing that it works

## Deploy Nightly
Upload the builds into Nightly's repository releases.

## Deploy Release
Upload the builds into LIKO-12's releases as drafts, and wait for Rami to publish them.