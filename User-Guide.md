<html><head></head><body><h1>User Guide</h1>
<blockquote>
<p>⚠️ <strong>Rewaita only styles GTK-3/4 applications; other UI toolkits will not be affected.</strong></p>
</blockquote>
<h2>Table of Contents</h2>
<ul>
<li><a href="#getting-started">Getting Started</a></li>
<li><a href="#flatpak-overrides">Flatpak Overrides</a></li>
<li><a href="#firefox">Firefox</a></li>
<li><a href="#gnome">GNOME</a>
<ul>
<li><a href="#apply-the-shell-theme">Apply the Shell Theme</a></li>
<li><a href="#apply-the-gdm-theme">Apply the GDM Theme</a></li>
<li><a href="#useful-extensions">Useful Extensions</a></li>
</ul>
<li><a href="#cinnamon">Cinnamon</a>
</li>
<li><a href="#get-involved">Get Involved</a></li>
</ul>
<hr>
<h2>Getting Started</h2>
<ol>
<li>
<p><strong>Run the Flatpak override commands.</strong>
This ensures Flatpak applications are themed accordingly. See <a href="#flatpak-overrides">Flatpak Overrides</a> below for details.</p>
</li>
<li>
<p><strong>Change the system theme.</strong>
Many Linux distributions set a custom GTK theme by default. To prevent conflicts, change the application theme to the default or <code>Adwaita</code>.</p>
</li>
<li>
<p><strong>Automatic switching.</strong>
Rewaita runs in the background to switch between light/dark mode and accent color changes. This can be disabled in preferences.</p>
</li>
<li>
<p><strong>Found a bug or want to contribute?</strong>
Open an issue or pull request in the upstream repository. See <a href="#get-involved">Get Involved</a> for details.</p>
</li>
</ol>
<hr>
<h2>Flatpak Overrides</h2>
<p>Run these commands so Flatpak applications can use your theme.</p>
<p><strong>GTK-3.0</strong></p>
<pre><code class="language-bash">sudo flatpak override --filesystem=xdg-config/gtk-3.0:rw
</code></pre>
<p><strong>GTK-4.0</strong></p>
<pre><code class="language-bash">sudo flatpak override --filesystem=xdg-config/gtk-4.0:rw
</code></pre>
<hr>
<h2>Firefox</h2>
<h3>Apply Theme to Firefox</h3>
<p>First, enable <strong>Generate Firefox CSS Theme</strong> in the <strong>Fine Tune</strong> tab. After that, follow the steps below to set it up.</p>
<ol>
<li>
<p><strong>Set any theme.</strong>
Rewaita does all the heavy lifting.</p>
</li>
<li>
<p><strong>Firefox GNOME Theme (optional).</strong>
Rewaita is also compatible with the <a href="https://github.com/rafaelmardojai/firefox-gnome-theme">Firefox GNOME Theme</a>, but the window controls will not be themed.</p>
</li>
<li>
<p><strong>Restart Firefox.</strong>
Fully quit and relaunch Firefox for the changes to take effect.</p>
</li>
</ol>
<hr>
<h2>GNOME</h2>
<h3>Apply the Shell Theme</h3>
<p>Rewaita includes a matching GNOME Shell theme. Follow these steps to enable it.</p>
<ol>
<li>
<p><strong>Install the User Themes extension.</strong>
GNOME Shell requires the <a href="https://extensions.gnome.org/extension/19/user-themes/">User Themes extension</a> to load custom shell themes.</p>
</li>
<li>
<p><strong>Set any theme.</strong>
Rewaita will generate the shell theme automatically and place it in <code>~/.local/share/themes</code>. This can be disabled in preferences.</p>
</li>
<li>
<p><strong>Select it in GNOME Tweaks.</strong>
Open <strong>GNOME Tweaks → Appearance → Shell</strong> and choose <strong>Rewaita</strong> from the dropdown.</p>
</li>
</ol>
<h3>Apply the GDM Theme</h3>
<p>While Rewaita's theme is compatible with GDM, this process must be done manually. <strong>Step 3 needs to be repeated any time you change themes.</strong></p>
<ol>
<li>
<p><strong>Install <a href="https://flathub.org/en/apps/io.github.realmazharhussain.GdmSettings">GDM Settings</a>.</strong>
This is required to activate the theme safely.</p>
</li>
<li>
<p><strong>Run the overrides.</strong>
After setting any theme, run these commands to give GDM Settings access to it:</p>
<pre><code class="language-bash">sudo flatpak override io.github.realmazharhussain.GdmSettings --filesystem=~/.local/share/themes/rewaita:ro
</code></pre>
<pre><code class="language-bash">sudo ln -sf ~/.local/share/themes/rewaita /usr/share/themes
</code></pre>
</li>
<li>
<p><strong>Choose the theme in GDM Settings.</strong>
Open <strong>GDM Settings → Appearance → Shell</strong> and choose <strong>Rewaita</strong> from the dropdown.</p>
</li>
</ol>
<h3>Useful Extensions</h3>
<p>These extensions pair well with Rewaita.</p>

Extension | Description | Link
-- | -- | --
ArcMenu | Application menu for GNOME Shell. | Install
Dash to Dock | Moves the overview dash into a persistent, themeable dock. | Install


<hr>
<h2>Get Involved</h2>
<p>🌿 <strong>Contribute to Rewaita</strong></p>
<p>Anyone, regardless of experience or background, is welcome to join. Open an issue to report bugs or suggest themes, or submit a pull request to contribute directly.</p>
<p><strong><a href="https://github.com/SwordPuffin/Rewaita">Open the repository on GitHub →</a></strong></p></body></html># User Guide

> ⚠️ **Rewaita only styles GTK-3/4 applications; other UI toolkits will not be affected.**

## Table of Contents

- [[Getting Started](https://github.com/SwordPuffin/Rewaita/wiki/_new#getting-started)](#getting-started)
- [[Flatpak Overrides](https://github.com/SwordPuffin/Rewaita/wiki/_new#flatpak-overrides)](#flatpak-overrides)
- [[Firefox](https://github.com/SwordPuffin/Rewaita/wiki/_new#firefox)](#firefox)
- [[GNOME](https://github.com/SwordPuffin/Rewaita/wiki/_new#gnome)](#gnome)
  - [[Apply the Shell Theme](https://github.com/SwordPuffin/Rewaita/wiki/_new#apply-the-shell-theme)](#apply-the-shell-theme)
  - [[Apply the GDM Theme](https://github.com/SwordPuffin/Rewaita/wiki/_new#apply-the-gdm-theme)](#apply-the-gdm-theme)
  - [[Useful Extensions](https://github.com/SwordPuffin/Rewaita/wiki/_new#useful-extensions)](#useful-extensions)
- [[Get Involved](https://github.com/SwordPuffin/Rewaita/wiki/_new#get-involved)](#get-involved)

---

## Getting Started

1. **Run the Flatpak override commands.**
   This ensures Flatpak applications are themed accordingly. See [[Flatpak Overrides](https://github.com/SwordPuffin/Rewaita/wiki/_new#flatpak-overrides)](#flatpak-overrides) below for details.

2. **Change the system theme.**
   Many Linux distributions set a custom GTK theme by default. To prevent conflicts, change the application theme to the default or `Adwaita`.

3. **Automatic switching.**
   Rewaita runs in the background to switch between light/dark mode and accent color changes. This can be disabled in preferences.

4. **Found a bug or want to contribute?**
   Open an issue or pull request in the upstream repository. See [[Get Involved](https://github.com/SwordPuffin/Rewaita/wiki/_new#get-involved)](#get-involved) for details.

---

## Flatpak Overrides

Run these commands so Flatpak applications can use your theme.

**GTK-3.0**

```bash
sudo flatpak override --filesystem=xdg-config/gtk-3.0:rw
```

**GTK-4.0**

```bash
sudo flatpak override --filesystem=xdg-config/gtk-4.0:rw
```

---

## Firefox

### Apply Theme to Firefox

First, enable **Generate Firefox CSS Theme** in the **Fine Tune** tab. After that, follow the steps below to set it up.

1. **Set any theme.**
   Rewaita does all the heavy lifting.

2. **[Firefox GNOME Theme](https://github.com/rafaelmardojai/firefox-gnome-theme) (optional).**
   Rewaita is also compatible with the [Firefox GNOME Theme](https://github.com/rafaelmardojai/firefox-gnome-theme), but the window controls will not be themed.

3. **Restart Firefox.**
   Fully quit and relaunch Firefox for the changes to take effect.

---

## GNOME

### Apply the Shell Theme

Rewaita includes a matching GNOME Shell theme. Follow these steps to enable it.

1. **Install the [User Themes extension](https://extensions.gnome.org/extension/19/user-themes/).**
   GNOME Shell requires the [User Themes extension](https://extensions.gnome.org/extension/19/user-themes/) to load custom shell themes.

2. **Set any theme.**
   Rewaita will generate the shell theme automatically and place it in `~/.local/share/themes`. This can be disabled in preferences.

3. **Select it in GNOME Tweaks.**
   Open **GNOME Tweaks → Appearance → Shell** and choose **Rewaita** from the dropdown.

### Apply the GDM Theme

While Rewaita's theme is compatible with GDM, this process must be done manually. **Step 3 needs to be repeated any time you change themes.**

1. **Install [[GDM Settings](https://flathub.org/en/apps/io.github.realmazharhussain.GdmSettings)](https://flathub.org/en/apps/io.github.realmazharhussain.GdmSettings).**
   This is required to activate the theme safely.

2. **Run the overrides.**
   After setting any theme, run these commands to give GDM Settings access to it:

   ```bash
   sudo flatpak override io.github.realmazharhussain.GdmSettings --filesystem=~/.local/share/themes/rewaita:ro
   ```

   ```bash
   sudo ln -sf ~/.local/share/themes/rewaita /usr/share/themes
   ```

3. **Choose the theme in GDM Settings.**
   Open **GDM Settings → Appearance → Shell** and choose **Rewaita** from the dropdown.

### Useful Extensions

These extensions pair well with Rewaita.

| Extension | Description | Link |
| --- | --- | --- |
| **ArcMenu** | Application menu for GNOME Shell. | [[Install](https://extensions.gnome.org/extension/3628/arcmenu/)](https://extensions.gnome.org/extension/3628/arcmenu/) |
| **Dash to Dock** | Moves the overview dash into a persistent, themeable dock. | [[Install](https://extensions.gnome.org/extension/307/dash-to-dock/)](https://extensions.gnome.org/extension/307/dash-to-dock/) |

---


## Cinnamon

Rewaita can generate a matching Cinnamon theme, below are steps to set it up:
1. Enable `Generate Cinnamon Theme` in `Fine Tune` if it is disabled (this setting is on by default).
2. Choose any theme from the main menu.
3. Select `Rewaita` as the desktop theme in the `themes` application.

## Get Involved

🌿 **Contribute to Rewaita**

Anyone, regardless of experience or background, is welcome to join. Open an issue to report bugs or suggest themes, or submit a pull request to contribute directly.

**[[See the code ->](https://github.com/SwordPuffin/Rewaita)](https://github.com/SwordPuffin/Rewaita)**