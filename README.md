<div align="center">

<img src="docs/showcase/banner.svg" width="100%" alt="Quill Custom — Your Telegram. Your workspace."/>

<br/>

[![Latest release](https://img.shields.io/github/v/release/ffonil/quill-custom-releases?style=flat-square&color=249ed5&label=release)](https://github.com/ffonil/quill-custom-releases/releases/latest)
[![Downloads](https://img.shields.io/github/downloads/ffonil/quill-custom-releases/total?style=flat-square&color=527dd5)](https://github.com/ffonil/quill-custom-releases/releases)
![Windows](https://img.shields.io/badge/Windows-10%20%2F%2011-0078d4?style=flat-square)
![Rust](https://img.shields.io/badge/Rust-native-e77d35?style=flat-square)

**Лёгкий, гибко настраиваемый Telegram-клиент для Windows.**

<a href="https://github.com/ffonil/quill-custom-releases/releases/latest/download/Quill-Custom-Setup.exe"><img src="https://img.shields.io/badge/СКАЧАТЬ-Quill_Custom_Setup-2389d7?style=for-the-badge&logo=windows&logoColor=white" alt="Скачать установщик Quill Custom"/></a>

[Что нового](https://github.com/ffonil/quill-custom-releases/releases/latest) · [Все версии](https://github.com/ffonil/quill-custom-releases/releases) · [Расширения](#расширения) · [English](#english)

</div>

---

## Твой Telegram, твой интерфейс

Quill Custom — независимая Windows-сборка на базе [Quill](https://github.com/shinycake/quill), написанного на Rust. Нативный интерфейс на GPUI, Telegram API через TDLib, привычный мессенджер с дополнительными настройками.

| Оформление | Удобство |
| :--- | :--- |
| **Default, Material, Liquid Glass** — три стиля интерфейса, темы, обои, персонализация. | **Компактный режим** — список чатов с аватарками вместо имён и превью. |
| **Папки** — нативные папки Telegram и дополнительные локальные чаты сверх серверного лимита. | **Горячие клавиши** — быстрый переход между чатами, избранное и двойной клик для ответа. |
| **Медиаплеер** — отдельное окно, масштабирование, перемотка, прозрачность и анимации. | **Расширения** — собственные команды и панели, исполняемая логика через API v4. |

<table>
<tr>
<td width="50%"><img src="docs/showcase/wallpaper-demo.png" alt="Material с персональными обоями, тестовая переписка"/></td>
<td width="50%"><img src="docs/showcase/extension-demo.png" alt="Material с элементами демонстрационного расширения Workbench"/></td>
</tr>
<tr><td align="center"><sub>Пример персонализации обоев</sub></td><td align="center"><sub>API v4 · Extension Workbench</sub></td></tr>
</table>

<sub>Скриншоты сделаны в демонстрационном режиме с искусственными чатами; реальная переписка не использовалась.</sub>

## Установка

1. Скачай **[Quill-Custom-Setup.exe](https://github.com/ffonil/quill-custom-releases/releases/latest/download/Quill-Custom-Setup.exe)**.
2. Установи клиент и войди в свой Telegram-аккаунт. Отдельно вводить API ID и hash не нужно.
3. Настрой оформление и расширения под себя.

**Windows 10/11 x64.** Администраторские права не требуются. Установщик не подписан коммерческим сертификатом Windows, поэтому SmartScreen может показать предупреждение. Загружай файл только из этого репозитория и сверяй контрольную сумму в релизе.

### Уже установлен Quill Custom?

Открой **Настройки → Система → Обновления Quill → Проверить обновления**. Клиент скачивает подписанный пакет, проверяет его целостность и предлагает перезапуск для установки.

## Расширения

В разделе **Настройки → Расширения** можно устанавливать пакеты, просматривать разрешения, включать, отключать и удалять их.

- **BetterHotKey** — быстрый переключатель чатов с аватарками и избранным.
- **Folder Workspace** — переключение полного и сфокусированного списка папок.
- **API v4** — независимая логика WebAssembly, события, хоткеи, локальное состояние, команды и компоненты интерфейса через предусмотренные точки расширения. Не произвольная инъекция кода в клиент.

Каталог: [extensions/](extensions/). Пакеты каталога и обновления проверяются по цифровой подписи. API v4 доступен с 0.1.12; каталог пока включает два перечисленных пакета.

## Файлы релиза

| Файл | Назначение |
| :--- | :--- |
| `Quill-Custom-Setup.exe` | Первичная установка и ручное обновление |
| `quill-custom-windows-x86_64.zip` | Пакет для встроенного обновления |
| `quill-custom-windows-x86_64.zip.sig` | Ed25519-подпись пакета |

Этот репозиторий — публичный канал релизов и каталог. Рабочий репозиторий исходников Quill Custom доступен команде отдельно.

## Важно

Quill Custom не связан с Telegram и не является официальным клиентом. Проект экспериментальный; держи официальный Telegram установленным. Базовый проект [Quill](https://github.com/shinycake/quill) распространяется по MIT. Уведомления и тексты лицензий сторонних компонентов входят в установщик.

## English

Quill Custom is an unofficial Windows desktop Telegram client based on [Quill](https://github.com/shinycake/quill), built with Rust, GPUI and TDLib. It adds customizable layouts, compact chat navigation, media viewer options, local folder enhancements and a sandboxed WebAssembly extension API. This repository hosts signed updates, installers and the extension catalog. [Download the latest release](https://github.com/ffonil/quill-custom-releases/releases/latest).
