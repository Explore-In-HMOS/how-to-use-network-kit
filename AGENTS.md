# How To Use Network Kit

HarmonyOS smart watch codelab that exercises Network Kit: an HTTP GET (standard and streaming), a WebSocket echo session and a TCP socket echo session, each on its own page with a live log. Part of the [Explore-In-HMOS sample catalog](https://github.com/Explore-In-HMOS/hmos-index).

## Project

| | |
|---|---|
| Platform | Smart wearable (HarmonyOS watch); also declares phone, `deviceTypes: ["phone", "wearable"]` |
| Language | ArkTS with ArkUI, Stage model, `Navigation` with a route map |
| SDK | HarmonyOS 5.1.0(18), target and compatible (`build-profile.json5`) |
| Kits | Network Kit (`@kit.NetworkKit` `socket`, `webSocket`; HTTP through `@ohos.net.http`), Basic Services Kit |
| Permissions | `ohos.permission.INTERNET` |
| Tested on | Huawei Watch 5 |

## Layout

| Path | Role |
|---|---|
| `entry/src/main/ets/pages/Index.ets` | Menu with the three tests, hosts the `Navigation` stack |
| `entry/src/main/ets/pages/HttpPage.ets` | HTTP GET and streaming request with progress events; URL from the `url` string resource |
| `entry/src/main/ets/pages/WebSocket.ets` | Connect, send, close against `wss://echo.websocket.org` |
| `entry/src/main/ets/pages/TcpSocket.ets` | Bind, DNS lookup, connect, send, close against the tcpbin.com echo server (`TCP_HOST`, `TCP_PORT`) |
| `entry/src/main/ets/utils/PermissionsUtil.ets` | Runtime permission request helper |
| `entry/src/main/resources/base/profile/route_map.json` | Page routes for `Navigation` |

## Before it runs

- `bindAddress` in `TcpSocket.ets` is empty: set it to the watch's local IP address before the TCP test.
- `streamByteUrl` in `HttpPage.ets` is empty: set it to a URL with a large response before the streaming test.
- `TcpSocket.connect` needs an IP address: the page resolves `TCP_HOST` with `connection.getAddressesByName` first. Keep that step if you change the host.
- The tests call public echo servers (jsonplaceholder.typicode.com, echo.websocket.org, tcpbin.com); the watch needs internet access, and results depend on those services being up.

## Build and run

1. Open the repository root in DevEco Studio 5.1 or later; the first sync runs `ohpm install`.
2. Signing: `signingConfigs` in `build-profile.json5` is empty on purpose. Use File > Project Structure > Signing Configs > Automatically generate signature, or a manual profile with the watch UDID.
3. Build: Build > Build Hap(s), or `hvigorw assembleHap --mode module -p product=default` with the DevEco command line tools.
4. Run on a watch or the emulator. Device setup: [Run on a Smart Wearable](https://github.com/Explore-In-HMOS/hmos-index/blob/main/docs/GETTING_STARTED.md#5-run-on-a-smart-wearable).

## Conventions

- Write "HarmonyOS", never "HarmonyOS NEXT" or "Harmony OS", in code, strings and docs.
- The first line of `README.md` is the catalog index note; keep it first. README titles use "How To ..." with every word capitalized.
- Never commit signing material (`*.p12`, `*.cer`, `*.p7b`).
- License: MIT, `Copyright (c) <year> Explore-In-HMOS`.
