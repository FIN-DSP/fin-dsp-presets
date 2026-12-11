# FIN-DSP Presets

The Butterchurn / MilkDrop visualizer preset library for FIN-DSP MOD Radio
(https://fin-dsp.github.io/mod-player.html).

15,033 presets, deduplicated by name and validated to load in Butterchurn
2.6.7 (the version the player vendors). Each preset is a Butterchurn preset
object (`baseVals`, `shapes`, `waves`, `init_eqs_str`, `frame_eqs_str`,
`pixel_eqs_str`, `warp`, `comp`).

## Sources

- ansorre/tens-of-thousands-milkdrop-presets-for-butterchurn — 15,056 presets
- dairyking98/hyperchurn (presets/butterchurn-presets.json) — 395 more
- The player's own vendored fallback set (butterchurn-presets 2.4.7) — 3 more
- jberg/butterchurn-presets v3 and zz-plant/stims were NOT included: their
  presets are raw MilkDrop EEL source (bare `if(` calls, bare `fps`/`time`/
  `q1` variables) which Butterchurn 2.6.7 cannot compile. 460 presets from
  the merged set were also skipped for the same reason; see skipped.json.

## Layout

- `presets-index.json` — `{version, count, shardSize, shards, names}`.
  `names` is the full preset list in sorted order; the preset at position
  `i` lives in shard `floor(i / shardSize)`.
- `shards/shard-000.json` … `shards/shard-030.json` — JSON objects
  `{presetName: presetObject}`, 500 presets per shard.
- `skipped.json` — presets excluded during the build, with the reason.

## How the player loads it

The player fetches `presets-index.json` from
`https://raw.githubusercontent.com/FIN-DSP/fin-dsp-presets/main/` when the
visualizer first starts, then fetches a shard on demand the first time a
preset from it is selected. The small vendored `presets.js` (14 presets)
stays as the fallback when this library cannot be reached.

## License

Presets are by their original MilkDrop authors, as collected by the sources
above (MIT where the source states it). See each source repo for its terms.
