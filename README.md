# TopoTech Tools

**Русский** · [Қазақша](#қазақша)

Установка и обновление плагинов TopoTech:

- **[TopoTech CAD](https://github.com/almas-aitymov/topotech-cad)** — плагин для AutoCAD и Civil 3D 2019–2027 (вкладка «TopoTech CAD»);
- **[TopoTech Excel](https://github.com/almas-aitymov/topotech-excel)** — надстройка для Microsoft Excel (вкладка «TopoTech Excel»).

Интерфейс — на русском или казахском: язык выбирается в «Настройках» TopoTech Tools или кнопкой «Язык» в плагинах
и меняется сразу во всех программах TopoTech.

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

---

## Қазақша

[Русский](#topotech-tools) · **Қазақша**

TopoTech плагиндерін орнату және жаңарту:

- **[TopoTech CAD](https://github.com/almas-aitymov/topotech-cad)** — AutoCAD және Civil 3D 2019–2027 үшін плагин («TopoTech CAD» қойындысы);
- **[TopoTech Excel](https://github.com/almas-aitymov/topotech-excel)** — Microsoft Excel үшін қондырма («TopoTech Excel» қойындысы).

Интерфейс — орыс немесе қазақ тілінде: тіл TopoTech Tools «Баптауларында» немесе плагиндердегі «Тіл» батырмасымен
таңдалады және TopoTech бағдарламаларының бәрінде бірден ауысады.

### Орнату

1. **[TopoTechTools.exe](https://github.com/almas-aitymov/topotech-tools/releases/latest/download/TopoTechTools.exe)** файлын жүктеп алыңыз — сілтеме әрқашан соңғы нұсқаға апарады.
2. Файлды іске қосыңыз. Windows «Windows компьютеріңізді қорғады» деп көрсетсе — «Толығырақ» → «Бәрібір орындау» батырмасын басыңыз.
3. Бағдарлама өзі орнатылады (`%LOCALAPPDATA%\TopoTechCAD\Updater` қалтасына, әкімші құқықтары қажет емес) және терезені ашады.
4. Тізімнен плагинді таңдап, «Орнату» батырмасын басыңыз. Орнатар алдында AutoCAD немесе Excel-ді жабыңыз;
   TopoTech CAD үшін Windows әкімші құқықтарын сұрауы мүмкін.

Осыдан кейін TopoTech Tools сағаттың жанындағы трейде тұрады, Windows-пен бірге іске қосылады және плагиндердің
әрі өзінің жаңартуларын өзі орнатады. .NET Framework 4.8 қажет (Windows 10 және 11-де бар).

Әр жаңарту тексеріледі: нұсқа сипаттамасы автордың кілтімен қол қойылған, жүктелген файлдың SHA-256 сәйкестігі салыстырылады.

### Жою

- **TopoTech Tools** — трейдегі белгіше мәзірі → «TopoTech Tools жою…» (плагиндер орнатулы тұрғанда бағдарлама оларға керек).
- **Плагиндер** — олардың мұрағатындағы `uninstall.cmd`.
- **TopoTech-тің бәрін бірден** (плагиндер, бағдарлама, өзіндік координаттар жүйелері мен баптаулар) —
  [TopoTech-Uninstall-All.cmd](https://github.com/almas-aitymov/topotech-tools/releases/latest/download/TopoTech-Uninstall-All.cmd).

### Автор

Алмас Айтымов — инженер-геодезист, әзірлеуші, «TopoTech Solutions» ЖШС құрылтайшысы.
Сайт: https://topotechsolutions.kz
