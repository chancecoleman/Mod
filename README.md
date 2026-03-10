# Century of Conflict: 1936–Present

A Hearts of Iron IV megacampaign mod spanning the full modern era — from the outbreak of World War II through the Cold War and into the present day.

## Vision

This mod bridges three eras of modern history into a single, seamless campaign:

| Era | Years | Inspiration |
|-----|-------|-------------|
| World War II | 1936–1956 | Road to 56 concepts |
| Cold War | 1956–2000 | **Original content (core work)** |
| Modern Day | 2000–present | Millennium Dawn concepts |

## Cold War Mechanics (Original Content)

The Cold War era (1956–2000) is the heart of this mod. Key mechanics include:

- **Proxy Wars & Insurgencies** — Vietnam, Korea, Angola, Afghanistan, and more superpower-backed conflicts
- **Nuclear Deterrence** — MAD doctrine, arms race event chains, missile crisis scenarios
- **Decolonization** — African and Asian independence movements with dedicated focus trees
- **Economic Blocs** — NATO/Warsaw Pact economic modeling, oil crisis events (1973, 1979)

## Start Dates

| Date | Scenario | Description |
|------|----------|-------------|
| `1936.1.1` | The Gathering Storm | WW2 era — the world on the brink |
| `1956.1.1` | The Cold War Begins | Post-Stalin, post-WW2 settlement |
| `2000.1.1` | The Modern World | Post-Cold War, new world order |

## Compatibility

- **HOI4 Version:** `1.17.*` (Musketeer)
- **DLC:** Designed to work with or without DLC; DLC features are gated via `has_dlc` checks

## File Naming Conventions

All mod-specific IDs use the `COC_` prefix to avoid conflicts with vanilla and other mods.

| File Type | Pattern | Example |
|-----------|---------|---------|
| Focus trees | `{era}_{TAG}.txt` | `coldwar_USA.txt` |
| Events | `{era}_{topic}.txt` | `coldwar_proxy_wars.txt` |
| Decisions | `{era}_{system}.txt` | `coldwar_nuclear_deterrence.txt` |
| Technologies | `{era}_{branch}.txt` | `coldwar_nuclear.txt` |
| Event IDs | `{era}_{topic}.{N}` | `coldwar_vietnam.1` |
| Focus IDs | `COC_{TAG}_{name}` | `COC_USA_build_nato` |
| Idea IDs | `COC_{name}` | `COC_mad_doctrine` |
| GFX sprites | `GFX_COC_{name}` | `GFX_COC_nuclear_doctrine` |

## Installation (Local Development)

1. Clone this repository to your desired location
2. Create a launcher `.mod` file in your Paradox mod directory:

   **Mac:** `~/Documents/Paradox Interactive/Hearts of Iron IV/mod/century_of_conflict.mod`

   ```
   name = "Century of Conflict: 1936-Present"
   version = "0.1.0-alpha"
   supported_version = "1.17.*"
   path = "/path/to/your/clone/of/Mod"
   ```

3. Launch HOI4 and enable the mod in the launcher

## Development Roadmap

### Phase 1 — Foundation
- [x] Mod scaffolding and file structure
- [x] Extended end date past 1949 (defines override)
- [x] Three start date bookmarks (1936, 1956, 2000)
- [x] Era detection scripted triggers
- [x] on_actions era transition framework
- [ ] Validate mod loads in HOI4 launcher with no errors

### Phase 2 — Cold War Bridge (Primary Original Work)
- [ ] **2a:** Cold War technology trees (nuclear, missiles, electronics, armor, aircraft)
- [ ] **2b:** Nuclear deterrence system (MAD doctrine, DEFCON analog, missile crisis events)
- [ ] **2c:** Proxy war decision/event system (Vietnam, Korea, Angola, Afghanistan)
- [ ] **2d:** Decolonization (African/Asian independence movements, new country tags)
- [ ] **2e:** Economic blocs (NATO/Warsaw Pact economics, oil crises 1973 & 1979)
- [ ] **2f:** Cold War focus trees (USA, USSR, China, generic)
- [ ] **2g:** 1991 USSR collapse event chain

### Phase 3 — Modern Era
- [ ] 2000 bookmark country history files
- [ ] Modern technology tree (digital warfare, precision munitions, drones)
- [ ] Post-Soviet world geopolitics and focus trees
- [ ] Modern global events

## Architecture Notes

- **`replace_path` not used** — mod layers on top of vanilla; only add `replace_path` when fully replacing a folder
- **Era gating** — all era-specific content uses `COC_era_triggers.txt` scripted triggers in `available = {}` blocks
- **Subdirectories** — HOI4 loads `.txt` files recursively, so `events/coldwar/` and `national_focus/coldwar/` work without special config
- **`COC_` prefix** — mandatory on all custom IDs to prevent silent conflicts with vanilla and other mods

## License

This mod is released under [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/).
Content inspired by Road to 56 and Millennium Dawn is used for non-commercial, transformative modding purposes only.
