<div align="center">

  ## [straysheep.dev](https://straysheep.dev)

</div>

<div align="center">

  [![GitHub](https://img.shields.io/badge/-gray?style=social&logo=github)](https://github.com/straysheep-dev)
  [![GitLab](https://img.shields.io/badge/-gray?style=social&logo=gitlab)](https://gitlab.com/straysheep-dev)
  [![Discord](https://img.shields.io/badge/straysheep_dev-gray?style=social&logo=discord)](#)
  [![HackTheBox](https://img.shields.io/badge/straysheepdev-gray?style=social&logo=hackthebox&logoColor=green)](#)
  [![TryHackMe](https://img.shields.io/badge/-gray?style=social&logo=tryhackme&logoColor=red)](https://tryhackme.com/p/straysheep.dev)
  [![Ansible Galaxy](https://img.shields.io/badge/-gray?style=social&logo=ansible&logoColor=black)](https://galaxy.ansible.com/ui/standalone/namespaces/22091/)

</div>

<div align="center">

[**Resources**](https://straysheep.dev/resources/) 🔸 [**Notes**](https://straysheep.dev/notes/about/) 🔸 [**Guides & Utilities**](https://straysheep.dev/#__tabbed_1_3)

</div>

<div align="center">

*Researching and documenting.*

</div>

##

<h3><a href="https://github.com/straysheep-dev/linux-configs">linux-configs</a></h3>

<p align="left">
<img src="https://img.shields.io/badge/Ubuntu-orange?logo=ubuntu&logoColor=white" alt="Ubuntu">
<img src="https://img.shields.io/badge/Fedora-white?logo=fedora" alt="Fedora">
<img src="https://img.shields.io/badge/Debian-white?logo=debian&logoColor=red" alt="Debian">
<img src="https://img.shields.io/badge/pfSense-blue?logo=pfsense&logoColor=white" alt="pfSense">
<img src="https://img.shields.io/badge/OpenWRT-white?logo=openwrt" alt="OpenWRT">
<img src="https://img.shields.io/badge/PowerShell-white?style=flat&color=blue" alt="PowerShell">
<img src="https://img.shields.io/badge/Bash-black?logo=gnubash" alt="Bash">
<img src="https://img.shields.io/badge/MIT-red" alt="MIT">
<img src="https://img.shields.io/badge/GPL--3.0-green" alt="GPL-3.0">
<img src="https://img.shields.io/badge/BSD--3--Clause-blue" alt="BSD-3-Clause">
</p>

Utilities and configuration files for any Unix-like OS. [ansible-configs](#ansible-configs) generally uses files from here.

##

<h3><a href="https://github.com/straysheep-dev/windows-configs">windows-configs</a></h3>

<p align="left">
<img src="https://img.shields.io/badge/Windows-white?style=flat&color=blue" alt="Windows">
<img src="https://img.shields.io/badge/PowerShell-white?style=flat&color=blue" alt="PowerShell">
<img src="https://img.shields.io/badge/Sysinternals-white?style=flat&color=blue" alt="Sysinternals">
<img src="https://img.shields.io/badge/WSL-white?logo=linux&logoColor=black" alt="WSL">
<img src="https://img.shields.io/badge/MIT-red" alt="MIT">
<img src="https://img.shields.io/badge/CC_BY--SA_4.0-orange" alt="CC BY-SA 4.0">
</p>

PowerShell modules and scripts used to configure windows or automate tasks. Targets Windows-desktop-specific items such as Hyper-V, Windows Sandbox, WSL + USB, logging & monitoring, and more.

##

<h3><a href="https://github.com/straysheep-dev/ansible-configs">ansible-configs</a></h3>

<p align="left">
<img src="https://img.shields.io/badge/Ansible-white?logo=ansible&logoColor=black" alt="Ansible">
<img src="https://img.shields.io/badge/MIT-red" alt="MIT">
<img src="https://img.shields.io/badge/GPL--3.0-green" alt="GPL-3.0">
<img src="https://img.shields.io/badge/BSD--3--Clause-blue" alt="BSD-3-Clause">
</p>

A collection of ansible roles, including example playbook and inventory files, as git submodules.

Roles are built from [ansible-role-template](https://github.com/straysheep-dev/ansible-role-template). [docker-configs](https://github.com/straysheep-dev/docker-configs) define the containers used for role testing in molecule.

See [notes/ansible](https://straysheep.dev/notes/ansible/) and [notes/ansible-molecule](https://straysheep.dev/notes/ansible-molecule/).

##

<h3><a href="https://github.com/straysheep-dev/packer-configs">packer-configs</a></h3>

<p align="left">
<img src="https://img.shields.io/badge/Packer-white?logo=packer&logoColor=green" alt="Packer">
<img src="https://img.shields.io/badge/Windows-white?style=flat&color=blue" alt="Windows">
<img src="https://img.shields.io/badge/Ubuntu-orange?logo=ubuntu&logoColor=white" alt="Ubuntu">
<img src="https://img.shields.io/badge/Rocky-white?logo=rockylinux" alt="Rocky">
<img src="https://img.shields.io/badge/Debian-white?logo=debian&logoColor=red" alt="Debian">
<img src="https://img.shields.io/badge/Kali-blue?logo=kalilinux&logoColor=white" alt="Kali">
<img src="https://img.shields.io/badge/MIT-red" alt="MIT">
</p>

Packer templates ready-to-use, with resources to help you learn, modify, and build upon what's here. [ansible-configs](#ansible-configs) is a submodule of this super project.

##

<h3><a href="https://github.com/straysheep-dev/docker-configs">docker-configs</a></h3>

<p align="left">
<img src="https://img.shields.io/badge/Docker-blue?logo=docker&logoColor=white" alt="Docker">
<img src="https://img.shields.io/badge/Ubuntu-orange?logo=ubuntu&logoColor=white" alt="Ubuntu">
<img src="https://img.shields.io/badge/Rocky-white?logo=rockylinux" alt="Rocky">
<img src="https://img.shields.io/badge/Fedora-white?logo=fedora" alt="Fedora">
<img src="https://img.shields.io/badge/Debian-white?logo=debian&logoColor=red" alt="Debian">
<img src="https://img.shields.io/badge/Kali-blue?logo=kalilinux&logoColor=white" alt="Kali">
<img src="https://img.shields.io/badge/MIT-red" alt="MIT">
</p>

Systemd-enabled Docker configuration files for molecule testing. All submodules in [ansible-configs](#ansible-configs) run molecule CI workflows using these.

##

<h3><a href="https://github.com/straysheep-dev/browser-configs">browser-configs</a></h3>

<p align="left">
<img src="https://img.shields.io/badge/Chrome-white?logo=googlechrome" alt="Chrome">
<img src="https://img.shields.io/badge/Firefox-purple?logo=firefox" alt="Firefox">
<img src="https://img.shields.io/badge/Edge-blue?logo=googlechrome&logoColor=white" alt="Edge">
<img src="https://img.shields.io/badge/MIT-red" alt="MIT">
<img src="https://img.shields.io/badge/MPL--2.0-green" alt="MPL-2.0">
<img src="https://img.shields.io/badge/BSD--3--Clause-blue" alt="BSD-3-Clause">
</p>

Browser configuration files. [Documentation](https://straysheep.dev/resources/#web-browsers).

##

<h3><a href="https://github.com/straysheep-dev/agent-configs">agent-configs</a></h3>

<p align="left">
<img src="https://img.shields.io/badge/Claude-black?logo=claudecode&logoColor=D97757" alt="Claude">
<img src="https://img.shields.io/badge/Linux-white?logo=linux&logoColor=black" alt="Linux">
<img src="https://img.shields.io/badge/MIT-red" alt="MIT">
</p>

Agent configuration files to document and bootstrap workflows based on my existing codebase. Narrowly scoped agents build reusable, agent-free workflows, so they're only solving new problems.

##

<h3><a href="https://github.com/straysheep-dev/terminal-configs">terminal-configs</a></h3>

<p align="left">
<img src="https://img.shields.io/badge/Bash-black?logo=gnubash" alt="Bash">
<img src="https://img.shields.io/badge/Linux-white?logo=linux&logoColor=black" alt="Linux">
<img src="https://img.shields.io/badge/MIT-red" alt="MIT">
<img src="https://img.shields.io/badge/GPL--3.0-green" alt="GPL-3.0">
</p>

Configuration management for terminal and shell environments.

##

<h3><a href="https://github.com/straysheep-dev/tool-configs">tool-configs</a></h3>

<p align="left">
<img src="https://img.shields.io/badge/Bash-black?logo=gnubash" alt="Bash">
<img src="https://img.shields.io/badge/Titus-D4002A" alt="Titus">
<img src="https://img.shields.io/badge/YARA-394EFF" alt="YARA">
<img src="https://img.shields.io/badge/Semgrep-2BBC8A" alt="Semgrep">
<img src="https://img.shields.io/badge/MIT-red" alt="MIT">
</p>

Platform-agnostic tool configuration files. Includes Titus and YARA rules, Semgrep configuration files, and more.

##

<h3><a href="https://github.com/straysheep-dev/vagrant-configs">vagrant-configs</a></h3>

<p align="left">
<img src="https://img.shields.io/badge/Vagrant-white?logo=vagrant&logoColor=blue" alt="Vagrant">
<img src="https://img.shields.io/badge/MIT-red" alt="MIT">
</p>

How vagrant works; includes a sample Vagrantfile for Kali on Hyper-V and VirtualBox showing what provider settings you may want to use. Quirks of Hyper-V and how to resolve them are covered. Lastly, resources to be aware of for building a home lab are linked.

##

<h3><a href="https://github.com/straysheep-dev/terraform-configs">terraform-configs</a></h3>

<p align="left">
<img src="https://img.shields.io/badge/Terraform-white?logo=terraform" alt="Terraform">
<img src="https://img.shields.io/badge/MIT-red" alt="MIT">
</p>

Ready to use terraform templates, and an easy to follow guide to go from installing, to deploying resources.

##

<h3><a href="https://github.com/straysheep-dev/alert-service">alert-service</a></h3>

<p align="left">
<img src="https://img.shields.io/badge/Windows-white?style=flat&color=blue" alt="Windows">
<img src="https://img.shields.io/badge/Linux-white?logo=linux&logoColor=black" alt="Linux">
<img src="https://img.shields.io/badge/PowerShell-white?style=flat&color=blue" alt="PowerShell">
<img src="https://img.shields.io/badge/Bash-black?logo=gnubash" alt="Bash">
<img src="https://img.shields.io/badge/Python3-blue?logo=python&logoColor=gold" alt="Python3">
<img src="https://img.shields.io/badge/MIT-red" alt="MIT">
</p>

Webhook based alerting (Slack, Discord) using [cyber deception](https://github.com/strandjs/IntroLabs/blob/master/IntroClassFiles/navigation.md) to catch malicious activity early, without noise.

See [IppSec's video on this topic](https://www.youtube.com/watch?v=J9owPmgmfvo&t=1545s).
