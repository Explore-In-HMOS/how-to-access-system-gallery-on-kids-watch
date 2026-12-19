# How to Access System Gallery on Kids Watch

Codelab for a HarmonyOS kids watch: one page with an "Open gallery" button that opens the system photo picker (`photoAccessHelper.PhotoViewPicker`) for a single image and shows the picked image, or a hint when nothing is chosen or the picker fails. As a system picker it needs no permission. Part of the [Explore-In-HMOS sample catalog](https://github.com/Explore-In-HMOS/hmos-index).

## Project

| | |
|---|---|
| Platform | Smart wearable (HarmonyOS watch), kids watch; `deviceTypes: ["wearable"]` |
| Language | ArkTS with ArkUI, Stage model, `@ComponentV2` with `@Local` state, single page |
| SDK | HarmonyOS 6.1.1(24), target and compatible (`build-profile.json5`) |
| Kits | Media Library Kit (`photoAccessHelper`: `PhotoSelectOptions`, `PhotoViewPicker`), Basic Services Kit (`BusinessError`) |
| Permissions | None |
| Tested on | Huawei Watch Kids X1 |

## Layout

| Path | Role |
|---|---|
| `entry/src/main/ets/pages/Index.ets` | Button, picker call (`IMAGE_TYPE`, `maxSelectNumber = 1`), image preview |
| `entry/src/main/ets/entryability/EntryAbility.ets` | Loads `pages/Index` |
| `entry/src/main/module.json5` | Module config, no `requestPermissions` |

## Notes

- `photoUris` is empty when the user leaves the picker without choosing; the page shows "No photo selected".
- The picked URI is a media library URI that the app may display but does not own; copy the file into the app sandbox if it must outlive the session.
- The code selects images only; the README use case also mentions videos (`PhotoViewMIMETypes.VIDEO_TYPE` or `IMAGE_VIDEO_TYPE` would be needed).

## Build and run

1. Open the repository root in DevEco Studio 6.1.1 or later; the first sync runs `ohpm install`.
2. Signing: `signingConfigs` in `build-profile.json5` is empty on purpose. Use File > Project Structure > Signing Configs > Automatically generate signature.
3. Build: Build > Build Hap(s), or `hvigorw assembleHap --mode module -p product=default` with the DevEco command line tools.
4. Run on a kids watch with photos in its gallery. Device setup: [Run on a Smart Wearable](https://github.com/Explore-In-HMOS/hmos-index/blob/main/docs/GETTING_STARTED.md#5-run-on-a-smart-wearable).

## Conventions

- Write "HarmonyOS", never "HarmonyOS NEXT" or "Harmony OS", in code, strings and docs.
- The first line of `README.md` is the catalog index note; keep it first. README titles use "How To ..." with every word capitalized.
- Do not add media read permissions: the system picker grants access to the picked file only.
- Never commit signing material (`*.p12`, `*.cer`, `*.p7b`).
- License: MIT, `Copyright (c) <year> Explore-In-HMOS`.
