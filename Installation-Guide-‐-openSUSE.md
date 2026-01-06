<h1>openSUSE Tumbleweed – Full Installation</h1>

<p>
This page provides installation steps for <strong>openSUSE Tumbleweed</strong>.
</p>

<p>
Tumbleweed is a rolling-release distribution with strong Wayland support,
making it suitable for Hyprland when configured correctly.
</p>

<hr>

<h2>Requirements</h2>

<ul>
  <li>openSUSE Tumbleweed (updated system)</li>
  <li><code>zypper</code> working correctly</li>
  <li>A working internet connection</li>
  <li>Wayland-capable graphics setup</li>
</ul>

<p>
It is recommended to fully update your system before proceeding.
</p>

<hr>

<h2>Recommended method (installer)</h2>

<p>
Hyprland-Rice supports openSUSE Tumbleweed through the interactive installer.
</p>

<pre>
git clone https://github.com/realekansh/Hyprland-Rice.git
cd Hyprland-Rice
chmod +x install.sh
./install.sh
</pre>

<p>
The installer will detect openSUSE and use <code>zypper</code> for package installation.
</p>

<p>
You will be asked to confirm all package and configuration changes.
</p>

<hr>

<h2>Wayland and session notes</h2>

<p>
Hyprland requires a Wayland session.
</p>

<p>
If you are using a display manager:
</p>

<ul>
  <li>Ensure Wayland sessions are enabled</li>
  <li>Select <strong>Hyprland</strong> from the session list after installation</li>
</ul>

<p>
If Hyprland does not appear in your session list, log in from a TTY
and start it manually to verify installation.
</p>

<hr>

<h2>Manual installation (advanced)</h2>

<p>
Advanced users may choose to install packages and apply configuration files manually.
</p>

<p>
In this case:
</p>

<ul>
  <li>Install required packages using <code>zypper</code></li>
  <li>Refer to distro-specific package lists in <code>packages/</code></li>
  <li>Copy configuration files from <code>config/</code> to <code>~/.config</code></li>
</ul>

<p>
Manual installation is recommended only if you want full control.
</p>

<hr>

<h2>After installation</h2>

<ul>
  <li>Log out of your current session</li>
  <li>Select <strong>Hyprland</strong> as your session</li>
  <li>Log in and verify functionality</li>
</ul>

<p>
If issues occur, check the installer log file and refer to the
Logs, Errors, and Bugs page.
</p>

<hr>

<h2>Known notes for Tumbleweed</h2>

<ul>
  <li>Rolling updates may occasionally introduce breakage</li>
  <li>Keeping the system updated reduces compatibility issues</li>
  <li>Wayland regressions are usually resolved quickly upstream</li>
</ul>

<hr>

<h2>Navigation</h2>

<ul>
  <li><a href="../Installation">Back to Installation</a></li>
  <li><a href="../Supported-Distributions">Supported Distributions</a></li>
  <li><a href="../Packages">Packages</a></li>
  <li><a href="../Logs,-Errors,-and-Bugs">Logs, Errors, and Bugs</a></li>
  <li><a href="../Support">Support</a></li>
</ul>
