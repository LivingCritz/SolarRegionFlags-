# SolarRegionFlags-
Add country flags, player overrides and flag shortcodes to your server.


# SolarRegionFlags

**Tagline:** Add country flags, player overrides and flag shortcodes to your server.

## Overview

Add country flags, player overrides and flag shortcodes to your server. This build is supplied with configurable resources and the features listed below.

## Features

- Country flags, player overrides and a flag selector
- Configurable chat shortcodes and display options
- GeoIP settings and optional resource-pack configuration


## Installation

1. Back up the server and use a compatible test server.
2. Install required dependencies listed below, including an economy provider if the feature requires one.
3. Place the supplied JAR in `plugins/` and restart the server.
4. Review the generated plugin data folder and customize its configuration. Restart or use the documented reload command where appropriate.
5. Test commands, permissions, integrations and the server log before deploying.


## Dependencies and integrations

- Required in plugin.yml: None declared.
- Optional/load-order integrations in plugin.yml: `PlaceholderAPI`, `ProtocolLib`, `packetevents`, `UnlimitedNameTags`, `ItemsAdder`, `Geyser-Spigot`, `floodgate`, `TAB`, `LuckPerms`
- Server-loaded libraries declared: None declared.

Soft dependencies are not necessarily sufficient for every feature; configuration may require additional services or providers.


## Commands

- `/<command> <reload|info|lookup|setflag|clearflag|gui>` — Manage SolarRegionFlags configuration, lookups, overrides, and flag selector. Aliases: `/srflags`, `/srf`, `/solarflags`.
- `/<command>` — Open the Country Flags selector GUI. Aliases: `/flags`, `/country`.


## Permissions

- `solarregionflags.admin` — Access to administrative commands (/srflags reload, info, lookup, setflag, clearflag). Default: `op`.
- `solarregionflags.see` — View country flags when require-permission is enabled. Default: `True`.
- `solarregionflag.see` — View country flags when require-permission is enabled (alias). Default: `True`.
- `solarregionflags.bypass` — Hides the player's own flag from display. Default: `False`.
- `solarregionflags.hide` — Hides the player's own flag from display (alias). Default: `False`.


## Placeholders and message tokens

These identifiers were found in the bundled compiled code or configuration; validate output on your server with PlaceholderAPI where applicable. Names alone do not establish runtime compatibility.

- `%SolarRegionFlags_flag%`
- `%SolarRegionFlags_srf_flag%`
- `%SolarRegionFlags_own_flag%`
- `%SolarRegionFlags_my_flag%`
- `%SolarRegionFlags_solarflags_flag%`
- `%SolarRegionFlags_code%`
- `%SolarRegionFlags_iso%`
- `%SolarRegionFlags_country%`
- `%SolarRegionFlags_name%`
- `%SolarRegionFlags_emoji%`
- `%SolarRegionFlags_code_flag%`
- `%srflags_flag%`
- `%srflags_srf_flag%`
- `%srflags_own_flag%`
- `%srflags_my_flag%`
- `%srflags_solarflags_flag%`
- `%srflags_code%`
- `%srflags_iso%`
- `%srflags_country%`
- `%srflags_name%`
- `%srflags_emoji%`
- `%srflags_code_flag%`
- `%srf_flag%`
- `%srf_srf_flag%`
- `%srf_own_flag%`
- `%srf_my_flag%`
- `%srf_solarflags_flag%`
- `%srf_code%`
- `%srf_iso%`
- `%srf_country%`
- `%srf_name%`
- `%srf_emoji%`
- `%srf_code_flag%`
- `%solarflags_flag%`
- `%solarflags_srf_flag%`
- `%solarflags_own_flag%`
- `%solarflags_my_flag%`
- `%solarflags_solarflags_flag%`
- `%solarflags_code%`
- `%solarflags_iso%`
- `%solarflags_country%`
- `%solarflags_name%`
- `%solarflags_emoji%`
- `%solarflags_code_flag%`

Shortcodes in the default configuration include `:in:`, `:india:`, `:flag_in:`, `:srf_flag:`, `:my_flag:`, `:own_flag:`, and `:country_flag:`. Output depends on settings and context. Dynamic flag parameters and naming aliases should be tested before use.


## Setup and configuration

### Configure country flags

1. Choose `display.mode` in `config.yml`: the bundled file documents `SPRITE_HEAD`, `RESOURCE_PACK_GLYPH` and `EMOJI`.
2. Review nametag, tab-list, visibility and disabled-world settings. Test against any other nametag or tab-list plugin in use.
3. Decide whether GeoIP is appropriate for your server. The bundled defaults enable GeoIP and configure an HTTP fallback that sends the player IP to `ip-api.com`. Review privacy obligations and settings before production.
4. For glyph mode, follow the bundled `resource-pack` and `flags/` configuration comments and test pack delivery on clients.
5. Use `/solarregionflags` management options and `/countryflags` to verify lookups and player selection. Check `/solarregionflags` help for full argument syntax.

Local shortcode examples from the configuration include `:in:`, `:india:`, `:flag_in:`, `:srf_flag:`, `:my_flag:`, `:own_flag:` and `:country_flag:`.

## Compatibility and release notes

GeoIP is enabled by default. The configured HTTP fallback contains the player IP in a request to ip-api.com; review privacy, consent and data protection before enabling it. A local GeoLite2 database may be configured. Do not claim all display integrations work without testing.

Static inspection only: no server startup, integration, gameplay, permissions, economy, performance or Folia tests were performed.

