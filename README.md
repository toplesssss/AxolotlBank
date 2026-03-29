<div align="center">
  <img src="https://i.imgur.com/axolotl-banner.png" alt="AxolotlBank Banner">
  <h1>AxolotlBank</h1>
  <p><strong>Complete Banking System for Minecraft</strong><br>
  Realistic, secure, and flexible banking for your server</p>
  
  [![SpigotMC](https://img.shields.io/badge/SpigotMC-1.16--1.20-orange)](https://www.spigotmc.org/)
  [![Java](https://img.shields.io/badge/Java-17-blue)](https://adoptium.net/)
  [![License](https://img.shields.io/badge/License-MIT-green)](LICENSE)
  [![Version](https://img.shields.io/badge/version-2.0.0-brightgreen)](https://github.com/yourname/AxolotlBank)
</div>

---

## 📖 Description

**AxolotlBank** is a powerful banking plugin that brings a full-featured financial system to your Minecraft server.  
Whether you run a small survival server or a large network, AxolotlBank provides virtual accounts, item-based or virtual currencies, cross-server database sync, and granular security.

---

## ✨ Core Features

- 💳 **Banking Operations** – Unique 5-digit account numbers, deposit/withdraw, player-to-player and account-number transfers, transaction logs.
- 🗄️ **Database Support** – MySQL (cross-server sync), SQLite (lightweight), H2 (high performance).
- 🌐 **Multi-Language** – YAML-based localization. English & Russian included – easily add any language.
- ⚙️ **Full Customization** – Currency items (Diamond Ore, Emerald, etc.), bank zones, virtual mode (no items required), hex color support.
- 🔒 **Security** – Permission-based access, bank zone restrictions, audit logs, anti-duplication protection.

---

## 📋 Commands & Permissions

### Commands

| Command | Permission | Description |
|---------|------------|-------------|
| `/bank account` | `axolotlbank.account` | View your balance |
| `/bank open <player>` | `axolotlbank.open` | Create an account for a player |
| `/bank deposit <player> <amount>` | `axolotlbank.deposit` | Deposit currency into an account |
| `/bank withdraw <player> <amount>` | `axolotlbank.withdraw` | Withdraw currency from an account |
| `/bank transfer <player> <amount>` | `axolotlbank.transfer` | Transfer to another player |
| `/bank transferto <account> <amount>` | `axolotlbank.transfer` | Transfer by account number |
| `/bank reload` | `axolotlbank.reload` | Reload config & language files |

### Permissions

```yaml
axolotlbank.account: true
axolotlbank.open: true
axolotlbank.deposit: true
axolotlbank.withdraw: true
axolotlbank.transfer: true
axolotlbank.reload: true
axolotlbank.bypasszone: true
axolotlbank.admin: true
