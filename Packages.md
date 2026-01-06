<h1>Packages</h1>

<p>
This page explains how packages are handled in Hyprland Rice.
</p>

<p>
The package system is designed to be <strong>modular</strong>,
<strong>distro-aware</strong>, and <strong>non-blocking</strong>.
Nothing is assumed, and nothing is forced.
</p>

<hr>

<h2>Package structure overview</h2>

<p>
Packages are organized into simple text files inside the <code>packages/</code> directory.
Each file contains a list of package names, one per line.
</p>

<p>
The installer reads these files and installs packages based on:
</p>

<ul>
  <li>Your Linux distribution</li>
  <li>Your choices during installation</li>
  <li>Package availability on your system</li>
</ul>

<hr>

<h2>Core packages</h2>

<p>
Core packages are required for Hyprland to function properly.
</p>

<p>
These include:
</p>

<ul>
  <li>Hyprland and Wayland components</li>
  <li>Portals and session integration</li>
  <li>Input, graphics, and audio basics</li>
</ul>

<p>
Core packages are listed in:
</p>

<pre>
packages/core.txt
</pre>

<p>
These are installed automatically on supported distributions.
</p>

<hr>

<h2>Distro-specific packages</h2>

<p>
Some packages have different names or availability depending on the distribution.
</p>

<p>
To handle this, Hyprland-Rice uses distro-specific package lists:
</p>

<pre>
packages/distros/
├── arch.txt
├── fedora.txt
├── opensuse.txt
</pre>

<p>
Only the file matching your detected distribution is used.
</p>

<p>
This avoids:
</p>

<ul>
  <li>Installing incorrect package names</li>
  <li>Hardcoding distro logic into scripts</li>
  <li>Breaking the installer on unsupported systems</li>
</ul>

<hr>

<h2>Optional packages (extras)</h2>

<p>
Optional packages are grouped into categories called <strong>extras</strong>.
</p>

<p>
These include:
</p>

<ul>
  <li>Status bars</li>
  <li>Launchers</li>
  <li>Notification daemons</li>
  <li>Utilities and tools</li>
</ul>

<p>
Extras are stored in:
</p>

<pre>
packages/extras/
</pre>

<p>
Each category is optional and only installed if you agree during the installer prompts.
</p>

<hr>

<h2>Why some packages are skipped</h2>

<p>
It is normal to see messages indicating that a package was skipped.
</p>

<p>
This may happen if:
</p>

<ul>
  <li>The package is already installed</li>
  <li>The package does not exist on your distribution</li>
  <li>The package name differs between distros</li>
</ul>

<p>
Skipped packages do <strong>not</strong> mean the installation failed.
</p>

<p>
The installer is intentionally designed to continue even if a package cannot be installed.
</p>

<hr>

<h2>Why the installer does not fail on missing packages</h2>

<p>
Different distributions package Hyprland and related tools differently.
</p>

<p>
Aborting the installer because a single optional package is unavailable would:
</p>

<ul>
  <li>Break installations unnecessarily</li>
  <li>Reduce compatibility across distros</li>
  <li>Create a poor user experience</li>
</ul>

<p>
For this reason, Hyprland-Rice treats missing packages as non-fatal.
</p>

<hr>

<h2>Adding or removing packages</h2>

<p>
Advanced users can customize the package lists easily.
</p>

<p>
To do so:
</p>

<ul>
  <li>Edit the relevant file in <code>packages/</code></li>
  <li>Add or remove package names (one per line)</li>
  <li>Re-run the installer if desired</li>
</ul>

<p>
No changes to the installer script are required.
</p>

<hr>

<h2>NixOS and Gentoo users</h2>

<p>
NixOS and Gentoo do not use the package installer logic.
</p>

<p>
For these distributions:
</p>

<ul>
  <li>Package lists are provided for reference only</li>
  <li>Installation must be handled manually</li>
  <li>Configs and assets can still be reused safely</li>
</ul>

<p>
Refer to the NixOS and Gentoo installation pages for details.
</p>

<hr>

<h2>Summary</h2>

<ul>
  <li>Packages are organized, readable, and distro-aware</li>
  <li>Nothing is installed without user confirmation</li>
  <li>Skipped packages are expected and safe</li>
  <li>The installer favors flexibility over strictness</li>
</ul>

<hr>

<h2>Navigation</h2>

<ul>
  <li><a href="https://github.com/realekansh/Hyprland-Rice/wiki/">Wiki Home</a></li>
  <li><a href="https://github.com/realekansh/Hyprland-Rice/wiki/Installation-Guide">Installation</a></li>
  <li><a href="https://github.com/realekansh/Hyprland-Rice/wiki/Supported-Distributions/Supported-Distributions">Supported Distributions</a></li>
  <li><a href="https://github.com/realekansh/Hyprland-Rice/wiki/Logs,-Errors,-and-Bugs/Logs,-Errors,-and-Bugs">Logs, Errors, and Bugs</a></li>
  <li><a href="https://github.com/realekansh/Hyprland-Rice/wiki/Support/Support">Support</a></li>
</ul>
