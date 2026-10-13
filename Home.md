<html><head></head><body><h1>User Guide</h1>
<blockquote>
<p>⚠️ <strong>Rewaita only styles GTK-3/4 applications; other UI toolkits will not be affected.</strong></p>
</blockquote>
<h2>Table of Contents</h2>
<ul>
<li><a href="#getting-started">Getting Started</a></li>
<li><a href="#flatpak-overrides">Flatpak Overrides</a></li>
<li><a href="https://github.com/SwordPuffin/Rewaita/wiki/firefox">Firefox</a></li>
<li><a href="https://github.com/SwordPuffin/Rewaita/wiki/GNOME">GNOME</a>
<ul>
<li><a href="https://github.com/SwordPuffin/Rewaita/wiki/GNOME#apply-the-shell-theme">Apply the Shell Theme</a></li>
<li><a href="https://github.com/SwordPuffin/Rewaita/wiki/GNOME#apply-the-gdm-theme">Apply the GDM Theme</a></li>
<li><a href="https://github.com/SwordPuffin/Rewaita/wiki/GNOME#useful-extensions">Useful Extensions</a></li>
</ul>
<li><a href="https://github.com/SwordPuffin/Rewaita/wiki/Cinnamon">Cinnamon</a>
<li><a href="https://github.com/SwordPuffin/Rewaita/wiki/Adw%E2%80%90GTK3">adw-gtk3</a>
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
<h2>Get Involved</h2>
<p>Anyone, regardless of experience or background, is welcome to join. Open an issue to report bugs or suggest themes, or submit a pull request to contribute directly.</p>
<p><strong><a href="https://github.com/SwordPuffin/Rewaita">See the code -></a></strong></p></body>
<p><strong><a href="https://github.com/SwordPuffin/Rewaita/issues">Create an issue -></a></strong></p></body>
<p><strong><a href="https://github.com/SwordPuffin/Rewaita/pulls">Contribute -></a></strong></p></body></html>