# QuanzaResources

Optional client-side cosmetics for the Quanza Minecraft server.

## Quanza Heraldry 1.0.0

The initial resource pack provides seven custom heraldic patterns for shields and banners: War Chevrons, Recon Ring, Winged Sword, Military Laurels, Recon Star, Imperial Crown, and Fortress.

- Target: Minecraft Java 26.3 (Paper server).
- Custom pattern registration requires the matching server-side Quanza Heraldry datapack.
- No additional Java client mods are required.
- Resource pack acceptance is optional; gameplay remains available without the pack.
- Bedrock clients can use equipment through Geyser/Floodgate, but custom artwork and some tooltip formatting do not translate faithfully.

## Distribution

Versioned resource pack ZIP files will be published under GitHub Releases. Install the ZIP unchanged in the client resourcepacks directory, or accept the optional server-provided pack when server distribution is configured.

The initial pack has passed local Java rendering, crafting, persistence, and cross-platform equipment tests. Automatic server distribution remains to be validated.

## Release policy

Preserve previous releases for rollback. Publish new versioned assets rather than replacing existing ZIP files. Verify the SHA-1 of each published ZIP before configuring the Minecraft server.

This repository is intended for client resource distribution only. Server credentials, private configuration, world data, and unrelated plugin source code do not belong here.
