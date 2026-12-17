# HHG - Audio
Audio for Unity: sounds, sound groups, playlists with fades, audio filters, and Addressables-loaded clips.

## Install
In the Package Manager, click **+ > Install package from git URL** and enter:

```
https://github.com/HalfHumanGames/HHG.Audio.git
```

Install these first, the same way (Unity can't resolve git dependencies of git packages):
- `https://github.com/HalfHumanGames/HHG.Common.git`

## Assemblies
| Assembly | Loaded when |
| --- | --- |
| `HHG.Audio.Runtime` / `HHG.Audio.Editor` | Always |
| `HHG.Audio.Timeline` | `com.unity.timeline` is installed (sound signal emitter and receiver) |

## Samples
No samples.
