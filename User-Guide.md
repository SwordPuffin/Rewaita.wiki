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

<h2>Cinnamon</h2>
<h4>Rewaita can generate a Cinnamon theme, follow the steps below to set it up:</h4>

<ol>
<li>Enable <code>Generate Cinnamon Theme</code> in <code>Fine Tune</code> if it is disabled (this is enabled by default).</li>
<li>Choose any theme from the main menu.</li>
<li>Select <code>Rewaita</code> as the desktop theme in the Cinnamon <code>Themes</code> application.</li>
</ol>

<hr>
<h2>Get Involved</h2>
<p>Anyone, regardless of experience or background, is welcome to join. Open an issue to report bugs or suggest themes, or submit a pull request to contribute directly.</p>
<p><strong><a href="https://github.com/SwordPuffin/Rewaita">See the code -></a></strong></p></body>
<p><strong><a href="https://github.com/SwordPuffin/Rewaita/issues">Create an issue -></a></strong></p></body>
<p><strong><a href="https://github.com/SwordPuffin/Rewaita/pulls">Contribute -></a></strong></p></body></html>