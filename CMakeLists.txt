name: Build AutoDeco Gryzo Mod

on:
  workflow_dispatch:
  push:
    branches:
      - "**"

jobs:
  build:
    name: Build Windows Mod
    runs-on: windows-latest

    steps:
      - name: Checkout
        uses: actions/checkout@v4

      - name: Build Geode Mod
        id: build
        uses: geode-sdk/build-geode-mod@main
        with:
          target: Win64
          sdk: latest

      - name: Upload Mod
        uses: actions/upload-artifact@v4
        with:
          name: AutoDeco-Gryzo-Mod
          path: ${{ steps.build.outputs.build-output }}
          if-no-files-found: error
