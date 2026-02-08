# ⚔️ MSBuild Dungeon

A text adventure written **entirely in MSBuild XML**. No C#. No scripts. No executables. Just one `.proj` file and `dotnet msbuild`.

Every game mechanic — combat, movement, inventory, keys, locks, leveling, state persistence — is pure MSBuild: targets, properties, property functions, conditions, and file I/O tasks.

## Install & Play

```bash
# Prerequisites: .NET SDK 8.0+ (https://dotnet.microsoft.com/download)
# Verify:
dotnet --version

# Clone & play:
git clone https://github.com/klaudius-owl/msbuild-dungeon.git
cd msbuild-dungeon
dotnet msbuild -t:New -nologo -v:minimal
dotnet msbuild -t:Look -nologo -v:minimal
```

> **Tip:** Alias it for convenience:
> ```bash
> alias ms='dotnet msbuild -nologo -v:minimal 2>/dev/null'
> ms -t:New && ms -t:Look
> ms -t:North
> ms -t:Fight
> ```

## Commands

| Target | Short | Description |
|--------|-------|-------------|
| `-t:New` | — | Start a new game |
| `-t:Look` | `-t:L` | Describe current room |
| `-t:North` / `South` / `East` / `West` | `-t:N/S/E/W` | Move |
| `-t:Fight` | `-t:F` | Attack monster |
| `-t:Rest` | `-t:R` | Heal +30 HP (safe rooms only) |
| `-t:Take` | `-t:T` | Pick up item |
| `-t:Status` | `-t:I` | Character sheet |
| `-t:Map` | `-t:M` | Dungeon map |
| `-t:Help` | `-t:H` | Show all commands |

## The Dungeon

12 rooms across 3 floors. Locked doors require keys. 7 monsters. 6 items.

```
🗼 Tower:
         [Throne]──[Treasure🔒]
            │
         [Tower Base]
            │
🕳️ Caves:
         [Lake]
            │
         [Caves]──[Forge]
            │
🏚️ Dungeon:
         [Great Hall🔒]──[Library]
            │
[Crypt]──[Hallway]──[Armory]
            │
         [Entrance]──[Guard Room]
```

## Features

- **12 rooms** across 3 themed floors (Dungeon, Caves, Tower)
- **7 monsters** with HP, ATK, and DEF stats
- **6 items**: Enchanted Sword (+7 ATK), Dwarven Shield (+5 DEF), Spell Scroll (25% crit), Health Potions ×2, Iron Key, Gold Key
- **Locked doors** — find keys to progress
- **Combat** with pseudo-random damage, ~15% dodge chance, critical hits, defense
- **Leveling** — every 40 XP: +2 ATK, +15 MaxHP
- **ANSI color** output
- **Persistent state** between invocations (saved to `.state/` directory)

## How It Works

**State:** Each game field (room, HP, ATK, XP, inventory, kills, keys, turns) is stored as an individual file in `.state/`. Read with `ReadLinesFromFile`, written with `WriteLinesToFile`.

**Map:** Rooms are MSBuild `<ItemGroup>` items with metadata for name, description, exits, monsters, items, and lock requirements. Room lookup uses `Condition="'%(Identity)' == '$(CurrentRoom)'"`.

**Combat:** Damage is pseudo-randomized using `System.DateTime.Now.Ticks` via MSBuild property functions. Defense reduces incoming damage. Dodge and crit are derived from tick digits.

**Movement:** Since MSBuild targets only run once per build, movement saves the new room to disk and re-invokes `dotnet msbuild` via the `Exec` task to display the destination.

**Locks:** Each room can specify a lock. The player's collected keys are tracked as a string; `.Contains()` checks if the required key is present.

### MSBuild Features Abused

- Property functions (`$([MSBuild]::Add())`, `$([System.DateTime]::Now)`, `$([System.Convert]::ToInt32())`)
- String methods (`.Contains()`, `.Substring()`, `.StartsWith()`)
- Conditions with `And`/`Or`, numeric comparisons
- Item batching + metadata transforms (`@(Room->'%(Name)')`)
- `ReadLinesFromFile` / `WriteLinesToFile` for state persistence
- `CallTarget` for control flow dispatch
- `Exec` for recursive self-invocation (movement display)
- `MakeDir`, `Delete` for file management
- ANSI escape codes via `%1B` property sequences

## Requirements

- [.NET SDK](https://dotnet.microsoft.com/download) 8.0 or later
- A terminal that supports ANSI colors (most modern terminals)

## License

MIT
