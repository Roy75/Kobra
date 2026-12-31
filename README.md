<p align="center">
  <img src="images/banner.jpg" alt="Kobra Black, a true black theme for Home Assistant">
</p>

<p align="center">
  <a href="https://hacs.xyz/docs/faq/custom_repositories"><img src="https://img.shields.io/badge/HACS-Custom-orange.svg" alt="HACS Custom"></a>
  <a href="LICENSE"><img src="https://img.shields.io/github/license/Roy75/kobra-black?color=blue" alt="License: MIT"></a>
  <a href="https://ko-fi.com/roy75ha"><img src="https://img.shields.io/badge/Ko--fi-Support-ff5e5b?logo=ko-fi&logoColor=white" alt="Support on Ko-fi"></a>
</p>

Kobra Black is a true black Home Assistant theme with soft white highlights and a warm orange accent, made for phones, tablets and wall panels with an OLED screen.

- **True black background**: OLED pixels are fully off, so the screen looks deep and saves battery.
- **Soft dark cards**: rounded cards that stand out from the background without heavy borders or shadows.
- **Clear switches**: orange is on, dark grey is off.
- **Works everywhere**: dashboards, pop-ups, the settings pages and Mushroom cards.

## Gallery

| Lights | Climate | House |
| :---: | :---: | :---: |
| <img src="images/gallery-lights.jpg" width="270" alt="Lights"> | <img src="images/gallery-climate.jpg" width="270" alt="Climate"> | <img src="images/gallery-house.jpg" width="270" alt="Blinds, music and weather"> |

## Before and after

| Default Home Assistant theme | Kobra Black |
| :---: | :---: |
| <img src="images/compare-default.jpg" width="420" alt="Default theme"> | <img src="images/compare-kobra-black.jpg" width="420" alt="Kobra Black"> |

## Installation

### Preparation

Make sure your `configuration.yaml` loads themes from the `themes` folder:

```yaml
frontend:
  themes: !include_dir_merge_named themes
```

Restart Home Assistant after adding this.

### HACS (recommended)

1. Open HACS and go to the menu (three dots) → **Custom repositories**
2. Add `https://github.com/Roy75/kobra-black` and choose **Theme** as the type
3. Search for **Kobra Black** and download it
4. Run the `frontend.reload_themes` action, or restart Home Assistant

### Manual

1. Copy `themes/kobra_black.yaml` to the `themes` folder in your Home Assistant config folder
2. Run the `frontend.reload_themes` action from **Tools → Actions** (named **Developer tools** before 2026.8)

## Enable the theme

Open your **Profile** in Home Assistant and choose **Kobra Black** under **Theme**.

To use it on a single dashboard view, add it to the view:

```yaml
views:
  - title: Home
    theme: Kobra Black
```

## Colors

| Role | Color |
| --- | --- |
| Background | <img src="images/colors/000000.png" width="14" height="14"> `#000000` |
| Cards | <img src="images/colors/111113.png" width="14" height="14"> `#111113` |
| Card border | <img src="images/colors/1e1e21.png" width="14" height="14"> `#1E1E21` |
| Text and highlights | <img src="images/colors/f2f2f4.png" width="14" height="14"> `#F2F2F4` |
| Secondary text | <img src="images/colors/9c9ca3.png" width="14" height="14"> `#9C9CA3` |
| Accent | <img src="images/colors/ff9f0a.png" width="14" height="14"> `#FF9F0A` |

## More from Kobra

- [Kobra Glass](https://github.com/Roy75/kobra-glass): an iOS Weather-style mobile dashboard with frosted glass and animated weather.
- [Home Assistant automations](https://github.com/Roy75/home-assistant-automations): simple automations with the YAML and short videos (in Dutch).

## Issues and ideas

Found a bug or have a suggestion? Open an [issue](https://github.com/Roy75/kobra-black/issues).

## Support

Kobra Black is free and will stay free. If you like it, you can support it by:

- Giving this repository a ⭐
- [Buying me a coffee on Ko-fi](https://ko-fi.com/roy75ha)

## Credits

Inspired by [AMOLED Blue](https://github.com/JuanMTech/amoled_blue) by JuanMTech.

## License

This project is licensed under the MIT license, see [LICENSE](LICENSE).
