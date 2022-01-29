## Default `config.yml`
When you first install FloodgateCP, it comes with an example panel and some descriptions of what each setting does:
```yaml
# Use to change phrasing or language of messages that will be sent by the plugin. Support for color codes with §.
lang:
  panel-not-available: '§cThis panel is not supported on Bedrock Edition.'
  no-permission: '§cYou are not allowed to do this.'
  prefix: '§2[§bFGCP§2] §r'
  config-reloaded: 'Reloaded the config.'

# List of panels that show up on bedrock edition. You can use any PlaceholderAPI placeholders here, or use %cp-player-name% for the player's username.
panels:
  # Panel title. This is where you put the name of the commandpanel that this will override on bedrock. This will not be shown to players.
  example:
    # Panel type. Currently, the only type available is simple.
    type: simple
    # User-visible title. Support for color codes with §.
    title: Example Panel
    # User-visible subtitle/body. Can be made multiline by adding '%n'. Support for color codes with §.
    content: This panel shows up on bedrock edition.
    # A list of buttons that will appear on the panel.
    buttons:
      # Button title. It is recommended to use integers with increasing value starting at 1, but you can use anything as long as no two button titles are the same per panel.
      # The buttons will be arranged on the panel by the order they are listed here, not by the number as their title.
      '1':
        # The visible text on a button. Can be made multiline by adding '%n', but it is recommended to only use two lines at most. Support for color codes with §.
        content: 'Click me to say hi!'
        # A list of commands that will be executed in this order when the button is pressed. Commands with no prefix will be executed as the player.
        # Begin a command with 'console= ' for it to be executed as the console, or 'msg= ' for it to be a message sent to the player, not a command. 'msg= ' supports color codes with §.
        commands:
          - 'say hi'
        # Icon that will be shown to the left of a button. Optional.
        icon:
          # Type of icon. Use PATH for a texture in the Bedrock Edition game files, and URL for a png online.
          type: PATH
          # Path to the texture in the game files, or a url to a png, depending on the type above.
          texture: 'textures/items/sign.png'
      '2':
        content: '/kill yourself'
        commands:
          - 'console= kill %cp-player-name%'
          - 'msg= §bYou killed yourself.'
        icon:
          type: URL
          texture: 'https://media-minecraftforum.cursecdn.com/attachments/170/896/635865881340253467.png'
```
Refer to this example panel for information on each setting.

## Bedrock Counterparts
Although in the config and in the plugin they are called panels, they are often better to think about as Bedrock Edition counterparts of panels. When a CommandPanel is opened for a Bedrock player, the panel's Bedrock counterpart, defined in this file, is opened instead. If there is no Bedrock counterpart defined in this file, no panel will open, and the `panel-not-available` message will be sent, by default "This panel is not supported on Bedrock Edition."

There is no way to create an entire panel from scratch in FloodgateCP, just versions of already existing CommandPanels that are used for Bedrock players.

## Creating a Counterpart
To define a Bedrock Edition counterpart, add a new entry under `panels` with the same name as the CommandPanel. (`/cp [what you would put here]`). Eg. If you used the command `/cp foo` to open your panel on Java, you should put `foo:` as the name for your entry. Under that new entry, put the following:
- `type`: The type of panel. Can currently only be set to `simple`, but more types may be added in the future. Eg. `type: simple`
- `title`: The title of the panel, shown to the player at the top. Supports [color codes](https://www.digminecraft.com/lists/color_list_pc.php) with `§`. Eg. `title: §bMy Awesome Panel`
- `content`: Text showed below the title but above the buttons. Supports [color codes](https://www.digminecraft.com/lists/color_list_pc.php) with `§` and newline with `%r`. Eg. `content: The coolest panel you've ever seen. §eThis is yellow§r %n and this is on another line.`

Before we get into buttons, let's review what we have so far:
```yaml
foo:
  type: simple
  title: §bMy Awesome Panel
  content: The coolest panel you've ever seen. §eThis is yellow§r %n and this is on another line.
```

## Buttons
Buttons are a bit harder to learn just from explanations, so it helps to look at an example.

(This would be in the same place as `type`, `title`, and `content`)
```yaml
buttons:
  '1':
    content: 'Click me to say hi!'
    commands:
      - 'say hi'
    icon:
      type: PATH
      texture: 'textures/items/sign.png'
  '2':
    content: '/kill yourself'
    commands:
      - 'console= kill %cp-player-name%'
      - 'msg= §bYou killed yourself.'
    icon:
      type: URL
      texture: 'https://media-minecraftforum.cursecdn.com/attachments/170/896/635865881340253467.png'
  '3':
    content: "Close"
    commands: []
```