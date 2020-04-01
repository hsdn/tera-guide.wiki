## Команды режима отладки
Toolbox(/8) | Описание команды
--- | ---
guide&nbsp;debug | вкл./выкл. режима отладки (все сообщения отладки выводятся в консоль Toolbox)
guide&nbsp;chat | вкл./выкл. вывода отладочной информации в чат Toolbox в игре
guide&nbsp;hp | вкл./выкл. вывода информации о здоровье босса
guide&nbsp;abnormal | вкл./выкл. вывода информации об эффектах босса
guide&nbsp;skill | вкл./выкл. вывода информации об умениях босса
guide&nbsp;boss | вкл./выкл. вывода информации о боссе
guide&nbsp;dm | вкл./выкл. вывода информации Dungeon Message
guide&nbsp;qb | вкл./выкл. вывода информации Quest Balloon

## Команды обработчика событий
Toolbox(/8) | Описание команды
--- | ---
guide&nbsp;event&nbsp;load&nbsp;`zone` | Загрузить указанный в параметре `zone` гайд (указывается id данжа из списка поддерживаемых). Допустимо указание значения **test** для чтения гайда из файла *guides/test.js*.
guide&nbsp;event&nbsp;reload | Перезагрузить конфигурацию текущего загруженного гайда.
guide&nbsp;event&nbsp;trigger&nbsp;`key` | Выполнить событие из загруженного гайда, где `key` указывается ключ события.
guide&nbsp;event&nbsp;spawn&nbsp;`context` | Создать объект (предмет, табличка и т.д.), где `context` указывается запись в формате JSON.
guide&nbsp;event&nbsp;text&nbsp;`context` | Вывести текстовое сообщение в чат или на экран, где `context` указывается запись в формате JSON.

### Примеры
    /8 guide event load zone 3026
    /8 guide event trigger "s-3026-1000-2153-0"
    /8 guide event text '{"sub_type":"message","message":"Сообщение"}'
    /8 guide event spawn '{"type":"item","id":"1","sub_delay":"999999"}'

## How to create a guide
### English version of this document here: https://github.com/tera-toolbox-mods/tera-guide

First enable debug setting in config.json, then go into the dungeon you wish to create a guide for.
Once you've entered look in console for the id. Once you have the id create a file under the guides folder.
The file should start with the number followed by ".js".

It's important to note you will need to include the very basic information for the file to get loaded and for the module to print out information. It won't print out anything if it can't find number.js file. (`module.exports = {};`)

When the module get's loaded, you're allowed to hook hooks using a "load" key. This key will get called with a dispatch argument passed upon getting loaded. The hooks will be automatically unloaded once the module finishes it's runtime.

So, now to create actions have debug option on and log the attacks/abnormalities then script what you want to happen during those attacks. Please refer below to options(things you can trigger upon the abnormality or attack).

### Naming keys
Prefix a means handle a abnormality. However in addition to this there are subtypes to abnormalities.

Sub type | Effect
--- | ---
m | The abnormality was applied by a mob to you. (m = mob)
e | The abnormality was applied by "nothing"/server to you. (e = empty)
b | The abnormality was applied to the bam. (b = bam)

Prefix s means handle a skill.

Prefix h means health. For instance "h-huntingZoneId-templateId-60", means it'll trigger on 60%

Prefix dm means dungeon message.

Prefix qb means quest balloon.

When creating an entry use a prefix, followed by "-huntingZoneId-templateId-" after the last "-" put the abnormality id, skill id or hp %.

### Options
Key | Required | Values | Usage
--- | --- | --- | ---
type | Yes | spawn, text, sound, stop_timer, func | Determines what action(s) will be taken when the event is called
sub_type | Yes(text), Maybe(spawn), No | notification(text), message(text), speech(text), collection(spawn(default)), item(spawn), build_object(spawn) | Used in conjunction with certain types.
id | Yes(spawn, sound, stop_timer), No | A unique identifier not used "anywhere" else in the file. | It's used for spawning item(the item id), stopping a notification/text in progress and id of a sound. **DO NOT USE 0 FOR THE ID IN ANY CASE!**
delay | No | A delay in milliseconds | Creates a timer that can be used to delay ANY event.
sub_delay | Yes(spawn), No | How long in milliseconds before it acts upon it. | Used with spawning items
distance | Maybe(spawn), No | Distance in units(1meter = 25 units) | Used when spawning something. (How far away it'll be spawned from the boss)
offset | Maybe(spawn), No | [-PI, PI] | Used when spawning something. (How it will be spawned in relation to the boss) **use this or pos**
pos | Maybe(spawn), No | {x, y, z} | Used when spawning something. (The location on the map) **use this or offset**
message | Yes(text), No | The text you wish to display when it gets triggered | Use with type text
func | Yes(func), No | A function which should get called when an entry is called. | The callback will get passed the function handlers(spawn, text, sound, stop_timer, func) in a object, the event it was called from, what entity information that triggered the event and the dispatch
class_position | No | tank, dps, heal | if this is used, it will only do the event for that class position

## Основные объекты маркеров
id | Название
-- | --
553 | Цилиндр с циазмами
912 | Яйцо страуса
445 | Эфра
537 | Мутировавший гриб
413 | Сладкий сеноцвет
476 | Лазурный осколок
548 | Отражающий корень

![](http://dev.hsdn.org/git/items.png)

## Объекты маркеров подсветки
id | Название
-- | --
88850 | Маска Бахаара
98260 | Голова Драколота
209904 | Книга опыта умений IV

![](http://dev.hsdn.org/git/items_markers.png)
