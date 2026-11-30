# Media notice

`muse-boot.mp4` is the default boot animation: a 10-second video of the Muse
mascot (cream-colored, fluffy, gold Apple Watch) with a warm voice greeting
("Hello, I'm Muse.") baked into the audio track, over soft ambient music.

- The video is bundled into the app at build time (`scripts/build-macos.sh`
  copies it into the app bundle). Rebuild after replacing it.
- To use your own animation, replace this file with any ~10-second mp4 that
  has an audio track, keeping the name `muse-boot.mp4`.
- If the file is missing, the launcher shows a warning instead of playing.
