# Re:Player

**Re:Player** — медиаплеер для **Android TV**, вдохновлённый лучшими чертами *nPlayer*.

Создан для комфортного просмотра на большом экране (10-foot experience, управление с пульта D-Pad): воспроизведение фильмов и сериалов по локальной сети через **UPnP / DLNA**, а также просмотр **IPTV / онлайн-ТВ** с телепрограммой (EPG) и архивом передач.

---

## 🚀 Ключевые возможности

* **Android TV Native UI (Jetpack Compose for TV, Material 3):**
  * Полная поддержка пульта (D-Pad), боковая навигация (`TvNavigationRail`), фокусные карточки (`TvFocusCard`) и защита от скачков прокрутки.
  * Главный экран с недавними просмотрами, избранными папками DLNA и избранными ТВ-каналами с лентой текущей программы передач.
* **Медиа-движок LibVLC (`org.videolan.android:libvlc-all:3.5.1`):**
  * Поддержка широкого спектра форматов (MKV, MP4, AVI/DivX/Xvid, TS, WebM и др.) и сетевых потоков.
  * **Выбор аудиодорожек и субтитров:** переключение встроенных и внешних дорожек во время воспроизведения.
  * Перемотка с предпросмотром позиции и удержание экрана включённым (`FLAG_KEEP_SCREEN_ON`) при проигрывании.
* **UPnP / DLNA медиасерверы:**
  * Фоновое SSDP-обнаружение серверов в домашней Wi-Fi/LAN-сети (роутеры с USB, NAS и др.) с удержанием `MulticastLock`.
  * Просмотр папок и списков, сохранение позиции фокуса, добавление папок в избранное удержанием `OK`.
* **IPTV / Онлайн-ТВ и EPG:**
  * Загрузка плейлистов `.m3u` / `.m3u8` по URL или из локального хранилища / флешки.
  * Поддержка XMLTV EPG (`.xml`, `.xml.gz`), логотипов каналов и подробного расписания передач.
  * Переключение каналов в полноэкранном плеере (zap OSD), просмотр архива передач (`catchup` / `tvg-rec`) и быстрый возврат к прямому эфиру.
* **Обновления и диагностика:**
  * Встроенная проверка и установка обновлений APK с GitHub Releases (каналы `Stable` и `Beta`).
  * Локальный сбор журналов сбоев (`CrashReporter`) и просмотр отчётов в настройках (с опциональной отправкой в Telegram).

---

## 📁 Структура проекта

```text
RePlayer/
├── app/
│   ├── build.gradle.kts                 # LibVLC 3.5.1, Compose for TV, OkHttp, Coil, ZXing
│   └── src/main/
│       ├── AndroidManifest.xml          # TV-манифест, Leanback Launcher, разрешения
│       └── java/com/replayer/
│           ├── MainActivity.kt          # Контейнер приложения и D-Pad навигация
│           ├── RePlayerApp.kt           # Application, ImageLoader и инициализация диагностики
│           ├── data/                    # IptvManager, FavoritesManager, RecentMediaManager, ServerConfigManager
│           ├── diagnostics/             # CrashReporter, TelegramConfigServer
│           ├── model/                   # MediaItem, TrackInfo, UpnpDevice, IptvChannel, EpgProgram и др.
│           ├── network/
│           │   ├── iptv/                # M3uParser, XmlTvParser
│           │   ├── upnp/                # SsdpDiscovery, UpnpDeviceParser, ContentDirectoryService
│           │   └── vportal/             # VPortalService (задел для будущей интеграции)
│           ├── player/                  # RePlayerEngine (LibVLC), RePlayerState
│           ├── ui/
│           │   ├── theme/               # Палитра, типографика и тема для ТВ
│           │   ├── components/          # TvFocusCard, TvNavigationRail, PlayerControls, EpgAccordionDialog,
│           │   │                        # TrackSelectionDialog, DiagnosticsSection, AppSplashScreen и settings/*
│           │   └── screens/             # HomeScreen, UpnpBrowseScreen, IptvScreen, PlayerScreen, SettingsScreen
│           └── updater/                 # UpdateManager (GitHub Releases)
├── docs/                                # Спецификации (vportal_api.md)
├── gradle/
│   └── libs.versions.toml               # AGP 8.7.1, Kotlin 2.0.21, Compose BOM 2024.10.00
├── tools/
│   └── publish_release.py               # Скрипт публикации релизов и отслеживания GitHub Actions
├── ARCHITECTURE.md                      # Архитектурные правила, навигация D-Pad и схема веток
└── PRIVACY.md                           # Политика конфиденциальности
```

---

## 🛠 Сборка, релизы и архитектура

* Сборка APK выполняется в **GitHub Actions** (`.github/workflows/build.yml`), готовые сборки публикуются в **GitHub Releases**.
* Подробности по архитектуре, D-Pad навигации и правилам веток (`main` / `beta`) описаны в [ARCHITECTURE.md](ARCHITECTURE.md).
