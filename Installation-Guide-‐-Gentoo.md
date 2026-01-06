<h1>Gentoo – Manual Installation Guide</h1>

<p>
This page describes a <strong>manual</strong> way to use Hyprland Rice on Gentoo systems.
</p>

<p>
Gentoo users are expected to manage their own packages, USE flags, and services.
This guide focuses on safely reusing configuration files and assets from this repository
without triggering unnecessary system rebuilds.
</p>

<hr>

<h2>Important notes</h2>

<ul>
  <li>This project does <strong>not</strong> provide an automated installer for Gentoo</li>
  <li>No system-wide commands are required</li>
  <li>No assumptions are made about your USE flags or kernel</li>
</ul>

<p>
If Hyprland already works on your system, this guide will not change that.
</p>

<hr>

<h2>Prerequisites</h2>

<p>
Before using Hyprland Rice on Gentoo, ensure that:
</p>

<ul>
  <li>Hyprland is already installed and launches correctly</li>
  <li>Wayland works on your system</li>
  <li>Required services (PipeWire, seat management, portals) are already configured</li>
</ul>

<p>
If Hyprland does not launch, fix that first before proceeding.
</p>

<hr>

<h2>Using Hyprland-Rice configuration files</h2>

<p>
Hyprland-Rice provides pre-made configuration files that can be reused on Gentoo.
</p>

<p>
Recommended workflow:
</p>

<ul>
  <li>Clone the repository</li>
  <li>Review files inside <code>config/hypr</code></li>
  <li>Copy the configuration directory manually</li>
</ul>

<pre>
mkdir -p ~/.config
cp -r config/hypr ~/.config/
</pre>

<p>
Do not overwrite existing configs unless you know what you are replacing.
Backing up manually is recommended.
</p>

<hr>

<h2>Optional configs</h2>

<p>
If you already use compatible tools, you may also copy:
</p>

<ul>
  <li>Waybar configuration (<code>config/waybar</code>)</li>
  <li>Terminal configuration (<code>config/kitty</code>)</li>
  <li>Notification daemon configuration (<code>config/mako</code>)</li>
</ul>

<p>
Only copy configurations for tools you already have installed.
</p>

<hr>

<h2>Wallpapers and assets</h2>

<p>
Wallpapers can be safely reused without affecting your system.
</p>

<p>
You may:
</p>

<ul>
  <li>Copy wallpapers from <code>assets/wallpapers</code></li>
  <li>Reference them in your Hyprland configuration</li>
  <li>Manage them however your setup prefers</li>
</ul>

<hr>

<h2>What this guide intentionally avoids</h2>

<ul>
  <li>No package installation commands</li>
  <li>No USE flag recommendations</li>
  <li>No kernel or driver assumptions</li>
  <li>No system-wide configuration changes</li>
</ul>

<p>
This is intentional to avoid unnecessary rebuilds or conflicts.
</p>

<hr>

<h2>Troubleshooting</h2>

<p>
If something does not work after applying configs:
</p>

<ul>
  <li>Start Hyprland from a TTY and read error output</li>
  <li>Comment out sections in <code>hyprland.conf</code> gradually</li>
  <li>Verify paths inside the configuration match your system</li>
</ul>

<p>
Gentoo users are encouraged to adapt configs incrementally.
</p>

<hr>

<h2>Navigation</h2>

<ul>
  <li><a href="../Installation">Back to Installation</a></li>
  <li><a href="../Supported-Distributions">Supported Distributions</a></li>
  <li><a href="../Packages">Packages</a></li>
  <li><a href="../Support">Support</a></li>
</ul>
