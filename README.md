# TopoTech Tools

Установка и обновление плагинов TopoTech:

- **TopoTech CAD** — плагин для AutoCAD и Civil 3D 2021–2027 (вкладка «TopoTech CAD»);
- **TopoTech Excel** — надстройка для Microsoft Excel (вкладка «TopoTech Excel»).

## Установка

1. Скачайте **[TopoTechTools.exe](https://github.com/almas-aitymov/topotech-tools/releases/latest/download/TopoTechTools.exe)** — ссылка всегда ведёт на последнюю версию.
2. Запустите файл. Если Windows покажет «Windows защитила ваш компьютер» — нажмите «Подробнее» → «Выполнить в любом случае».
3. Программа установится сама (в `%LOCALAPPDATA%\TopoTechCAD\Updater`, права администратора не нужны) и откроет окно.
4. Выберите плагин в списке и нажмите «Установить». Перед установкой закройте AutoCAD или Excel;
   для TopoTech CAD Windows может спросить права администратора.

После этого TopoTech Tools живёт в трее у часов, запускается вместе с Windows и сама ставит обновления плагинов
и свои. Нужен .NET Framework 4.8 (есть в Windows 10 и 11).

Каждое обновление проверяется: описание версии подписано ключом автора, у скачанного файла сверяется SHA-256.

## Удаление

- **TopoTech Tools** — меню значка в трее → «Удалить TopoTech Tools…» (пока установлены плагины, программа нужна им).
- **Плагины** — `uninstall.cmd` из их архивов.
- **Всё TopoTech сразу** (плагины, программа, свои системы координат и настройки) —
  [TopoTech-Uninstall-All.cmd](https://github.com/almas-aitymov/topotech-tools/releases/latest/download/TopoTech-Uninstall-All.cmd).

## Автор

Алмас Айтымов — инженер-геодезист, разработчик, учредитель ТОО «TopoTech Solutions».
Сайт: https://topotechsolutions.kz
