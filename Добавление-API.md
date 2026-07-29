🌎 Choose language: [EN — English](API) · **RU — Русский**

# API

Всё на этой странице необязательно. Для HUD код не нужен — это для плагинов, которые хотят кормить
HUD своими данными или управлять им.

## Подключение зависимости

Публикуется только `hudengine-api`: в нём интерфейсы и никакой реализации.

```xml
<dependency>
    <groupId>io.github.nacvark</groupId>
    <artifactId>hudengine-api</artifactId>
    <version>1.0.0</version>
    <scope>provided</scope>
</dependency>
```

```kotlin
compileOnly("io.github.nacvark:hudengine-api:1.0.0")
```

Затем объявите плагин в `plugin.yml`:

```yaml
softdepend: [HUDEngine]
```

Именно `softdepend`, а не `depend`, если только ваш плагин не бесполезен без HUD. Он лишь задаёт
порядок запуска; ваш плагин загрузится и без HUDEngine.

## Как получить движок

HUDEngine регистрируется как сервис Bukkit, и **только после того, как конфигурация скомпилировалась**.
Это сделано намеренно: движок, который не собрался, использовать нельзя, и отсутствующий сервис честно
говорит об этом сразу, вместо того чтобы сломаться позже так, что причину не найти.

```java
Optional<HudEngine> maybe = HudEngineProvider.find();   // пусто, если недоступен
HudEngine hud = HudEngineProvider.get();                // бросает исключение, если недоступен
```

`find()` — при запуске, `get()` — когда уже знаете, что он есть.

## Свои значения

Зарегистрируйте функцию под ключом, и `[ключ]` заработает в любом `pattern` в `layouts/`.

```java
HudEngineProvider.find().ifPresent(hud ->
        hud.values().register("myplugin:mana", player ->
                String.valueOf(manaOf(player))));
```

```yaml
texts:
  1:
    name: default
    pattern: "Мана [myplugin:mana]"
```

Разделяйте ключи пространством имён. `mana` столкнётся со всем остальным, что тоже называет себя
маной; `myplugin:mana` — нет.

Возврат `"1"` или `"0"` делает значение пригодным для `condition`, так что показывать и прятать
элементы можно вообще без дальнейшего API.

**Провайдер вызывается раз за тик HUD на каждого игрока, в потоке этого игрока.** Держите его на
уровне обычного поиска по памяти. Если значение дорогое — считайте его по своему расписанию и
возвращайте закэшированное:

```java
hud.values().register("myplugin:rank", player ->
        rankCache.getOrDefault(player.getUniqueId(), ""));   // никаких обращений к базе здесь
```

`register` возвращает то, что было зарегистрировано под этим ключом раньше, или null.
`unregister(key)` убирает ваше — делайте это в `onDisable()`.

## Точки компаса

Здесь API окупается. Постоянные точки живут в `points/`; всё, что движется, приходит из кода.

```java
hud.compass().register("quests", player ->
        questsOf(player).stream()
                .map(quest -> CompassPoint.at(quest.location(), "quest"))
                .toList());
```

Три способа собрать точку:

```java
CompassPoint.at(location, "quest");                  // видна с любого расстояния
CompassPoint.within(location, "quest", 300);         // только в пределах 300 блоков
CompassPoint.flat("world", 128, -512, "bank");       // без Y, высота не учитывается
```

`icon` называет ключ из `file:` в вашем описании компаса. Не указывайте его, чтобы получить метку по
умолчанию.

Участники группы, квестовые цели, ближайший магазин, движущийся босс — всё одной формы: возвращаете
текущий список, движок его рисует.

## Управление худами игрока

```java
PlayerHuds huds = hud.player(player);

huds.toggle();                    // возвращает новую видимость
huds.setVisible(false);
huds.show("boss_fight");
huds.hide("boss_fight");
huds.showFor("level_up", 60);     // показать и снова спрятать через 60 тиков
huds.reset();                     // вернуть набор по умолчанию
huds.visible();                   // что сейчас на экране
huds.refresh();                   // пересобрать немедленно, не дожидаясь следующего тика
```

`showFor` — то, что нужно на событие: плашка о новом уровне, уведомление об убийстве,
предупреждение, которое гаснет само.

## Измерение текста

Шрифт HUD — не шрифт чата, поэтому `String.length()` ничего не говорит о ширине строки. `HudMetrics`
измеряет в том шрифте, которым реально пользуется конкретный элемент:

```java
int px = hud.metrics().width("dialog", "dialog_text_1", "Привет");
List<String> lines = hud.metrics().wrap("dialog", "dialog_text_1", description, 220);
```

`wrap` разбивает текст по ширине в пикселях — то, что нужно для диалогов и описаний непредсказуемой
длины.

## Реакция на перезагрузку

`/hudengine reload` подменяет скомпилированную модель. Всё, что вы закэшировали о ключах худов, после
этого устарело:

```java
@EventHandler
public void onHudsReloaded(HudsReloadedEvent event) {
    event.huds();     // ключи худов, которые теперь существуют
}
```

Зарегистрированные значения и провайдеры компаса перезагрузку переживают — заново их регистрировать
не нужно.
