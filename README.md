# GC Workshop

Metadata-only collection for loading and downloading the shared GC addon set.
Open `addon.gproj` in Workbench, with the Core, Units, Missions and Lobby Dev
checkouts available. There are no scripts, overrides, bundled third-party assets,
or MCP requirements in this addon.

The development identity is `GlobalConflictsWorkshopDev`, GUID
`6B8E05204D634FA9`. This preserves the earlier Workbench collection prototype's
unpublished identity. It is a Dev collection, not a published release: its GC
dependencies use Dev identities. Do not substitute release GUIDs piecemeal or
publish it as a release collection until those matching packages are available.

## Dependency ownership

- **Core:** shared systems and mod-pack behavior. Core loads ACE All in One Dev,
  ACE Wirecutters Dev and ACE Medical AI Dev. CSI supports the compass.
  GC Workshop includes RHS Status Quo separately so Core can load without it.
- **Units** owns the shared loadouts and equipment overrides.
- **Missions** owns the mission worlds, headers and per-scenario runtime addon lists.
- **GC Workshop** declares shared terrain, equipment, framework and gameplay
  providers. Its Missions Dev dependency is `62D55563549DA97C`. Install any
  additional providers in the mission's runtime list before editing that world.

Keep Tactical Flava components separate. The umbrella includes BM-21.
WolfsBuildingPack remains a direct requirement because other terrains use it
without Longmoor. Zagoria 89 BMP2 and its fix are mission-specific because
the vehicle requires TALOS. M4 MAAWS brings Laser Rangefinder when selected.
These packages remain available to individual missions.

## Downloading and updating

Publish this project separately through Workbench to create its Workshop listing.
In Reforger, use the collection's native **Download dependencies**, **Update
dependencies**, and **Enable dependencies** actions as offered by the Workshop.
Updating the collection package alone is not a promise that every dependency has
been updated; the native dependency update action handles that separately.
Loading it activates its dependency set; loading an addon is not a background
updater. Republish the collection when its selected dependencies change.

Use the GC Lobby mission launcher on the server. Configure always-on systems in
the server baseline or GC Core. Keep the authoring collection out of that baseline.

Keep this project outside GC Lobby's Workshop package. The migration receipt and
validation live in the GC Lobby repository at
`external/development/dependency-migration`; they are development evidence only.
