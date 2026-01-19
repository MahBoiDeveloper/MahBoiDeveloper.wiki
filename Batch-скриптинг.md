# Batch — это база
Батниками в винде можно сделать всё — от удаления файла, до активировации винды и офиса.

# Своппинг оболочек
В Windows 10 PowerShell и Command Line поддерживается взаимозаменяемость командами `powershell` и `cmd` соответственно.

# Запуск cmd от админа из cmd
Как известно, MS сделала всё, чтобы нельзя было просто повысить привилегии текущей сессии консоли до админских. Однако есть костыль, который до сих пор не пофикшен, а именно запуск cmd из powershell с делегированием прав. Запустив команду ниже, вы получите новое окно с админскими правами.

```bat
powershell "start cmd -verb runas"
```

# Удаление логов, временных файлов, дампов
Не знаю как вы, но я пользуюсь следующим batch-скриптом для очистки дисков от мусорных файлов
> [!WARNING]
> Никогда не ставьте в этом цикле например `C:\*.log*`, т.к. такое выражение удалит вам все библиотеки логгирования! Также будьте осторожны с удалением `.msi` файлов, т.к. некоторые из них обязаны быть в винде, чтобы правильно удалять библиотеки/расширения/обновления!

```bat
@echo off
chcp 65001 > nul

echo Удаление мусора на C:\ ...
for /f "tokens=*" %%f in ('dir C:\*.log /a:a /s /b')  do del /f /q "%%f" > nul 2> nul
for /f "tokens=*" %%f in ('dir C:\*.tmp /a:a /s /b')  do del /f /q "%%f" > nul 2> nul
for /f "tokens=*" %%f in ('dir C:\*.dmp /a:a /s /b')  do del /f /q "%%f" > nul 2> nul
for /f "tokens=*" %%f in ('dir C:\*.dump /a:a /s /b') do del /f /q "%%f" > nul 2> nul
echo Готово
echo.

echo Удаление мусора в D:\ ...
for /f "tokens=*" %%f in ('dir D:\*.log /a:a /s /b')  do del /f /q "%%f" > nul 2> nul
for /f "tokens=*" %%f in ('dir D:\*.tmp /a:a /s /b')  do del /f /q "%%f" > nul 2> nul
for /f "tokens=*" %%f in ('dir D:\*.dmp /a:a /s /b')  do del /f /q "%%f" > nul 2> nul
for /f "tokens=*" %%f in ('dir D:\*.dump /a:a /s /b') do del /f /q "%%f" > nul 2> nul
echo Готово
echo.

pause
```
# Скачивание последнего релиза из репозитория на GitHub
Очень удобный скрипт, крайне рекомендую его применять при CI/CD.

```batch
@echo off
:: set repo=Phobos-developers/Phobos
set repo=Rampastring/WorldAlteringEditor
echo Check api.github.com availablity
ping api.github.com
echo.

echo Lastest version
for /f "tokens=1,* delims=:" %%A in ('curl -ks https://api.github.com/repos/%repo%/releases/latest ^| find "tag_name"') do echo %%B
echo.

echo Download latest release
for /f "tokens=1,* delims=:" %%A in ('curl -ks https://api.github.com/repos/%repo%/releases/latest ^| find "browser_download_url"') do curl -kOL %%B
pause
```
# Git CLI фичи
Несколько фич гита, которые я выяснил при работе c cli.

```batch
git remote add <name> <url>        - добавить удалённый репозиторий
git branch --track <name>/<branch> - текущая ветка будет отслеживать ветку из указанного удалённого репозитория
git remote show <name>             - посмотреть инфу об удалённой репе, а также узнать отслеживаемые ветки
git submodule update --remote      - вытаскивание изменений из репы подмодуля в текущую репу
```
# Запуск скрипта из-под NT\System
Детали можно прочитать [здесь](https://www.outsidethebox.ms/21899/).

```powershell
#https://www.outsidethebox.ms/21899
#Параметры задания
$taskname = 'RunAsTI'
$execute = 'powershell'
#Запись в раздел реестра, которым владеет TI (предотвращение установки Teams), и вывод whoami в текстовый файл
$argument = '-ExecutionPolicy Bypass -Noprofile -Command "& {
    #команды на powershell, которые исполнятся от имени системы
}"'
$action = New-ScheduledTaskAction -Execute $execute -Argument $argument
#Создание задание в планировщике
Register-ScheduledTask -TaskName $taskname -Action $action
#Запуск задания от имени TrustedInstaller
$svc = New-Object -ComObject 'Schedule.Service'
$svc.Connect()
$user = 'NT SERVICE\TrustedInstaller'
$folder = $svc.GetFolder('\')
$task = $folder.GetTask('RunAsTI')
$task.RunEx($null, 0, 0, $user)
#Удаление задания
Unregister-ScheduledTask -TaskName $taskname -Confirm:$false
```
