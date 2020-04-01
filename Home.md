## Команды режима отладки / Debug Commands
Toolbox(/8) | Описание команды
--- | ---
guide&nbsp;debug | - вкл./выкл. режима отладки

## Команды обработчика событий / Event Commands
Toolbox(/8) | Описание команды
--- | ---
guide&nbsp;event&nbsp;load&nbsp;`zone` | Загрузить указанный в параметре `zone` гайд (указывается id данжа).
guide&nbsp;event&nbsp;reload | Перезагрузить конфигурацию текущего загруженного гайда.
guide&nbsp;event&nbsp;trigger&nbsp;`key` | Выполнить событие из загруженного гайда, где `key` указывается ключ события.
guide&nbsp;event&nbsp;spawn&nbsp;`context` | Создать объект, где `context` указывается запись в формате JSON.
guide&nbsp;event&nbsp;text&nbsp;`context` | Вывести текстовое сообщение, где `context` указывается запись в формате JSON.

### Примеры использования
    /8 guide event load zone 3026
    /8 guide event trigger "s-3026-1000-2153-0"
    /8 guide event text '{"sub_type":"message","message":"Сообщение"}'
    /8 guide event spawn '{"type":"item","id":"1","sub_delay":"999999"}'

## Основные объекты маркеров / Generic Markers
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

## Объекты маркеров подсветки / Highlight Markers
id | Название
-- | --
88850 | Маска Бахаара
98260 | Голова Драколота
209904 | Книга опыта умений IV

![](http://dev.hsdn.org/git/items_markers.png)
