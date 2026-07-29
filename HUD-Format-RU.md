🌎 Choose language: [EN — English](HUD-Format) · **RU — Русский**

# Из чего состоит HUD

Четыре вида файлов, каждый в своей папке:

| Папка | Отвечает на вопрос |
|---|---|
| `huds/` | из каких лейаутов состоит HUD и где он на экране |
| `layouts/` | какие элементы в нём и где относительно этого места |
| `images/`, `texts/`, `heads/`, `compasses/` | что представляет собой каждый элемент |
| `assets/`, `fonts/` | сами файлы PNG и TTF |

Читается снаружи внутрь. **HUD** ставится на экран, **лейаут** ставится внутрь HUD, **элемент**
ставится внутрь лейаута.

```yaml
# huds/default.yml — поставить лейаут "status" в левый верхний угол
status:
  layouts:
    1:
      name: status
      x: 2      # процент ширины экрана
      y: 4      # процент высоты экрана
```

Проценты, а не пиксели: HUD останется на месте при любом разрешении у игрока.

```yaml
# layouts/main.yml — что внутри, в пикселях от этого угла
status:
  x: 0
  y: 0
  texts:
    1:
      name: default          # шрифт из texts/
      pattern: "[health]/[max_health]"
      x: 20
      y: 0
      scale: 1
      color: white
      align: left
      layer: 1
```

`layer` определяет, что поверх чего рисуется: больше — выше. При равенстве сохраняется порядок в
конфиге.

## Значения

Всё в квадратных скобках — значение. Многое движок вычисляет сам, без единого стороннего плагина:

| Группа | Ключи |
|---|---|
| Игрок | `name` `uuid` `world` `gamemode` `ping` |
| Позиция | `x` `y` `z` `x_exact` `y_exact` `z_exact` `yaw` `pitch` `direction` `direction_short` |
| Здоровье | `health` `health_rounded` `max_health` `health_percent` `absorption` |
| Атрибуты | `armor` `armor_toughness` `attack_damage` `attack_speed` `movement_speed` |
| Голод | `food` `saturation` `exhaustion` |
| Воздух | `air` `max_air` `air_percent` |
| Опыт | `level` `xp_percent` `total_experience` |
| Мир | `world_time` `clock` `is_day` `is_raining` `is_thundering` |
| Состояние | `on_ground` `is_sneaking` `is_sprinting` `is_flying` `is_swimming` |

Любое имя принимается и с приставкой `player_`, потому что так их пишет PlaceholderAPI.

Для всего остального `[papi:какой_то_плейсхолдер]` уходит в PlaceholderAPI, если он установлен, а
свой плагин может публиковать собственные значения через [API](API-RU).

## Текст

```yaml
texts:
  1:
    name: default
    pattern: "XP [level] — [x] [y] [z]"
    x: 0
    y: 0
    scale: 1
    color: white
    align: center      # left, center, right
    outline: 1         # 1 рисует ванильную тень текста как обводку
    layer: 1
```

Цветовые коды `§` работают внутри значения, поэтому плагин может покрасить часть строки тем, что он
вернул.

Следите за размером: высота — это масштаб шрифта, умноженный на масштаб элемента, и меньше пяти
пикселей текст перестаёт читаться. Движок об этом предупредит, а не оставит вас гадать, почему цифры
выглядят как пятна. См. [Шрифты](Fonts-RU).

## Картинки и полосы

Картинка — это спрайт. Добавьте `type: listener`, и она станет полосой: движок нарежет её на `split`
шагов и выберет один по значению относительно максимума.

```yaml
# images/bars.yml
bar_health:
  file: bar_health.png
  type: listener
  split: 40            # сколько шагов заполнения
  split-type: left     # с какого края заполняется
  setting:
    scale: 1
    listener:
      value: "health"
      max: "max_health"    # имя значения или просто число вроде "20"
```

## Условия

Любая картинка или полоса может нести `condition`. Он называет значение, и элемент рисуется, только
пока это значение истинно. Истинно всё, кроме пустоты, `0` и `false`, а встроенные значения состояния
дают ровно `1` или `0`:

```yaml
images:
  5:
    name: bar_air
    x: 20
    y: 16
    condition: is_swimming     # только пока плывёт
```

Это весь механизм. Ни кода, ни API.

## Голова игрока

```yaml
# heads/face.yml
face:
  pixel: 2       # экранных пикселей на пиксель скина, то есть 2 даёт лицо 16x16
```

Лицо берётся из скина самого игрока. На offline-сервере скина взять неоткуда, и рисуется встроенное
лицо — если только что-нибудь вроде SkinRestorer не подставляет свой, тогда всё работает как обычно.

## Компас

```yaml
# compasses/simple.yml
simple:
  length: 30                  # ширина в столбцах
  space: 2
  scale: 1
  scale-equation: "1 - t/30"  # иконки уменьшаются к краям
  apply-opacity: true         # и растворяются
  file:
    n:     { name: compass_cardinal.png, scale: 1 }
    chain: { name: compass_chain.png, scale: 0.7, opacity: 0.6 }
    point: { name: compass_marker.png, scale: 1 }
```

![Компас](https://raw.githubusercontent.com/Nacvark/HUDEngine/main/docs/img/03-compass.png)

Постоянные точки лежат в `points/`:

```yaml
# points/places.yml
spawn:
  world: world
  x: 0
  z: 0
  icon: bank      # ключ своей иконки; без него будет метка по умолчанию
  radius: 300     # только в пределах стольких блоков; 0 — всегда
```

Подвижные точки — квесты, участники группы — приходят из других плагинов через [API](API-RU).
