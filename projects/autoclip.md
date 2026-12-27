[← Back to profile](../README.md) · [Español](autoclip-es.md)

<img src="../assets/autoclip.png" width="72" alt="" />

# AutoClip Studio 1.4


[**View source**](https://github.com/Antoniox36/AutoClip-Studio) · [Tests](https://github.com/Antoniox36/AutoClip-Studio/tree/main/tests) · [Dependencies](https://github.com/Antoniox36/AutoClip-Studio/blob/main/THIRD_PARTY.md)
A local Windows editor that combines playback, captions, dubbing and multitrack editing in one window.

![Vertical preview with a multitrack timeline](../assets/editor.png)

## From one recording to ten clips

For a ten-minute recording, setting a one-minute segment length prepares ten clips for batch export. Before exporting, the editor can correct a line, adjust the crop and review the balance between speech and ambient sound.

## Engineering choices

- **Interface** · Python and PySide6 separate the media library, playback and timeline controls.
- **Languages** · Independent source and target settings support English-to-Spanish and Spanish-to-English workflows.
- **Export** · FFmpeg mixes the tracks. Captions can be burned in or saved as SRT files.

Running the editor requires a private dependency bundle.
