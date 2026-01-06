<h1>Fedora – Full Installation</h1>

<p>
This page provides full installation steps for Fedora and Red Hat-based distributions.
</p>

<p>
If you are new to Hyprland Rice, it is recommended to read the main
<strong>Installation</strong> page first.
</p>

<hr>

<h2>Requirements</h2>

<ul>
  <li>Fedora Linux (Workstation or minimal install)</li>
  <li><code>dnf</code> working and up to date</li>
  <li>A working internet connection</li>
  <li>Wayland session support (default on Fedora)</li>
</ul>

<p>
Optional but recommended:
</p>

<ul>
  <li>RPM Fusion repositories enabled</li>
</ul>

<hr>

<h2>Recommended method (installer)</h2>

<p>
The easiest way to install Hyprland-Rice on Fedora is using the interactive installer.
</p>

<pre>
git clone https://github.com/realekansh/Hyprland-Rice.git
cd Hyprland-Rice
chmod +x install.sh
./install.sh
</pre>

<p>
The installer will automatically detect Fedora and use the appropriate package manager.
</p>

<p>
During installation, you will be asked:
</p>

<ul>
  <li>Which core and optional packages to install</li>
  <li>Whether to install desktop utilities (bar, launcher, notifications, etc.)</li>
  <li>Whether to back up and copy configuration files</li>
</ul>

<hr>

<h2>Wayland and system notes</h2>

<p>
Fedora ships with strong Wayland support by default.
Hyprland works best when running in a Wayland session.
</p>

<p>
If you are using a display manager:
</p>

<ul>
  <li>Make sure Wayland is enabled</li>
  <li>Select <strong>Hyprland</strong> from the session list after installation</li>
</ul>

<hr>

<h2>Manual installation (advanced)</h2>

<p>
Advanced users may choose to install packages and apply configuration files manually.
</p>

<p>
In this case:
</p>

<ul>
  <li>Refer to the Fedora-specific package lists in the <code>packages/</code> directory</li>
  <li>Install required packages using <code>dnf</code></li>
  <li>Copy configuration files from <code>config/</code> to <code>~/.config</code></li>
</ul>

<p>
Manual installation is recommended only if you want full control over each component.
</p>

<hr>

<h2>After installation</h2>

<ul>
  <li>Log out of your current session</li>
  <li>Select <strong>Hyprland</strong> from your display manager</li>
  <li>Log in and verify the setup</li>
</ul>

<p>
If something does not work as expected, check the installer log file and refer to the
Logs, Errors, and Bugs page.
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
