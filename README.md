# JARVIS plugin store

The plugins JARVIS can install from its store (Studio → Store). Each plugin is one JSON file —
**no code runs from a plugin** — and is off until the user turns it on (Settings → Plugins);
every plugin ability goes through JARVIS's permissions.

To publish: put this folder's contents in a **public** GitHub repository (e.g. `jarvis-plugins`),
then in JARVIS: Studio → Store → `owner/jarvis-plugins`. After adding or changing a plugin, run
`python tools/build_store.py` (in the JARVIS project) and commit the new `index.json`: JARVIS
installs a plugin only if its file matches the SHA-256 in the index.
