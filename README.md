GrimVPS

A powerful Discord-based VPS provisioning and management bot.

GrimVPS is an automated VPS management bot designed to simplify server deployment and resource management directly through Discord.

Supporting both KVM and LXC virtualization, GrimVPS aims to make VPS provisioning easier, faster, and more accessible.

Features

- KVM Virtualization – Create and manage virtual machines using KVM/QEMU.
- LXC Virtualization – Lightweight container-based VPS provisioning.
- Discord Integration – Manage VPS operations directly through Discord.
- Automated Provisioning – Simplified VPS creation workflow.
- Resource Management – Configure CPU, RAM, and storage allocations.
- Multiple Operating Systems – Support for available Linux distributions.
- SSH Access – Connect to provisioned VPS instances.
- User Management – Manage users and their VPS resources.
- Automated Operations – Simplify common VPS management tasks.

Virtualization Support

Technology| Support
KVM/QEMU| Supported
LXC| Supported

Requirements

- Linux VPS or dedicated server
- Python 3
- Discord Bot Application
- KVM or LXC environment
- Sufficient CPU, RAM, and disk storage

Installation

Clone the repository:

git clone YOUR_REPOSITORY_URL
cd GrimVPS

Install dependencies:

pip install -r requirements.txt

Configure your environment variables:

cp .env.example .env

Edit ".env" and configure your Discord bot token and other required settings.

Start the bot:

python3 bot.py

Installation and configuration requirements may vary depending on your deployment environment.

Security

- Never publish your Discord bot token.
- Never commit private credentials.
- Use appropriate permissions for VPS provisioning.
- Keep your host system and dependencies updated.

Project Goals

GrimVPS aims to provide an accessible and automated VPS provisioning experience through Discord while supporting both traditional virtualization and lightweight container technologies.

Author

Developed by Adrian Zain Arabi

License

See the "LICENSE" (LICENSE) file for licensing information.
