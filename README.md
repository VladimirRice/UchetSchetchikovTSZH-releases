# Учет счетчиков ТСЖ — релизы

Публичные сборки Android-приложения «Учет счетчиков ТСЖ».

- Исходный код (private): https://github.com/VladimirRice/UchetSchetchikovTSZH
- Релизы: https://github.com/VladimirRice/UchetSchetchikovTSZH-releases/releases
- Документация проекта: в приватном репозитории исходников (`README.md`, `docs/`)

## Релизы

| Версия | Дата | Файл | SHA-256 |
|---|---|---|---|
| [v1.0](https://github.com/VladimirRice/UchetSchetchikovTSZH-releases/releases/tag/v1.0) | 2026-12-26 | `UchetSchetchikovTSZH-1.0.apk` (45 631 801 байт) | `b6ccbbe5ea954d4cf28cbd2a95f3ecf3693fb2df6853004adaf8ca2fc92b6cef` |

В каждом релизе приложены APK, файл `.sha256` и `notes.md`. APK подписан debug-ключом Android (схема v2) и предназначен для локальной установки; для публикации в магазинах требуется собственная подпись.

```powershell
# проверка контрольной суммы (PowerShell)
(Get-FileHash -Algorithm SHA256 .\UchetSchetchikovTSZH-1.0.apk).Hash.ToLower()
```
