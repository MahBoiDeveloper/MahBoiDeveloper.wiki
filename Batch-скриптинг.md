# Batch — это база
Батниками в винде можно сделать всё — удалить файл, так и активировать винду.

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