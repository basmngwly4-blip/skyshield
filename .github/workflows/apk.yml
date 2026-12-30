name: Build APK
on:
  push:
  workflow_dispatch:
jobs:
  apk:
    runs-on: ubuntu-latest
    container: barichello/godot-ci:3.5.3
    steps:
      - uses: actions/checkout@v4
      - name: Unpack the game
        run: unzip -q -o ramadan-war.zip
      - name: Set up Godot
        run: |
          mkdir -p ~/.config ~/.local/share
          cp -a /root/.config/godot ~/.config/
          cp -a /root/.local/share/godot ~/.local/share/
      - name: Export
        run: |
          mkdir -p build
          cd ramadan
          godot -v --export-debug "Android" ../build/SkyShield.apk
          test -s ../build/SkyShield.apk
      - uses: actions/upload-artifact@v4
        with:
          name: SkyShield-apk
          path: build/SkyShield.apk
