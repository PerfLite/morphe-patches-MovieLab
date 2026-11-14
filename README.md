<div align="center">

<img src="assets/banner.svg" alt="MovieLab Patches" width="100%">

<p>
  <a href="#english">🇬🇧 English</a> ·
  <a href="#русский">🇷🇺 Русский</a>
</p>

<p>
  <img src="https://img.shields.io/github/v/release/PerfLite/morphe-patches-MovieLab?style=flat-square" alt="release">
  <img src="https://img.shields.io/github/license/PerfLite/morphe-patches-MovieLab?style=flat-square" alt="license">
  <img src="https://img.shields.io/github/languages/top/PerfLite/morphe-patches-MovieLab?style=flat-square" alt="language">
  <img src="https://img.shields.io/github/stars/PerfLite/morphe-patches-MovieLab?style=flat-square" alt="stars">
  <img src="https://img.shields.io/github/downloads/PerfLite/morphe-patches-MovieLab/total?style=flat-square" alt="downloads">
</p>

<p>
  <a href="https://github.com/PerfLite/morphe-patches-MovieLab/releases/latest"><b>⬇️ Download / Скачать</b></a> ·
  <a href="https://github.com/PerfLite/morphe-patches-MovieLab/releases">📦 All releases / Все релизы</a>
</p>

</div>

## ⬇️ Download / Скачать

| File / Файл | Description / Описание | Link / Ссылка |
|---|---|---|
| `patches-1.0.0.mpp` | Morphe Patch Bundle · Пакет патчей Morphe | [Download](https://github.com/PerfLite/morphe-patches-MovieLab/releases/latest/download/patches-1.0.0.mpp) |

> Older versions and changelogs: [Releases](https://github.com/PerfLite/morphe-patches-MovieLab/releases) ·
> Старые версии и список изменений: [Релизы](https://github.com/PerfLite/morphe-patches-MovieLab/releases)

---

## English

Morphe patches for MovieLab Android app — ad-free viewing, disabled telemetry, and clean playback experience.

### Features

- **Disable Ads**: Removes VAST/VMAP video prerolls, pause banners, native catalog banner ads, and ad inventory configuration endpoints.
- **Disable Telemetry**: Blocks Firebase Analytics, Firebase Crashlytics, and OneSignal background user/session tracking.
- **Install as Separate App (Clone)**: Optional patch to change package name and app title so MovieLab can be installed alongside the original official application.
- **Instant Playback**: Video playback starts without ad delays or timeouts.

### Supported Apps

- **MovieLab** `2.0.22-movielab-mobile` (versionCode `1`, package `com.movielab.mobile`).

### Install

Add the patch repository to Morphe Manager or patch the APK directly:

```
https://github.com/PerfLite/morphe-patches-MovieLab
```

### Build

```bash
./gradlew build
```

The compiled patch bundle will be located at `patches/build/libs/patches-1.0.0.mpp`.

### License

GNU General Public License v3.0 — see [LICENSE](LICENSE).

<p align="right"><a href="#english">↑ Back to top</a> · <a href="#русский">Русский ↓</a></p>

---

## Русский

Патчи Morphe для приложения MovieLab на Android — просмотр без рекламы, отключение телеметрии и чистый интерфейс.

### Возможности

- **Вырезание рекламы**: Отключение видео-прероллов VAST/VMAP перед просмотром, баннеров на паузе, нативных рекламных блоков в каталоге и рекламных эндпоинтов.
- **Отключение телеметрии**: Полная нейтрализация Firebase Analytics, Firebase Crashlytics и фонового трекинга сессий OneSignal.
- **Установка отдельным приложением (Клон)**: Возможность изменить имя пакета и название приложения для параллельной установки рядом с оригиналом.
- **Быстрый запуск**: Мгновенное начало воспроизведения видео без ожидания рекламы.

### Поддерживаемые версии

- **MovieLab** `2.0.22-movielab-mobile` (versionCode `1`, пакет `com.movielab.mobile`).

### Установка

Добавьте репозиторий источников в Morphe Manager или пропатчите APK напрямую:

```
https://github.com/PerfLite/morphe-patches-MovieLab
```

### Сборка

```bash
./gradlew build
```

Собранный пакет патчей сохраняется в `patches/build/libs/patches-1.0.0.mpp`.

### Лицензия

GNU General Public License v3.0 — см. [LICENSE](LICENSE).

<p align="right"><a href="#русский">↑ Наверх</a> · <a href="#english">English ↑</a></p>
