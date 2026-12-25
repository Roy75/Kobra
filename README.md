<p align="center">
  <img src="images/logo.png" width="120" alt="Kobra Smart Home logo">
</p>

<h1 align="center">Kobra Black</h1>

<p align="center">
  A true black Home Assistant theme with soft white highlights and a warm orange accent.<br>
  Made for AMOLED and OLED screens: phones, tablets and wall panels.
</p>

<p align="center">
  <a href="https://hacs.xyz/docs/faq/custom_repositories"><img src="https://img.shields.io/badge/HACS-Custom-orange.svg" alt="HACS Custom"></a>
  <a href="LICENSE"><img src="https://img.shields.io/github/license/Roy75/Kobra?color=blue" alt="License: MIT"></a>
  <a href="https://ko-fi.com/roy75ha"><img src="https://img.shields.io/badge/Ko--fi-Support-ff5e5b?logo=ko-fi&logoColor=white" alt="Support on Ko-fi"></a>
</p>

<p align="center">
  <img src="images/preview.png" alt="Kobra Black dashboard">
</p>

## Why Kobra Black?

- **True black (`#000000`)**: pixels on an OLED screen are fully off, which saves battery and looks deep and sharp.
- **Calm white highlights**: active lights, sliders and switches use soft white instead of bright colors, so your dashboard stays quiet at night.
- **Orange accent where it matters**: badges and warnings stand out without turning the whole screen into a light show.
- **Subtle card borders**: cards stay readable on pure black without heavy shadows.
- **Works everywhere**: standard Home Assistant cards, the settings pages, and custom cards that follow the theme colors, such as Mushroom.

## Before and after

| Default Home Assistant theme | Kobra Black |
| :---: | :---: |
| <img src="images/compare-default.jpg" width="400" alt="Default theme"> | <img src="images/compare-kobra-black.jpg" width="400" alt="Kobra Black"> |

## Gallery

| Lights | Climate | Covers |
| :---: | :---: | :---: |
| <img src="images/card-lights.jpg" width="260" alt="Light tiles"> | <img src="images/card-climate.jpg" width="260" alt="Thermostat and climate tiles"> | <img src="images/card-covers.jpg" width="260" alt="Cover tiles"> |

## Colors

| Role | Color |
| --- | --- |
| Background | <img src="images/colors/000000.png" width="14" height="14"> `#000000` |
| Secondary background | <img src="images/colors/0d0d0d.png" width="14" height="14"> `#0D0D0D` |
| Highlights (active states, sliders, switches) | <img src="images/colors/e1e1e1.png" width="14" height="14"> `#E1E1E1` |
| Accent (badges) | <img src="images/colors/ff9800.png" width="14" height="14"> `#FF9800` |
| Text | <img src="images/colors/bdc1c6.png" width="14" height="14"> `#BDC1C6` |
| Secondary text | <img src="images/colors/8e9399.png" width="14" height="14"> `#8E9399` |
| Card border | <img src="images/colors/1a1a1a.png" width="14" height="14"> `#1A1A1A` |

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
2. Add `https://github.com/Roy75/Kobra` and choose **Theme** as the type
3. Search for **Kobra Black** and download it
4. Run the `frontend.reload_themes` action, or restart Home Assistant

### Manual

1. Copy `themes/kobra_black.yaml` to the `themes` folder in your Home Assistant config folder
2. Run the `frontend.reload_themes` action from **Developer tools → Actions**

## Enable the theme

Open your **Profile** in Home Assistant and choose **Kobra Black** under **Theme**.

To use it on a single dashboard view, add it to the view:

```yaml
views:
  - title: Home
    theme: Kobra Black
```

## More from Kobra

- [Kobra Glass](https://github.com/Roy75/kobra-glass): an iOS Weather-style mobile dashboard with frosted glass and animated weather.

## Issues and ideas

Found a bug or have a suggestion? Open an [issue](https://github.com/Roy75/Kobra/issues).

## Support

Kobra Black is free and will stay free. If you like it, you can support it by:

- Giving this repository a ⭐
- [Buying me a coffee on Ko-fi](https://ko-fi.com/roy75ha)

## Credits

Inspired by [AMOLED Blue](https://github.com/JuanMTech/amoled_blue) by JuanMTech.

## License

This project is licensed under the MIT license, see [LICENSE](LICENSE).
