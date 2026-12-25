# DiscordThemes

Discord themes for [Vencord](https://vencord.dev) with custom background images.
Forked from [adithkumarAdi/DiscordThemes](https://github.com/adithkumarAdi/DiscordThemes).

## Themes

| File | Background image |
| --- | --- |
| `naida.css` | `wallhaven-vp3qkl_1920x1200.png` |
| `MaiinDiscordTheme.css` | `wallhaven-9o833w_1920x1200.png` |
| `naida-glass.theme.css` | `wallhaven-yqv2wx.jpg` — full Roxy theme with glass on floating panels |
| `liquid-glass.theme.css` | `wallhaven-yqv2wx.jpg` (set in `:root`) — frosted glass panels |

## Install in Vencord

1. Open Discord, go to **User Settings → Vencord → Themes**.
2. Turn on **Local themes** and click **Open themes folder**.
3. Copy the `.css` file you want into that folder.
4. Back in Vencord's Themes page, enable the theme.

You can also paste the raw file URL into **Online themes** if you host the CSS yourself.

## Change the background image

The background is set by the `background-image` line near the top of each CSS file:

```css
background-image: url(https://raw.githubusercontent.com/Ashira-senthal/Dsicord-theme/main/wallhaven-vp3qkl_1920x1200.png);
```

To use your own picture:

1. Add the image to this repo (or host it anywhere).
2. Use the **raw** file URL, not the GitHub page URL. It looks like `https://raw.githubusercontent.com/<user>/<repo>/main/<file>`.
3. Replace the URL in that line and save. Reload Discord (`Ctrl+R`) to see the change.

Links such as `github.com/.../blob/main/...` open a web page, not the image, so Discord cannot show them.
