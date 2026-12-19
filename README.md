# Kobra Black

A true black Home Assistant theme with white highlights and an orange accent, made for AMOLED and OLED screens such as phones, tablets and wall panels.

[![hacs_badge](https://img.shields.io/badge/HACS-Custom-orange.svg)](https://hacs.xyz/docs/faq/custom_repositories)

![Kobra Black preview](images/preview.png)

## Colors

| Role | Color |
| --- | --- |
| Background | `#000000` |
| Secondary background | `#0D0D0D` |
| Highlights (active states, sliders, switches) | `#E1E1E1` |
| Accent (badges) | `#FF9800` |
| Text | `#BDC1C6` |
| Secondary text | `#8E9399` |
| Card border | `#1A1A1A` |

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
