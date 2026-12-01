# Paradox

A Paradev-inspired T3 Code theme with warm charcoal in dark mode, soft off-white in light mode, and copper accents. It adds a left navigation rail, a wide composer, and compact single-line rows in Pinned and Sessions. GitHub links in chat show their kind with the sidebar's icons: a pull request icon or an issue icon.

| Dark | Light |
| --- | --- |
| ![Paradox in dark mode](dark.png) | ![Paradox in light mode](light.png) |

Both screenshots show the live T3 Code desktop window.

## Install

From the repository root, run:

```bash
t3 theme set themes/paradox/paradox.json
```

In **Settings → Appearance**, select **System** to follow your OS. In **Settings → Labs**, turn on **Boring sidebar (group by project)** and turn off **Two-line folder rows**. Sessions shows threads without a project. The rail and split-pane styling apply at viewport sizes of at least `90rem × 39rem` (1,440 × 624 CSS pixels at the default scale).

## Copy a prompt for your T3 Code agent

```text
Install and activate the Paradox theme from beardwhocodes/t3-themes. Use
themes/paradox/paradox.json from the repository, or download the JSON from
https://raw.githubusercontent.com/beardwhocodes/t3-themes/main/themes/paradox/paradox.json.

If the T3 theme tools are available, call t3_theme_read, then t3_theme_set
with themeId "paradox", appearance "system", and the parsed JSON as theme.
Otherwise run t3 theme set with the path to paradox.json and choose
Settings → Appearance → System.

In Settings → Labs, turn on Boring sidebar (group by project) and turn off
Two-line folder rows. Verify that Paradox is active and that existing pinned
threads, threads without a project, and project folders appear under Pinned,
Sessions, and Projects when present. If you cannot change the Labs settings,
tell me exactly which switches to change.
```
