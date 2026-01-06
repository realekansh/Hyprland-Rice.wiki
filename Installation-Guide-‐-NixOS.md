<h1>NixOS – Installation Guide</h1>

<p>
This page explains how to use Hyprland Rice on <strong>NixOS</strong>.
</p>

<p>
NixOS is fundamentally different from other Linux distributions.
Because of its declarative system design, the interactive installer
(<code>install.sh</code>) is <strong>not supported</strong> on NixOS.
</p>

<hr>

<h2>Important notice</h2>

<p>
<strong>Do not run <code>install.sh</code> on NixOS.</strong>
</p>

<p>
The installer is designed for imperative package managers
(pacman, dnf, zypper) and may cause conflicts or unexpected behavior
on NixOS.
</p>

<p>
Hyprland-Rice can still be used on NixOS, but setup must be done
manually and declaratively.
</p>

<hr>

<h2>Requirements</h2>

<ul>
  <li>A working NixOS system</li>
  <li>Basic understanding of <code>configuration.nix</code> or flakes</li>
  <li>Hyprland enabled through NixOS modules</li>
</ul>

<p>
This guide assumes you already know how to rebuild your system safely
using <code>nixos-rebuild</code>.
</p>

<hr>

<h2>Installing Hyprland (declarative)</h2>

<p>
Hyprland should be installed using the official NixOS modules.
</p>

<p>
Example (non-flake setup):
</p>

<pre>
programs.hyprland.enable = true;
</pre>

<p>
You may also need related services depending on your setup, such as
PipeWire, portals, and seat management.
</p>

<p>
Refer to the official NixOS and Hyprland documentation for the
most up-to-date module options.
</p>

<hr>

<h2>Using Hyprland-Rice configuration files</h2>

<p>
Hyprland-Rice provides configuration files that can be reused on NixOS.
However, they should be copied <strong>manually</strong>.
</p>

<p>
Recommended approach:
</p>

<ul>
  <li>Clone the repository</li>
  <li>Review configuration files inside <code>config/</code></li>
  <li>Copy only what you understand into <code>~/.config</code></li>
</ul>

<p>
Do not blindly overwrite existing configuration files.
NixOS users are encouraged to adapt configs gradually.
</p>

<hr>

<h2>Wallpapers and assets</h2>

<p>
Wallpapers provided in this repository can be used safely on NixOS.
</p>

<p>
You may:
</p>

<ul>
  <li>Copy wallpapers from <code>assets/wallpapers</code></li>
  <li>Reference them from your Hyprland configuration</li>
  <li>Manage them declaratively or imperatively as you prefer</li>
</ul>

<hr>

<h2>Optional tools and utilities</h2>

<p>
Tools such as status bars, launchers, and notification daemons
must be installed through NixOS packages.
</p>

<p>
Examples include:
</p>

<ul>
  <li>Waybar</li>
  <li>Notification daemons (e.g., mako)</li>
  <li>Launchers (rofi, alternatives)</li>
</ul>

<p>
Refer to NixOS package definitions and modules for correct usage.
</p>

<hr>

<h2>Troubleshooting</h2>

<p>
If something does not work as expected:
</p>

<ul>
  <li>Check your system rebuild logs</li>
  <li>Verify Hyprland is launching correctly</li>
  <li>Ensure required services are enabled declaratively</li>
</ul>

<p>
Avoid mixing imperative system changes with declarative configuration.
</p>

<hr>

<h2>Navigation</h2>

<ul>
  <li><a href="../Installation">Back to Installation</a></li>
  <li><a href="../Supported-Distributions">Supported Distributions</a></li>
  <li><a href="../Packages">Packages</a></li>
  <li><a href="../Logs,-Errors,-and-Bugs">Logs, Errors, and Bugs</a></li>
  <li><a href="../Support">Support</a></li>
</ul>
