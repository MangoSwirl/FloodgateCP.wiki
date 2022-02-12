## Spigot
Download the plugin [here](https://github.com/MangoSwirl/FloodgateCP/releases/latest) and put it into your plugins folder. Restart the server when you are done.
## BungeeCord or Velocity

### On ALL backend servers:
- Install [Floodgate](https://github.com/GeyserMC/Floodgate/)
- Use the same `key.pem` file as the proxy (same between backend servers, too!)
- Set `bungeecord` to `true` in your `spigot.yml`

### On on the proxy:
- Install [Floodgate](https://github.com/GeyserMC/Floodgate/)
- Install [Geyser](https://geysermc.org/)
- Enable `ip_forward` in your BungeeCord `config.yml` if using BungeeCord
- In the Floodgate config: set `send-floodgate-data` to `true`

### On all servers with [CommandPanels](https://www.spigotmc.org/resources/command-panels-custom-guis.67788/):
- [Install FloodgateCP](https://github.com/MangoSwirl/FloodgateCP/releases/latest)
---
Restart all servers when you are done.