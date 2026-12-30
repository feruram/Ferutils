# Ferutils App guide

## Backups

- Stored in `backups` inside your data folder.
- Database backups keep owned items, notes, registration IDs, and database metadata, without downloadable API caches. Settings backups are stored separately.
- Older database backups are reduced automatically when safe; their saved inventory is preserved. After restoring, market data is fetched again as needed.
- Default: 5 database backups and 5 settings backups, within a combined 1 GiB budget. Manual backups count toward these limits.
- Older backups are removed automatically. The newest database and settings backup are always kept, even if they exceed the budget.
- Change `Backup generations` and `Backup budget (MiB)` in Settings, then save and restart the App.
- Copy backups you want to keep indefinitely outside the `backups` folder. Inventory, exports, saved runs, and run logs are not cleaned up.

## Start

1. Start `FerutilsApp.exe`.
2. Wait for `MOD ○ Waiting`, then launch Minecraft.
3. Confirm that the status changes to `MOD ● Connected`.
4. Select `Lootrun`, `Item Manager`, `Mount Manager`, or `Settings`.

## Mount Manager

- **Feeding**: hover Wyvern Reins to preview a plan without registering. Check Gen; it is approximate until you link the parents. If Max is missing, hover the reins in the Feeder or enter the values.
- **Recent hovers**: click any of the last three distinct previews. History is temporary and does not add mounts to the stable. New hovers update the plan automatically unless you have unsaved edits.
- Hold the gear registration key (default **Left Alt**) over a slot to add a Wyvern. Each registration creates a separate entry, even for identical hatchlings. Give each one a short name.
- **Update an existing Wyvern**: hover its reins in the Feeder first, then select the registered Wyvern, click **Import hover**, verify the values and **Save changes**. Fresh Gen 0 Wyverns with 240 Potential use 30 per stat as a starting assumption.
- **Feeding order**: follow the steps from top to bottom. A ride step names one stat to train. If no Limit is high enough, feed the listed materials first.
- **Fewest types** is off by default. Turn it on to use fewer different materials, even if you need more units.
- **Base feeding time** excludes riding, powerups and time already elapsed. The planner orders the selected materials to shorten feeding at low Limits. At a rounded-up average Limit of 20 or higher, ordinary materials all take six hours. At 11, the [feeding table](https://wynncraft.wiki.gg/wiki/Mounts#Feeding_Time) has no entry, so the estimate uses a range between neighboring tiers.
- **Gen 0: use crafting materials** switches Gen 0 plans and supply totals from Hearty Kibble I to level 10 materials. Leave it off for the default Kibble plan.
- **Breeding**: select A and B, then **Pair**. Prefer the same generation and Primary, with a small Limit gap. Feed both to Max. Fully train A unless B is already fully trained. After breeding in game, register the child, select the pair and choose **Link child**. The parents remain in the history but no longer count toward supplies.
- **Mount Prices**: [edit estimates or inspect TM samples](MOD_GUIDE.md#mount-prices). Only 240 Potential Wyverns contribute to TM statistics.

| Generation | Target Current in one stat | Materials |
| --- | --- | --- |
| 0 | None | Hearty Kibble I × 10 per fresh Wyvern |
| 1 | 50 | Silver, Jungle, Rye |
| 2 | 80 | Diamond, Pine, Rice |
| 3 | 100 | Voidstone, Sky, Hemp |
| 4 | 115 | Cinnabar, Redwood, Heather |

Quantities depend on each stat's remaining Limit gap. Stop feeding when all Limits reach Max. For Gen 4, reach 1,280 Potential with [Golden Blend](https://wynncraft.wiki.gg/wiki/Golden_Blend) if needed, finish feeding, then train all stats to Max. Ferutils does not feed or breed mounts automatically.

Back up `mounts.json` separately from the gear database.

## Lootrun

The Advisor ranks the choices visible in Minecraft from the current run state.

While the mod is connected, Beacon choices, selections, Challenge results, Mission choices, and Trial choices are synchronized when Wynntils exposes them. The player still makes every game action.

Any visible choice can be selected in the App. The recommendation has a larger action button, but it is not mandatory.

In-game Beacon Rerolls are detected automatically when the Wynncraft Reroll link is clicked. Complete Wynncraft Beacon prompts synchronize candidates after normal Challenges, Rerolls, and `/class` reloads; the Wynntils Beacon model is used as a fallback.

Loading a saved Lootrun state restores the current Beacon candidates from the connected mod automatically.

If synchronization stops, open `/class`, select `Reload game state` under `Run status`, then return to the Lootrun. The App waits for a complete Beacon set before replacing its phase and candidates.

Mission and Trial candidates are loaded automatically when available. Their manual picker opens only from the candidate selection button.

Select a goal under `Run status`. The selected goal remains active for later runs and App restarts.

Use the correction controls when a value could not be read. Use `Resume` when joining a run already in progress.

The editable strategy file is stored at:

`FerutilsData\settings\lootrun-strategy.toml` beside `FerutilsApp.exe` (new installations).

The complete latest strategy is bundled with the App and attached separately to each Release. Select another TOML file with `Settings` → `Lootrun strategy`, then save. `Open strategy` opens the selected file. Schema 1 and 2 files are upgraded while keeping compatible settings.

After a Lootrun ends, select `Export run log` to save a JSON record. No file is created unless you select a save location.

- Use `Save` before closing the App, then `Load` when resuming. The final log includes the saved history and new events.
- Logs include the strategy filename used for each event. Earlier events keep their original filename if you switch strategies between sessions.
- Older state-only saves still load, but their missing earlier events cannot be recovered.

See [Strategy file format](STRATEGY_FORMAT.md).

### Local AI

1. Obtain a compatible Ferutils model. This release includes the AI runtime, but no trained model.
2. Keep `manifest.json`, `policy.onnx`, and `verification.json` together. The data folder's `models` subfolder is a suitable location.
3. Open `Settings` → `Lootrun advisor` and choose `Local AI`.
4. Use `AI model (manifest.json)` to select the model, then save.

The model name appears above the recommendation when it is ready. Switching models or returning to `Strategy file` takes effect on Save. No GPU or separate AI software is required by the packaged Windows App.

- Loading, model errors, unsupported Goals or missing inputs: the selected strategy file supplies recommendations and the status shows the fallback.
- `AI error`: check that all model files belong to the same package. Reselect a compatible model and save to retry.
- Reroll and end-run recommendations do not perform Minecraft actions.
- Run logs include the model name, version and checksum for AI recommendations. Saved logs retain this information when resuming.
- AI ranking scores are not success probabilities. Model quality depends on the supplied model.

## Item Manager

Hover identified gear in Minecraft to view:

- Reference price
- Actual IDs and roll percentages
- Number of owned copies
- Role-based comparison with the relevant owned copy
- Separate `Not owned` and `Upgrade` decisions
- The IDs used for the comparison and their differences

Analysis continues after the cursor moves away. Earlier results remain in the Minecraft link history.

Hover unidentified gear to show the market price beside each possible item in Minecraft. These are typical identified asking prices; final IDs and the unidentified item's sale price are still unknown. Keep the App running to load these prices.

Hold `Left Alt` while hovering gear to register it. Identical stats are not registered twice. The registration key can be changed in the mod settings.

Hold `Right Alt` while hovering gear to remove its registration. This does not remove the Minecraft item or other owned copies. A backup is saved first. Both hotkeys can be changed in the mod settings (`O`).

After removal, analysis updates automatically. With no owned copies left, the item shows `Not owned`; otherwise it is compared with the remaining owned copies.

Unowned gear is recommended for registration even with limited market samples. Market-value decisions use the price shown in the tooltip and the threshold in Settings.

Regular and Masterwork gear are priced separately. Existing owned items use the current ID ranges when re-analyzed; no re-registration is needed. Estimates reflect observed asking prices, not guaranteed sale prices.

Gear and Ingredients with the same name are analyzed separately.

- `★ Melee`, `★ Mobility`, etc.: a role's best owned copy. Tied leaders share the badge.
- `★ Overall IDs`: the highest overall ID rolls when no role is known.
- `vs Spell #353`: the role and registration number used for comparison.
- Zero differences against the same copy are hidden. `Equal` means matching rolls; `Comparison: missing IDs` means a comparison is unavailable.

The `Owned items` tab supports filtering, ID comparison, notes, JSON/CSV export, duplicate cleanup, reload, and re-analysis.

Price analysis uses matching item names across all available listing pages. Listings without ID data cannot contribute to ID-based estimates. Similarly named gear, such as Warp and Masterwork Warp, is not combined.

### Organize owned items

In `Owned items`, select an `Organize` filter. Use `Refresh analysis` for up-to-date comparisons.

- **Outclassed in known roles:** one owned copy matches or exceeds every ID used by the market-supported roles, with at least one improvement. Any loss in other IDs is shown separately.
- **Outclassed in all IDs:** one owned copy matches or exceeds every variable ID, with at least one improvement. No market-supported role is required.
- **Roles unresolved:** review items with several copies of the same name. The default minimum is 3; change the count beside the filter.

Select a candidate to see its reference registration number, actual IDs, and percentage-point differences. `Compare with reference` selects both copies together. Comparisons follow the usual ID roll direction; special builds may value different stats. Missing or incompatible stats never establish dominance.

These are review candidates, not disposal instructions. Nothing is deleted automatically. Existing registration-removal controls affect the App inventory only, not Minecraft items. General-purpose stat preferences are not used to declare an item inferior.

### Optional price weights

- Open `Settings` → `Item Manager rules`, enable `Wynnpool price weights` and/or `Nori price weights`, save, and restart the App. Both are off by default.
- Weights describe community preferences, not guaranteed sale prices. Official Wynncraft data supplies ID ranges, not price weights.
- Current catalogs cover Mythic gear. Other gear keeps the usual estimate unless an exact, compatible scale becomes available.
- Weighted estimates require enough complete samples and lower validation error. Missing IDs, unsupported rolls, Shiny gear, or unavailable weight services use the usual model.
- Item details show the selected source and scale, or why the usual model was retained. Prices reflect observed listings, not confirmed sales.
- Turn both options off to restore the usual estimation method. Ingredients and ownership-comparison weights are unchanged.

## Ingredients

Hover an Ingredient or search its name in the App to view its per-item price and stack total. Ingredients are not registered as owned gear.

## Settings

Save and restart the App and Minecraft after changing connection settings.

- `Language`: Auto, Japanese, or English
- `Data folder`: owned items, backups, exports, settings, and logs
- `Wynnventory API key`: market-price access
- `Wynnpool price weights` and `Nori price weights`: optional price-estimation aids; save and restart the App
- `App host` and `App port`: mod connection
- `Item Manager link` and `Lootrun link`: enable or disable integration
- `Lootrun strategy`: selects a Lootrun strategy TOML file
- `Lootrun advisor`: strategy file or local AI; applies on Save
- `AI model (manifest.json)`: selects or replaces the local model; applies on Save
- `Open strategy`: opens the selected strategy file
- `Open folder`: opens the current data folder
- `Back up`: creates an owned-item backup
- `Update and restart`: verifies and installs the latest App, saves and restores the run, and restarts automatically
- `Update strategy`: downloads the latest standalone strategy beside the selected TOML and switches to it after validation

Upgrade from 0.10.0 or earlier by extracting the new ZIP once. Later updates need no manual extraction. The updater exchanges only the EXE and runtime folder, retaining user data. A failed replacement or exited new App restores the previous executable. If startup remains unconfirmed, recovery files remain in `.ferutils-update` beside the EXE; do not delete them. Successful-update temporary files are cleaned automatically. Strategy updates keep previous files and reject modified same-name files. Both downloads use SHA-256 verification. The MOD is updated separately.

New installations save data in `FerutilsData` beside the EXE. Saved custom locations are retained. Changing `Data folder` copies data and switches the running App immediately; the original files remain. JSON run saves directly inside the data folder are included, but externally saved files are not moved.

## If data does not update

1. Confirm that the top bar shows `MOD ● Connected`.
2. Use matching App and mod versions.
3. Check that Item Manager and Lootrun integration are enabled.
4. Restart the App first, then Minecraft.
5. Review `logs\app-errors.log` in the data folder.

See the [mod guide](MOD_GUIDE.md) for Minecraft controls.
