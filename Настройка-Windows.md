# Установка Windows 10
Лучшее место, откуда вы можете скачать Windows 10 — это официальный сайт [Microsoft](https://www.microsoft.com/en-us/software-download/windows10). В крайнем случае, можно взять перезалив оригинальных образов с [рутрекера](https://rutracker.org/forum/viewtopic.php?t=6518952).

magnet-ссылка: `magnet:?xt=urn:btih:A9BF672E5164BB6BA800F7ADA3E232EA0D54E95D&tr=http%3A%2F%2Fbt.t-ru.org%2Fann%3Fmagnet&dn=Microsoft%20Windows%2010%20IoT%20Enterprise%20LTSC%202021%20%D0%9E%D1%80%D0%B8%D0%B3%D0%B8%D0%BD%D0%B0%D0%BB%D1%8C%D0%BD%D1%8B%D0%B5%20%D0%BE%D0%B1%D1%80%D0%B0%D0%B7%D1%8B%20%5BRu%5D`

Крайне желательно ставить `Professional (Pro)` / `Enterprise` версии винды, которые содержат полный функционал, например `gpedit.msc`.

# Установка MS Office
Его вообще скачать можно с сайта [massgrave](https://massgrave.dev/genuine-installation-media). Думаю, у вас не возникнет проблем со скачиванием.

# Активация Windows 10
Если вас устраивает плашка "Активируйте Windows" и прочие ограничения, которые вводят майки для [неактивированных версий Windows](https://3dnews.ru/1103507/microsoft-edge-zastavit-aktivirovat-windows-11-no-eto-ne-tochno), тогда можете спокойно пропускать этот параграф.

Для всех остальных сейчас поясним за активацию Windows на пальцах. Вместо поиска активаторов-вирусняков по Интернету, лучше возьмите на вооружение утилиту с сайта [massgrave.dev](https://massgrave.dev)

![image](https://github.com/MahBoiDeveloper/MahBoiDeveloper/assets/61310813/9071a55f-b3eb-468f-9688-02718de862dc)

Вставив строчку `irm https://massgrave.dev/get | iex` в вашу powershell, вы сможете скачать и запустить невирусную, на которую не срабатывают антивирусы, программу активации.

![image](https://github.com/MahBoiDeveloper/MahBoiDeveloper/assets/61310813/a8b33618-a87f-4168-90f0-28ff44fe2118)

# Активация `gpedit.msc` на бич-версиях Windows

Посмотрите инструкцию на сайте [тут](https://www.itechtics.com/enable-gpedit-windows-10-home/)... Либо запустите от админа `cmd` и выполните 2 строки команд.

```batch
for %f in ("%SystemRoot%\servicing\Packages\Microsoft-Windows-GroupPolicy-ClientTools-Package~*.mum") do (dism /Online /NoRestart /Add-Package:"%f")
for %f in ("%SystemRoot%\servicing\Packages\Microsoft-Windows-GroupPolicy-ClientExtensions-Package~*.mum") do (dism /Online /NoRestart /Add-Package:"%f")
```

# Отключение автоматических обновлений Windows
Набирайте в пуске `gpedit.msc` и нажимайте Enter (если ничего не ищется, посмотрите параграф выше). Далее выбирайте последовательно `Локальный компьютер` → `Конфигурация компьютера` → `Административные шаблоны` → `Компоненты Windows` → `Центр обновления Windows` → `Настройка автоматического обновления` → `Включить` → `2-уведомление о загрузке и автоматическая установка` → `Применить`.

Перезагружайте ПК и всё будет ок. Обновления никогда не будут скачиваться без вашего ведома, винда только будет без конца уведовлять вас, что есть обновления, и вы можете начать их скачивание и установку в центре обновлений шинды.
