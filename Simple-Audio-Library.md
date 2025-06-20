## Description
**Simple Audio Library** is a `runtime` and `cross-platform` package for **Unity** for `loading`, `decoding`, `encoding` and `converting` audio clips. It also provides additional features for modifying audio clips (cut, trim, normalize, change sampling rate and speed), reading ID3 tags and creating histograms.

**Simple Audio Library** is the most complete and powerfull audio library on the **Asset Store**.

## Disclaimer
**Simple Audio Library ** includes 3rd party assets for encoding audio. Please refer to `LICENSE.txt` available for each asset in `ThirdParty` folder. I provide limited support about 3rd party assets. If there are some issues with these assets, I can only contact authors for resolution.

## Purchase
* [Unity Asset Store](https://assetstore.unity.com/packages/slug/206886)

## Supported platforms
| Feature / Platform | Android | iOS| macOS | Windows (Standalone) | UWP | WebGL | Other |
| --- | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| Load from file/binary| ⬤ | ⬤ | ⬤ | ⬤ | ⬤ |  | ◍ |
| Load from web | ⬤ | ⬤ | ⬤ | ⬤ | ⬤ | ⬤ | ◍ |
| Encode to WAV | ⬤ | ⬤ | ⬤ | ⬤ | ⬤ | ⬤ | ◍ |
| Encode to MP3 | ⬤ | ⬤ | ⬤ | ⬤ | ⬤ | ⬤ | ◍ |
| Encode to OGG | ⬤ | ⬤ | ⬤ | ⬤ | ⬤ |  | ◍ |
| Edit `AudioClip` | ⬤ | ⬤ | ⬤ | ⬤ | ⬤ | ⬤ | ◍ |

◍ - should work with managed C# codecs, but not tested. Make sure that `ManagedCodecs.dll` is enabled for target platform.

## Script reference
### AudioLoader
| Method | Arguments | Description |
| :--- | :--- | :--- |
| AudioLoader.Load | `string` path | Synchronously loads `AudioClip` from the specified path and returns `AudioClip` instance. On large files code execution may freeze, consider using `LoadAsync()`. |
| AudioLoader.Load | `byte[]` binary, `AudioFormat` format | Synchronously loads `AudioClip` from bytes and returns `AudioClip` instance. On large files code execution may freeze, consider using `LoadAsync()`. |
| AudioLoader.LoadAsync | `string` path, `Action<bool, string, AudioClip>` callback | Asynchronously loads `AudioClip` from the specified path and returns `AudioClip` instance in callback. Should be started as a coroutine with `StartCoroutine()`. |
| AudioLoader.LoadAsync | `byte[]` binary, `AudioFormat` format, `Action<bool, string, AudioClip>` callback | Asynchronously loads `AudioClip` from bytes and returns `AudioClip` instance in callback. Should be started as a coroutine with `StartCoroutine()`. |
| AudioEditor.LoadFromWeb | `string` url, `AudioType` type | Synchronously loads `AudioClip` from the specified URL and returns `AudioClip` instance. On large files code execution may freeze, consider using LoadFromWebAsync(). |
| AudioEditor.LoadFromWebAsync | `string` url, `AudioType` type, `Action<bool, string, AudioClip>` callback | Asynchronously loads `AudioClip` from the specified URL and returns `AudioClip` instance in callback. Should be started as a coroutine with StartCoroutine(). |

__* WebGL does not support System.IO as there is no file system in a browser. All methods that work with `path` are unavailable for WebGL.__
### AudioEncoder
| Method | Arguments | Description |
| :--- | :--- | :--- |
| AudioEncoder.Encode| `AudioClip` clip, `AudioFormat` format, `int` bitRate = 128, `float` quality = 0.4f | Performs `AudioClip` encoding to the selected format. |
| AudioEncoder.Encode | `string` path, `AudioClip` clip, `AudioFormat` format, `int` bitRate = 128, `float` quality = 0.4f | Performs `AudioClip` encoding to the selected format. |
| AudioEncoder.EncodeToWav | `AudioClip` clip | Saves `AudioClip` as Waveform Audio File (WAV) and returns a byte array. |
| AudioEncoder.EncodeToWav | `AudioClip` clip, `string` path | Saves `AudioClip` as Waveform Audio File (WAV) to the specified path. |
| AudioEncoder.EncodeToMp3 | `AudioClip` clip, `int` bitRate = 128 | Saves `AudioClip` as MP3 and returns a byte array. |
| AudioEncoder.EncodeToMp3 | `AudioClip` clip, `string` path, `int` bitRate = 128 | Saves `AudioClip` as MP3 to the specified path. |
| AudioEncoder.EncodeToOgg | `AudioClip` clip, `float` quality = 0.4f | Saves `AudioClip` as Ogg Vorbis (OGG) and returns a byte array. |
| AudioEncoder.EncodeToOgg | `AudioClip` clip, `string` path | Saves `AudioClip` as Ogg Vorbis (OGG) to the specified path. |
### AudioEditor
| Method | Arguments | Description |
| :--- | :--- | :--- |
| AudioEditor.Copy | `AudioClip` source | Copies `AudioClip` and returns a new `AudioClip` instance. |
| AudioEditor.Cut | `AudioClip` source, `float` start, `float` end | Cuts `AudioClip` by start and end time given (in seconds) and returns a new `AudioClip` instance. |
| AudioEditor.ToMono | `AudioClip` source, `bool` average = true | Forces `AudioClip` (with 2 channels) to mono and returns a new AudioClip instance. Halves stereo `AudioClip` size. |
| AudioEditor.Normalize | `AudioClip` source | Normalize AudioClip returns a new AudioClip instance. Used to make audio louder. |
| AudioEditor.SetSampleRate | `AudioClip` source, `int` frequency | Changes `AudioClip` frequency and returns a new `AudioClip` instance. |
| AudioEditor.SetSpeed | `AudioClip` source, `float` speed | Changes `AudioClip` speed and returns a new `AudioClip` instance. Default playback speed is 1. |
| AudioEditor.TrimSilence | `AudioClip` source, `float` min = 0.005f | Removes silence (empty samples) from the beginning and from the end of `AudioClip` and returns a new `AudioClip` instance. |
| AudioEditor.ReadMeta | `string` path | Reads `ID3` tags from audio files. |
| AudioEditor.CreateHistogramTexture | `AudioClip` clip, `Color32` color, `Color32` background, `int` width = 512, `int` height = 32 | Creates a histogram for `AudioClip` and returns a `Texture2D` instance. |
| AudioEditor.CreateHistogramSprite | `AudioClip` clip, `Color32` color, `Color32` background, `int` width = 512, `int` height = 32 | Creates a sprite for `AudioClip` and returns a `Sprite` instance. |

## Known issues
* When MP3 encoding results in a zero-byte file for small audio files, it's usually due to the MP3's lossy compression and the specific encoding parameters used. [AS IS]
* WebGL does not support System.IO as there is no file system in a browser. All methods that work with files are unavailable. You can load audio clips from Resources and URL only. [AS IS]
* OGG Vorbis encoding stucks for WebGL builds. [UNDER INVESTIGATION]
* Artefacts when encoding specific files with managed codecs (macOS, WebGL). [UNDER INVESTIGATION]

## FAQ
* **How to load audio clips in WebGL?** You can load audio clips from `Resources` or from URL with `AudioEditor.LoadFromWeb` or `AudioEditor.LoadFromWebAsync` (CORS should be enabled on the website).

## Third party plugins
* `Lame-For-Unity` is licensed under The MIT License (MIT)
* `Unity Vorbis Plugin` is licensed under The MIT License (MIT)
* `GroovyCodecs` is licensed under [LGPL-3.0]
* `.NET-Ogg-Vorbis-Encoder` is licensed under The MIT License (MIT)
* `TagLib#` is licensed under GNU Lesser General Public License v2.1
