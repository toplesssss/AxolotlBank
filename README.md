<div align="center">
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

axolotlbank.account: true
axolotlbank.open: true
axolotlbank.deposit: true
axolotlbank.withdraw: true
axolotlbank.transfer: true
axolotlbank.reload: true
axolotlbank.bypasszone: true
axolotlbank.admin: true

### ⚙️ Configuration

Example config.yml:
# Database Settings
database:
  type: "sqlite"  # mysql, sqlite, h2
  mysql:
    host: "localhost"
    port: 3306
    database: "axolotlbank"
    username: "root"
    password: ""

# Currency Settings
currency:
  material: "DIAMOND_ORE"
  require_item: true   # false = virtual currency

# Bank Zones (players can only use banks inside these regions)
zones:
  bank_zones:
    main_bank:
      world: "world"
      x1: 100
      y1: 64
      z1: 200
      x2: 120
      y2: 70
      z2: 220

language: "en.yml"

### 📥 Installation

Download the latest AxolotlBank.jar from the Releases page.

Place the JAR file into your server's plugins/ folder.

Restart your server (do not use /reload – it can cause issues).

Configure the plugin in plugins/AxolotlBank/config.yml.

(Optional) Set up bank zones to restrict banking to specific areas.

Done! Your players can now use /bank account to get started.

<div align="center"> <b>AxolotlBank</b> – Making Minecraft Economies More Realistic & Fun<br> <sub>❤️ Created by toples | Support on <a href="https://github.com/toplesssss/AxolotlBank/issues">Issue</a></sub> </div>
