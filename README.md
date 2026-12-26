# Учет счетчиков ТСЖ — релизы

Публичные сборки Android-приложения «Учет счетчиков ТСЖ».

- Исходный код (private): https://github.com/VladimirRice/UchetSchetchikovTSZH
- Релизы: https://github.com/VladimirRice/UchetSchetchikovTSZH-releases/releases
- Документация проекта: в приватном репозитории исходников (`README.md`, `docs/`)

## Релизы

| Версия | Дата | Файл | SHA-256 |
|---|---|---|---|
| [v1.1](https://github.com/VladimirRice/UchetSchetchikovTSZH-releases/releases/tag/v1.1) | 2026-12-26 | `UchetSchetchikovTSZH-1.1.apk` (33 661 381 байт) | `7ccee3acdc43627a60c0d27485d568012b84e7cb8e0efae4c575d1081a085a7e` |
| [v1.0](https://github.com/VladimirRice/UchetSchetchikovTSZH-releases/releases/tag/v1.0) | 2026-12-26 | `UchetSchetchikovTSZH-1.0.apk` (45 631 801 байт) | `b6ccbbe5ea954d4cf28cbd2a95f3ecf3693fb2df6853004adaf8ca2fc92b6cef` |

В каждом релизе приложены APK, файл `.sha256` и `notes.md`. APK подписан debug-ключом Android (схема v2) и предназначен для локальной установки; для публикации в магазинах требуется собственная подпись.

- **v1.1 (текущий):** `versionCode=2`, офлайн-OCR Tesseract (`rus+eng`), необязательный облачный OCR Яндекс Vision (`handwritten`), разбор таблицы по координатам, автозаполнение собственника и слесаря, подсветка нераспознанных полей, сохранение записи только с фото, сворачиваемые блоки и отдельный экран фото с масштабированием.
- **v1.0 (история):** `versionCode=1`, ML Kit Text Recognition v2 (Latin), 15 тестов.

```powershell
# проверка контрольной суммы (PowerShell)
(Get-FileHash -Algorithm SHA256 .\UchetSchetchikovTSZH-1.1.apk).Hash.ToLower()
```
