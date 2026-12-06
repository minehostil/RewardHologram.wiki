
# RewardHologram 🎁

RewardHologram is a Spigot/Paper plugin for Minecraft 1.21.x. It makes floating reward holograms appear in front of players at random moments. The player clicks the hologram to claim a reward, which is a list of console commands you define.

## Start here

1. [Installation](#installation): requirements, installing and a first test.
2. [How It Works](#how-it-works): when holograms appear, how they are claimed, cooldowns.
3. [Examples](#examples): ready-to-copy hologram configurations.
4. [Configuration](#configuration): every option with its default value.
5. [Commands and Permissions](#commands-and-permissions)
6. [Troubleshooting](#troubleshooting): common problems and answers.

## At a glance

- Two renderers: classic armor stands or modern Display entities (scale, glow, billboard, animations).
- Each hologram belongs to one player, and only that player can claim it.
- Chance, interval and despawn time are configured per hologram.
- Rewards are console commands with individual chances.
- Cooldowns are saved and survive server restarts.
- No other plugins are required.

---

## Installation

### Requirements

- Spigot or Paper 1.21.11 or newer
- Java 21
- No other plugins are required. Some reward commands may need other plugins (see [How It Works](#reward-commands)).

### Install

1. Download `RewardHologram-1.0.0.jar` and place it in your server's `plugins/` folder.
2. Start the server. The plugin creates `plugins/RewardHologram/config.yml`.
3. Stop the server or keep it running, then edit `config.yml` (see [Configuration](#configuration)).
4. Apply changes with `/rh reload`.

### Build from source

```bash
git clone https://github.com/yourusername/RewardHologram
cd RewardHologram
mvn clean package
# Output: target/RewardHologram-1.0.0.jar
```

### First test

The default config includes two example holograms, `daily_reward` and `bonus_reward`.

1. Join the server with an operator account.
2. Run `/rh spawn daily_reward <your name>`.
3. A hologram appears in front of you. Look at it and click it with the right mouse button.
4. The default reward commands run, and the hologram disappears.

The default rewards use the commands `give`, `effect give`, `eco give` and `broadcast`. `eco give` and `broadcast` need a plugin that provides them, such as EssentialsX. If you do not have one, replace those commands in `config.yml`.

### Generated files

```
plugins/RewardHologram/
├── config.yml       # Hologram configuration
└── cooldowns.yml    # Per-player cooldowns (created automatically)
```

---

## How It Works

### When a hologram appears

Every second the plugin checks each online player against each hologram defined in `config.yml`. A hologram appears only if all of these are true:

1. The player has no active hologram with the same ID.
2. At least `interval` seconds have passed since that hologram last appeared for the player.
3. A random roll passes `chance` (a value from 0 to 100).

The roll happens every second. Once the interval has passed, `chance` is therefore a per-second probability:

| `chance` | Typical result after the interval ends |
|---|---|
| `100.0` | Appears on the next check, within one second |
| `30.0` | Appears within a few seconds |
| `1.0` | Appears after roughly a minute and a half on average |
| `0.1` | Appears after roughly 17 minutes on average |

Use a low value if holograms should appear at unpredictable moments.

When a hologram appears naturally, it replaces any other hologram the player currently has active. A player sees one at a time. The appear message, title, sound and particles then play.

### Lifetime

- The hologram stays for `despawn-after` seconds. If it is not claimed in time, it disappears with the despawn effects.
- The interval counts from the moment the hologram appears, not from when it is claimed. Waiting to claim does not delay the next one.
- Intervals are saved in `cooldowns.yml`, so restarting the server does not reset them.
- A player who joins for the first time must wait one full interval before their first hologram.

### Ownership

Each hologram belongs to the player it appeared for, and only that player can claim it. Other nearby players can see it but cannot claim, damage or take items from it.

A hologram is removed when its owner quits or changes world.

### Claiming

The player looks at the hologram and clicks it. The `click-type` option decides which button works: `RIGHT`, `LEFT` or `BOTH`.

When a claim succeeds:

1. The rewards are processed.
2. The claim message and claim sound play.
3. The hologram despawns. While the despawn animation plays, it cannot be claimed again.

`settings.click-cooldown-ms` limits how fast a player can click, which prevents spam.

### Reward commands

Rewards are commands run by the server console.

- Write commands without the leading slash.
- `%player%` is replaced with the name of the player who claimed.
- Any command works, including commands from other plugins.

```yaml
rewards:
  pick: -1
  list:
    - command: "give %player% diamond 3"
      chance: 100.0
    - command: "eco give %player% 500"
      chance: 25.0
```

How rewards are chosen:

- `pick: -1`: every reward in the list rolls its own `chance`, independently. A player can receive all of them, some of them or none.
- `pick: N`: the plugin picks N random rewards from the list, then each picked reward rolls its own `chance`.
- A reward without `chance` has `100.0`.

For exactly one random prize, use `pick: 1` and give every reward `chance: 100.0`.

### Reloading and shutdown

- `/rh reload` re-reads `config.yml` and removes every hologram that is currently active. Cooldowns are kept.
- When the server stops, all holograms are removed.
- When the server starts, the plugin removes any leftover hologram entities from the worlds.

### Renderers

| Renderer | What it is | Best for |
|---|---|---|
| `ARMOR_STAND` | Classic armor stands with custom names | Maximum compatibility, including Bedrock players through Geyser |
| `DISPLAY` | TextDisplay and ItemDisplay entities | Scale, glow, billboard modes, text styling and animations |

`settings.renderer` sets the default. Each hologram can override it with its own `renderer` key (`DEFAULT`, `ARMOR_STAND` or `DISPLAY`).

Options marked as DISPLAY-only in [Configuration](#configuration) are ignored by armor stand holograms.

---

## Examples

Copy an example under `holograms:` in `config.yml`, change the ID and the values, then run `/rh reload`.

Test any of them without waiting: `/rh spawn <id> <player>`.

### Minimal hologram

The smallest useful hologram. Everything not written uses its default.

```yaml
holograms:
  surprise_reward:
    chance: 5.0
    interval: 1800
    despawn-after: 20
    lines:
      - "&6&lSurprise reward!"
      - "&eRight click to claim"
    rewards:
      pick: -1
      list:
        - command: "give %player% diamond 2"
          chance: 100.0
    appear-message: "&6A reward appeared in front of you!"
    claim-message: "&aYou claimed your reward!"
```

### Daily reward with title, sound and particles

Appears every 10 minutes or more, with effects.

```yaml
holograms:
  daily_reward:
    renderer: DISPLAY
    chance: 30.0
    interval: 600
    despawn-after: 20
    click-type: RIGHT
    lines:
      - "{line_scale:1.2}&#FFD700&l✦ DAILY REWARD ✦"
      - "&eClick to &aclaim"
    rewards:
      pick: -1
      list:
        - command: "give %player% diamond 3"
          chance: 100.0
        - command: "effect give %player% speed 600 1"
          chance: 50.0
    appear-message: "&6&l[Reward] &eYou have a reward available! Look in front of you."
    claim-message: "&a&l[Reward] &fYou claimed your reward!"
    title:
      enabled: true
      title: "&6&l✦ REWARD ✦"
      subtitle: "&eA reward appeared in front of you"
    sound:
      enabled: true
      name: "ENTITY_EXPERIENCE_ORB_PICKUP"
      pitch: 1.2
    claim-sound:
      enabled: true
      name: "ENTITY_PLAYER_LEVELUP"
      pitch: 1.5
    appear:
      animation: POP
      particles:
        enabled: true
        type: TOTEM_OF_UNDYING
    despawn:
      animation: POP
      particles:
        enabled: true
        type: CLOUD
```

### Rare jackpot with a spinning head

Low chance, one random prize, glow and a custom head.

```yaml
holograms:
  jackpot:
    renderer: DISPLAY
    chance: 0.5          # rolled every second after the interval
    interval: 3600
    despawn-after: 15
    click-type: BOTH
    lines:
      - "{line_scale:1.5}&#FFD700&l★ JACKPOT ★"
      - "&eClick before it disappears!"
    rewards:
      pick: 1            # exactly one prize, because every chance is 100
      list:
        - command: "give %player% diamond 16"
          chance: 100.0
        - command: "give %player% emerald 32"
          chance: 100.0
        - command: "give %player% netherite_ingot 1"
          chance: 100.0
    claim-message: "&6&l[Jackpot] &fYou won a prize!"
    display:
      glow:
        enabled: true
        color: GOLD
    skull:
      enabled: true
      texture: "PASTE_BASE64_VALUE_HERE"
      height-offset: 0.7
      scale: 1.5
      rotation:
        enabled: true
        speed: 2.0
      effects:
        squash:
          enabled: true
        tilt:
          enabled: true
    appear:
      animation: POP
```

### Economy bonus with a broadcast

Needs a plugin that provides `/eco` and `/broadcast`, such as EssentialsX.

```yaml
holograms:
  bonus_reward:
    chance: 10.0
    interval: 1800
    despawn-after: 15
    click-type: BOTH
    lines:
      - "&d&lSPECIAL BONUS"
      - "&fClick to claim"
    rewards:
      pick: -1
      list:
        - command: "eco give %player% 500"
          chance: 100.0
        - command: "eco give %player% 250"
          chance: 50.0
        - command: "broadcast &a%player% &fgot a special bonus!"
          chance: 100.0
    claim-message: "&a&l[Bonus] &fThanks for playing!"
```

### Armor stand hologram for Bedrock players

The `ARMOR_STAND` renderer has the best compatibility with Bedrock players connected through Geyser. DISPLAY-only options are ignored.

```yaml
holograms:
  bedrock_friendly:
    renderer: ARMOR_STAND
    chance: 20.0
    interval: 900
    lines:
      - "&b&lFree gift"
      - "&7Click to claim"
    rewards:
      list:
        - command: "give %player% bread 8"
          chance: 100.0
```

### Text with a background

Semi-transparent black background behind the text (DISPLAY renderer).

```yaml
holograms:
  background_example:
    renderer: DISPLAY
    lines:
      - "&f&lReward ready"
    display:
      text:
        background: "#80000000"
        shadowed: true
    rewards:
      list:
        - command: "give %player% apple 1"
```

---

## Configuration

All options live in `plugins/RewardHologram/config.yml`. Apply changes with `/rh reload`.

Every option under a hologram is optional. If a key is missing, its default is used.

### Global settings

```yaml
settings:
  debug: false
  click-cooldown-ms: 500
  renderer: DISPLAY
```

| Key | Default | Description |
|---|---|---|
| `settings.debug` | `false` | Writes extra information to the console. |
| `settings.click-cooldown-ms` | `500` | Milliseconds a player must wait between clicks on a hologram. |
| `settings.renderer` | `ARMOR_STAND` | Default renderer: `ARMOR_STAND` or `DISPLAY`. The shipped config sets `DISPLAY`. |

### Hologram definition

Holograms are defined under `holograms:`. The key is the hologram ID, used in commands.

```yaml
holograms:
  my_reward:
    chance: 30.0
    interval: 600
    ...
```

#### Timing and position

| Key | Default | Description |
|---|---|---|
| `renderer` | `DEFAULT` | `DEFAULT` uses `settings.renderer`. Or force `ARMOR_STAND` / `DISPLAY` for this hologram. |
| `chance` | `25.0` | Probability from 0 to 100, rolled every second once the interval has passed. |
| `interval` | `300` | Seconds between appearances for each player. |
| `despawn-after` | `30` | Seconds until an unclaimed hologram disappears. |
| `click-type` | `RIGHT` | Button that claims it: `RIGHT`, `LEFT` or `BOTH`. |
| `offset.x` | `0.0` | Extra shift along the world X axis. |
| `offset.y` | `1.5` | Height relative to the player. |
| `offset.z` | `2.5` | Distance in front of the player, following where they look. |
| `bobbing.enabled` | `true` | Smooth up and down movement. |
| `bobbing.amplitude` | `0.15` | Movement range in blocks. |
| `bobbing.speed` | `0.05` | Higher is faster. |
| `line-spacing` | `0.28` | Vertical space between lines. |

#### Lines

```yaml
lines:
  - "{line_scale:1.2}&#FFD700&l✦ DAILY REWARD ✦"
  - "&eClick to &aclaim"
```

- Supports `&` color codes and `&#RRGGBB` hex colors (hex needs a 1.16+ client).
- `{line_scale:X}` at the start of a line resizes that line. It works with the `DISPLAY` renderer only. Use values above 0.
- Put the line in quotes when it uses `{line_scale:X}`, because YAML would read a leading `{` as a mapping.

#### Rewards and messages

| Key | Default | Description |
|---|---|---|
| `rewards.pick` | `-1` | `-1` rolls every reward. A number N picks N random rewards, then rolls each. |
| `rewards.list` | none | List of rewards. Each has `command` and an optional `chance` (default `100.0`). |
| `appear-message` | empty | Chat message when the hologram appears. Empty disables it. |
| `claim-message` | empty | Chat message when it is claimed. Empty disables it. |

Commands run from the console without a slash. `%player%` is replaced with the player's name, also in `appear-message` and `claim-message`. Older configs that put the list directly under `rewards:` or use a `commands:` list still load.

#### Title

| Key | Default | Description |
|---|---|---|
| `title.enabled` | `false` | Show a title when the hologram appears. |
| `title.title` | empty | Main title text. |
| `title.subtitle` | empty | Subtitle text. |
| `title.fade-in` | `10` | Ticks (20 ticks = 1 second). |
| `title.stay` | `60` | Ticks. |
| `title.fade-out` | `20` | Ticks. |

#### Sounds

`sound` plays when the hologram appears and `claim-sound` plays when it is claimed. Both have the same keys.

| Key | Default (`sound` / `claim-sound`) | Description |
|---|---|---|
| `enabled` | `false` | Turn the sound on. |
| `name` | `ENTITY_EXPERIENCE_ORB_PICKUP` / `ENTITY_PLAYER_LEVELUP` | A Minecraft key (`entity.player.levelup`) or enum name (`ENTITY_PLAYER_LEVELUP`). |
| `volume` | `1.0` | Volume. |
| `pitch` | `1.0` | Pitch. |

#### Skull

A custom head shown at the top of the hologram.

| Key | Default | Description |
|---|---|---|
| `skull.enabled` | `false` | Show the head. |
| `skull.texture` | a built-in head | Base64 texture. Copy the "Value" field from [minecraft-heads.com](https://minecraft-heads.com). |
| `skull.head-yaw` | `0.0` | Initial angle: 0 north, 90 east, 180 south, 270 west. |
| `skull.height-offset` | `0.5` | Extra height above the last line. |
| `skull.scale` | `1.0` | Head size. `DISPLAY` only. |
| `skull.rotation.enabled` | `false` | Spin the head continuously. |
| `skull.rotation.speed` | `2.0` | Degrees per tick. |
| `skull.effects.squash.enabled` | `false` | Cartoon squash and stretch. `DISPLAY` only. |
| `skull.effects.squash.amplitude` | `0.12` | About 0.1 is subtle, 0.3 is very cartoonish. |
| `skull.effects.squash.speed` | `0.15` | Higher is faster. |
| `skull.effects.tilt.enabled` | `false` | Left and right sway. `DISPLAY` only. |
| `skull.effects.tilt.amplitude` | `8.0` | Degrees to each side. |
| `skull.effects.tilt.speed` | `0.06` | Higher is faster. |

#### Display options (DISPLAY renderer only)

| Key | Default | Description |
|---|---|---|
| `display.billboard` | `CENTER` | `CENTER`, `VERTICAL`, `HORIZONTAL` or `FIXED`. |
| `display.scale` | `1.0` | Scale of every line and the skull. |
| `display.glow.enabled` | `false` | Outline glow. |
| `display.glow.color` | `WHITE` | A color name such as `WHITE`, `RED`, `GOLD`, `YELLOW`, `GREEN`, `AQUA`, `BLUE`, `LIGHT_PURPLE`, `GRAY`, `BLACK` or a `DARK_*` color. |
| `display.text.shadowed` | `false` | Text shadow. |
| `display.text.see-through` | `false` | Text visible through walls. |
| `display.text.background` | `TRANSPARENT` | `TRANSPARENT`, `DEFAULT`, or a quoted `"#RRGGBB"` / `"#AARRGGBB"` color. |

Always quote hex background colors, for example `"#80000000"`. Without quotes, YAML treats `#` as a comment.

#### Appear and despawn effects

`appear` runs when the hologram shows up and `despawn` runs when it disappears, by timeout or by claim. Both have the same keys.

| Key | Default (`appear` / `despawn`) | Description |
|---|---|---|
| `animation` | `NONE` | `NONE` or `POP`. `POP` scales the hologram in or out. `DISPLAY` only. |
| `duration-ticks` | `6` | Length of the animation. |
| `particles.enabled` | `false` | Spawn particles. Works with both renderers. |
| `particles.type` | `TOTEM_OF_UNDYING` / `CLOUD` | Particle name. |
| `particles.count` | `25` / `15` | Number of particles. |
| `particles.spread` | `0.5` / `0.4` | Spread in blocks. |
| `particles.speed` | `0.1` / `0.05` | Particle speed. |

Use particle types that need no extra data. Types such as `DUST`, `ITEM` or `BLOCK` are skipped with a warning in the console.

---

## Commands and Permissions

The main command is `/rewardhologram`, with the alias `/rh`.

### Commands

| Command | Description |
|---|---|
| `/rh reload` | Reload `config.yml`. Removes all active holograms. |
| `/rh list` | List the defined holograms with their chance, interval and renderer. |
| `/rh active` | List all active holograms with owner and coordinates. |
| `/rh tpto <player> <id>` | Teleport to a player's active hologram. Only players can use it. |
| `/rh spawn <id> <player>` | Show a hologram to an online player right now. |
| `/rh remove <id> <player>` | Remove a player's active hologram. |
| `/rh removenear [radius]` | Remove all hologram entities within the radius. The default is 5 blocks. Only players can use it. |

Notes:

- `/rh spawn` ignores `chance` and `interval`, and restarts the interval for that player.
- All commands support tab completion. `/rh tpto` suggests only players that have an active hologram, then their hologram IDs.
- `<id>` is the key you used under `holograms:` in `config.yml`.

### Permissions

| Permission | Default | Description |
|---|---|---|
| `rewardhologram.admin` | op | Access to every `/rh` command |

Players do not need any permission to claim their own holograms.

### Fixing a stuck hologram

If a hologram stays on screen with no animation:

1. Run `/rh active` to list all active holograms with coordinates.
2. Run `/rh tpto <player> <id>` to teleport to it.
3. Run `/rh removenear 5` to remove it from the world.

These commands look for the plugin's entities directly in the world, so they also find leftover entities that the plugin no longer tracks.

---

## Troubleshooting

### Nothing appears

- Run `/rh spawn <id> <player>`. If the hologram appears, the definition works and the problem is timing.
- Check `chance` and `interval`. A hologram needs the full interval since its last appearance, and new players must wait one interval after their first join. See [How It Works](#when-a-hologram-appears).
- Run `/rh list` to confirm the hologram was loaded. If it is missing, check the console for YAML errors.
- Look in the console for warnings about invalid sounds, particles, colors or textures.

### I changed the config but nothing changed

Run `/rh reload`. Also check the YAML indentation: use spaces, never tabs. A line that starts with `{line_scale:X}` must be in quotes.

### The hologram cannot be clicked

- Look directly at the hologram and use the button set in `click-type`.
- Only the player the hologram appeared for can claim it.
- Wait for the click cooldown (`settings.click-cooldown-ms`) between clicks.
- For Bedrock players, use `renderer: ARMOR_STAND`.

### Colors show as plain text

Check that the code is `&` followed by a color letter or number, or `&#RRGGBB` for hex. Hex colors need a 1.16+ client. Put the line in quotes if it contains `{line_scale:X}`.

### A reward does nothing

Run the same command from the console, exactly as written but without the slash, and replace `%player%` with a real name. If the console says the command is unknown, the plugin that provides it is not installed. The default examples use `eco give` and `broadcast`, which need a plugin such as EssentialsX.

### The head looks wrong or is the default head

The `skull.texture` value must be a valid Base64 texture. Copy the "Value" field from [minecraft-heads.com](https://minecraft-heads.com). An invalid value produces a warning in the console and the default head is used.

### A hologram stays stuck in the world

Use `/rh active`, `/rh tpto <player> <id>` and `/rh removenear 5`. See [Commands and Permissions](#fixing-a-stuck-hologram).

### FAQ

**Can other players claim my hologram?**
No. Only the player it appeared for can claim it. Other nearby players can see it.

**Does waiting to claim delay the next hologram?**
No. The interval counts from when the hologram appears.

**Can a player have several holograms at once?**
Holograms that appear naturally replace the player's current one. Holograms shown with `/rh spawn` replace only a hologram with the same ID.

**Does it work with Bedrock players?**
The `ARMOR_STAND` renderer is the safest option through Geyser. Support for `DISPLAY` depends on your Geyser version.

**Do I need to restart to apply changes?**
No. Use `/rh reload`. It removes the holograms that are active at that moment.

**Does it need a permission to claim?**
No. Only the `/rh` commands need `rewardhologram.admin`.