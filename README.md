# ONI Together Transports

Custom network transports for [Oxygen Not Included Together](https://github.com/Lyraedan/Oxygen_Not_Included_Together).

ONI Together already ships with built-in Steam and LiteNetLib networking. The mods here
add extra transports through the `ONI_Together_API` custom transport API. Each transport
is a standalone mod that sits next to ONI Together and shows up under **Custom** in the
host/join screen.

> The host and every joining player need ONI Together and the **same** transport mod.
> Built-in Steam and LiteNetLib keep working without any of these.

## Available transports

| Transport | Provider id | Under the hood | Internet play | Save transfer |
| --- | --- | --- | --- | --- |
| [EOS](#eos) | `eos` | Epic Online Services P2P | Yes, relay or direct, no port forwarding | Normal packet path |
| [Riptide](#riptide) | `riptide` | UDP | Direct IP / port forwarding | Direct TCP (`port + 1`) |
| [TCP](#tcp) | `tcp` | TCP | Direct IP / port forwarding | Direct TCP (`port + 1`) |

### EOS

Epic Online Services P2P. Players log in with an Epic account, then join with a short
lobby code or through the public lobby browser. Works across Steam and Epic copies of the
game and needs no port forwarding.

- Steam Workshop: [Here](https://steamcommunity.com/sharedfiles/filedetails/?id=3847673454)
- Release page: [Here](https://github.com/Lyraedan/ONI-Together-Transports/releases)

### Riptide

Riptide over UDP for LAN and direct IP play, and the replacement for the old built-in
Riptide transport (removed from the main mod). Defaults to UDP `8080`, with TCP `8081`
used for save transfer.

- Steam Workshop: [Here](https://steamcommunity.com/sharedfiles/filedetails/?id=3847674356)
- Release page: [Here](https://github.com/Lyraedan/ONI-Together-Transports/releases)

### TCP

Plain TCP sockets, the simplest transport to reason about and debug. Defaults to port
`7777`, with save transfer on `7778`. Everything is reliable and ordered, so a bad link
can stall behind head-of-line blocking.

- Steam Workshop: N/A
- Release page: [Here](https://github.com/Lyraedan/ONI-Together-Transports/releases)

## Installing a transport

1. Install [ONI Together](https://steamcommunity.com/sharedfiles/filedetails/?id=3630759126)
   and make sure it loads.
2. Download the transport from its release page (or subscribe on the Steam Workshop) and
   put the mod local folder
3. Enable both **Oxygen Not Included Together** and the transport in the mod list.
4. Host or join from the **Custom** tab and select the matching transport. Each transport
   remembers its own settings.

## Made your own transport?

Community transports are welcome. Start from the
[example transports](https://github.com/Lyraedan/ONI-Together-Example-Transports) or the
[custom transport docs](https://github.com/Lyraedan/Oxygen_Not_Included_Together/blob/main/README_NUGET.md#custom-network-transports),
then tell me on the [Discord](https://discord.gg/HtHGSazYsK) or open an issue / PR here
and I'll add it to the list.

## Links

- [ONI Together](https://github.com/Lyraedan/Oxygen_Not_Included_Together)
- [Custom transport API](https://www.nuget.org/packages/ONI_Together_API)
- [Example transports](https://github.com/Lyraedan/ONI-Together-Example-Transports)
- [Discord](https://discord.gg/HtHGSazYsK)
