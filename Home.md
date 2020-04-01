## Команды режима отладки
Toolbox(/8) | Описание команды
--- | ---
guide&nbsp;debug | вкл./выкл. режима отладки (все сообщения отладки выводятся в консоль Toolbox)
guide&nbsp;debug&nbsp;chat | вкл./выкл. вывода отладочной информации в чат Toolbox в игре
guide&nbsp;debug&nbsp;hp | вкл./выкл. вывода информации о здоровье босса
guide&nbsp;debug&nbsp;abnormal | вкл./выкл. вывода информации об эффектах босса
guide&nbsp;debug&nbsp;skill | вкл./выкл. вывода информации об умениях босса
guide&nbsp;debug&nbsp;boss | вкл./выкл. вывода информации о боссе
guide&nbsp;debug&nbsp;dm | вкл./выкл. вывода информации Dungeon Message
guide&nbsp;debug&nbsp;qb | вкл./выкл. вывода информации Quest Balloon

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

## Как создать свой гайд
### English version of this document here: https://github.com/tera-toolbox-mods/tera-guide

Сначала установите параметр отладки в dbg.json, затем войдите в данж, для которого вы хотите создать гайд. Как только вы вошли, посмотрите в консоли на идентификатор (id). Далее создайте файл в папке guides. Имя файла должно состоять из id (номера) данжа с расширением ".js". Далее отредактируйте файл config.json, добавив в него информацию о нужном данже, указав там его id и название (см. примеры в файле).

Важно отметить, что вам нужно будет включить основную информацию для загрузки в созданный файл (`module.exports = {};`)

Когда модуль загружен, вы можете перехватывать хуки с помощью ключа `load`. Этот ключ будет вызываться с аргументом отправки, переданным после загрузки. Хуки будут автоматически выгружены после завершения работы модуля.

Итак, теперь для создания действий включите опцию отладки и зарегистрируйте атаки/эффекты босса, а затем составьте сценарий того, что необходимо делать во время этих атак. Обратитесь к опциям ниже (вещи, которые вы можете вызвать при наложении эффекта или атаке).

### Именование ключей
Префикс указывает на средство обработки эффекта. Однако помимо этого, есть подтипы к эффектам.

Подтип | Описание
--- | ---
m | Эффект был наложен на вас мобом. (m = mob)
e | Эффект был наложен на вас "никем"/сервером. (e = empty)
b | Эффект был наложен на БАМа. (b = bam)

Префикс `s` указывает на обработку скила босса.

Префикс `h` указывает на здоровье босса. Для данжа "h-huntingZoneId-templateId-60", означает, что это сработает на 60% здоровья.

Префикс `dm` указывает на обработку dungeon message.

Префикс `qb` указывает на обработку quest balloon.

При создании записи используйте префикс, за которым следует "-huntingZoneId-templateId-" после последней "-", введите идентификатор эффекта, навыка или hp%.

### Опции
Ключ| Обязательный| Значения | Использование
--- | --- | --- | ---
type | Да | spawn, text, sound, stop_timer, func | Определяет, какие действия будут произведены при вызове события.
sub_type | Да(text), Возможно(spawn), Нет | notification(text), message(text), speech(text), collection(spawn(default)), item(spawn), build_object(spawn) | Используется в сочетании с определенными типами.
id | Да(spawn, sound, stop_timer), Нет | Уникальный идентификатор, который не используется нигде в файле. | Он используется для создания предмета (item id), остановки вывода уведомления/текста в процессе. **НЕ ИСПОЛЬЗУЙТЕ 0 ДЛЯ ID НИ В КАКОМ СЛУЧАЕ!**
delay | Нет | Задержка в миллисекундах | Создает таймер, который можно использовать для задержки ЛЮБОГО события.
sub_delay | Да(spawn), Нет | How long in milliseconds before it acts upon it. | Used with spawning items
distance | Возможно(spawn), Нет | Distance in units(1meter = 25 units) | Used when spawning something. (How far away it'll be spawned from the boss)
offset | Возможно(spawn), Нет | [-PI, PI] | Used when spawning something. (How it will be spawned in relation to the boss) **use this or pos**
pos | Возможно(spawn), Нет| {x, y, z} | Used when spawning something. (The location on the map) **use this or offset**
message | Да(text), Нет | The text you wish to display when it gets triggered | Use with type text
func | Да(func), Нет | A function which should get called when an entry is called. | The callback will get passed the function handlers(spawn, text, sound, stop_timer, func) in a object, the event it was called from, what entity information that triggered the event and the dispatch
class_position | Нет | tank, dps, heal | if this is used, it will only do the event for that class position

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
