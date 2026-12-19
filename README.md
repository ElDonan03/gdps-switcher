# GDPS Switcher

**Current version:** 2.0.3  
**Supported Geometry Dash version:** 2.2091 (Windows and Android 64-bit)  
**Geode SDK:** 6.1.0  
**Required dependency:** [Server API](https://github.com/ElDonan03/server-api) 4.0.3

GDPS Switcher lets you switch between Geometry Dash Private Servers (GDPS) without manually changing the game's server configuration.

## Features

- Separate save data for each configured server.
- Import and export server lists.
- MOTD and server logo support. Server owners can see the [server integration guide](https://github.com/ElDonan03/gdps-switcher/wiki/Server-Integration).
- Integrates with Server API 4.0.3 to route supported Geometry Dash web requests through the currently selected GDPS.
- Supports Windows and Android 64-bit builds for Geometry Dash 2.2091.

## Compatibility and request routing

Server API 4.0.3 provides the request-routing layer used by this release:

- Geode mods that use Geode's `web::WebRequest` for official Geometry Dash endpoints can have those requests routed to the active GDPS.
- Automatic mod-request redirection can be controlled with the **Redirect mod requests** setting in Server API.
- A request can opt out by including the `__SERVERAPI_NO_OVERRIDE_URL=1` cookie.
- The legacy `__SERVERAPI_OVERRIDE_URL=1` cookie can explicitly request redirection.
- Requests to unrelated external services are not redirected.

This does **not** guarantee compatibility with every mod. Mods using their own networking stack, hard-coded external services, or features that a GDPS does not implement may still be incompatible.

## Requirements

- Geometry Dash 2.2091.
- Geode SDK/runtime 6.1.0.
- Server API 4.0.3 installed and enabled.

## Notes and known limitations

- GDPS Switcher does not create GDPS servers; it only connects to existing servers.
- A server that does not support the current Geometry Dash version may not work.
- Some mods may not function correctly on private servers, even when request routing is enabled.

## Credits

- [Brift](https://x.com/BriftXD) — Pencil icon.
- [Geode Discord](https://discord.com/geode) — Help and support.
- [Uproxide](https://x.com/uproXide) — Event levels in 2.206 (idea and parts of the implementation).
- [TheSillyDoggo](https://github.com/TheSillyDoggo) — macOS event-level bindings for 2.206.
- [OmgRod](https://github.com/OmgRod) — API suggestions and initial implementation.
- [RighteousRyan](https://github.com/RighteousRyan1) — Save-file bug investigation and testing.
- [cdc](https://github.com/cdc-sys) — Server URL regular expression.

## Issues

Please report bugs and compatibility problems in the [ElDonan03/gdps-switcher issue tracker](https://github.com/ElDonan03/gdps-switcher/issues).

## Source code

[GitHub repository](https://github.com/ElDonan03/gdps-switcher)
