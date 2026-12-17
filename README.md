# Useless Solutions — обновления

Здесь лежат Windows-сборки Useless Solutions для автоматического обновления.

## Скачать

Последняя версия — в разделе [Releases](https://github.com/tvinkcmd-ctrl/update/releases/latest):
файл `UselessSolutions-windows-x64.exe`.

## Автообновление

Useless Solutions 1.1.0 и новее на Windows при запуске и раз в несколько часов проверяет этот
репозиторий, скачивает новый выпуск, сверяет SHA-256 по `SHA256SUMS.txt` и перезапускается. Пока
идут загрузки файлов, установка ждёт их окончания. Выключить — «Настройки → Система → Проверять
автоматически».

## Выпуски

- Тег: `vX.Y.Z` (например, `v1.1.0`) — та же версия, что в собранном exe.
- Файлы: `UselessSolutions-windows-x64.exe` и `SHA256SUMS.txt`.
- Выпуск должен быть опубликован (не черновик и не пре-релиз), чтобы стать последним.
- SHA-256: `certutil -hashfile UselessSolutions-windows-x64.exe SHA256` или
  `Get-FileHash .\UselessSolutions-windows-x64.exe -Algorithm SHA256`.
