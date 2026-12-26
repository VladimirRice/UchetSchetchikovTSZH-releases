# Учет счетчиков ТСЖ — релизы

Публичные сборки Android-приложения «Учет счетчиков ТСЖ».

- Исходный код (private): https://github.com/VladimirRice/UchetSchetchikovTSZH
- Релизы: https://github.com/VladimirRice/UchetSchetchikovTSZH-releases/releases
- Документация проекта: в приватном репозитории исходников (`README.md`, `docs/`)

## Релизы

| Версия | Дата | Файл | SHA-256 |
|---|---|---|---|
| [v1.2](https://github.com/VladimirRice/UchetSchetchikovTSZH-releases/releases/tag/v1.2) | 2026-12-26 | `UchetSchetchikovTSZH-1.2.apk` (33 664 409 байт) | `fb6bb7de34330c6c6fb80a05412acfd12764a5b455d1fc253494c50e19223588` |
| [v1.1](https://github.com/VladimirRice/UchetSchetchikovTSZH-releases/releases/tag/v1.1) | 2026-12-26 | `UchetSchetchikovTSZH-1.1.apk` (33 661 381 байт) | `7ccee3acdc43627a60c0d27485d568012b84e7cb8e0efae4c575d1081a085a7e` |
| [v1.0](https://github.com/VladimirRice/UchetSchetchikovTSZH-releases/releases/tag/v1.0) | 2026-12-26 | `UchetSchetchikovTSZH-1.0.apk` (45 631 801 байт) | `b6ccbbe5ea954d4cf28cbd2a95f3ecf3693fb2df6853004adaf8ca2fc92b6cef` |

В каждом релизе приложены APK, файл `.sha256` и `notes.md`. APK подписан debug-ключом Android (схема v2) и предназначен для локальной установки; для публикации в магазинах требуется собственная подпись.

- **v1.2 (текущий):** `versionCode=3`; постоянная подсветка пустых полей формы, бесплатная кнопка «Разобрать текст» (без OCR и сети), подтверждение перед каждым платным запросом Яндекс Vision OCR. Включает всё из v1.1.
- **v1.1 (история):** `versionCode=2`; офлайн-OCR Tesseract (`rus+eng`), необязательный облачный OCR Яндекс Vision (`handwritten`), разбор таблицы по координатам, автозаполнение собственника и слесаря, сохранение записи только с фото, сворачиваемые блоки и отдельный экран фото с масштабированием; 23 теста.
- **v1.0 (история):** `versionCode=1`; ML Kit Text Recognition v2 (Latin), 15 тестов.

```powershell
# проверка контрольной суммы (PowerShell)
(Get-FileHash -Algorithm SHA256 .\UchetSchetchikovTSZH-1.2.apk).Hash.ToLower()
```
