# Kobra Black

A true black Home Assistant theme with white highlights and an orange accent, made for AMOLED and OLED screens such as phones, tablets and wall panels.

[![hacs_badge](https://img.shields.io/badge/HACS-Custom-orange.svg)](https://hacs.xyz/docs/faq/custom_repositories)

![Kobra Black preview](images/preview.png)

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

## Credits

Inspired by [AMOLED Blue](https://github.com/JuanMTech/amoled_blue) by JuanMTech.

## Installation

### Preparation

Make sure your `configuration.yaml` loads themes from the `themes` folder:

```yaml
frontend:
  themes: !include_dir_merge_named themes
```

Restart Home Assistant after adding this.

### HACS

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

## Issues and ideas

Found a bug or have a suggestion? Open an [issue](https://github.com/Roy75/Kobra/issues).

## Support

Kobra Black is free and will stay free. If you like it, you can support it by:

- Giving this repository a ⭐
- [Buying me a coffee on Ko-fi](https://ko-fi.com/roy75ha)

## License

This project is licensed under the MIT license, see [LICENSE](LICENSE).
