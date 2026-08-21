# 🎙️ Muted Whisper Wiki

**MutedWhisper** is a client-side Minecraft (Fabric) mod designed for roleplay and stealth communication. It automatically intercepts your regular chat messages and redirects them as private messages (`/msg`) only to players nearby.

---

## ⚙️ Requirements & Installation
To run Muted Whisper smoothly, ensure you have the following installed for **Minecraft 1.21.1**:
* **Fabric Loader** (>= 0.16.0)
* **Fabric API**
* **Cloth Config** (Required for the in-game configuration menu)
* **Mod Menu** (To access settings from the mods list)

---

## 🛠️ Configuration & Settings
Starting from version 2.1, Muted Whisper fully integrates with **Mod Menu** and **Cloth Config**. 
You can easily customize your experience directly in-game by clicking the settings button next to the mod in Mod Menu:
* **Command for PM:** Change the underlying private message command (`msg`, `tell`, `w`) to match your server's plugins.
* **Chat Prefix:** Customize the prefix displayed before system messages.
* **Accent Color:** Set a custom Minecraft color code (e.g., `§6` for gold, `§b` for aqua) to style your prefixes and notifications.
* **Notifications:** Toggle confirmation messages in chat when whispers are successfully sent.

---

## 📋 Commands Reference (`/wl`)
All mod features are controlled via client-side commands starting with `/wl`:

| Command | Description |
| :--- | :--- |
| `/wl on` | Enable whisper mode (intercept chat). |
| `/wl off` | Disable whisper mode. |
| `/wl notification <on\|off>` | Turn whisper confirmation messages on or off. |
| `/wl wnear` | Show a list of players currently within your whisper range. |
| `/wl group <message>` | Send a message to all nearby players instantly. |
| `/wl group1 <player> <message>` | Send a whisper to a specific nearby player (supports Tab-completion). |
| `/wl cmd <msg\|tell\|w>` | Change the private message command. |
| `/wl bloc add <name>` | Add a player to your blacklist. |
| `/wl bloc remove <name>` | Remove a player from your blacklist. |
| `/wl bloc list` | View your current blacklist. |
| `/wl help` | Display full in-game help and useful links. |

---

## 🌐 Links & Support
* **Download:** [Modrinth Page](https://modrinth.com/mod/mutedwhisper)
* **Source Code & Issues:** [GitHub Repository](https://github.com/BestDay333/muted-whisper-mod)