# HUD Studio UI

Live UI updates for **HUD Studio**, a HUD plugin for Space Engineers 2.

The plugin (in dev mode, with a `remote.json` pointing here) checks this repository for new commits and applies
them while the game runs: new styles and look changes swap in live; a new core is used after a restart.

## What is here

| file | what it is |
|---|---|
| `manifest.json` | every file of the current update with its size and SHA-256, the update's version number, and the core the views were built for |
| `manifest.sig` | the developer's ECDSA P-256 signature over `manifest.json` |
| `code/` | the plugin's DLLs for this update |
| `styles/` | style tuning (JSON), when an update carries any |

## Why it is safe to point the plugin here

The plugin applies an update only when `manifest.sig` verifies against the public key built into it, and every file
matches its hash in the signed manifest. The private key never leaves the developer's PC, so a change pushed by anyone
else, or any edit to a file here, is refused. Older updates are never re-applied.

`code/0Harmony.dll` is [Harmony](https://github.com/pardeike/Harmony) by Andreas Pardeike, MIT licensed
(`code/0Harmony-LICENSE.txt`).
