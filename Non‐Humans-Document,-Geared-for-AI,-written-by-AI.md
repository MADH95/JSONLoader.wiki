# JSONLoader Nightly — The Complete Research Report

**Research date:** September 13, 2026 (updated September 14, 2026 EDT for release 0.1.3)
**Researched by:** Perplexity Computer, from primary sources

## The Research Questions

This report answers two requests, together:

> **Question 1:** *"Research into JSONLoader Nightly and send back a detailed report of its structure, it's a Modding API for Inscryption."*

> **Question 2:** *"In a user friendly manner… compare it to the original JSONLoader and JSONLoader2."*

A third round added fourteen follow-up questions, all answered in this document:

> **Question 3:** *"What do the Semantics of the class names mean, and why were they called that?"* — Part 8
>
> **Question 4:** *"What does each Function in a given class do, in depth?"* — Part 9 (function-by-function reference)
>
> **Question 5:** *"How does it differ from the current JSONLoader?"* — Part 2 (the linked [JSONCardLoader package](https://thunderstore.io/c/inscryption/p/MADH95Mods/JSONCardLoader/) is the V2 stable loader, "JSON Loader V2")
>
> **Question 6 & 7:** *"How is the Wiki laid out, what does each topic cover? What does each topic cover in depth under the wiki?"* — Part 10
>
> **Question 8:** *"What is the significance of the new Logo?"* — Part 11
>
> **Question 9, 10, 11:** *"Will I need to update my mod to ensure compatibility? Will older mods remain compatible? How can I ensure my mod remains compatible?"* — Part 12 (FAQ)
>
> **Question 12:** *"What does Nightly entail?"* — Part 1 and Part 12
>
> **Question 13:** *"What does Nightly offer that the current JSONLoader doesn't?"* — Part 2 and Part 12
>
> **Question 14:** *"How are Files Loaded? In-Depth please"* — Part 4 (the walkthrough) and Part 9 (the full journey, including the newest unreleased change)
>
> **Question 15:** *"How do I use JSON-Editor in association with Nightly?"* — Part 12
>
> **Question 16:** *"How does Nightly handle Duplicates?"* — Part 12

So this document does three things: it explains **what JSONLoader Nightly is** in plain language a newcomer can follow, it **compares all three versions** of JSONLoader generation by generation, and it documents **how the Nightly is actually built** — down to what each class *and each function* in the source code does and how they cooperate.

Everything below was verified against the actual source code and documentation, not summaries: the [MADH95/JSONLoader GitHub repository](https://github.com/MADH95/JSONLoader) — specifically the development branch [`Refactor-JSONLoader-3`](https://github.com/MADH95/JSONLoader/tree/Refactor-JSONLoader-3) (which is what the Nightly is built from), the stable [`master`](https://github.com/MADH95/JSONLoader) branch (JSONLoader2), the archived [v1.0.1 tag](https://github.com/MADH95/JSONLoader/tree/v1.0.1) (the original), the [Chaosyr/JSONCardLoaderWiki repository](https://github.com/Chaosyr/JSONCardLoaderWiki) (both wiki generations: the Nightly wiki — contents reviewed from a clone of the wiki repository, checked against its [Thunderstore](https://thunderstore.io/c/inscryption/p/MADH95Mods/JSON_and_CSV_Loader_Nightly/wiki/5766-home) and [GitHub](https://github.com/Chaosyr/JSONCardLoaderWiki/wiki) surfaces — and the older V2-era pages), and the [Thunderstore package pages](https://thunderstore.io/c/inscryption/p/MADH95Mods/JSON_and_CSV_Loader_Nightly).

---

# Part 0: Words You'll Need (The 60-Second Glossary)

If you're new to modding, these terms come up constantly. Quick, painless definitions:

- **Inscryption** — the card-based horror game by Daniel Mullins that all of this is for.
- **Mod** — any fan-made addition that changes the game.
- **JSON** — a plain-text format for describing data, written with curly braces: `{"name": "Bear", "attack": 2}`. Humans can read and write it in any text editor.
- **BepInEx** — the "mod loader" framework that most Unity games (including Inscryption) use. It's the scaffolding that lets fan-made plugins be loaded into a game. A BepInEx install lives in a `BepInEx` folder next to the game, and mods go inside `BepInEx/plugins`.
- **Plugin / DLL** — a mod written in C# that BepInEx loads. A DLL is the compiled file it comes as. "Plugin" and "mod" are used interchangeably here.
- **InscryptionAPI** — [the community's official toolkit](https://github.com/InscryptionModding/InscryptionAPI) for adding content to the game. JSONLoader doesn't talk to the game directly; it talks to InscryptionAPI, which handles the game side. Every JSONLoader version depends on it.
- **GUID** — a Globally Unique Identifier; a mod's registration name, like `Chaosyr.MADH95.Inscryption.JSON.CSVLoader`. It prevents different mods from clashing.
- **Schema** — a rulebook that describes what a valid JSON file must look like: which fields exist, what types they are, what values are allowed.
- **Linter** — a checker that reads a file and reports everything wrong with it (missing commas, bad values, misspelled field names) *before* anything breaks.
- **Reflection** — a programming technique where code inspects itself at runtime: "look at this class, list all its fields, read the notes attached to them." JSONLoader Nightly leans on this heavily, and it's why its documentation is auto-generated.
- **Harmony** — a library that lets mods rewrite or intercept game code while it runs. Used by the older JSONLoader versions for advanced features.

Keep these nearby — everything else builds on them.

---

# Part 1: What Is JSONLoader? The Story of Three Versions

Inscryption mods are normally written in C# — real code, compiled, debugged, and re-verified every time the game or InscryptionAPI updates. JSONLoader exists so that **people who don't write code can still make Inscryption content**. You describe your card in a JSON text file, drop it in a folder, and the plugin builds it in-game for you.

There have been three generations. The family tree:

```
JSONLoader V1 (2021)          "JSONCardLoader"
│  .jldr files — cards only
│
└── JSONLoader V2 (2021–2024) "JSONLoader"  ← the stable version on Thunderstore today
    │  .jldr2 files — cards, sigils, decks, tribes, encounters, talking cards, and more
    │  can optionally read & convert old .jldr files
    │
    └── JSONLoader Nightly (2026)  "JSON and CSV Loader Nightly"
         Preview of V3 — a from-scratch rebuild
         Today: loads .jldr and .jldr2 cards, plus .jldr2 starter decks (0.1.3)
         Coming: .jldr3 files and a CSV (spreadsheet) loader
```

One critical fact up front: **the Nightly is not an update to V2 — it's a replacement being built alongside it.** The development branch keeps V2's entire old codebase in the repo purely as a reference, but the Nightly plugin itself is brand-new code. Since release 0.1.1 it ships a small decoy DLL that stops the old stable JSONLoader from loading, so the two don't double-create your cards ([Nightly changelog](https://github.com/MADH95/JSONLoader/blob/Refactor-JSONLoader-3/JSONLoader3/CHANGELOG.md)).

## Version 1: The Original (2021)

The first version, originally called **JSONCardLoader**, did exactly one thing: cards. You wrote a `.jldr` text file, placed it in a `Cards` folder beside the plugin's DLL, placed your art in an `Artwork` folder, and it became a playable card ([v1.0.1 README](https://github.com/MADH95/JSONLoader/tree/v1.0.1)).

What it was like to use:

- **Strict structure.** JSON files *had* to be in a `Cards` folder, art *had* to be in an `Artwork` folder, both beside the DLL. No flexibility.
- **Nested sub-blocks.** Special behaviors were defined as little objects inside your card — an `"evolution"` section with its own name and turn count, a `"tail"` section, an `"iceCube"` section.
- **Early limitations.** The very first release couldn't handle evolve, tail, or ice-cube cards at all; support came in later 1.x updates.
- **No training wheels.** If your file was malformed, you got whatever error the game's parser felt like giving you.

It worked, and an entire modding ecosystem grew around it. But anything beyond "a card" still required writing C#.

## Version 2: The Big Expansion (2021 onward)

V2 is the version that made JSONLoader the standard tool it is today ([V2 README](https://github.com/MADH95/JSONLoader/blob/master/README.md), [changelog](https://github.com/MADH95/JSONLoader/blob/master/CHANGELOG.md)):

**A new file format: `.jldr2`.** Same idea, smarter layout. The nested sub-blocks got flattened onto the card itself — instead of an `"evolution"` object, you write `"evolveIntoName": "Bear"` and `"evolveTurns": 1` directly. A compatibility mode could optionally read old `.jldr` files, convert them to `.jldr2`, and write them back next to the originals — though the README cautions the conversion, especially of card name prefixes, wasn't guaranteed perfect.

**Far more than cards.** Over its life V2 added sigils, starter decks, tribes, encounters, regions, masks, new languages and translations, talking cards, gramophone music, items, traits, power stats, and bottled cards.

**Configils — sigils without code.** V2's superpower. A Configil is a sigil defined entirely in JSON: *when this trigger happens, run these actions* (`buffCards`, `transformCards`, `drawCards`, `damageSlots`, `changeAppearance`, `placeCards`, custom actions…), with a formula language called NCalc for anything fancier, and mod-registered custom variables and actions so other mods could extend it.

**Unified references.** Vanilla abilities are written by plain name (`"Flying"`); modded ones as `ModGUID.Name` (like `"ATS.Deathburst"` for a sigil from the All the Sigils pack). Same convention for tribes, traits, special abilities, and stat icons. The Nightly keeps this system — and as of 0.1.2, its schemas can validate vanilla card-name references against base-game names, so the linter can flag a misspelled reference before the game ever sees it.

**Quality of life.** Press **Shift+R** to reload your files without restarting the game; a hotkey to export in-game content back out as `.jldr2`; comments allowed inside JSON; fields case-insensitive (added by contributor James); errors that name the offending file and even suggest similarly-named cards and correctly-named fields (from 2.5.1 onward).

**Error checking was still mostly manual.** V2 shipped reference JSON Schemas, but you validated by pasting your file into a website like [jsonschemavalidator.net](https://www.jsonschemavalidator.net) *before* launching the game. In-game failures gave console errors you decoded yourself.

V2 now sits in **maintenance mode** — bug fixes only. The maintainer, Chaosyr (who took over at V2.7.0; the original author is MADH95), is spending new effort on V3.

## Version 3 Nightly: The Rebuild (2026)

Why rebuild something that works? Because V2 grew organically for years — each feature bolting more code onto one ever-expanding project — and a clean foundation is wanted before InscryptionAPI 3.0 arrives. The Nightly ([Thunderstore](https://thunderstore.io/c/inscryption/p/MADH95Mods/JSON_and_CSV_Loader_Nightly)) is that foundation, published as a prerelease so modders can test it early.

The honest trade-off: **the Nightly currently does less than V2.** It fully supports `.jldr` and `.jldr2` cards and — as of the newest release — `.jldr2` starter decks; the other content types, the new `.jldr3` format, and the CSV loader are placeholders. The newest release — **0.1.3, published September 15 UTC / September 14 EDT, 2026** — switched the starter-deck scaffold on (the code sat dormant in 0.1.2 waiting for InscryptionAPI 2.24.1, which the Nightly now depends on), shipped the smarter file-finding fallback, and made the old C# API's fate official: it isn't coming (Parts 4 and 12 have the details). Per the maintainer, the release initially hit a Thunderstore rejection but was approved later the same day — it's now available on both GitHub Releases and Thunderstore. What the Nightly already does better is the *experience* — finding your files, checking them, and explaining mistakes — which is where the rest of this report goes.

---

# Part 2: Side-by-Side Comparison

| | **JSONLoader (V1)** | **JSONLoader2 (V2)** | **JSONLoader Nightly (V3 preview)** |
|---|---|---|---|
| **Status** | Long replaced | Stable, maintenance mode (bug fixes only) | Active development, prerelease |
| **File format** | `.jldr` | `.jldr2` (+ can optionally read/convert `.jldr`) | Reads `.jldr` and `.jldr2`; `.jldr3` and `.csv` planned |
| **What you can make** | Cards only | Cards, sigils (Configils), decks, tribes, encounters, regions, masks, languages, talking cards, gramophone, items, traits… | Cards and starter decks (`.jldr`/`.jldr2`) today; the rest as V3 develops |
| **Where files go** | Rigid `Cards` + `Artwork` folders beside the DLL | Anywhere in the plugins folder | Configurable search paths, scanned per-mod, set in config |
| **Modded content references** | Handled separately from vanilla | Unified `GUID.Name` (e.g. `ATS.Deathburst`) | Same `GUID.Name` system |
| **Checking your file** | Hope the console error helps | Manual: paste into an external schema-validator website | Automatic: built-in linter checks every file on load |
| **When a file fails** | Often cryptic | Better — names the file, suggests fixes (since 2.5.1) | Skips just that file; reports file, field, problem, and fix |
| **Schema/docs** | Hand-written, can drift | Shipped schemas, synced manually | Auto-generated from the code — rules and docs come from one source |
| **Hot reload** | None | Shift+R reload, export hotkey | Not visible in the Nightly core as of this review |
| **Sigils without code** | No | Yes — Configils | Not visible in the Nightly core as of this review |
| **Settings** | Minimal | Config options incl. hotkeys, verbose logging | Expanded config: paths, schema location, three logging tiers, compatibility toggle |
| **Built on** | InscryptionAPI 1.x | InscryptionAPI 2.x | InscryptionAPI 2.24 (readying for API 3.0) |
| **Codebase** | Original | One ever-growing project | Clean rewrite, modular design; V2 kept as reference |

**Which one should you use?**

- **Just playing mods:** stay on stable V2. The Nightly's own description calls it "a preview of what's to come."
- **Making a card mod:** the Nightly is a genuinely nicer workshop — instant, specific error messages beat pasting files into a validator website, and your `.jldr2` files still work on stable V2. But since it's a prerelease, test against V2 too before publishing unless you deliberately target the Nightly.
- **Making sigils, talking cards, encounters, and so on today:** you need V2 — those systems aren't reimplemented in the Nightly yet.
- **Watching the future:** JSONLoader 3.0.0 lands before InscryptionAPI 3.0.0; `.jldr3` and the CSV loader follow; docs are moving to wiki systems on GitHub and Thunderstore ([Nightly README](https://github.com/MADH95/JSONLoader/blob/Refactor-JSONLoader-3/JSONLoader3/README.md)).

The one-line story: **V1 proved cards-from-text-files could work, V2 made it the standard way to mod Inscryption, and the Nightly is rebuilding the foundation so the next era — instant error feedback, generated documentation, spreadsheet support — has somewhere solid to stand.**

---

# Part 3: The Structure of the Nightly (Repository Layout)

The Nightly is built from the [`Refactor-JSONLoader-3`](https://github.com/MADH95/JSONLoader/tree/Refactor-JSONLoader-3) branch of the [MADH95/JSONLoader repository](https://github.com/MADH95/JSONLoader). The solution file (`JSONLoader.sln`, verified) contains **three projects plus a wiki submodule** — 274 tree entries (files and folders) in total at 0.1.3, up from 258 at 0.1.2: the starter-deck trio went from dormant scaffold to live code, and the package gained five example files (four example cards and an example deck, all `_example`-suffixed so the loader skips them) plus eight example artwork images:

```
JSONLoader/  (branch: Refactor-JSONLoader-3)
├── JSONLoader.sln                # ties the three projects together
├── README.md / CHANGELOG.md / LICENSE.md
├── .run/                         # Rider IDE build configurations (TS-Build, TS-Build JSONLoader3)
├── JSONCardLoaderWiki/           # git submodule → the project wiki
│
├── JSONLoader3/                  # ⭐ THE NEW V3 CORE (what the Nightly actually is)
│   ├── JSONLoader3.cs            # plugin entry point (detailed in Part 4)
│   ├── JSONLoader3.csproj        # build + Thunderstore packaging metadata
│   ├── JSONLoaderNightlyLogo.ase # package logo (Aseprite source file)
│   │
│   ├── Cores/                    # per-format content support — one folder per file version
│   │   ├── JSONLoaderV1Support/  #   handles .jldr  (each contains Objects/, Schemas/, Utilities/)
│   │   ├── JSONLoaderV2Support/  #   handles .jldr2 (same three-part layout; also holds the
│   │   │                         #   Starter Deck trio — dormant in 0.1.2, live since 0.1.3)
│   │   ├── (CSVLoaderV1Support/Schemas/)    # csproj-declared placeholder, not yet a real folder
│   │   └── (JSONLoaderV3Support/Schemas/)   # csproj-declared placeholder for future .jldr3
│   │
│   ├── Peripheral/               # shared machinery used by all Cores
│   │   ├── FILE_Loader/          #   FindFiles.cs, LoadFiles.cs — discovery & dispatch
│   │   ├── ImageHandling/        #   ScanImages.cs — artwork loading
│   │   ├── JSON_LINT/            #   LintingTools.cs — the JSON linter (~75 KB, largest file)
│   │   ├── JSON_SCHEMA/          #   LoadSchema.cs, WriteSchema.cs — schema generation/loading
│   │   ├── Tooltip_Parser/       #   TooltipDisector.cs — decodes field validation rules
│   │   └── XML_Parser/           #   ReadDocumentationFile.cs — reads the DLL's own docs
│   │
│   ├── Subperipheral/            # the startup & settings layer
│   │   ├── JSONLoaderStartupPhase/Startup.cs
│   │   └── JSONLoader_Configuration/DefineConfiguration.cs
│   │
│   ├── Dependencies/OldJSONLoader Shell/   # the compiled decoy DLL (see below)
│   ├── Thunderstore-Package-Elements/       # icon, Card Names.md, Enums.md,
│   │   └── plugins/Scripts/Examples/        #   example .jldr cards + example artwork
│   └── TS-Build.bat              # Thunderstore packaging script
│
├── JSONLoaderOld/                # the legacy V1/V2 codebase, kept as reference
│   ├── V1Code/                   #   V1 parser, data classes, utilities
│   ├── V2Code/                   #   V2: encounters, tribes, regions, masks, talking cards,
│   │                             #      languages, gramophone, hotkeys, starter decks…
│   ├── Configils/                #   the JSON-sigil system (data classes, interpreter,
│   │                             #      NCalc functions, Harmony patches)
│   ├── API/JSONLoaderAPI.cs      #   C# API for other mods
│   └── Thunderstore-Package-Elements/       # example .jldr2 content + reference schemas
│
└── JSONLoaderOld-ShellProject/   # builds the decoy "JSONLoader.dll"
    └── Program.cs
```

## Why three projects?

1. **`JSONLoader3`** is the Nightly itself — everything new. Output DLL: `JSON Loader v3.dll`.
2. **`JSONLoaderOld`** is the entire V1/V2 codebase, preserved inside the repo. It's a reference library, not the active runtime path — the Nightly loads `.jldr` and `.jldr2` through its *own* new implementations in `Cores/`. Keeping the old code around matters for two reasons: porting features (Configils, talking cards, etc.) one at a time, and checking "how did V2 do this?" while building the replacement.
3. **`JSONLoaderOld-ShellProject`** compiles to a DLL literally named `JSONLoader.dll` — the same filename as the old stable plugin — whose *only* behavior is logging a message that the old JSONLoader won't load while the Nightly is installed ([Program.cs](https://github.com/MADH95/JSONLoader/blob/Refactor-JSONLoader-3/JSONLoaderOld-ShellProject/Program.cs)). Because two plugins with the same GUID (`MADH.inscryption.JSONLoader`) can't both load, shipping this stub alongside the Nightly prevents the old version from double-creating every card. Changelog 0.1.1 ("Added a Shell so that when Nightly is installed we don't load JSONLoaderV2.7.0 or earlier") describes exactly this.

## The three-part pattern inside every Core

Every `Cores/<Something>Support/` folder uses the same internal layout, and understanding it makes the whole design click:

- **`Schemas/`** — the *definition*. A plain C# class (`Card.cs`) with one public field per JSON field your file can contain. Each field carries two attachments: a documentation comment (the human explanation) and a custom `[Tooltip("…")]` attribute (the validation rules).
- **`Utilities/`** — the *loader*. `CardUtils.cs` receives discovered files, sends them through schema generation and linting, and parses the survivors into values.
- **`Objects/`** — the *builder*. `CardObject.cs` takes the parsed values and constructs an actual game object out of them, handing it to InscryptionAPI.

Definition → checking → building. Each new content type V3 adds will follow this same recipe.

---

# Part 4: How the Nightly Actually Works — Class by Class

This is the heart of Question 1: the detailed structure. Follow along as one `.jldr2` file travels from your mod folder to a card in your game. (Everything in this section is from the actual source on the [Refactor-JSONLoader-3 branch](https://github.com/MADH95/JSONLoader/tree/Refactor-JSONLoader-3).)

## 4.1 `JSONLoader3` — The Front Door

**File:** `JSONLoader3/JSONLoader3.cs`

Every BepInEx plugin has one entry class, and this is the Nightly's. It declares three constants other mods rely on:

- `PluginGuid = "Chaosyr.MADH95.Inscryption.JSON.CSVLoader"` — the mod's permanent registration name (the source comments promise changes would be announced in the changelog, since C# dependencies hang on it)
- `PluginName = "JSON_and_CSV_Loader"`
- `PluginVersion` — Major.Minor.Patch plus a packed nightly counter (e.g. nightly 0.1.3)

When BepInEx loads the plugin, it calls `Awake()`, which does exactly two things:

1. **Arms the startup phase** — hands the method `JSONLoaderStartupPhase()` to `AddJSONLoaderStartupPhase.Install()` (next class).
2. Logs that the phase is armed.

The real work happens later, in `JSONLoaderStartupPhase()`, which runs the entire pipeline in order:

```
DefineConfiguration.DefineConfigs(Config)      → load/create settings
FindFiles.FindFilesToLoad()                    → discover files
LoadFiles.LoadFoundFiles()                     → dispatch to the Cores
… then log every card that loaded, by name
```

The class also owns **`FormatLogger`**, the Nightly's voice. Instead of calling BepInEx's logger directly, everything routes through `FormatLogger(level, source, message)`, which prints with ANSI color coding (built on the maintainer's own `Cecil.ANSI_Utils` color library) and mirrors into BepInEx's disk log file via its `DiskLogListener`. The levels, each with its own color and style:

| Level | Look | Meaning | On by default? |
|---|---|---|---|
| Error | red, double-underline | something failed | yes |
| Warning | yellow, underlined | something's off but might still work | yes |
| Information | bold, ANSI-256 color | general progress | yes |
| Debug | muted gray | internal detail | no — needs "Verbose Logging" |
| AdditionalInformation | italic | deeper error explanations with references | no |
| Summary | framed | per-property linting reports | no |

That's why a normal user sees a clean console while a mod developer can crank up three extra levels of detail on demand.

## 4.2 `AddJSONLoaderStartupPhase` — The Careful Timing

**File:** `Subperipheral/JSONLoaderStartupPhase/Startup.cs`

This small class solves a subtle problem. When a game boots, every plugin's `Awake()` runs in quick succession — and plugins that load content *during* `Awake()` sometimes race each other. The Nightly instead waits for exactly the right moment.

How: Unity (the engine Inscryption runs on) has a "player loop" — the master to-do list the engine works through every frame and at startup, containing phases like `Initialization`, `Update`, and so on. This class:

1. Reads the current player loop with `PlayerLoop.GetCurrentPlayerLoop()`.
2. Builds a brand-new phase entry whose callback is `ExecuteStartupPhase`.
3. Uses a recursive `InsertAfter()` method to splice that entry into the loop **immediately after Unity's `Initialization` phase** — per the changelog, this is intended to run after all plugins' `Awake()` work has resolved and before any `Start()` methods run.
4. Writes the modified loop back with `PlayerLoop.SetPlayerLoop()`.

A one-shot guard (`hasPhaseExecuted`) makes sure the phase runs exactly once, then removes itself from further consideration. If the insertion fails or the callback throws, you get a clear error instead of a silent broken load. For a new-user translation: *the Nightly politely waits until every other mod has unpacked its bags before it starts building your cards.*

## 4.3 `DefineConfiguration` — The Settings

**File:** `Subperipheral/JSONLoader_Configuration/DefineConfiguration.cs`

BepInEx gives every plugin a config file; this class defines the Nightly's seven settings (stored in `BepInEx/config/Chaosyr.MADH95.Inscryption.JSON.CSVLoader.cfg`). Every one is defined with a friendly description that becomes in-file documentation:

| Section | Setting | Default | What it does |
|---|---|---|---|
| Configuration | JSON Loading Origination Path | `Scripts, Plugins/Scripts, Cards, Plugins/Cards` | A comma-separated list of folder names (relative to each mod's own folder under `plugins`) that get recursively scanned for JSON |
| Configuration | CSV Loading Origination Path | `Sheets, Plugins/Sheets` | Same idea, for future CSV files |
| Configuration | Schema Save Path | `/Schemas` | Where generated schema files are written, relative to the DLL; `../` climbs up a folder |
| Logging | Show Verbose Logging | false | Enables the Debug level |
| Logging | Show Additional Information | false | Enables deeper error explanations — "a modmakers tooling" |
| Logging | Show Summary Information | false | Prints property descriptions during linting |
| Compatibility | Recursively Scan At Plugin Level | false | Scans each mod's entire folder instead of just the configured paths — for older mods with different layouts; off by default to keep load times fast |

## 4.4 `FindFiles` — The Mailroom

**File:** `Peripheral/FILE_Loader/FindFiles.cs`

This class answers "which files exist and whose are they?" Its entry point, `FindFilesToLoad()`, works like this:

1. **Locate itself.** It takes the DLL's own location on disk and calls a helper, `FindElementInPath()`, which walks *up* the folder hierarchy one level at a time until it finds a folder named `BepInEx`. (If it can't, you get a gently-worded error — the code even muses "Not sure how this is even running right now" — plus an extended explanation telling you the plugin probably isn't inside the plugins folder.) From there it goes one level down into `plugins`.
2. **Visit each mod folder.** Every subfolder of `plugins` is treated as one mod ("plugin").
3. **Scan the right places.** For each mod, it splits the configured path list on commas, normalizes `/` to the platform's folder separator, and if such a folder exists, recursively collects every file inside it. (If the compatibility toggle is on, it instead grabs everything in the mod's folder, recursively.)
4. **…and if nothing matches, sweep everything.** Since 0.1.3 ([commit `7e8e246`](https://github.com/MADH95/JSONLoader/commit/7e8e246e0189ac79265de96c7795b483713d3cbd), which shipped in that release) there's a backup: if *none* of the configured folders exist inside a mod's folder, the finder logs that it's switching to a recursive scan "because none of the specified folders exist" and searches the mod's entire folder tree anyway. In other words: mods that ignore the recommended `Scripts`/`Cards` layout no longer silently load nothing — the finder now meets them halfway. The same fallback exists independently for CSV paths.
5. **Sort the mail.** Each found file passes through `HandleJSONFile()` or `HandleCSVFile()`, which:
   - checks the extension, case-insensitively — `.jldr`, `.jldr2`, `.jldr3` for JSON, `.csv` for spreadsheets;
   - skips anything ending in `_example` (that's how bundled example files stay inert);
   - drops the file into the matching list on `LoadFiles` — **tagged with the mod folder it came from**, as a `(plugin, file)` pair. That tag is what makes later stages resolve your artwork paths and error messages relative to *your* mod, not someone else's.

## 4.5 `LoadFiles` — The Dispatcher

**File:** `Peripheral/FILE_Loader/LoadFiles.cs`

The simplest class, and deliberately so. It holds the four buckets `FindFiles` filled — `JLDRFiles`, `JLDR2Files`, `JLDR3Files`, `CSVFiles` — and its `LoadFoundFiles()` is just a clean handoff:

1. `ReadDocumentationFile.FetchDocFile()` — load the documentation (next classes explain why).
2. Every `.jldr` file is appended to `Cores.JSONLoaderV1Support.Utilities.CardUtils.CardsToLoad`, then `HandleCards()` runs.
3. Every `.jldr2` file likewise goes to the V2Support core, then its `HandleCards()` runs.
4. `.jldr3` and `.csv` loops exist but are **empty** — visible placeholders for what's coming. Seeing them in the code is the clearest possible statement of the roadmap.

The plugin entry then logs every loaded card's name, separately for V1 files and V2 files, and announces "Finished Loading JSONLoader, JSONLoader2, JSONLoader3 and CSVLoader."

## 4.6 Inside a Core: Schemas, Utils, and Objects

This is where a file becomes game content. The V1 core (`JSONLoaderV1Support`) is the fully-read example; V2 follows the identical pattern with the flattened `.jldr2` field set.

*Update — it has.* Release 0.1.2 quietly added a second trio to the V2 core — `Schemas/Deck.cs`, `Utilities/DeckUtils.cs`, and `Objects/DeckObject.cs` — as fully written but commented-out code; release 0.1.3 switched it on. `LoadFiles` now routes any `.jldr2` file whose name ends in `_deck` to `DeckUtils.StarterDecksToLoad`, and after handling cards it calls `DeckUtils.HandleDecks()` — the same WriteSchema → LoadSchema → Lint pipeline as cards, pointed at the `Deck` schema. The unlock was InscryptionAPI 2.24.1, which the Nightly now depends on for `StarterDeckManager.New` (Part 9.2 documents the deck classes function by function). The per-format recipe has now officially scaled beyond cards.

### `Schemas/Card` — the single source of truth

**File:** `Cores/JSONLoaderV1Support/Schemas/Card.cs`

A plain C# class with one field per JSON field: `name`, `displayedName`, `description`, `metaCategories`, `temple`, `baseAttack`, `baseHealth`, `bloodCost`, `bonesCost`, `energyCost`, `gemColors`, `tribes`, `traits`, `abilities`, `specialAbilities`, `evolution`, `tail`, `iceCube`, `texture`, `decals`, and so on. Each field carries:

- a **documentation comment** carrying *both* the original V1-era description and the new V3 rewrite (a nice touch: history is preserved inline), and
- a **`[Tooltip]` attribute** encoding the validation rules in a mini-language, e.g.:

```csharp
[Tooltip("REQUIRED | MinimumLength(1) | Pattern(^[a-zA-Z\\d_]+$)")]
public string name;

[Tooltip("Default(Vanilla) | Enums(Vanilla, Simple, Intermediate, Advanced)")]
public string cardComplexity;
```

Nobody writes schema files by hand — the class *is* the schema, wearing C# clothes.

### `Utilities/CardUtils` — the conveyor belt

**File:** `Cores/JSONLoaderV1Support/Utilities/CardUtils.cs`

`HandleCards()` is the pipeline operator. For the batch of files it was handed:

1. `WriteSchema.WriteJSONSchema<Card>("JSONLoaderV1")` — generate the schema file.
2. `LoadSchema.FindAndLoadSchema<Card>("JSONLoaderV1")` — read it back.
3. For each file: `LintingTools.LintAgainstSchema<Card>(file, Schema, "JSONLoaderV1")`. If it returns `check == false`, the file is **skipped with an explanation** — the rest of the mod still loads. (V2 famously had the opposite failure mode: one bad sigil file could stop everything, a bug it explicitly patched in 2.6.0.)
4. Survivors go to `Parse()`.

`Parse()` is deliberately old-school and readable: it declares a local variable for every field with its default (`temple = "Nature"`, `baseHealth = 1`, `cardComplexity = "Vanilla"`…), then walks the linter's output — a list of `(depth, propertyName, propertyValue)` tuples — matching each top-level property by name. Strings get unquoted, ints get parsed, arrays get exploded via `LintingTools.GetArrayItems()`, and nested objects (`evolution`, `tail`, `iceCube`, custom abilities) get their properties dug out with `GetObjectProperties()` and packed into small helper classes (`EvolveData`, `TailData`, `IceCubeData`, `AbilityData`). Every single match logs a Debug line naming the file, the mod, the field, and the value — that's the verbose logging you can switch on.

Finally it constructs a `CardObject` from all those values and asks it to convert itself.

### `Objects/CardObject` — the builder

**File:** `Cores/JSONLoaderV1Support/Objects/CardObject.cs`

`ConvertCardObjectToCardInfo()` has two completely separate modes:

**Edit mode** — if `fieldsToEdit` is non-empty, you're modifying an existing game card. As of 0.1.2, the class looks up your `name` (with the loader's own `PluginGuid` prefix stripped — V1 doesn't have a `modPrefix` field, so every V1 card is prefixed with the loader's GUID) in InscryptionAPI's `CardManager.BaseGameCards`, falling back to `CardManager.NewCards` for cards added by other mods, then applies **only the fields you listed** in `fieldsToEdit` — a surgical `if (fieldsToEdit.Contains("displayedName")) info.displayedName = displayedName;` for every property. (Earlier nightlies searched `AllCardsCopy`, which turned out to be a read-only snapshot; the 0.1.2 changelog switched lists so edits actually take.) Misspelled enum values fail here loudly rather than corrupting the card.

**Create mode** — otherwise, it's a new card, built with one call:

```csharp
info = CardManager.New(JSONLoader3.PluginGuid, name, displayedName,
                       baseAttack, baseHealth, description);
```

`CardManager.New` is InscryptionAPI's card factory — it registers the card under the Nightly's GUID so the game knows it's modded. Then the setters cascade: abilities and tribes are converted from strings into game enums (`Enum.Parse`), and portraits are loaded through `ScanImages` and attached with `SetPortrait`, `SetEmissivePortrait`, `SetPixelPortrait`. Evolve, tail, and ice-cube references get one clever piece of handling: if the target card was *itself loaded by JSONLoader* (i.e. it exists under the Nightly's GUID prefix), the reference is rewritten to `PluginGuid + "_" + evolution.name` so it points at the right modded card — otherwise it's passed through as a vanilla name.

The finished `CardInfo` is added to `allJLDRCards`, exposed publicly as a read-only `allJLDRCardsPublic` — so other mods can query every card JSONLoader created (and from 0.0.5, the list updates automatically as cards load).

## 4.7 `WriteSchema` + `TooltipDisector` — The Rulebook Writer

**Files:** `Peripheral/JSON_SCHEMA/WriteSchema.cs`, `Peripheral/Tooltip_Parser/TooltipDisector.cs`

Together these two implement the Nightly's best idea. `WriteJSONSchema<Card>(loaderName)` writes a genuine [JSON Schema](https://json-schema.org) document (draft-04, with the repo URL as its `$id`) by **reflecting over the schema class**:

1. `CreateSchemaDirectors` / `CreateAndOpenSchema` — make `Schemas/<LoaderName>/` next to the DLL and open a file named like `JSONLoaderV1_Card_Schema.json`.
2. Write the header: `$schema`, `$id`, title, description, `type: object`, and `additionalProperties: false` (unknown fields are errors — that's how typos get caught instead of silently ignored).
3. `GetToolTips(fields)` — pull every field's `[Tooltip]` string and dissect it (that's `TooltipDisector`'s job — it splits on `|` delimiters, respecting `|` inside regexes, and parses each `Name(value)` pair).
4. `GetRequired(...)` — every field whose tooltip contains `REQUIRED` goes into the schema's `required` array.
5. `GetWritable(...)` — every field *not* marked `EXCLUDED` gets written, with the writer dispatching on the field's C# type: `HandleString` (emits type, default, pattern, enum, minimum length), `HandleInt` (`minimum`, `maximum`, `default`), `HandleBoolean`, `HandleStringArray` (item type, uniqueness, enums, `AnyOf` variants), `HandleObjectArray`, and `HandleObject` for nested classes.
6. Nested objects recurse through `RecursiveWrite` — a sub-object like V1's `evolution` gets its own full sub-schema, generated from the `EvolveData`-shaped class.

The `TooltipDisector` mini-language, for the record, supports: `REQUIRED`, `EXCLUDED`, `MinimumLength`, `Pattern`, `Items`, `ItemType`, `Enums`, `UniqueItems`, `Default`, `Minimum`, `Maximum`, `AdditionalProperties`, and `AnyOf` (which has its own little sub-syntax for "any of these variations are okay"). The docs note that adding a new rule means adding handling in both the schema writer and the linter — the two sides of the contract.

Because the human descriptions also live on these same fields, the generated schemas come out fully documented: field rules and field explanations are generated from one place, so they're much less likely to drift apart (unlike V1's hand-written docs and V2's manually-maintained schema files).

## 4.8 `LoadSchema` — The Librarian

**File:** `Peripheral/JSON_SCHEMA/LoadSchema.cs` (~2 KB)

The quiet partner: reads the schema file `WriteSchema` just produced back into a list of lines, so the linter can work against it. Keeping schema writing and schema loading as separate steps makes the pipeline easier to reason about — in the current flow, the schema is generated first, then loaded for linting.

## 4.9 `LintingTools` — The Inspector

**File:** `Peripheral/JSON_LINT/LintingTools.cs` (~75 KB — the project's largest file, and its pride: changelog 0.0.3 announces "MADE A FULL FLEDGED JSON LINTER")

This is a hand-built JSON validator — not a library call, actual from-scratch parsing, tuned to give *helpful* errors. Its public face is:

```csharp
LintAgainstSchema<T>(file, schemaLines, loaderName)
    → (List<(int depth, string propertyName, string propertyValue)> validatedJSON, bool check)
```

Internally, the work divides into two families of methods:

**Dissection (reading your file):**
- `LoadInJSONItem` — reads the raw file into lines.
- `DisectedJSON` — the core tokenizer: walks the JSON character by character, tracking brace/bracket depth, producing the `(depth, propertyName, propertyValue)` tuples every later stage consumes.
- `GetObjectProperties` / `GetArrayItems` — explode nested objects and arrays into the same tuple form.
- `GetTraversalPath` — builds a human-readable path like `cards[0].evolution.turnsToEvolve` so an error can tell you *where* in the file the problem is.

**Schema queries (reading the rulebook):**
- `GetJSONSchemaProperty` / `DigThroughSchemaFindRelevant` — find the schema section governing a given property, even nested inside arrays.
- `GetRequiredFromSchema` — the list of mandatory fields (your file's "you must fill these in" list).
- `AllowExtraFieldsCheck` — whether unknown fields are tolerated.
- `GetAnyOfSchemas` — the multiple-choice variations.

**Validation (comparing the two):**
- `ValidatePropertyAgainstSchema` — the dispatcher, matching each property to its schema entry.
- `ValidateString`, `ValidateInteger`, `ValidateBoolean`, `ValidateObject`, `ValidateArray`, `ValidateAnyOf` — the per-type checkers. This is where the tooltip rules get enforced: a `Pattern` mismatch reports the regex; an `Enums` violation lists the legal values; a `Minimum` breach names the floor; an array with `UniqueItems(true)` catches duplicates.

The output philosophy is visible in the method signatures: every validator takes the `file` (and often the schema file) so its error messages can name both. A failure tells you the file, the field, the traversal path, what was expected, and — with AdditionalInformation/Summary logging on — how to fix it and where to read more. That is a night-and-day change from V1's "guess which field you typo'd."

## 4.10 `ReadDocumentationFile` — The Memory

**File:** `Peripheral/XML_Parser/ReadDocumentationFile.cs`

A small but architecturally lovely piece. When the project builds, the C# compiler (with `GenerateDocumentationFile` enabled in the csproj) emits an XML file alongside the DLL containing every `///` documentation comment in the source. This class loads that XML at runtime and provides lookups:

- `FetchDocFile` — read the whole XML doc file into memory.
- `GetInfo<T>(fieldName)` — compute the namespace/class/field coordinates for a field.
- `FetchItemSummary` — pull the full doc-comment text for a field.
- `GetJSONSummary` — same, with `EscapeJSON` applied so the text can be embedded inside a generated schema.

Result: when `WriteSchema` documents the `temple` field, the description in the schema *is* the documentation comment the developer wrote above `public string temple;` — automatically. Schema documentation therefore follows the code comments (the comments themselves, of course, still have to be written well).

## 4.11 `ScanImages` — The Art Department

**File:** `Peripheral/ImageHandling/ScanImages.cs`

`ParseImage(plugin, imagePath)` accepts artwork in three forms, chosen by inspection:

1. **Base64-embedded** — strings beginning `data:image/png;base64,` or `base64:`. `GetTextureFromBase64` decodes the text straight into a `Texture2D`. No image file needed at all; useful for keeping art inside your JSON.
2. **Bare filename** — anything without a `/`. `GetSpriteFromFileName` recursively searches the mod's own folder for a matching PNG, then loads it (`LoadCustomPNG` → `LoadCustomTexture` → `GetCustomImage` → converted to a Sprite via InscryptionAPI's texture helpers).
3. **Relative path** — paths with `/` (descend) or `../` (ascend), resolved against the mod folder: `Artwork/Cards/bear.png`.

The README documents the exact regex the linter uses to pre-validate these strings — the same three-form logic, enforced before the file system is ever touched.

## 4.12 The Legacy Side: `JSONLoaderOld` (V1/V2 Reference Code)

The old codebase kept in the repo is worth a guided tour too, since it's where V3's remaining features will come from:

- **`V1Code/`** — the original implementation: `JSONParser.cs` (built on the TinyJson library — a contrast with V3's hand-rolled linter), data classes (`CardData`, `EvolveData`, `TailData`, `IceCubeData`, `AbilityData`, `SpecialAbilityData`), utilities (`Dictionaries.cs`, `IDUtils.cs`, `ErrorUtils.cs`), and the original `Plugin.cs` entry point.
- **`V2Code/`** — the V2 feature surface: `CardSerializeInfo.cs` (the `.jldr2` card model), plus `EncounterData`, `TribesData`, `TraitsData`, `MaskData`, `RegionDataSerializeInfo`, `StarterDecksData`, `GramophoneData`, `LanguageData`, `HotkeyController` (Shift+R reload and the export hotkey live here), and a `TalkingCards/` subsystem.
- **`Configils/`** — the sigil-without-code system: `SigilData.cs` and `AbilityBehaviourData.cs` (the trigger → action model), a large `SubData/` folder with one class per action (`buffCards`, `transformCards`, `drawCards`, `damageSlots`, `changeAppearance`, `strafeData`, `gainCurrency`, …), `Interpreter.cs` (NCalc expression evaluation), `ConfigilFunctions/` (custom functions like `hasAbility()`, `random()`, `setVar()`), and `SigilCode/Patches/` — Harmony patches into game methods that fire those triggers. Plus `Data Classes/Helpers/SacrificeHelper.cs`, coroutines, and cached card data for performance.
- **`API/JSONLoaderAPI.cs`** — the C# surface other mods coded against: `AddCard`/`AddCards` (parse JSON straight into the game), `RemoveCard(s)`, `ParseCard(s)` (parse without registering), `ConfigilAction` registration (mods adding their own Configil actions), a `ModifyVariableList` event, and `customFileExtensionExceptions` (mods telling JSONLoader to ignore certain files). All of this will need a V3 successor eventually — one reason the plugin GUID stability is explicitly promised.

---

# Part 5: The File Formats in Detail

## `.jldr` (V1) — nested style

```json
{
    "name": "MyMod_Gorilla",
    "displayedName": "Gorilla",
    "description": "Big and angry.",
    "temple": "Nature",
    "baseAttack": 2, "baseHealth": 3,
    "bloodCost": 2,
    "abilities": ["Flying"],
    "evolution": { "name": "Silverback", "turnsToEvolve": 1 },
    "tail": { "name": "GorillaTail", "tailLostPortrait": "tailless.png" },
    "iceCube": { "creatureWithin": "FrozenGorilla" },
    "texture": "gorilla.png"
}
```

Custom abilities are separate objects (`customAbilities` with `name` + `GUID` pairs) rather than mixed into the main lists.

## `.jldr2` (V2) — flattened style

```json
{
    "name": "Gorilla", "modPrefix": "MyMod",
    "evolveIntoName": "Silverback", "evolveTurns": 1,
    "tailName": "GorillaTail", "tailLostPortrait": "tailless.png",
    "iceCubeName": "FrozenGorilla",
    "abilities": ["Flying", "ATS.Deathburst"]
}
```

The full field reference from the [Nightly README](https://github.com/MADH95/JSONLoader/blob/Refactor-JSONLoader-3/JSONLoader3/README.md): identity (`fieldsToEdit`, `name`, `modPrefix`, `displayedName`, `description`), classification (`metaCategories`, `cardComplexity`, `temple`), stats (`baseAttack`, `baseHealth`, `hideAttackAndHealth`), costs (`bloodCost`, `bonesCost`, `energyCost`, `gemsCost`), characteristics (`specialStatIcon`, `tribes`, `traits`, `abilities`, `specialAbilities`, `appearanceBehaviour`), evolution (flattened, above), behavior (`flipPortraitForStrafe`, `onePerDeck`, `extensionProperties`), and textures — `texture`/`emissionTexture`/`altTexture`/`altEmissionTexture` at 114×94, `pixelTexture` at 41×28 (Act 2's pixel style), `titleGraphic` at 113×28 (the tentacle-card name cover), `decals` at 125×190. All textures accept a path or base64.

Two conventions matter for compatibility: modded enums are referenced as `GUID.Name` (e.g. `ATS.Deathburst`), and card names as `[modPrefix]_[name]` — the prefix exists so two mods can both have a "Gorilla" without colliding. As of 0.1.2, `modPrefix` is no longer required: leave it out and the Nightly falls back to your plugin's own GUID as the prefix. Name-reference fields in the schemas can also now validate against base-game card names, so the linter can flag a card reference it doesn't recognize before the game ever sees it.

## `.jldr3` and `.csv`

Declared but not yet implemented — empty dispatch loops and csproj placeholder folders in the code, and two empty documentation sections in the README, waiting to be filled.

---

# Part 6: Build, Release, and Versioning

From [`JSONLoader3.csproj`](https://github.com/MADH95/JSONLoader/blob/Refactor-JSONLoader-3/JSONLoader3/JSONLoader3.csproj) and the changelogs:

- **Toolchain:** modern .NET SDK-style project targeting .NET Framework 4.7.2, Unity 2019.4.24 modules, with NuGet packages for `BepInEx.Core 5.4.21`, `API_dev-API 2.24.1` (InscryptionAPI — raised from 2.24.0 in 0.1.3 to enable starter-deck support), `Cecil.ANSI_Utils 2.0.0` (the color/logging library), and `BepInEx.AssemblyPublicizer` (a tool that unlocks the game's private internals for the mod to use).
- **Thunderstore metadata lives in the project file itself:** package name `JSON_and_CSV_Loader_Nightly`, release mode `Prerelease`, dependency strings naming BepInExPack 5.4.2305, MonoMod Loader 1.0.0, API 2.24.1, the Cecil Libraries package, and the ANSI Mod. A `StripAllNuGetFromPublish` build step prunes everything but the mod's own DLL from output.
- **Versions:** published Nightlies so far are 0.0.1 → 0.1.3. The milestones: 0.0.3 (schema loader, the linter, image scanning, working `.jldr` support — "the beginning of Nightly Releases"), 0.0.6 (`.jldr2` cards fully implemented), 0.1.0 (PlayerLoop startup phase, modded-enum fix), 0.1.1 (the old-loader shell), and 0.1.2 (September 13, 2026: `modPrefix` now optional with GUID fallback, card editing switched from the read-only `AllCardsCopy` list to the editable `BaseGameCards`/`NewCards` lists, schema name-validation against base-game card names, a couple of linter fixes, and the dormant starter-deck groundwork). Then 0.1.3 (September 15 UTC / September 14 EDT, 2026) delivered: **JLDR2 starter deck support** (the dormant trio switched on, with the InscryptionAPI dependency raised to 2.24.1 for it); the `FindFiles()` recursive-scan fallback from [commit `7e8e246`](https://github.com/MADH95/JSONLoader/commit/7e8e246e0189ac79265de96c7795b483713d3cbd); `ToLower()` properly applied to `AnyOf` schema types (so generated schemas stay valid even when an annotation's Type is written capitalized); four example `.jldr2` cards and one example starter deck (plus example artwork) added to the package; two new README documentation sections ("Fields To Edit" and "Extension Properties"); and the README's wiki links corrected to the Nightly wiki (Part 10.1). The 0.1.3 changelog also settles the old C# API's fate: it "cannot be implemented into the new design because it lacks the fields necessary," so "the old endpoints will not exist" — file loading is unaffected. The cadence is maintainer-availability-based but explicitly faster than the main API, "that way you can test features in advance."
- **Where things go for users:** the Nightly is installed like any Inscryption mod — mod manager (Thunderstore Mod Manager, Gale, r2modman) or manually into `BepInEx/plugins`, with full instructions in the README covering Windows, Steam Deck, Mac/Linux, and Xbox Game Pass installs.

---

# Part 7: Summary — The Answers in Brief

**Question 1 (structure):** The Nightly is a clean, modular rewrite: a `JSONLoader3` core built from per-format "Cores" (definition/utilities/builder trios for `.jldr` and `.jldr2` today), shared "Peripheral" machinery (file discovery, schema generation, a hand-built linter, tooltip parsing, XML doc reading, image handling), a "Subperipheral" layer (PlayerLoop-timed startup, configuration), plus a preserved V1/V2 reference codebase and a decoy DLL that keeps the old stable loader from conflicting. Its defining architectural idea is that **one documented, annotated C# class per content type is the single source of truth** — schemas, validation, and documentation are all generated from it.

**Question 2 (friendly comparison):** V1 (2021) proved cards-from-text-files work, but only cards, in rigid folders, with unhelpful failures. V2 (2021 onward) made it the standard — nearly every content type, the Configil sigil system, hot-reload, and unified mod references — but validation stayed a manual website step, and the codebase grew into one giant project now frozen at bug-fix-only. The Nightly (2026) is the rebuild: fewer features *today* (cards and starter decks so far), but automatic per-file validation with field-level error messages, auto-generated documentation, smarter per-mod file discovery, color-coded multi-level logging, and a proper settings file — with `.jldr3`, the CSV loader, and the V2 feature surface all planned to arrive on this new foundation.

**Questions 3–16 (the follow-up round):** class names are decoded in Part 8, every function in every main class is documented in Part 9, the file-loading journey end-to-end is in Part 9.1, the wiki is mapped and deep-dived in Part 10, the new logo is read in Part 11, and the compatibility/editor/duplicates questions get practical answers in Part 12.

---

# Part 8: The Names, Decoded — What the Class Names Mean

*One honest caveat first: nothing in the source, changelogs, or README explicitly records why each name was chosen — so what follows is what the names signal, read against what the classes actually do. Where a name has an obvious plain-English or borrowed-from-elsewhere meaning, that's noted; nothing here is claimed as recorded maintainer intent.*

## 8.1 The three vocabulary layers

The Nightly's folder namespaces form a deliberate geography, and the metaphor is consistent:

- **`Cores`** — the engines. One folder per *file format generation*: `JSONLoaderV1Support`, `JSONLoaderV2Support`, plus placeholders for `JSONLoaderV3Support` and `CSVLoaderV1Support`. The word "core" says this is the heart of the operation — strip everything else away and these are what make cards exist. The "Support" suffix is the key semantic: these folders don't *contain* a version of JSONLoader, they *support* (load files written for) that generation of it. The Nightly is one program that speaks several file formats' languages.
- **`Peripheral`** — the word is borrowed from computing/biology: peripherals are the organs attached *around* a core that the core needs to function. Everything here (`FILE_Loader`, `JSON_SCHEMA`, `JSON_LINT`, `ImageHandling`, `Tooltip_Parser`, `XML_Parser`) is machinery **shared by all Cores** — a card, a future deck, a future encounter all get found, schema-checked, linted, and illustrated by the same equipment. Name a Core and the Peripherals serve it.
- **`Subperipheral`** — one step further out: `JSONLoader_Configuration` (and the startup-phase class). These are the settings and timing that shape how everything else behaves — present, load-bearing, but never touching content directly.

So the architecture literally spells out its own shape: **Subperipheral configures, Peripherals serve, Cores create.**

## 8.2 The three-part pattern inside every Core

Every Core contains the same trio of subfolders, and the names divide responsibility the way a factory floor does:

- **`Schemas`** — the blueprint. A plain C# class whose fields and `[Tooltip]` annotations define what a valid file looks like. "Schema" is the standard JSON-Schema-community word for "the description of a data shape."
- **`Objects`** — the materials. The in-memory shape your file becomes after parsing (`CardObject`, and — live since 0.1.3 — `DeckObject`). An "object" in the programmer's sense: a bundle of values with a name.
- **`Utilities`** — the workshop. The machinery that converts file → object → game content (`CardUtils`, `DeckUtils`). "Utils"/"Utilities" is the conventional name for a grab-bag of worker functions.

The pattern is a pipeline spelled as folders: **Schema defines it, Utilities process it, Objects carry it.**

## 8.3 Class-by-class

| Name | What it means / why it reads that way |
|---|---|
| `JSONLoader3` | The third generation of JSONLoader — and also literally the project/assembly name. The entry class carries the product's own name because it *is* the product. |
| `AddJSONLoaderStartupPhase` | Verb-first: its one job is to *add* a startup phase to Unity's player loop. Classes named after their single action. |
| `DefineConfiguration` | Verb-first again: *defines* the plugin's configuration entries at boot. |
| `FindFiles` / `LoadFiles` | Plain-English verb phrases — the mailroom (find) and dispatcher (load). Each name promises exactly one job, and each class keeps that promise. |
| `WriteSchema` / `LoadSchema` | Producer and consumer, named by direction: one *writes* the schema file to disk, the other *loads* it back. |
| `LintingTools` | "Lint" is a famous term from C-language tooling: lint picks the small fluff off fabric, and a linter picks small errors off code before they become big ones. This class is the project's hand-built linter — the changelog announces it proudly as "A FULL FLEDGED JSON LINTER." |
| `TooltipDisector` | The `[Tooltip("…")]` strings on schema fields get cut apart — *dissected* — into individual tokens (REQUIRED, MinimumLength, Pattern…). The spelling in code is "Disector," which reads as "dissector" minus an s; its own doc comment says it "handles Tooltip Dissection." |
| `ReadDocumentationFile` | Literal: reads the compiler-generated XML documentation file (`JSONLoader3.xml`) that ships beside the DLL, so doc comments become schema descriptions. |
| `ScanImages` | Literal: scans the disk (or decodes base64) for images and turns them into game sprites. |
| `CardObject`, `DeckObject` | "An object representing a card/deck" — the in-memory data shape between parsing and game registration. |
| `CardUtils`, `DeckUtils` | The worker classes that shepherd cards/decks through write-schema → lint → parse → convert. |
| `JSONLoaderOld` | The retired V1/V2 codebase, kept in the solution for reference. "Old" as in: preserved, not deleted, but no longer the future. |
| `JSONLoaderOld-ShellProject` | "Shell" in the decoy sense — an empty husk bearing the old plugin's identity (same GUID, same DLL filename) with none of its behavior. BepInEx refuses to load two plugins with one GUID, so the shell crowds out the real V2 loader. |
| `JSONLoaderAPI` (legacy) | The public C# surface other mods called in V2 — AddCard, ParseCard, ConfigilAction. "API" = the contract other programs code against. |
| `.jldr` / `.jldr2` / `.jldr3` | The file extensions *are* the naming system: **J**SON**L**oa**D**e**R**, suffixed with the generation that understands it. A file's extension literally tells you which Core will handle it. |
| `Chaosyr.MADH95.Inscryption.JSON.CSVLoader` | The plugin GUID: current maintainer (Chaosyr), original author (MADH95), game, and function — JSON *and CSV* loading, announcing the CSV future in the identifier itself. |

---

# Part 9: Files and Functions In Depth

## 9.1 The full journey of one file

Follow one card — `MyMod/Scripts/Gorilla.jldr2` — from game launch to playable card. Every step below is a function you can find in the reference tables in 9.2.

1. **Boot.** BepInEx scans `BepInEx/plugins`, finds the Nightly's DLL, and calls its `Awake()`. `Awake()` does almost nothing: it stores the logger, hands `JSONLoaderStartupPhase()` to `AddJSONLoaderStartupPhase.Install()` as a callback, and logs that the phase is armed — no config read, no content touched. `Install()` splices a new phase into Unity's player loop, right after `Initialization`.
2. **The pause.** The inserted phase fires at a moment that is *intended*, per the changelog, to fall after all plugins' `Awake()` work — including mods that register sigils, tribes, and abilities with InscryptionAPI — and before any `Start()` methods run. When it fires, `ExecuteStartupPhase()` checks its one-shot guard, confirms a callback is assigned (a clear error if not), and invokes `JSONLoaderStartupPhase()` inside a try/catch. That's the entire point of the PlayerLoop trick: by the time JSONLoader reads your files, every custom ability your card references should already exist.
3. **The sweep.** `FindFiles.FindFilesToLoad()` walks *up* from its own DLL to find the `BepInEx` folder, then walks *down* into `plugins`. Each subfolder = one mod. For your mod it checks the configured paths (`Scripts`, `Plugins/Scripts`, `Cards`, `Plugins/Cards` by default) — your `Scripts` folder matches, so every file inside is collected recursively. *(Since 0.1.3: if none of the configured folders exist in a mod's folder, the finder falls back to scanning that mod's whole folder tree.)* Every file passes through `HandleJSONFile()`: extension checked case-insensitively, `_example` files skipped, and the survivor dropped into `LoadFiles.JLDR2Files` — tagged `(plugin, file)` so every later error message and artwork lookup knows it's *yours*.
4. **Dispatch.** `LoadFiles.LoadFoundFiles()` runs: first it loads the XML documentation file (`ReadDocumentationFile.FetchDocFile`), then hands the `.jldr` list to the V1 core's `CardUtils.HandleCards()` and the `.jldr2` list to the V2 core's `CardUtils.HandleCards()` — except `.jldr2` files whose names end in `_deck`, which since 0.1.3 are routed to `DeckUtils.HandleDecks()` right after the cards. (The `.jldr3` and CSV loops remain empty placeholders.)
5. **Schema writing.** Your card's `HandleCards()` call begins with `WriteSchema.WriteJSONSchema<Card>("JSONLoaderV2")`: reflection walks the `Schemas/Card` class, `TooltipDisector` dissects each field's `[Tooltip]` into rules, `ReadDocumentationFile` contributes the doc-comment descriptions, and a JSON Schema (draft-04) is written to `BepInEx/plugins/<loader folder>/Schemas/JSONLoaderV2/JSONLoaderV2_Card_Schema.json`. The schema is regenerated from the current annotated schema classes on every load, so it's much less likely to drift out of sync with the code than a hand-maintained static file — though it still only reflects the annotations, tooltips, and doc comments as they're actually written.
6. **Schema loading.** `LoadSchema.FindAndLoadSchema<Card>()` reads that file straight back in, line by line — the linter's rulebook.
7. **Linting.** For each file, `LintingTools.LintAgainstSchema<Card>()`: reads your JSON, flags trailing commas, dissects it into `(depth, name, value)` triples (`DisectedJSON`), checks every field exists in the schema (with a camelCase suggestion if you mis-cased it), ticks off every REQUIRED field, and validates each value's type, pattern, length, enum membership, and uniqueness (`ValidateString/Integer/Boolean/Object/Array`). A schema or property validation failure produces a specific error, a suggestion, and the exact file path — and the file is skipped, not half-loaded (the shown trailing-comma check logs the issue before continuing; it's the validation failures that definitely skip the file). *(The linter even tells you where the schema lives and recommends a JSON editor — see Part 12.)*
8. **Parsing.** Clean files go to `CardUtils.Parse()`, which walks the validated triples and fills local variables field by field — `name`, `modPrefix`, stats, abilities — with defaults applied where the schema allows.
9. **Building.** The values become a `CardObject`; `ConvertCardObjectToCardInfo()` runs. With `fieldsToEdit` empty it's create mode: `CardManager.New(modPrefix, ...)` registers a brand-new card under your prefix, with V2 reference fields applied by the V2 builder — `evolveIntoName` is looked up by name. With `fieldsToEdit` set it's edit mode: the existing card is found in `CardManager.BaseGameCards` (falling back to `NewCards`) and only the listed fields are overwritten.
10. **Art.** Every texture field goes through `ScanImages.ParseImage()`: base64 strings are decoded; bare filenames trigger a recursive hunt through your mod's folder; relative paths are resolved against it. A missing image yields a blank 114×94 sprite plus an error — never a crash.
11. **Registry.** The finished `CardInfo` is added to InscryptionAPI's card manager (so the game can draw it) *and* to `CardUtils.allJLDR2CardsPublic` — the read-only collection other mods can query for "every card JSONLoader made."

## 9.2 Function reference

Signatures below are simplified for readability (generics shown as `<T>`); behavior summaries come from reading the source.

### `JSONLoader3` — [source](https://github.com/MADH95/JSONLoader/blob/Refactor-JSONLoader-3/JSONLoader3/JSONLoader3.cs)

| Function / member | What it does |
|---|---|
| `Awake()` | BepInEx's entry point. Stores the logger, assigns the startup callback, installs the phase. Deliberately lazy — no config, no content; real work waits for the PlayerLoop. |
| `JSONLoaderStartupPhase()` | The callback the player loop runs at the chosen moment — the whole pipeline in one method: `DefineConfiguration.DefineConfigs` (settings), `FindFiles.FindFilesToLoad()` (discovery), `LoadFiles.LoadFoundFiles()` (loading), then a by-name log line for every card each core created. |
| `FormatLogger(level, source, message)` | The project's single logging door. Routes by level to the right color and BepInEx log level. Levels and their looks: **Error** (double-underlined bright red), **Warning** (underlined bright yellow), **Information** (bold, pale gold #230), **Debug** (dulled gray #248, only when verbose is on), **ExtendedInformation** (italic gold #228), **SummaryInformation** (framed pink #219). Every message is prefixed with its *source class*, so a log line tells you both what happened and which organ said it. |
| `LogToBepInExFile(level, source, message)` | The sink under `FormatLogger` — writes into BepInEx's own LogOutput.log with matching severity. |

### `AddJSONLoaderStartupPhase` — [source](https://github.com/MADH95/JSONLoader/blob/Refactor-JSONLoader-3/JSONLoader3/Subperipheral/JSONLoaderStartupPhase/Startup.cs)

| Function / member | What it does |
|---|---|
| `Install()` | Grabs the current player loop (`PlayerLoop.GetCurrentPlayerLoop()`), builds a new phase whose callback is `ExecuteStartupPhase`, splices it after the `Initialization` phase, writes the loop back. If something's missing it logs a clear error instead of failing silently. |
| `ExecuteStartupPhase()` | The phase's body: flips the one-shot `hasPhaseExecuted` guard, checks that a callback is assigned (clear error if not), then invokes `OnStartupPhaseExecuted` inside a try/catch so an exception produces a logged error rather than a broken boot. It doesn't load anything itself — the callback it fires does. |
| `InsertAfter(subsystem, target, toInsert)` | Recursive helper: walks a `PlayerLoopSystem` tree looking for the subsystem named `Initialization`, inserts the new entry after it, and rebuilds the tree upward. |
| `OnStartupPhaseExecuted` (property) | The `Action` property that `Awake()` assigns `JSONLoaderStartupPhase` to — the indirection that lets the plugin class own the pipeline while this class owns the timing. |
| `hasPhaseExecuted` (field) | The one-shot boolean. |

### `DefineConfiguration` — [source](https://github.com/MADH95/JSONLoader/blob/Refactor-JSONLoader-3/JSONLoader3/Subperipheral/JSONLoader_Configuration/DefineConfiguration.cs)

| Function / member | What it does |
|---|---|
| `DefineConfigs(config)` | Binds seven `ConfigEntry`s to `Chaosyr.MADH95.Inscryption.JSON.CSVLoader.cfg`: `JSONLoadingPaths` (default `Scripts, Plugins/Scripts, Cards, Plugins/Cards`), `CSVLoadingPaths` (`Sheets, Plugins/Sheets`), `SchemaSavePath` (`/Schemas`), `ShowVerboseLogging`, `ShowAdditionalInformation`, `ShowSummary`, `toggleRecursiveOnPlugin`. Every other class reads these statics live. |

### `FindFiles` — [source](https://github.com/MADH95/JSONLoader/blob/Refactor-JSONLoader-3/JSONLoader3/Peripheral/FILE_Loader/FindFiles.cs)

| Function | What it does |
|---|---|
| `FindFilesToLoad()` | The sweep (Part 9.1 step 3): find BepInEx, iterate mod folders, check configured paths per mod, and — since 0.1.3 — recursively scan the mod's whole folder if no configured path exists. Also emits the friendly "missing plugins folder" and "not sure how this is even running" errors. |
| `HandleJSONFile(file, plugin)` | Filter + sorter: extension must be `.jldr`/`.jldr2`/`.jldr3` (case-insensitive), `_example` files are skipped, and the file lands in the matching `LoadFiles` list tagged with its mod folder. |
| `HandleCSVFile(file, plugin)` | Same for `.csv` files (with its own `_example` skip). |
| `FindElementInPath(fullPath, toFind)` | Walks *up* a path one folder at a time until it hits the named folder (`BepInEx`); returns that prefix or `null`. How the plugin finds its bearings from anywhere in the plugins tree. |

### `LoadFiles` — [source](https://github.com/MADH95/JSONLoader/blob/Refactor-JSONLoader-3/JSONLoader3/Peripheral/FILE_Loader/LoadFiles.cs)

| Member | What it does |
|---|---|
| `JLDRFiles` / `JLDR2Files` / `JLDR3Files` / `CSVFiles` | Four `(plugin, file)` lists — the mail slots. The file finder fills them; nothing else touches the disk. |
| `LoadFoundFiles()` | First loads the XML docs (`ReadDocumentationFile.FetchDocFile`), then for each non-empty list hands it to the matching Core's `CardUtils.HandleCards()` — and since 0.1.3, `.jldr2` files whose names end in `_deck` are routed to `DeckUtils.StarterDecksToLoad` and handled by `DeckUtils.HandleDecks()` right after the cards. The JLDR3 and CSV loops remain empty placeholders, exactly as documented. |

### `CardUtils` (V1 and V2 cores are parallel) — [V2 source](https://github.com/MADH95/JSONLoader/blob/Refactor-JSONLoader-3/JSONLoader3/Cores/JSONLoaderV2Support/Utilities/CardUtils.cs)

| Function / member | What it does |
|---|---|
| `CardsToLoad` (list) | This core's incoming queue, filled by `LoadFiles`. |
| `allJLDR2Cards` / `allJLDR2CardsPublic` | Every successfully created card, internal and as a read-only public collection — the queryable "what did JSONLoader make" list. |
| `HandleCards()` | The conveyor belt: writes the schema, loads it, then for each file lints (`LintAgainstSchema`) and on success calls `Parse()`. |
| `Parse(JSONCard, file, pluginName)` | Walks the validated `(depth, name, value)` triples in a `switch`-style cascade over field names, filling locals with defaults where absent, then constructs a `CardObject` and calls `ConvertCardObjectToCardInfo()`. |

### `CardObject` (one per core) — [V2 source](https://github.com/MADH95/JSONLoader/blob/Refactor-JSONLoader-3/JSONLoader3/Cores/JSONLoaderV2Support/Objects/CardObject.cs), [V1 source](https://github.com/MADH95/JSONLoader/blob/Refactor-JSONLoader-3/JSONLoader3/Cores/JSONLoaderV1Support/Objects/CardObject.cs)

| Function | What it does |
|---|---|
| `CardObject(...)` constructor | Bundles every parsed field into one object, remembering `file` and `pluginName` for error and artwork messages. V2 stores the card's name as `modPrefix + "_" + name`; V1 has no `modPrefix` and always prefixes with the loader's own `PluginGuid`. |
| `ConvertCardObjectToCardInfo()` (V2) | The builder, two modes. **Edit** (`fieldsToEdit` non-empty): looks up `name` with `modPrefix + "_"` stripped in `CardManager.BaseGameCards`, falling back to `NewCards`, then applies only the listed fields via surgical `if (fieldsToEdit.Contains(...))` blocks — stats, costs, tribes, traits, abilities, portraits, `evolveIntoName`, even `extensionProperties`. **Create**: `CardManager.New(modPrefix, name, displayedName, baseAttack, baseHealth, description)`, resets every list to empty, refills them from the parsed strings, and attaches portraits via `ScanImages`. |
| `ConvertCardObjectToCardInfo()` (V1) | Same two modes, but keyed to the loader's `PluginGuid`: edits strip `PluginGuid + "_"`, creation calls `CardManager.New(JSONLoader3.PluginGuid, ...)`, and the nested `EvolveData`/`TailData`/`IceCubeData` blocks resolve into `SetEvolve`/`SetTail`/`SetIceCube` calls with GUID-prefix rewriting. |
| `GetEnumValue<T>(value)` (V2, private) | Small generic parser that turns a validated string into the right game enum (`Tribe`, `Ability`, `SpecialStatIcon`…) — so a misspelled value fails loudly right at the card, not silently downstream. |
| `AbilityData` / `SpecialAbilityData` / `EvolveData` / `TailData` / `IceCubeData` (V1 only) | Nested data classes for V1's nested ability/evolution/tail/ice-cube blocks. V2's flatter `.jldr2` model replaces them with plain fields (`abilities`, `evolveIntoName`, `tailName`, `iceCubeName`). |

### `DeckUtils` and `DeckObject` (V2 core, starter decks — live since 0.1.3) — [DeckUtils source](https://github.com/MADH95/JSONLoader/blob/Refactor-JSONLoader-3/JSONLoader3/Cores/JSONLoaderV2Support/Utilities/DeckUtils.cs), [DeckObject source](https://github.com/MADH95/JSONLoader/blob/Refactor-JSONLoader-3/JSONLoader3/Cores/JSONLoaderV2Support/Objects/DeckObject.cs)

| Function / member | What it does |
|---|---|
| `StarterDecksToLoad` (list) | The deck queue — every `_deck`-suffixed `.jldr2` file `LoadFiles` found, tagged `(pluginName, file)`. |
| `allJLDR2Decks` / `allJLDR2DecksPublic` | Every successfully created deck, internal and as a read-only public collection — the deck counterpart of the cards' queryable "what did JSONLoader make" list. |
| `HandleDecks()` | The cards' conveyor belt, copied for decks: writes the `Deck` schema, loads it, and for each queued file lints (`LintAgainstSchema`) and on success calls `Parse()`; a failed lint skips that file with `continue`, exactly like cards. |
| `Parse(JSONStarterDeck, file, pluginName)` | Walks the validated triples, pulls each deck out of the top-level `decks` array, and fills the seven deck fields (`fieldsToEdit`, `name`, `modPrefix`, `title`, `cards`, `iconTexture`, `unlockLevel`) with defaults where absent. An empty `modPrefix` falls back to the loader's own GUID — the same convention cards adopted in 0.1.2. Each deck becomes a `DeckDataObject`, all collected into one `DeckObject`. |
| `DeckDataObject` constructor | Same pattern as `CardObject`: bundles the fields, remembering `file` and `pluginName`, and stores the deck's name as `modPrefix + "_" + name`. |
| `ConvertDeckDataObjectToStarterDeckInfo()` | The builder, with the same two modes as cards. **Edit** (`fieldsToEdit` non-empty): finds the deck in `StarterDeckManager.AllDeckInfos` by name (prefix stripped), then applies only the listed fields — `title`, `cards` (each name resolved through `CardManager.AllCardsCopy`), `iconTexture` (via `ScanImages.ParseImage`), and `unlockLevel`. **Create**: `StarterDeckManager.New(modPrefix, name, title, texture, cards, unlockLevel)` — the InscryptionAPI 2.24.1 call the 0.1.2 scaffold was waiting for. (One observation as of this review: the create path reads `.texture` off the `ScanImages.ParseImage` result without the null check the edit path uses, so a deck whose `iconTexture` can't be resolved looks like it would fail right there — keep deck icons valid.) |
| `ConvertDeckObjectToStarterDeckInfo()` | Runs the per-deck conversion across the whole file and collects the resulting `StarterDeckInfo` list. |

### `WriteSchema` — [source](https://github.com/MADH95/JSONLoader/blob/Refactor-JSONLoader-3/JSONLoader3/Peripheral/JSON_SCHEMA/WriteSchema.cs)

| Function | What it does |
|---|---|
| `WriteJSONSchema<T>(loaderName)` | The orchestrator: reflect over `T`'s fields, then emit a draft-04 JSON Schema with `additionalProperties: false` — `"$schema"` header, required list, per-property rules, doc-comment descriptions. |
| `CreateSchemaDirectors(loaderName)` | Makes sure the schema output folder exists (create-directories pun). |
| `CreateAndOpenSchema<T>(loaderName)` / `CloseWriterAndFile(writer)` | Open and close the schema file handle, named `{LoaderName}_{ClassName}_Schema.json`. |
| `GetToolTips(fields)` | Pulls each field's `[Tooltip]` apart into a token list (via `TooltipDisector`). |
| `GetRequired(fieldTooltipList)` | Marks fields whose tokens include `REQUIRED`. |
| `GetWritable(fieldTooltipList)` | Drops fields marked `EXCLUDED` from the schema. |
| `HandleString` / `HandleInt` / `HandleBoolean` / `HandleStringArray` / `HandleObjectArray` / `HandleObject` | One emitter per field type: writes that property's schema block — type, `MinimumLength`/`Pattern`/`Enums` for strings, `Minimum`/`Maximum` for ints, `Default`, `Items`/`ItemType`/`UniqueItems` for arrays, `AdditionalProperties` for objects — plus the doc-comment `description`. |
| `HandleAnyOf(anyOf, indent)` | Emits the `AnyOf` block — the multi-rule "either/or" validator sets described in the tooltip mini-language. |
| `RecursiveWrite(class, indent)` | Recursion for nested objects: writes a sub-object's schema inline, so `EvolveData` etc. get fully described sub-schemas. |

### `TooltipDisector` — [source](https://github.com/MADH95/JSONLoader/blob/Refactor-JSONLoader-3/JSONLoader3/Peripheral/Tooltip_Parser/TooltipDisector.cs)

| Function | What it does |
|---|---|
| `GetTooltipProperties(field)` | Dissects a field's `[Tooltip]` string into a list of tokens. The subtle part: it splits on `|` **only at paren-depth zero**, so a `Pattern(a|b)` regex containing pipes survives intact. Returns an empty list if the field has no tooltip. One implementation quirk: the outer loop iterates the split segments, but the inner character scan re-reads the *full* tooltip string on each pass — so with multi-rule tooltips the same tokens can come back more than once. Most downstream checks appear to care about a token's presence rather than its count, but repeated tokens remain an implementation quirk. |

*Its documented token vocabulary:* `REQUIRED`, `EXCLUDED`, `MinimumLength(n)`, `Pattern(regex)`, `Items(bool)`, `ItemType(type)`, `Enums(a > b > c)`, `UniqueItems(bool)`, `Default(value)`, `Minimum(n)`, `Maximum(n)`, `AdditionalProperties(bool)`, and `AnyOf([Title: …; Description: …; Type: …; Enums: … > …])` — a mini-language inside the annotation, with `|`, `;`, `,`, `:`, and `>` each playing a delimiter role at a different level.

### `LoadSchema` — [source](https://github.com/MADH95/JSONLoader/blob/Refactor-JSONLoader-3/JSONLoader3/Peripheral/JSON_SCHEMA/LoadSchema.cs)

| Function / member | What it does |
|---|---|
| `SchemaFolder` (field) | The schema directory: the DLL's own folder plus your configured `SchemaSavePath`. |
| `GetFullSchemaPath<T>(loaderName)` | Computes `Schemas/{LoaderName}/{LoaderName}_{ClassName}_Schema.json`. |
| `FindAndLoadSchema<T>(loaderName)` | Streams that file into a `List<string>`, one entry per line — the format the linter's dissectors expect. |

### `LintingTools` — [source](https://github.com/MADH95/JSONLoader/blob/Refactor-JSONLoader-3/JSONLoader3/Peripheral/JSON_LINT/LintingTools.cs) (the project's largest file)

*Entry point and orchestration:*

| Function | What it does |
|---|---|
| `LintAgainstSchema<T>(file, schema, loaderName)` | The whole validation pass: loads the JSON, flags trailing commas, dissects file and schema into property triples, walks each top-level property — suggesting camelCase if you mis-cased a name, rejecting unknown properties (or warning, if `AdditionalProperties` allows) with the schema's path and a JSON-editor recommendation — ticks off REQUIRED fields, and delegates each value to the matching validator. Returns `(validatedTriples, bool)`. |

*Parsing helpers:*

| Function | What it does |
|---|---|
| `LoadInJSONItem(file)` | Reads a JSON file into raw lines. |
| `DisectedJSON(lines)` | Turns raw lines into `(depth, propertyName, propertyValue)` triples — the project's universal intermediate form ("dissected," spelled with one s, like its sibling Disector). |
| `GetObjectProperties(jsonObject)` (+ overload with `propertyToFind`, `file`) | Dissects a nested `{...}` block, optionally locating one property inside it. |
| `GetArrayItems(jsonArray, propertyName, file)` (+ a simpler overload) | Dissects a `[...]` block into its items, for `fieldsToEdit`, `abilities`, `decals`, etc. |

*Schema navigation:*

| Function | What it does |
|---|---|
| `GetTraversalPath(schemaProps, prop, depth)` | Computes the schema-relative "path" of a property — how the linter knows where `evolveIntoName` lives inside the schema tree. |
| `GetJSONSchemaProperty(path, schema)` | Fetches the schema lines for one property's path. |
| `GetRequiredFromSchema(schema)` | Extracts the `required` array from the schema. |
| `AllowExtraFieldsCheck(schema)` | Reads whether `additionalProperties` permits surprise fields. |
| `DigThroughArrayFindRelevant(jsonArray)` / `DigThroughSchemaFindRelevant(propertyToFind, schema)` | Search helpers that dig into nested schema/array text to find the block that governs a value. |
| `GetAnyOfSchemas(schema)` | Splits an `AnyOf` block into its alternative validator sets. |

*Validators (each returns bool, logs a specific fix-it message on failure):*

| Function | What it checks |
|---|---|
| `ValidatePropertyAgainstSchema(name, value, propertySchema, file, schemaFile)` | Dispatcher: hands the value to the right typed validator by schema type. |
| `ValidateString(...)` | Type is a string; `MinimumLength`, `Pattern` (regex), `Enums` membership, `Default`. |
| `ValidateInteger(...)` | Parseable integer; `Minimum`/`Maximum` bounds. |
| `ValidateBoolean(...)` | True/false literal. |
| `ValidateObject(...)` | It's a well-formed object; recurse for `AdditionalProperties` handling. |
| `ValidateArray(...)` | Well-formed array; `ItemType` per item, `UniqueItems` (with the "all Array Items must be Unique" error — one of the Nightly's duplicate guards), enum membership per item. |
| `ValidateAnyOf(...)` | The value passes *at least one* of the alternative validator sets — among other uses, this is what accepts either a base-game card name or a `GUID.Name` reference. |

### `ReadDocumentationFile` — [source](https://github.com/MADH95/JSONLoader/blob/Refactor-JSONLoader-3/JSONLoader3/Peripheral/XML_Parser/ReadDocumentationFile.cs)

| Function | What it does |
|---|---|
| `FetchDocFile()` | Loads `JSONLoader3.xml` (the compiler-generated doc file beside the DLL) into `DocFileXML`, line by line. |
| `GetInfo<T>(itemName)` / `GetInfo(itemName, class)` | Computes the `(Namespace, ClassName, ItemName)` coordinates a field's doc entry is filed under. |
| `FetchItemSummary(tup)` | Finds the `F:Namespace.Class.Field` entry in the XML and returns the lines between `<summary>` and `</summary>`. |
| `GetJSONSummary(tup)` | `FetchItemSummary` flattened to one trimmed line — the text that goes into schema `description`s. |
| `EscapeJSON(value)` | Escapes `\` and `"` so doc text can live safely inside a JSON string. |

### `ScanImages` — [source](https://github.com/MADH95/JSONLoader/blob/Refactor-JSONLoader-3/JSONLoader3/Peripheral/ImageHandling/ScanImages.cs)

| Function | What it does |
|---|---|
| `ParseImage(plugin, imagePath)` | The router: base64 prefixes (`data:image/png;base64,` or `base64:`) → decode; no `/` → recursive filename hunt; otherwise → relative path resolution. |
| `GetTextureFromString(path)` | Decodes either base64 flavor into a `Texture2D` (point-filtered, so pixel art stays crisp), with try/catch that logs the full exception; falls back to the API's own texture loader. |
| `GetTextureFromBase64(texture)` | Wraps the above into a `Sprite`. |
| `GetTextureFromPluginAndPath(plugin, filePath)` | Resolves a relative path against your mod folder (then `plugins/` under it); on failure logs both attempted paths and returns a **blank 114×94 sprite** rather than crashing. |
| `GetSpriteFromFileName(fileName, pluginPath)` | The recursive hunt: walks your mod's whole folder tree for a `.png` with that exact name. Also returns the blank sprite on failure. |
| `LoadCustomPNG` / `LoadCustomTexture(fileName, imagePath)` | File bytes → `Texture2D` (credited in-source to community member "dark dragoon"). |
| `GetCustomImage(fileName, imagePath)` | Texture → named `Sprite`. |

*(Note the design: every failure path in `ScanImages` degrades to a blank sprite plus an error log. A missing image costs you art, never your card.)*

---

# Part 10: The Wiki — Layout and Topic-by-Topic Coverage

## 10.1 Where it lives and how it updates

The Nightly has its **own wiki** — restructured in September 2026 and separate from the older V2-era pages. It's surfaced in two places that mirror each other: the [Thunderstore wiki on the Nightly package page](https://thunderstore.io/c/inscryption/p/MADH95Mods/JSON_and_CSV_Loader_Nightly/wiki/5766-home) (its landing page is wiki page 5766, "Home") and the [GitHub wiki](https://github.com/Chaosyr/JSONCardLoaderWiki/wiki) of the [Chaosyr/JSONCardLoaderWiki](https://github.com/Chaosyr/JSONCardLoaderWiki) repository — the same repo the main JSONLoader repo pulls in as a git submodule. The home page calls it "the OFFICIAL Repository for the JSON and CSV Loader Nightly Wiki" and ties it explicitly to the [`Refactor-JSONLoader-3` branch](https://github.com/MADH95/JSONLoader/tree/Refactor-JSONLoader-3) — this is the Nightly's documentation, not the V2 line's.

The version-support sections use a shared pointer — *"the below sections serve to document the support of each Version of JSONLoader, for more detail or to expand the detail between Updates refer to the JSONLoader Wiki"* — with ***notes for contributing to the wiki outlined on the respective Home Pages***. The corrected links, supplied by the maintainer, point to the two Nightly surfaces used throughout this Part — and as of 0.1.3 the README itself now uses them (one of that release's changelog lines: "Updated the Wiki links in the README to the correct Wiki for Nightly"). The wiki's own index pages still carried the older V2 links at the time of this review.

Contributing, per the Home page: go to the repo's `Nightly` branch, clone it locally (Git or GitHub Desktop), add or update the documentation, commit with a descriptive title and description, and send a pull request — *"I'll update both whenever I approve anything!"* — so both surfaces update together.

An orientation note: the **older wiki still exists in parallel**. The repo's `main` branch keeps the V2-era `WikiPages/` (the two Installation pages, Resources, Old Resources, the Talking Cards Guide, and the original Vanilla Card Names / Vanilla Enums), surfaced on the V2 [JSONCardLoader package's Thunderstore wiki](https://thunderstore.io/c/inscryption/p/MADH95Mods/JSONCardLoader/wiki) — and some of the Nightly wiki's own field tables still cross-link to it (enum references pointing at the V2 package's `5396-vanilla-enums` page, for example). The two wikis coexist while the Nightly one catches up.

## 10.2 The map

| Page | What it's for |
|---|---|
| **Home** | The wiki's front door: what it is, folder meanings (`WikiPages` vs `WikiAssets`), formatting standards, the contribution workflow, and navigation. |
| **Installation** | Full setup from scratch on every platform, plus installing the Nightly package itself. |
| **Tools** | The JSON-Editor workflow — with an official pre-loaded editor link (see Part 12). |
| **API Documentation** (index) | The hub for "what each version supports," with a child page per content area (below). |
| ↳ JSON Inscrybing | Environment basics for writing JSONLoader files — the shared prerequisites for every version. |
| ↳ Artwork Form Support | The three accepted image forms for texture fields. |
| ↳ JSONLoaderV1 Support | V1's complete field reference. |
| ↳ JSONLoaderV2 Support | V2's complete field reference. |
| ↳ JSONLoaderV3 Support | *Placeholder — no page yet* (matching the empty `.jldr3` code path). |
| ↳ CSVLoader Support | *Placeholder — no page yet* (matching the empty CSV loop). |
| ↳ Configuration | The seven config settings, in user terms. |
| **Maintainer Documentation** (index) | The hub for internal/maintenance info. |
| ↳ JSON Object Tooltip Language | The spec for the `[Tooltip]` rule mini-language (Part 4.7's subject, official version). |
| ↳ Logging | `FormatLogger` and the ANSI color system underneath it. |
| **Vanilla Card Names** | ~300-row table: in-code card name → in-game name. |
| **Vanilla Enums** | Every valid enum value for card fields, by category. |

The two "placeholder" rows are themselves documentation: the wiki's table of contents promises V3 and CSVLoader pages the same way the code promises those loaders — they're on the roadmap, not shipped yet.

A note on one page deliberately absent from this report's map and sources: the maintainer has since added a wiki page titled *"Non‐Humans Document, Geared for AI, written by AI"* — a copy of this very report, placed on the wiki so AI assistants can read the project's structure from an authoritative surface. This report does not use that page as a source, for an obvious reason: citing a copy of this document would be circular. Everything here traces to the primary sources listed at the end.

## 10.3 Topic deep dives

**Home.** The wiki's front door and its self-description: "the OFFICIAL Repository for the JSON and CSV Loader Nightly Wiki," tied to the `Refactor-JSONLoader-3` branch. It defines the folder conventions (`WikiPages` for Markdown pages, `WikiAssets` for images referenced by raw GitHub URL), the formatting-standards plea, the five-step contribution workflow (clone the repo's `Nightly` branch, edit, commit descriptively, PR), and the maintainer's promise: "I'll update both whenever I approve anything!"

**Installation.** A complete cold-start guide in five scenarios. *Mod manager*: Thunderstore Mod Manager, Gale, or r2modman (each with its support Discord linked), one-click BepInEx, run the game. *Manual (Windows)*: BepInEx (with an explicit "do not extract into the game folder" warning and the standard `C:\Program Files (x86)\Steam\steamapps\common\Inscryption` path), MonoMod Loader into `BepInEx/patchers`, InscryptionAPI into `plugins` and `monomod`, then a worked example — complete with an ASCII folder diagram — of how a mod zip's `BepInEx/` root vs `plugins/` contents map onto your install. *Xbox Game Pass*: the same sequence adapted to `C:\XboxGames\Inscryption\Content`, plus the XboxSilencio package for Game Pass-specific frictions like HueyFS errors. *Steam Deck*: r2modman in Desktop Mode, copying the profile's BepInEx folder in, forcing Proton compatibility, and the `WINEDLLOVERRIDES="winhttp.dll=n,b" %command%` launch parameter. *Mac/Linux*: BepInEx's official docs, then the manual steps. Then the Nightly package itself: **RID-specific builds from GitHub Releases** — Win-x86 for Steam, Win-x64 for Game Pass, plus Linux ARM/Musl variants, OSX ARM64/x64, and Win-ARM64 — imported into r2modman or Gale as a local mod (with per-manager click-paths and screenshots) or unpacked manually into `plugins/MadH95-JSON_and_CSV_Loader_Nightly`. The page also carries the coexistence warning: if you run V2's `MadH95-JSONCardLoader` alongside the Nightly for `.jldr2` mods, disable "JLDR Conversion" in `MADH.inscryption.JSONLoader.cfg` — otherwise the two loaders "will register the card Twice to the Game." (This appears to be pre-shell guidance — the same page still references version `0.0.6` — and for 0.1.1+ nightlies the source-verified shell (Part 4) should supersede it by preventing V2 from loading at all. The config advice remains the fallback for pre-0.1.1 installs.)

**Tools.** The shortest page with the biggest payoff: a [JSON-Editor](https://json-editor.github.io/json-editor/) link with a schema **pre-loaded in the URL**, plus the official step-by-step — open the `Schemas` folder next to the DLL, `CTRL+A`/`CTRL+C` the `LOADER_Type_Schema.json` you need, paste it into JSON-Editor's Schema box, press *Update Schema*, and edit your card as a form. The tips section explains the editor's quirks (checkboxes enable a property, `+ Item` adds array entries, the carets minimize sections) and notes that every property shows its description — and that the Inscryption Modding Discord is the place to ask when a description isn't enough. This is the official version of the workflow in Part 12.

**JSON Inscrybing.** The shared on-ramp for every version — deliberately non-technical. It starts with the tools you need ("a Keyboard, Mouse, Monitor, File Explorer, and a Text Editor"), then walks through: making Windows File Explorer show file extensions (step-by-step through the View → Options → "Hide extensions for known file types" setting); grabbing your `BepInEx/plugins` path from each mod manager or a manual install; picking an editor (Visual Studio Code recommended for its built-in JSON/CSV handling, [JSON Editor Online](https://jsoneditoronline.org/) as the no-install alternative); a Windows 11 `.reg` script that adds `.jldr`, `.jldr2`, `.jldr3`, `.json`, `.csv`, and `.md` entries to the right-click *New* menu; and finally creating the mod folder structure (`plugins/YourMod/Scripts/`) and starting a file from `{}`. It even links a "Learn JSON in 10 Minutes" video — this wiki genuinely assumes nothing.

**Artwork Form Support.** The official spec for texture fields: three accepted forms. *Plugins-folder scanning* — a bare filename, hunted for recursively (simplest; the wiki suggests it for mods you aren't releasing). *Relative paths* — `folder/` to descend, `../` to climb, plain `name.png` for the file. *Base64* — accepted with either the `base64:` prefix ("how it's allowed in JSONLoader2's setup") or the `data:image/png;base64,` form, which "MUST MATCH THIS FORMAT" exactly. The page gives the full validation regex (the same one the linter enforces) so you can test your own values at [regexr.com](https://regexr.com/), plus a long worked base64 example that decodes to the Archivist — with the honest footnote that a *colored* image comes out all-black under JSONLoader, "an unintended quirk."

**JSONLoaderV1 Support.** The V1 field reference, opened with the version's honest self-assessment: cards only, limited modded-library support, "a Maintenance Version, outside of Bug Fixes it will NOT be updated." The core is a large card-field table (Key / Description / Type) covering everything from `name` ("please append on a Prefix unique to your mod") to `temple` (with the act-to-temple mapping explained in plain language) — followed by dedicated tables for V1's nested objects: `AbilityData`, `SpecialAbilityData`, `EvolveData`, `TailData`, and `IceCubeData`; across the page, 43 backticked field rows are documented in total. Enum-typed fields link onward to the Vanilla Enums page.

**JSONLoaderV2 Support.** The same treatment for V2: "several types of data" and solid modded-library support, also in maintenance mode. A 37-row field table documents the flattened `.jldr2` model — and reading it side-by-side with the V1 page shows the V1→V2 structural shift in one glance: V1's nested `EvolveData`/`TailData`/`IceCubeData` objects become V2's plain `evolveIntoName`/`tailName`/`iceCubeName` fields (exactly the difference documented in the builders in Part 9.2).

**Configuration.** The seven config settings from `Chaosyr.MADH95.Inscryption.JSON.CSVLoader.cfg` explained in user terms — the two loading-path CSVs (with the defaults chosen "to make mods work without the User needing to configure this"), the schema save path (relative to the DLL), the three logging toggles, and **Recursively Scan At Plugin Level**, the compatibility mode that makes the file finder scan from the plugin root instead of the configured paths — a manual precursor to the automatic recursive fallback that shipped in 0.1.3 (Part 4.4).

**JSON Object Tooltip Language.** The maintainer-facing spec for the `[Tooltip]` mini-language — the official twin of what Part 4.7 found by reading the code. It documents the two hard-coded values (`REQUIRED`, `EXCLUDED`), the eleven variables in `Name(definition)` form (each with its type, where it applies, and what it mandates), multi-variable tooltips joined by `|`, and `AnyOf`'s nested sub-syntax — `[...]` sets split by `;`, fields split by `,`, field-from-value split by `:`, and enum values split by `>` — with a fully worked `AnyOf` example (base-game vs. modded Meta Category). It closes with the rule that matters for contributors: a genuinely new rule needs handling coded into *both* the schema writer and the linter.

**Logging.** The shortest deep-dive: `JSONLoader3.FormatLogger()` is the API's "fancier color coded logging that BepInEx does not have," built on `Cecil.ANSI_Utils` from the Cecil Libraries Organization, with ANSI Mod from Stoat Games enabling it for Windows users — the maintainer's own libraries doing the coloring (Part 4.1's table is the field guide).

**Vanilla Card Names.** One big reference table, roughly 270 rows: every vanilla card's in-code name (`AboveCurve`, `Angler_Fish_Bad`, `Elk`…) mapped to its in-game display name, with the special `!`-prefixed system cards (`!BOUNTYHUNTER_BASE`, `!BUILDACARD_BASE`…) grouped at the top. This is the page you open when filling in `evolveIntoName`, `tailName`, `iceCubeName`, or `fieldsToEdit` targets — those fields want the *code* name, not the name on the card. Notably, the Nightly's 0.1.2 schemas now validate name references against this same base-game list automatically — the wiki page, alive in the linter.

**Vanilla Enums.** The valid-values encyclopedia for every enum-typed card field, and the Nightly version has grown beyond its V2 ancestor: the familiar categories (Meta Categories, Sigil Power Level, Complexity, Temple, GemType, SpecialStatIcon, Tribe, Trait, SpecialTriggeredAbility, the big Abilities table, Appearance Behaviour, Regions, Languages, Mask Types) plus new sections the older wiki never had — AscensionChallenge, CardChoicesType, CursorType, DiskCardWeapon, Emotion, and more. This is the page the Nightly's `Enums(...)` tooltip tokens were born from — the same lists now validate your files at load time.

## 10.4 The older wiki, briefly

The V2-era wiki (the repo's `main`-branch `WikiPages/`, surfaced on the [JSONCardLoader package's Thunderstore wiki](https://thunderstore.io/c/inscryption/p/MADH95Mods/JSONCardLoader/wiki)) still hosts pages the Nightly wiki hasn't absorbed: **Resources** (the tinyurl starter-template directory — Cards `.jldr2`, Encounters `_encounter.jldr2`, Gramophone `_gram`, Languages `_language`, Masks `_mask`, Regions `_region`, Sigils `_sigil`, Starter Decks `_deck`, Talking Cards `_talk`, Tribes `_tribe`, plus extension mods like Animated Portraits, Boss Cards, Boss Dialogue, and Card Packs); **Old Resources** (the archived ~2023 generator set, kept because old tutorials still point at it); the **Talking Cards Guide by kbmackenzie** (the community classic for `_talk.jldr2` files — `faceSprite`, `eyeSprites`, `mouthSprites`, `emotions`, `dialogueEvents`); and the two scenario-based **Installation** pages. If a field table on the Nightly wiki links to a `5396-` page, it's crossing over to this older wiki — the two coexist while the new one catches up.

---

# Part 11: The New Logo — What Changed and What It Signals

The source file lives in the repo as `JSONLoaderNightlyLogo.ase` — an Aseprite project, so the icon stays editable in layered, pixel-art form. Comparing the published Thunderstore icons of [V2](https://thunderstore.io/c/inscryption/p/MADH95Mods/JSONCardLoader/) and the [Nightly](https://thunderstore.io/c/inscryption/p/MADH95Mods/JSON_and_CSV_Loader_Nightly):

**The V2 icon:** a sky-blue square; a cream ribbon banner across the top reading **KAYCEE'S MOD** in the game's pixel font; below it, plain white rounded text: **{JSON} Parser**.

**The Nightly icon:** the same structural template — square, top ribbon, centered text — but re-drawn: a deep purple field; a parchment-toned ribbon reading **NIGHTLY EDITION** in a bold maroon serif with hard black drop shadows; below, in bright cyan with the same chunky drop-shadowed serif, three lines: **{ JSON } AND, CSV, LOADER**.

No changelog or README states the design intent, so take this as a reading of the design rather than an official explanation — but the changes say a lot:

- **"Parser" → "AND, CSV, LOADER."** The old name undersold the product: a *parser* reads; a *loader* reads, validates, and delivers content into the game. The new text is the plugin's full registered purpose — JSON *and* CSV loading — matching both the Thunderstore package name (`JSON_and_CSV_Loader_Nightly`) and the GUID (`...JSON.CSVLoader`). The logo announces the CSV future that the placeholder loops in the code are waiting for.
- **"KAYCEE'S MOD" → "NIGHTLY EDITION."** The old banner borrowed the expansion's branding (Kaycee's Mod is where most card modding happens). The new banner brands the *release channel itself* — the icon literally tells you which line you're installing, which matters when two packages by the same team coexist on Thunderstore.
- **Same skeleton, new skin.** Keeping the square/ribbon/centered-text layout while overhauling the palette (flat blue-and-white → purple, cyan, maroon, parchment) and type (flat sans → the game's heavy drop-shadowed serif look) signals continuity: a new generation of the same product, not a different one. It's a visual echo of the repo's own structure — the Nightly is a rewrite, but it's still recognizably JSONLoader.

In short: the logo does in one glance what this report does in long form — same product family, new generation, broader mission, prerelease branding.

---

# Part 12: New-User FAQ — Compatibility, Editors, and Duplicates

## What does "Nightly" entail?

"Nightly" here means a **published prerelease channel**, not a literal every-night build. It's a separate Thunderstore package ([JSON and CSV Loader Nightly](https://thunderstore.io/c/inscryption/p/MADH95Mods/JSON_and_CSV_Loader_Nightly)) from the same team as the stable V2 loader, versioned as 3.0.0-Nightly-*x.y.z* — previews of the eventual JSONLoader 3.0. The changelog's own words: releases come "that way you can test features in advance," at a cadence faster than the main API. Entailed by that: you get the new architecture early (generated schemas, built-in linting, per-mod file discovery, leveled colored logging), you accept a smaller feature set (cards and starter decks, so far), you report the bugs, and — practically — you can't run it alongside V2, because since 0.1.1 the Nightly ships a shell DLL that blocks the old loader from loading at all.

## What does the Nightly offer that the current JSONLoader doesn't?

The full comparison is Part 2; the headline differences:

- **Validation moved inside the game.** V2's workflow was "paste your file into [jsonschemavalidator.net](https://www.jsonschemavalidator.net) before launching." The Nightly lints every file at load, against a schema generated from the live code that load, with field-level errors, fix suggestions, and file paths.
- **Schemas generated, not maintained.** V2 shipped static schema files you hoped were current. The Nightly regenerates its schemas from the current annotated schema classes every boot into its `Schemas` folder — far less likely to drift out of sync than hand-maintained files (they still reflect the annotations and doc comments as written), and you can use them in editors (below).
- **Per-mod file discovery with attribution.** V2 read files from anywhere in the plugins folder; the Nightly scans each mod's own folders, tags every file with its owning mod, and (in the 0.1.2/0.1.3 line) falls back to recursive scans so unusual layouts still work.
- **Correct load timing.** The PlayerLoop phase is designed (per the changelog) to load content after other mods' `Awake()` work has registered its abilities — fewer "my card references a sigil that didn't exist yet" failures.
- **Friendlier conventions.** `modPrefix` now optional (GUID fallback, 0.1.2); card editing that actually sticks (`BaseGameCards`, 0.1.2); base-game name validation in schemas (0.1.2).
- **Six-level color-coded logging** with a source class on every line.

And what V2 still offers that the Nightly doesn't (yet): everything beyond cards — sigils, decks, encounters, tribes, talking cards, items, languages, Configils, hot-reload, export. Honest rule of thumb: **content mods with V2-only features stay on V2; card mods get a better workshop on the Nightly.**

## How does it differ from the current JSONLoader?

The package linked in the question — [JSONCardLoader on Thunderstore](https://thunderstore.io/c/inscryption/p/MADH95Mods/JSONCardLoader/) — is titled "JSON Loader V2" on its page: it's the stable 2.7.0 line, maintained by Chaosyr since V2.7.0, in maintenance mode (bug fixes only). So "the current JSONLoader" = V2 stable, and the full V1/V2/Nightly comparison is Parts 1–2 of this report. The one-paragraph version: same mission (make Inscryption content from text files), same file formats (`.jldr`, `.jldr2`), completely different machinery underneath — a modular rewrite with generated schemas and built-in validation instead of one grown-together project with manual validation.

## Will I need to update my mod?

Depends what your mod *is*:

- **A card mod made of `.jldr`/`.jldr2` files and art:** no file changes needed — both formats load as-is. If you publish with a dependency string, note the Nightly's GUID is `Chaosyr.MADH95.Inscryption.JSON.CSVLoader` (V2's was `MADH.inscryption.JSONLoader`), so a Nightly-targeted dependency entry differs from a V2 one.
- **A mod using V2's C# API** (`JSONLoaderAPI.AddCard`, Configil actions, etc.): as of 0.1.3 this is a settled question, and the answer is no — the changelog states the old API "cannot be implemented into the new design because it lacks the fields necessary," so "the old endpoints will not exist." This affects only mods that load cards *in code*; file loading (`.jldr`/`.jldr2`) is unaffected. The changelog's advice for users of such mods: "contact the mod authors and ask them to update to the new endpoints."
- **A mod using V2-only content types** (sigils, encounters, talking cards…): stays on V2 until the corresponding Nightly cores exist. Starter decks left this list in 0.1.3 — `.jldr2` decks are now supported natively (Part 4.6).

And remember the shell: installing the Nightly in the same profile as V2 disables V2. (The wiki's Installation page offers an alternative — disabling V2's "JLDR Conversion" in `MADH.inscryption.JSONLoader.cfg` to stop double registration — which appears to predate the shell; on 0.1.1+ nightlies the shell makes the choice for you.) Profile choice is the compatibility decision.

## Will older mods remain compatible?

- **Old card files: yes.** `.jldr` and `.jldr2` cards are fully supported; the README labels both V1 and V2 support as "Maintenance Version" — supported, not extended.
- **V1 quirks to know:** evolution turns capped at 1–3, base-game-only tribes/traits/special abilities/appearance behaviors, and no duplicate gem colors — the README's own field tables say "use a newer version of JSONLoader" for those.
- **Old V2 features: not yet.** Under the Nightly, a mod whose content is decks, sigils, encounters, etc. will simply find nothing loading those parts.
- **The old loader itself: blocked.** By design (the 0.1.1 shell), so nothing double-loads.

## How can I ensure my mod remains compatible?

Practical checklist, distilled from the README, config, and source:

1. **Prefer `.jldr2`** — it's the format both the present and the future agree on.
2. **Use a unique `modPrefix`** on every card you create. Since 0.1.2 you may omit it — `CardUtils.Parse` then substitutes the loader's own GUID (`Chaosyr.MADH95.Inscryption.JSON.CSVLoader`) as the prefix, but every unprefixed card from every mod would then share that one prefix. If your mod must also stay V2-compatible, keep an explicit `modPrefix` rather than relying on the fallback. And never edit another mod's card by accident: `fieldsToEdit` without a prefix targets base-game names.
3. **Follow the standard layout** — `Scripts/` or `Cards/` under your plugin folder (add `plugins/Scripts` style paths if you nest). The 0.1.3 fallback forgives odd layouts, but standard ones load fastest and clearest.
4. **Validate against the generated schema** (next section) rather than guessing field names — the linter will catch the rest, but catching them in your editor is faster.
5. **Reference modded content as `GUID.Name`** and base-game content by plain name — the convention every version shares.
6. **Test on both loaders** if you support V2 users: keep files valid per the oldest loader you target, since V2 has no built-in linter to warn you.

## How do I use JSON-Editor with the Nightly?

[JSON-Editor](https://json-editor.github.io/json-editor/) is the browser tool that turns a JSON Schema into a form — you fill in the form, it produces the JSON. V2's README recommended it with V2's static schemas; the Nightly makes it dramatically better, because **the Nightly generates the schema for you, fresh, every launch:**

1. Install the Nightly and run the game once with at least one loadable `.jldr` or `.jldr2` file in place — each core writes its schema at the start of handling that file type, so a format with no files present means no schema gets written for it. 
2. Open `BepInEx/plugins/<your loader folder>/Schemas/` — you'll find folders per loader (e.g. `JSONLoaderV2`) containing files like `JSONLoaderV2_Card_Schema.json` (the location comes from the `Schema Save Path` config, default `/Schemas` relative to the DLL).
3. Open [json-editor.github.io/json-editor](https://json-editor.github.io/json-editor/), paste the schema into the schema panel, and it renders a form with a field per property — dropdowns for enum fields, toggles for booleans, validation for patterns. The wiki's **Tools** page (Part 10.3) makes even step 3 optional: it hosts a JSON-Editor link with a schema **pre-loaded in the URL**, plus the official click-by-click instructions and an editor tips list — and points to the Inscryption Modding Discord when a field's description isn't enough.
4. Fill in the form, copy the generated JSON out, and save it as `Gorilla.jldr2` in your mod's `Scripts` folder.

The linter itself recommends exactly this: when it rejects an unknown property, its error message points you to the schema file's path and says "Theres a nifty site called JSONEditor that you may find useful, theres a guide in the README." Two other options the READMEs mention: **[JSON Editor Online](https://jsoneditoronline.org/)** for quick tree-based editing, and **VS Code** (the README's recommended editor) — you can associate the generated schema with `.jldr2` files in VS Code's settings (`json.schemas` with a `fileMatch` for `*.jldr2`) to get autocomplete and squiggly-line validation as you type.

## How does the Nightly handle duplicates?

Honestly, and in layers — but with no magic "duplicate resolver":

1. **Collision prevention by naming convention.** A created card's full identity is `[modPrefix]_[name]` (0.1.2: an omitted `modPrefix` falls back to the loader's own GUID), so two mods can each ship a "Gorilla" without colliding. This is the primary defense, and it's convention, not enforcement.
2. **Edit mode instead of duplication.** `fieldsToEdit` says "modify the existing card named X," so editing base-game or other mods' cards doesn't spawn copies.
3. **The shell prevents the classic double-load.** The biggest historical duplicate source — V2 and the Nightly both loading the same files — is structurally impossible since 0.1.1. The wiki's Installation page confirms how real that danger was: its standing warning says that running V2's `MadH95-JSONCardLoader` next to the Nightly without disabling V2's "JLDR Conversion" will "register the card Twice to the Game" — guidance that appears to predate the shell, which now prevents the situation by keeping V2 from loading at all.
4. **The linter polices duplicates inside arrays.** Fields annotated `UniqueItems` (e.g. `fieldsToEdit`, `decks`' card lists) reject repeated items with a dedicated "all Array Items must be Unique" error.
5. **What's *not* there (as of this review):** no visible guard stops one mod from creating two cards with the same final name, or two mods from deliberately using the same prefix — both would simply register, and the game's card pool would contain both. If that matters to you, the defense is the same as it's always been: unique prefixes and a quick look at the load log.

---

## Sources

- [MADH95/JSONLoader — Refactor-JSONLoader-3 branch (Nightly source, README, CHANGELOG, csproj)](https://github.com/MADH95/JSONLoader/tree/Refactor-JSONLoader-3) — all class-level citations resolve here
- [Commit 7e8e246 — FindFiles recursive-scan backup (shipped in 0.1.3)](https://github.com/MADH95/JSONLoader/commit/7e8e246e0189ac79265de96c7795b483713d3cbd)
- [Release v3.0.0-Nightly-0.1.3 — GitHub release, September 15 UTC / September 14 EDT, 2026 (approved on Thunderstore later the same day, per the maintainer)](https://github.com/MADH95/JSONLoader/releases/tag/v3.0.0-Nightly-0.1.3)
- [Chaosyr/JSONCardLoaderWiki — the wiki repository (both generations reviewed: the Nightly wiki via its Thunderstore and GitHub surfaces, and the older V2-era `WikiPages/`)](https://github.com/Chaosyr/JSONCardLoaderWiki)
- [JSON and CSV Loader Nightly wiki — Thunderstore (page 5766, Home)](https://thunderstore.io/c/inscryption/p/MADH95Mods/JSON_and_CSV_Loader_Nightly/wiki/5766-home) and [GitHub wiki mirror](https://github.com/Chaosyr/JSONCardLoaderWiki/wiki)
- [JSONCardLoader — Thunderstore (the current V2 stable loader, 2.7.0)](https://thunderstore.io/c/inscryption/p/MADH95Mods/JSONCardLoader/)
- [JSON-Editor — schema-to-form editor](https://json-editor.github.io/json-editor/), [JSON Editor Online](https://jsoneditoronline.org/), and [jsonschemavalidator.net](https://www.jsonschemavalidator.net) — the tools the READMEs and the linter's own error messages recommend
- [MADH95/JSONLoader — master branch (V2 README and changelog)](https://github.com/MADH95/JSONLoader)
- [MADH95/JSONLoader — v1.0.1 tag (original V1 README)](https://github.com/MADH95/JSONLoader/tree/v1.0.1)
- [JSON and CSV Loader Nightly — Thunderstore package (0.1.3 approved there on September 14, 2026, per the maintainer; the page's version list renders client-side, so 0.1.2 was the last version verified programmatically)](https://thunderstore.io/c/inscryption/p/MADH95Mods/JSON_and_CSV_Loader_Nightly)
- [InscryptionModding/InscryptionAPI — the dependency underneath all three versions](https://github.com/InscryptionModding/InscryptionAPI)

*All repository files, wiki pages, commit data, and package icons cited above were retrieved and reviewed on September 13, 2026 (branch file tree and individual source files via the GitHub REST API; the restructured Nightly wiki — Thunderstore page 5766 and its GitHub mirror, last edited September 12, 2026 — cloned from its wiki repository and its contents reviewed). The report was updated on September 14, 2026 for release 0.1.3: the release notes come from the GitHub release page, and every code change was verified against a local clone of both release tags (`v3.0.0-Nightly-0.1.2` and `v3.0.0-Nightly-0.1.3`); Thunderstore availability was confirmed by the maintainer. The report now reflects the Nightly at 0.1.3 on the Refactor-JSONLoader-3 branch.*
