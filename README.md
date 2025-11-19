# 🎮 GameBot v1 - First Release

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
[![Node.js](https://img.shields.io/badge/Node.js-16.x+-green)]()
[![YouTube](https://img.shields.io/badge/YouTube-Code%20Nexus-red)](https://www.youtube.com/@cn_nexus)
[![Discord](https://img.shields.io/badge/Discord-Join%20Server-5865F2)](https://discord.gg/mFEehCPKEW)
[![PayPal](https://img.shields.io/badge/Donate-PayPal-blue)](https://www.paypal.com/paypalme/rewebby)


- **Youtube:** [Code Nexus](https://www.youtube.com/@cn_nexus)  
- **Discord:** [Join Server](https://discord.gg/mFEehCPKEW)

GameBot is a Discord bot designed for interactive mini-games, challenges, and fun activities in your server. This is the **first official release** of GameBot.

---

## 🔹 Features

- 🎲 Multiple mini-games (brands, capitals, guessing games, and more)
- 🏆 Leaderboards for top players
- 🎯 Real-time interaction with users
- ⚡ Lightweight and easy to use
- 📦 Fully modular commands for easy expansion

---

## 🚀 Installation & Setup

1. **Go `.env` file** in the project root:

```env
DISCORD_TOKEN=your-bot-token
CLIENT_ID=your-client-id
RESPONSIBLE_ID=admin-id
LOG_CHANNEL_ID=log-channel-id

```

## 📦 Install dependencies
npm install

## ▶️ Run the bot
node index.js

---

## ⚙️ Configuration

All main settings are stored in **config.json**:

- 🔑 **Prefix** → Change command prefix (`prefix`)  
- 🌍 **Language** → Default language (`default_language`)  
- 🎮 **Game Channel** → Channel ID for games (`setup_channel`)  
- 🛡️ **Admins** → Add/remove admin IDs (`admins`)  
- 💰 **Game Currency** → Change coin name (`name_coins`)  

⚡ For further changes in games, commands, or aliases, edit the respective sections in **config.json**.

---

## 🎮 Games

Here are some of the available mini-games:

| Game         | Description                                      |
|--------------|--------------------------------------------------|
| 🔤 Letters   | Count letters in the word                        |
| ⌨️ FastType  | Type the word quickly                            |
| 🏷️ Brands    | Guess the brand from the logo                    |
| 🏛️ Capitals  | Choose the correct capital city                  |
| 😊 Emoji Quiz | General knowledge with emojis                   |
| 🎯 Zer       | Press the colored button fast                    |
| 🔀 Disassemble | Unscramble the word                            |
| 🚩 Flags     | Guess the country from the flag                  |
| 🔁 Reverse   | Type the reversed word                           |
| 🕵️ Character | Find the word with a missing letter             |
| 🎨 Color     | Choose the correct color                         |
| 👻 HoldMe    | Click the ghost before it disappears             |
| ➕ Math      | Solve math questions                             |
| 🧩 Merge     | Merge letters to form the correct word           |
| 📊 Ranking   | Arrange numbers as instructed                    |

👉 For the full list of games and settings, see **config.json** or if you need more games just join [Code Nexus](https://discord.gg/mFEehCPKEW) server discord.

---

## 📂 Commands

### 👥 Public Commands
| Command               | Description                          |
|-----------------------|--------------------------------------|
| ❓ `[PREFIX]help`     | Show information for all commands     |
| 👤 `[PREFIX]show`     | Show a specific user's coins          |
| 🏆 `[PREFIX]leaderboard` | Display the top players by coins |
| 📡 `[PREFIX]ping`     | Test bot response speed               |

---

### 🛡️ Admin Commands
| Command                   | Description                                |
|---------------------------|--------------------------------------------|
| 🔗 `[PREFIX]aliases`      | Manage command aliases                     |
| ♻️ `[PREFIX]reset_coins`  | Remove all data for all users              |
| 💰 `[PREFIX]coins`        | Change the game currency name              |
| 🌍 `[PREFIX]language`     | Change system language                     |
| 🔑 `[PREFIX]prefix`       | Change the bot's prefix                    |
| ⚙️ `[PREFIX]setup`        | Configure the game channel                 |
| ✅ `[PREFIX]enable`       | Enable or disable the game                 |
| ➕ `[PREFIX]add_coins`    | Give coins to a user                       |
| ➖ `[PREFIX]remove_coins` | Remove coins from a user                   |

---

## 📬 Contact

- 💬 **Discord:** [rewebby](https://discord.com/users/756947441592303707)  
- 📧 **Email:** [jradisstofayman@gmail.com](mailto:jradisstofayman@gmail.com)

---

## 💖 Donate & Support

You can support us financially so we can continue publishing open-source projects to improve your Discord server or develop new features.  

- 💰 **PayPal:** [Support via PayPal](https://www.paypal.com/paypalme/rewebby)  
- 💬 **Discord:** Join our [Code Nexus Server](https://discord.gg/mFEehCPKEW)  
- ▶️ **YouTube:** Watch & Subscribe at [Code Nexus](https://www.youtube.com/@cn_nexus)

## 🙏 Thank You

- Thank you for using **GameBot v1**  
- We hope you enjoy the mini-games and features
- Happy Gaming 🎮

## 📜 License & Copyright

- This project is licensed under the [MIT License](LICENSE).  
- © 2025 Code Nexus. All rights reserved.