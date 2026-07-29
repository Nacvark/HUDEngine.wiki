🌎 Choose language: **EN — English** · [RU — Русский](Home-RU)

# HUDEngine

A server-side HUD engine for Paper and Folia. Players install nothing: the plugin builds a resource
pack, the server sends it, and the HUD appears.

## Install

Drop the jar in `plugins/` and start the server. On first start the plugin writes an example HUD into
`plugins/HUDEngine/` and compiles it, so there is something on screen before you change anything.

![Starter HUD](https://raw.githubusercontent.com/Nacvark/HUDEngine/main/docs/img/starter-hud.png)

The pack lands in `plugins/HUDEngine/build/HUDEngine.zip`. Nothing sends it to players yet — that is
the one decision you have to make, and it is on the [Resource pack](Resource-Pack) page.

There are no required dependencies. PlaceholderAPI is used if present and ignored if not.

## Where to go next

| Page | What is on it |
|---|---|
| [How a HUD is built](HUD-Format) | folders, huds, layouts, elements, coordinates, values, conditions |
| [Fonts](Fonts) | using your own TTF, and which fonts survive eight pixels |
| [config.yml](Configuration) | every option the plugin itself takes |
| [Resource pack](Resource-Pack) | getting the pack to players, hiding the vanilla HUD |
| [Boss bars](Boss-Bars) | sharing the screen with other plugins that use boss bars |
| [Commands](Commands) | commands and permissions |
| [Performance](Performance) | what costs what, and the one setting worth touching |
| [Coming from BetterHud](From-BetterHud) | what carries over and what does not |
| [Troubleshooting](Troubleshooting) | what the errors mean |
| [API](API) | publishing values and compass points from your own plugin |

## Editing

Change a config and run `/hudengine reload`. Text and positions update immediately. New images, fonts
or moved elements need players to rejoin, because that is when a client picks up a new pack.
