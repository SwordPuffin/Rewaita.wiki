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
ArcMenu | Application menu for GNOME Shell. | [Install](https://extensions.gnome.org/extension/3628/arcmenu/)
Dash to Dock | Moves the overview dash into a persistent dock. | [Install](https://extensions.gnome.org/extension/307/dash-to-dock/)