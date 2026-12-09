# SwordFFA Kit — Minecraft Skript Plugin

SwordFFA Kit is a lightweight Minecraft Skript script that automatically equips players with a Diamond Sword Kit whenever they join a world named `sword_FFA`. Upon joining, the player receives a diamond sword and full diamond armor (helmet, chestplate, leggings and boots), while any leftover kit items are removed first to prevent duplicates. A friendly chat message confirms that the kit has been given, making it ideal for free-for-all sword fight minigame worlds.

## Install

1. Make sure your server runs Minecraft with a plugin that supports Skript scripts (for example the Skript plugin or Skript forks such as SkBee-compatible setups).
2. Install and enable Skript on your server.
3. Copy the file `sword_ffa_kit.sk` into your server's `plugins/Skript/scripts` folder.
4. Restart the server, or run `/sk reload sword_ffa_kit` to load the script without a restart.

## Use

1. Ensure the world used for your sword fights is named exactly `sword_FFA` (case-sensitive).
2. Have players join that world in survival mode.
3. On join, the script automatically:
   - removes any previous diamond sword and diamond armor pieces from the player's inventory to avoid duplicates,
   - gives the player 1 diamond sword,
   - equips the player with a diamond helmet, diamond chestplate, diamond leggings and diamond boots,
   - sends the message "You received the Diamond Sword Kit!".
4. No commands are required by players; the kit is granted automatically every time they join the world.
5. To customize, open `sword_ffa_kit.sk` and change the world name, the items given, or the chat message, then reload the script with `/sk reload sword_ffa_kit`.

---

More Minecraft plugin projects by EnderDevelopment: https://github.com/EnderDevelopment

Project page: https://dash.enderdevelopment.com/community/12fa6746-cfd0-484e-896b-f0f5334fa25f?utm_source=github&utm_medium=readme&utm_campaign=auto_publish&utm_content=12fa6746-cfd0-484e-896b-f0f5334fa25f
