🌎 Choose language: [EN — English](Commands) · **RU — Русский**

# Команды и права

```
/hudengine toggle [игрок]           включить или выключить HUD
/hudengine show <худ> [игрок]       добавить худ в набор игрока
/hudengine hide <худ> [игрок]       убрать один
/hudengine reset [игрок]            вернуть набор по умолчанию
/hudengine list [игрок]             что существует и что сейчас видно
/hudengine reload                   пересобрать
```

Сокращённо `/hud`.

## Права

| Право | Даёт | По умолчанию |
|---|---|---|
| `hudengine.command.toggle` | `/hudengine toggle` | оператор |
| `hudengine.command.show` | `/hudengine show` | оператор |
| `hudengine.command.hide` | `/hudengine hide` | оператор |
| `hudengine.command.reset` | `/hudengine reset` | оператор |
| `hudengine.command.list` | `/hudengine list` | оператор |
| `hudengine.command.reload` | `/hudengine reload` | оператор |
| `hudengine.command.others` | действия над чужим худом | оператор |
| `hudengine.admin` | всё перечисленное | оператор |

`hudengine.command.others` вынесено отдельно намеренно. Разрешить игроку прятать свой худ и разрешить
прятать чужой — разные вещи, и сервер, которому нужно первое, обычно не хочет второго.

Чтобы каждый мог переключать свой худ, выдайте `hudengine.command.toggle` группе по умолчанию, а
`hudengine.command.others` оставьте персоналу.

## Перезагрузка

`/hudengine reload` пересобирает конфигурацию на месте. Текст и позиции меняются сразу у всех, кто в
сети. Новые картинки, шрифты и перемещённые элементы требуют перезахода: новый пак клиент читает
только при подключении.

Если первая компиляция при запуске провалилась, команда всё равно существует — перезагрузка это и
есть способ починить сломанный конфиг, не перезапуская сервер.
