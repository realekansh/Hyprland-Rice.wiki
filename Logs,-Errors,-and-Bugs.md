<h1>Logs, Errors, and Bugs</h1>

<p>
This page explains how logging works in Hyprland-Rice, how to interpret common
messages, and how to report issues properly.
</p>

<p>
Not every warning or error message indicates a problem.
This page will help you understand the difference.
</p>

<hr>

<h2>Log files</h2>

<p>
Hyprland-Rice creates log files during installation to help with debugging
and issue reporting.
</p>

<p>
Logs are typically stored in:
</p>

<pre>
logs/
</pre>

<p>
Each installation run generates a new log file.
Older logs are not overwritten.
</p>

<hr>

<h2>What logs contain</h2>

<p>
Log files may include:
</p>

<ul>
  <li>Detected Linux distribution</li>
  <li>Package installation attempts</li>
  <li>Skipped or unavailable packages</li>
  <li>Installer decisions and user choices</li>
</ul>

<p>
Logs do <strong>not</strong> contain personal data.
</p>

<hr>

<h2>Common messages explained</h2>

<h3>Package skipped</h3>

<p>
Messages indicating a package was skipped are normal.
</p>

<p>
This usually means:
</p>

<ul>
  <li>The package is already installed</li>
  <li>The package is not available on your distribution</li>
  <li>The package name differs between distros</li>
</ul>

<p>
Skipped packages do not indicate failure.
</p>

<hr>

<h3>Package not found</h3>

<p>
A “package not found” message means the package does not exist
in your distribution’s repositories.
</p>

<p>
This is expected behavior for optional packages and does not stop the installer.
</p>

<hr>

<h3>Permission or sudo errors</h3>

<p>
If you see permission-related errors:
</p>

<ul>
  <li>Ensure you are running the installer from a normal user account</li>
  <li>Ensure your user has sudo access</li>
</ul>

<p>
Do not run the installer as the root user.
</p>

<hr>

<h2>What counts as a bug</h2>

<p>
A bug is an issue where:
</p>

<ul>
  <li>The installer behaves incorrectly</li>
  <li>A confirmed supported distribution fails unexpectedly</li>
  <li>Configs are copied incorrectly despite confirmation</li>
</ul>

<p>
Warnings, skipped packages, or missing optional tools are not bugs.
</p>

<hr>

<h2>Before reporting an issue</h2>

<p>
Before opening an issue, please:
</p>

<ul>
  <li>Read the relevant Wiki pages</li>
  <li>Check your log file</li>
  <li>Confirm your distribution is supported</li>
</ul>

<p>
Many issues can be resolved without opening a report.
</p>

<hr>

<h2>How to report a bug</h2>

<p>
If you believe you have found a bug, include the following:
</p>

<ul>
  <li>Your Linux distribution and version</li>
  <li>The log file from the failed installation</li>
  <li>A clear description of what went wrong</li>
  <li>What you expected to happen</li>
</ul>

<p>
Attach logs as files or paste relevant sections only.
</p>

<hr>

<h2>Unsupported scenarios</h2>

<p>
Hyprland-Rice does not provide support for:
</p>

<ul>
  <li>Running the installer on unsupported distributions</li>
  <li>Manually modified installer scripts</li>
  <li>Heavily customized systems without logs</li>
</ul>

<p>
This helps keep support manageable and effective.
</p>

<hr>

<h2>Navigation</h2>

<ul>
  <li><a href="https://github.com/realekansh/Hyprland-Rice/wiki/Home">Wiki Home</a></li>
  <li><a href="https://github.com/realekansh/Hyprland-Rice/wiki/Installation-Guide/Installation">Installation</a></li>
  <li><a href="https://github.com/realekansh/Hyprland-Rice/wiki/Packages/Packages">Packages</a></li>
  <li><a href="https://github.com/realekansh/Hyprland-Rice/wiki/Supported-Distributions/Supported-Distributions">Supported Distributions</a></li>
  <li><a href="https://github.com/realekansh/Hyprland-Rice/wiki/Support/Support">Support</a></li>
</ul>
