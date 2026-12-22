Tested against: **Unity 6.7 (6000.7.3f1)**

<a href="https://apps.apple.com/app/bagel-express-idle-bakery/id6833707711"><img src="https://toolbox.marketingtools.apple.com/api/v2/badges/download-on-the-app-store/black/en-us" height="40" align="middle" alt="Download on the App Store"></a> <a href="https://play.google.com/store/apps/details?id=unity.ui.bagelexpress"><img src="https://play.google.com/intl/en_us/badges/static/images/badges/en_badge_web_generic.png" height="60" align="middle" alt="Get it on Google Play"></a> <a href="https://play.unity.com/en/games/2273464f-cbc1-4719-a8fd-338bfd0f4451/bagel-express"><img src="Docs/unity-play-badge.svg" height="40" align="middle" alt="Play it on Unity Play"></a>

# Bagel Express · ベーグル急行

<p align="center">
  <img src="Docs/title.png" width="19%" alt="The title screen">
  <img src="Docs/home.png" width="19%" alt="Home: the bakery">
  <img src="Docs/shops.png" width="19%" alt="Shops">
  <img src="Docs/lucky-bag.png" width="19%" alt="The Lucky Bag">
  <img src="Docs/recipes.png" width="19%" alt="The Recipe Book">
</p>

A Montréal × Tokyo idle bakery tycoon built entirely with **UI Toolkit**, to show what's new in it from Unity 6.4 to 6.7. It has no image or audio assets: the art is USS gradients, shadows and filters, SVG, Painter2D, mesh modifiers and a UI Shader Graph, and every sound is synthesized as it plays.

**Get it for iPhone on the [App Store](https://apps.apple.com/app/bagel-express-idle-bakery/id6833707711)**, **for Android on [Google Play](https://play.google.com/store/apps/details?id=unity.ui.bagelexpress)**, or **[play it in your browser on Unity Play](https://play.unity.com/en/games/2273464f-cbc1-4719-a8fd-338bfd0f4451/bagel-express)**. The Web version needs a browser with WebGPU, such as a recent Chrome or Edge, and it has no sound.

## Requirements

- **Unity 6.7:** 6000.7.0b9 or a later 6.7 release, from [Unity Hub](https://unity.com/download) or the Unity CLI. The game uses USS `box-shadow`, which 6000.7.0b8 doesn't have.
- The project uses UI Toolkit's experimental features (Grid layout, UI Components, accessibility for runtime panels). Their project settings are on, and the per-user ones are turned on each time the project opens.

## Run it

1. Open this folder: in Unity Hub with **Add › Add project from disk**, or with the Unity CLI:
   ```bash
   unity open .
   ```
2. Open `Assets/Scenes/Main.unity`, set the Game view to **Simulator** with a portrait iPhone, and press **Play**. Each Play session starts a new game.

## In the Editor

Under the **Bagel** menu:

- **Bagel UI:** every screen of the game live in one window, without Play mode.
- **Bagel Features:** each UI Toolkit feature the game uses, with a live sample, short snippets and the places in the game that use it, plus the ones it doesn't use.
- **Art Sampler:** all the art drawn with Painter2D.

The tests are in **Window › General › Test Runner** (EditMode and PlayMode).

## Builds

The project's build profiles (**File › Build Profiles**) cover macOS (Apple silicon), Windows, iOS, Android (ARM64, Android 8.0 or later) and the Web (WebGPU only, without sound; it's on [Unity Play](https://play.unity.com/en/games/2273464f-cbc1-4719-a8fd-338bfd0f4451/bagel-express)). Each needs its Build Support module from Unity Hub › Installs.

The screenshots above are in `Docs/`; **Bagel › Dev › Update README Screenshots** takes them again. See [CHANGELOG.md](CHANGELOG.md) for what changed in each version.

## Contributions

Found a bug, or have a question about the game or how it's made? Open an [issue](https://github.com/Unity-Technologies/BagelExpress/issues). At this time, we don't accept pull requests or GitHub review requests. This might change in the future.

## License

Bagel Express is licensed under the Unity Companion License for Unity-dependent projects; see [LICENSE](LICENSE). The bundled fonts (Bangers, Poppins, Noto Sans JP) are under the SIL Open Font License 1.1; see [Third Party Notices.md](Third%20Party%20Notices.md).

Apple and the Apple logo are trademarks of Apple Inc. Google Play and the Google Play logo are trademarks of Google LLC.
