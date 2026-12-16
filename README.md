# 📅 MyDaySchedule

---

## 🇷🇺 Русский

**MyDaySchedule** — настраиваемое Android-приложение для школьного расписания, календаря задач, оповещений, шпаргалок, чтения PDF, мини-игр и кастомизации интерфейса. Работает в режиме **offline-first**, с поддержкой погоды по координатам, пользовательского словаря и автоматической сборки APK через GitHub Actions.

### ✨ Основные возможности

* **Навигация и локализация (`MainActivity`, `res/menu/drawer.xml`, `menu_strings.xml`, `values-uk`, `values-en`)**
  * Боковое меню навигации, поддержка языков (русский, украинский, английский) и ресурсы ночной темы (`values-night`).
* **Расписание, виджет и обратный отсчёт (`HomeFragment`, `Lesson`, `LessonAdapter`, `ScheduleStore`, `NextWidget`, `CountdownActivity`)**
  * Ведение расписания уроков, виджет ближайшего события (`NextWidget`) и экран отсчёта важных дат (`CountdownActivity`).
* **Календарь и задачи (`CalendarFragment`, `Task`, `TaskStore`)**
  * Выбор даты, просмотр и добавление задач/домашки на день и отметка выполнения.
* **Оповещения и напоминания (`AlertsFragment`, `AlertScheduler`, `AlarmReceiver`, `BootReceiver`, `NotificationHelper`, `NotifLog`)**
  * Настройка уведомлений, автоматическое восстановление после перезагрузки устройства и журнал оповещений.
* **Погода и визуальные эффекты (`WeatherRepo`, `SnowView`, `Look`, `Prefs`)**
  * Получение погоды по координатам, эффекты осадков (`SnowView`), настройка оформления (`Look`) и сохранение параметров (`Prefs`).
* **Учёба, шпаргалки, фото и PDF (`StudyFragment`, `TrainFragment`, `HelpFragment`, `PdfFragment`, `PhotoUtil`, `assets/study.txt`)**
  * Учебные темы и тренажёры (`StudyFragment`, `TrainFragment`, `study.txt`), справка (`HelpFragment`), работа с фото (`PhotoUtil`) и просмотр PDF-файлов (`PdfFragment`).
* **Мини-игры и словарь (`GameFragment`, `GameView`, `ArcadeFragment`, `ArcadeView`, `Dict`)**
  * Обновлённый аркадный модуль (`ArcadeView`, `ArcadeFragment`, `GameView`, `GameFragment`) и пользовательский словарь/замены текстов (`Dict`).

### 🛠️ Сборка через GitHub Actions

1. Загрузите файлы проекта или архив `MyDaySchedule-Game-Updated.zip` в репозиторий.
2. Запустите workflow сборки через Gradle (`assembleDebug`) во вкладке **Actions** (или дождитесь автоматического запуска при пуше).
3. Скачайте готовый APK из раздела **Artifacts** на странице успешного запуска и установите его на устройство Android.

---

## 🇬🇧 English

**MyDaySchedule** is a customizable Android app for school schedules, task calendars, alerts, study guides, PDF reading, mini-games, and interface customization. Built **offline-first**, with coordinate-based weather, custom dictionary support, and automated APK builds via GitHub Actions.

### ✨ Key Features

* **Navigation & Localization (`MainActivity`, `res/menu/drawer.xml`, `menu_strings.xml`, `values-uk`, `values-en`)**
  * Navigation drawer, multi-language support (Russian, Ukrainian, English), and night theme resources (`values-night`).
* **Schedule, Widget & Countdown (`HomeFragment`, `Lesson`, `LessonAdapter`, `ScheduleStore`, `NextWidget`, `CountdownActivity`)**
  * Class schedule management, upcoming event widget (`NextWidget`), and countdown screen (`CountdownActivity`).
* **Calendar & Tasks (`CalendarFragment`, `Task`, `TaskStore`)**
  * Date-based tasks and homework tracking with completion states.
* **Alerts & Reminders (`AlertsFragment`, `AlertScheduler`, `AlarmReceiver`, `BootReceiver`, `NotificationHelper`, `NotifLog`)**
  * Scheduled reminders, rescheduling after device reboot, and a notification log.
* **Weather & Visual Effects (`WeatherRepo`, `SnowView`, `Look`, `Prefs`)**
  * Weather lookup by coordinates, precipitation effects (`SnowView`), visual styling (`Look`), and persistent settings (`Prefs`).
* **Study, Help, Photos & PDF (`StudyFragment`, `TrainFragment`, `HelpFragment`, `PdfFragment`, `PhotoUtil`, `assets/study.txt`)**
  * Study screens and practice (`StudyFragment`, `TrainFragment`, `study.txt`), help sections (`HelpFragment`), photo utilities (`PhotoUtil`), and PDF viewing (`PdfFragment`).
* **Mini-Games & Dictionary (`GameFragment`, `GameView`, `ArcadeFragment`, `ArcadeView`, `Dict`)**
  * Updated arcade game view (`ArcadeView`, `ArcadeFragment`, `GameView`, `GameFragment`) and custom dictionary/text replacements (`Dict`).

### 🛠️ Building with GitHub Actions

1. Push the project files or `MyDaySchedule-Game-Updated.zip` to your repository.
2. Run the Gradle build workflow (`assembleDebug`) from the **Actions** tab (or let it trigger automatically on push).
3. Download the built APK from the **Artifacts** section of the completed workflow run and install it on your Android device.[cite: 13]
