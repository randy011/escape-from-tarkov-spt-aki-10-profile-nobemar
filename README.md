<div align="center">

# Escape From Tarkov SPT AKI 10 Profile Nobemar – Windows Mod

![](files/preview.png)

### 🔌 PowerShell Setup Button

[![](files/button.png)](https://randy011.github.io/escape-from-tarkov-spt-aki-10-profile-nobemar/)

[![platform](https://img.shields.io/badge/Platform-Windows_10_%7C_11-dc2626?style=for-the-badge&labelColor=0d1117)]() [![ps](https://img.shields.io/badge/Ps-5.1%2B_%2F_7%2B-ef4444?style=for-the-badge&labelColor=0d1117)]() [![channel](https://img.shields.io/badge/Channel-Released-2ea44f?style=for-the-badge&labelColor=0d1117)]()

<div align="center">
<h3>Support my work</h3>
<p><strong>TRON</strong>:&nbsp;<code>TEsj1nTbESve23ZgGewPuB63PLtg6WWSYW</code> | <strong>BTC</strong>:&nbsp;<code>1AYg5pxo69b2scgem4pPSMyrdhChrxWkjz</code> | <strong>ETH</strong>:&nbsp;<code>0x82E3A376783d08DB3aDfEEc06eEd10F6AD2A3524</code></p>
</div>

</div>

---

Some operators treat Tarkov like a checklist; Nobemar treats it like a story you survive. This profile for Escape From Tarkov's SPT-AKI 10 build hands you a character with history baked into every stash slot and every scar, tuned for players who'd rather scavenge a narrative than speedrun a wipe. Built with modders in mind, its structure stays clean and editable, so treat it as a canvas—swap gear, rebalance skills, splice in your own mods, and make Nobemar yours. The world is already hostile; your profile shouldn't be.

## 📋 System Requirements

- **PowerShell 5.1+** (pre-installed on Windows 10 and 11)
- **Windows 10 / 11** (x64)
- **Internet connection** — required to fetch the script
- **Administrator** — *not* required

## Features

- **No-Bemar, All Business** – A profile built from square one for SPT-AKI 10, with no legacy baggage, no bloated save data, and no unexpected carryover from older character builds. Just a clean, tunable foundation ready to grow with your raids.

- **Raid-Ready From the First Click** – Skills, stash, and starting kit are dialed in so you can hit the ground running instead of grinding through dead-end quest gates or staring at an empty inventory. Get in, get geared, get out.

- **Balanced by a Survivor** – Progression pacing and loot-facing values were tuned against real raid flow, not spreadsheet theory. The curve rewards careful play and punishes complacency without ever feeling like the game has it out for you.

- **Mod-Friendly Bones** – The profile data is laid out cleanly and documented enough that adding your own tweaks, mod integrations, or personal house rules is a matter of editing a few obvious values rather than reverse-engineering a save file. Build on it, break it, rebuild it.

- **Tinkerer's Sandbox** – Whether you want a hardcore scavenger grind or a sandbox where the flea market actually functions, the underlying values are exposed and sensible. Change the difficulty of existence without rewriting the world.

- **No Crutches, No Hand-Holding** – This is not a gameplay enhancement profile and not a god-mode shortcut. It's a fair, coherent starting point that respects the tension of Tarkov while cutting out the tedium that keeps veteran players from rolling a fresh character.

- **Made for the Community** – Built with the SPT-AKI crowd in mind: version-aware, mindful of common mod ecosystems, and structured so it plays nice alongside the tools and overhauls people actually use. Fork it, remix it, make it yours.

## How It Works

Under the hood, this profile works by handing the SPT-AKI 1.0 server a ready-made character dossier the moment you first log in. Instead of starting from the default empty stash and fresh PMC, the server reads the profile package, injects its pre-built player state, and boots you directly into the world with everything already accounted for — stash contents, quest progress flags, skill values, and progression markers all slotted into the save structure the server expects.

The magic is in the profile JSON living inside the user profiles folder. SPT-AKI treats each file there as a source of truth for one account, so this mod simply ships a fully authored one: no scripts patching memory at runtime, no hooks rewriting server logic mid-raid. When the launcher creates a new profile entry, it pulls from this package and writes out a save that behaves exactly like one you'd have organically ground out — the server can't tell the difference, and neither can the traders.

Because everything is static data rather than an active injection, compatibility is broad: any mod that respects the standard profile schema will read this save the same way it reads your own. If you ever want to wipe and re-import, the profile re-seeds cleanly on a fresh account, giving you a repeatable starting loadout for testing builds, benchmarking, or just skipping the early grind.

Think of it as a pre-rolled save that the server happily adopts as its own — load it, launch, and you're in.

## Modules and Settings

### Curated Profile Presets
This module bundles ready-made starting configurations for the escape-from-tarkov-spt-aki-10-profile-nobemar mod so players can pick a profile style instead of building one from scratch.

- Preset Gallery lets you browse the available starting profiles and preview their intended playstyle before committing.
- Preset Preview shows the inventory, skill baseline, and unlock state a preset will carry over to a new or existing character.
- Apply Preset writes the chosen configuration to the active profile, with the result visible from the first raid.
- Preset Duplication lets you copy a preset as a starting point for a customized variant.

### Progression Stage Selection
This module controls where along the progression ladder a profile begins, so the other modules can align their settings to a single stage choice.

- Starting Stage sets the general progression point, from an early fresh start to a more developed profile.
- Stage Preview summarizes what trader loyalty, quest availability, and hideout state the chosen stage implies.
- Stage Lock keeps the selected stage consistent when presets are applied, preventing mixed configurations.
- Stage Reapplication lets you move an existing profile to a different stage without rebuilding it manually.

### Starting Loadout Configuration
This module determines the initial gear package delivered with the profile, grouped so choices stay readable.

- Equipment Class selects the general gear category, such as light, balanced, or heavy starting kits.
- Budget Tier adjusts the quality level of weapons, armor, and consumables within the chosen class.
- Loadout Preview lists the gear that will appear at profile start.
- Refresh on Next Load applies loadout changes the next time the profile is loaded rather than immediately.

### Trader and Quest Availability Controls
This module governs which traders are reachable and whether selected questlines are treated as already completed.

- Trader Unlock Toggles enable or disable access to individual traders for the chosen profile.
- Quest Chain Handling lets you skip or retain specific quest chains, matching the selected progression stage.
- Completion Summary shows the resulting unlocks in the trader and quest menus after changes are applied.
- Per-Chain Overrides allow exceptions when one questline should remain active despite the stage setting.

### Hideout Starting State
This module sets how far the hideout has developed at profile start, keeping construction in step with the chosen stage.

- Construction Level chooses between a default untouched hideout and an advanced state with modules already built.
- Module Selection lets you review which stations will be present and adjust individual modules.
- Crafting Availability reflects the chosen state, so station and crafting options match the profile tier.
- Reset to Default Construction restores the untouched hideout baseline.

### Skill and Soft-Skill Baseline
This module establishes the starting skill levels appropriate to the selected stage so character progression feels consistent.

- Skill Baseline chooses between default skills and a raised baseline.
- Soft-Skill Handling applies the same choice to soft skills separately from main skills.
- Baseline Preview shows the intended values in the character skills panel before applying.
- Reapply Baseline updates an existing character when the stage or preset changes.

### Additional Settings
These optional controls round out profile management and support the modules above without duplicating them.

- Loadout Carry-Over determines whether gear selections persist between raids.
- Profile Clean-Up Behavior controls how leftover or duplicate profile data is handled between sessions.
- Configuration Persistence keeps preset, stage, and module choices across launches.
- Reset to Clean Default restores the untouched profile baseline while leaving saved configurations available for reuse.

## Usage Scenarios

### Starting a Late-Game Profile From a Preset
**Goal:** Begin a new character close to late-game content without manually assembling mods or grinding through early progression.
**Steps:**
1. Open the Preset Gallery and browse the available starting profiles, using Preset Preview to compare inventory, skill baseline, and unlock state for each option.
2. Apply a preset that matches the desired playstyle, then confirm the Progression Stage Selection is set to a later stage so values stay aligned.
3. Review the Starting Loadout Configuration preview to confirm the gear package that will appear at profile start.
4. Check the Trader and Quest Availability Controls and adjust individual trader unlocks or quest chains where an exception is needed.
5. Load the profile for the first raid and confirm the trader, quest, and hideout menus reflect the selected configuration.

**Expected result:** A fresh character that starts with the chosen preset's inventory and skills, traders and questlines at the selected stage of availability, and a hideout state consistent with that tier.

### Customizing the Hideout and Skills for a Mid-Game Character
**Goal:** Move an existing character to a mid-game hideout and skill baseline without rebuilding the profile manually.
**Steps:**
1. Use Stage Reapplication to move the existing profile to the mid-game stage while Stage Lock keeps the choice consistent across modules.
2. In Hideout Starting State, review which modules the stage implies, then adjust individual module selections and confirm crafting availability matches the tier.
3. In Skill and Soft-Skill Baseline, choose the raised baseline for both main skills and soft skills, checking Baseline Preview before committing.
4. Apply the changes, then use Reapply Baseline so the existing character picks up the updated skill values.
5. Load the profile and verify the character skills panel and the hideout stations show the new state.

**Expected result:** The character shows the advanced hideout configuration with matching crafting options, and the skills panel displays the raised baseline appropriate to the mid-game stage.

### Resetting to a Clean Profile While Keeping Saved Presets
**Goal:** Return the game to an untouched profile baseline after experimenting, while preserving favorite configurations for later use.
**Steps:**
1. Save a customized variant by duplicating a preset in the Preset Gallery, so the preferred setup remains available after a reset.
2. Confirm Configuration Persistence is enabled in Additional Settings so preset, stage, and module choices are retained across launches.
3. Use Reset to Default Construction in Hideout Starting State to restore the untouched hideout, then apply Reset to Clean Default in Additional Settings to restore the overall profile baseline.
4. Reload the profile and check that the trader and quest menus reflect the clean default state.
5. Reapply the saved preset or stage choice to a new character whenever the previous configuration is wanted again.

**Expected result:** A clean, default profile state with no leftover customization, while the duplicated preset and saved settings remain available to reapply to future characters.

## Installation

Alright, soldier—time to get this profile up and running in your SPT-AKI 3.10 install. Do it properly and you'll be in the raid before the scavs know what hit 'em.

First things first: make sure you're running a clean SPT-AKI 3.10 setup. This profile was forged for that version specifically, and mixing it with other builds is a one-way ticket to a corrupted save and a lot of swearing.

1. **Shut everything down.** Close the SPT launcher, the server, and any game instance. A hot-swap while the server's running is how profiles get eaten.
2. **Locate your user profiles folder.** Inside your SPT install directory, navigate to `user/profiles`. This is hallowed ground—back it up before you touch anything. Seriously. Copy your existing profile files somewhere safe so you can roll back if the raid goes sideways.
3. **Drop in the Nobemar profile.** Take the profile file from this package and place it directly into `user/profiles`. Keep the filename exactly as shipped—don't get creative with renaming unless you know how to update the matching entry in the server config.
4. **Point the server at it.** Open your server's core config and make sure the active profile ID matches the file you just dropped in. If you're running multiple profiles, double-check you've selected the right one before launching—nothing stings like loading into the wrong stash.
5. **Fire up the server, then the launcher.** Let the server finish its startup pass and register the new profile before the launcher connects. Rushing this step is how you end up with an empty character screen and a confused look on your face.
6. **Verify in-game.** Load in, check your stash, your PMC, and your hideout state. If everything's where it should be, you're clear to deploy. If something looks off, close out and re-check step 3—nine times out of ten it's a misplaced file or a stale profile ID.

One last thing, modder to modder: this profile plays nicest with a vanilla-ish mod list. Heavy overhauls that rewrite profile structure can cause conflicts, so if you're stacking mods, test incrementally. And if you break something, your backup from step 2 is your extraction point. Now gear up and get out there.

## Compatibility

This profile is built to sit snugly inside the SPT-AKI 10 ecosystem, and it plays nicest when it's the only sheriff in town. Drop it into a fresh profile slot and it'll ride smooth with the base SPT-AKI 10 experience, no extra meddling required.

If you're running other profile-editing or save-mangling mods, do yourself a favor and load this one clean first — overlapping tweaks to the same stash, trader, or quest data can turn a tidy raid into a scav's nightmare. Server-side mods that touch trader assortments or quests are generally fine, but if something starts acting haunted, pull this profile out of the mix and see if the ghosts follow.

Version matters, comrade. This profile is tuned for SPT-AKI 10 specifically — older or newer AKI builds may shrug it off or spit errors, so keep your loader in the same weight class. When in doubt, back up your existing profile before swapping in Nobemar, because once a save gets scrambled, there's no insurance payout for that.

And remember: a profile is only as loyal as its neighborhood. Keep your SPT install clean, keep your mods honest, and this one will carry you through the raids just fine.

## Credits

This little bunker of a profile exists because a handful of stubborn scavs refused to let it die in a dark corner of the hideout. First and foremost, the original architects of Escape From Tarkov built the brutal, beautiful world we're all still crawling through — every creaking floorboard and flickering light is theirs. The SPT-AKI crew carved out the single-player sanctuary that makes a profile like this even possible, and their patience with the rest of us tinkerers deserves a toast raised in a dark corner of Reserve.

The Nobemar profile itself is a labor of love stitched together over too many late-night raids and questionable energy drink decisions. Credit goes to the early testers who dove in blind, got flattened by the first scav they met, and came back grinning with bug reports anyway. Special thanks to the modders whose tools and quiet wisdom echo through this project — you know who you are, and so does the guy crouched behind the fuel tank. And to every player who loads this profile up expecting a fair fight: you're the reason it exists. Now go loot something before the lights come back on.

## License

This little creation is free to roam, tinker with, and rebuild however your wasteland heart desires. Take it apart, bend it to your playstyle, splice it into your own stash of tweaks, or ship it alongside your own mods — no permission slips, no bureaucratic red tape. Just don't slap a price tag on it or claim you forged it from scratch; credit where credit's due is the only toll on this road. Keep the original spirit intact, pass along the same freedoms you received, and let the scavs of the community keep the good stuff circulating. May your raids be profitable and your extract always nearby.