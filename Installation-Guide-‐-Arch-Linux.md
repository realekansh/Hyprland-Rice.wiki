<h1>Arch Linux – Full Installation</h1>

<p>
This page provides full installation steps for Arch Linux and Arch-based distributions
(Manjaro, EndeavourOS, etc.).
</p>

<p>
If you are new to Hyprland Rice, it is recommended to read the main
<strong>Installation</strong> page first.
</p>

<hr>

<h2>Requirements</h2>

<ul>
  <li>Arch Linux or an Arch-based distribution</li>
  <li><code>pacman</code> working and up to date</li>
  <li><code>base-devel</code> installed</li>
  <li>A working internet connection</li>
</ul>

<p>
Optional but recommended:
</p>

<ul>
  <li>An AUR helper (paru or yay)</li>
</ul>

<hr>

<h2>Recommended method (installer)</h2>

<p>
The easiest way to install Hyprland-Rice on Arch Linux is using the interactive installer.
</p>

<pre>
git clone https://github.com/realekansh/Hyprland-Rice.git
cd Hyprland-Rice
chmod +x install.sh
./install.sh
</pre>

<p>
During installation, you will be asked:
</p>

<ul>
  <li>Which packages to install</li>
  <li>Whether to install optional components</li>
  <li>Whether to back up and copy configuration files</li>
</ul>

<p>
Already-installed packages will be skipped safely.
</p>

<hr>

<h2>AUR support</h2>

<p>
On Arch-based systems, some packages may be installed from the AUR.
</p>

<p>
The installer can optionally install an AUR helper (<code>paru</code> or <code>yay</code>)
if none is detected.
</p>

<p>
You will always be asked for confirmation before any AUR-related action.
</p>

<hr>

<h2>Manual installation (advanced)</h2>

<p>
If you prefer full manual control, you can install packages and copy configuration
files yourself.
</p>

<p>
In this case:
</p>

<ul>
  <li>Refer to the package lists in the <code>packages/</code> directory</li>
  <li>Copy configuration files from <code>config/</code> to <code>~/.config</code></li>
  <li>Ensure required services (pipewire, seatd, etc.) are enabled</li>
</ul>

<p>
This method is recommended only for experienced users.
</p>

<hr>

<h2>After installation</h2>

<ul>
  <li>Log out of your current session</li>
  <li>Select <strong>Hyprland</strong> from your display manager</li>
  <li>Log in and verify your setup</li>
</ul>

<p>
If something goes wrong, check the log file and refer to the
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
