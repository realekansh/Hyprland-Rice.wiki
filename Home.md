<h1>Hyprland Rice Wiki</h1>

<p>
Welcome to the <strong>Hyprland Rice</strong> documentation.
</p>

<p>
This Wiki contains all guides, explanations, and references related to setting up and using this repository.
The main README is intentionally kept short — everything detailed lives here.
</p>

<hr>

<h2>What is Hyprland Rice?</h2>

<p>
Hyprland Rice is a modular and interactive setup for <strong>Hyprland</strong>, designed to make installation
and configuration easier without forcing a fixed workflow.
</p>

<p>
Instead of providing a single hard-coded rice, this project focuses on:
</p>

<ul>
  <li>giving users choices,</li>
  <li>keeping things transparent,</li>
  <li>and staying flexible across different Linux distributions.</li>
</ul>

<p>
You can use this repository as:
</p>

<ul>
  <li>a starting point for a new Hyprland setup,</li>
  <li>a reusable base when reinstalling a system,</li>
  <li>or a reference for organizing your own configs.</li>
</ul>

<hr>

<h2>Project philosophy</h2>

<ul>
  <li><strong>Opt-in by default</strong><br>
  Nothing is installed without your confirmation.</li>

  <li><strong>Distro-aware</strong><br>
  Package installation and behavior vary by distribution and are handled accordingly.</li>

  <li><strong>Non-destructive</strong><br>
  Existing configuration files are backed up before new ones are applied.</li>

  <li><strong>Minimal assumptions</strong><br>
  The project does not assume a specific workflow, theme, or usage style.</li>
</ul>

<p>
Hyprland Rice is not meant to replace learning Hyprland — it’s meant to make getting started
(and restarting) smoother.
</p>

<hr>

<h2>How the installer works (high level)</h2>

<p>
The installer is an interactive script that:
</p>

<ol>
  <li>Detects your Linux distribution</li>
  <li>Installs required core components</li>
  <li>Offers optional packages (bars, launchers, utilities, etc.)</li>
  <li>Copies configuration files only if you agree</li>
  <li>Creates a log file for reference and debugging</li>
</ol>

<p>
For exact steps and prompts, see the <strong>Installation</strong> pages.
</p>

<hr>

<h2>Documentation structure</h2>

<p>
Use the links below to navigate the Wiki:
</p>

<ul>
  <li><strong>Supported Distributions</strong><br>
  Which distros are supported and how support is handled.</li>

  <li><strong>Installation</strong><br>
  Basic installation overview with links to distro-specific guides.</li>

  <li><strong>Packages</strong><br>
  Explanation of the package system (core, extras, distro-specific).</li>

  <li><strong>Logs, Errors, and Bugs</strong><br>
  Where logs are stored and how to debug common issues.</li>

  <li><strong>Support</strong><br>
  How to get help and what to include when reporting issues.</li>
</ul>

<hr>

<h2>NixOS users</h2>

<p>
NixOS requires a different setup approach due to its declarative nature.
</p>

<p>
If you are using NixOS, please read the <strong>NixOS Installation Guide</strong> before attempting
to use this repository.
</p>

<hr>

<h2>Final note</h2>

<p>
This Wiki will continue to grow as support for more distributions and workflows is added.
</p>

<p>
If something is unclear, outdated, or missing:
</p>

<ul>
  <li>Check the relevant Wiki section,</li>
  <li>Then open an issue with logs if needed.</li>
</ul>
