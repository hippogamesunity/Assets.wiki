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
### AudioEncoder
| Method | Arguments | Description |
| :--- | :--- | :--- |
| AudioEncoder.Encode| AudioClip clip, AudioFormat format, int bitRate = 128, float quality = 0.4f | Performs audio clip encoding to the selected format. |
| AudioEncoder.Encode| string path, AudioClip clip, AudioFormat format, int bitRate = 128, float quality = 0.4f | Performs audio clip encoding to the selected format. |
| AudioEncoder.EncodeToWav | AudioClip clip | Saves AudioClip as Waveform Audio File (WAV) and returns a byte array. |
| AudioEncoder.EncodeToWav | AudioClip clip, string path | Saves AudioClip as Waveform Audio File (WAV) to the specified path. |
| AudioEncoder.EncodeToMp3 | AudioClip clip, int bitRate = 128 | Saves AudioClip as MP3 and returns a byte array. |
| AudioEncoder.EncodeToMp3 | AudioClip clip, string path, int bitRate = 128 | Saves AudioClip as MP3 to the specified path. |
| AudioEncoder.EncodeToOgg | AudioClip clip | Saves AudioClip as Ogg Vorbis (OGG) and returns a byte array. |
| AudioEncoder.EncodeToOgg | AudioClip clip, string path | Saves AudioClip as Ogg Vorbis (OGG) to the specified path. |
