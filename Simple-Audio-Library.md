## Description
**Simple Audio Library** is a `runtime` and `cross-platform` package for **Unity** for `loading`, `decoding`, `encoding` and `converting` audio clips. It also provides additional features for modifying audio clips (cut, trim, change sampling rate), reading ID3 tags and creating histograms.

## Purchase
* [Unity Asset Store](https://assetstore.unity.com/packages/slug/206886)

## Supported platforms
| Feature / Platform | Android | iOS| macOS | WebGL | UWP | Windows (Standalone) |
| --- | :---: | :---: | :---: | :---: | :---: | :---: |
| Decode ALL | ⬤ | ⬤ | ⬤ | ⬤ | ⬤ | ⬤ |
| Encode WAV | ⬤ | ⬤ | ⬤ | ⬤ | ⬤ | ⬤ |
| Encode MP3 | ⬤ | ⬤ |  |  |  | ⬤ |
| Encode OGG | ⬤ | ⬤ | ⬤ |  |  | ⬤ |
| Edit `AudioClip` | ⬤ | ⬤ | ⬤ | ⬤ | ⬤ | ⬤ |

## Script reference
### AudioLoader
| Method | Arguments | Description |
| :--- | :--- | :--- |
| AudioLoader.Load | string path | Synchronously loads an audio clip from the specified path and returns `AudioClip` instance. On large files code execution may freeze, consider using `LoadAsync()`. |
| AudioLoader.Load | byte[] binary, AudioFormat format | Synchronously loads an audio clip from bytes and returns `AudioClip` instance. On large files code execution may freeze, consider using `LoadAsync()`. |
| AudioLoader.LoadAsync | string path, Action<bool, string, AudioClip> callback | Asynchronously loads an audio clip from the specified path and returns `AudioClip` instance in callback. Should be started as a coroutine with `StartCoroutine()`. |
| AudioLoader.LoadAsync | byte[] binary, AudioFormat format, Action<bool, string, AudioClip> callback | Asynchronously loads audio an clip from bytes and returns `AudioClip` instance in callback. Should be started as a coroutine with `StartCoroutine()`. |