---
Title: "Практическая работа №11: Управление зависимостями проекта во Flutter"
Discipline: "Разработка мобильных приложений"
Tags: [flutter, dependencies, pubspec, pub-dev, semver, build-runner, plugins, cocoapods, gradle]
---

# 📋 ПРАКТИЧЕСКАЯ РАБОТА №11 @flemixyt: "Управление зависимостями проекта во Flutter (Pub, SemVer, Plugins)"

> [!NOTE]
> **Цель работы:** Досконально освоить систему управления пакетами экосистемы Dart и Flutter. Научиться работать с семантическим версионированием (SemVer), подключать внешние, локальные и Git-зависимости, разрешать конфликты версий через `dependency_overrides`, настраивать кодогенерацию (`build_runner`), управлять нативными платформенными плагинами (Gradle/CocoaPods) и проводить аудит безопасности и лицензий.

---

## 📋 Содержание

1. [Экосистема пакетов Dart: архитектура пакетного менеджера Pub](#1-экосистема-пакетов-dart-архитектура-пакетного-менеджера-pub)
2. [Тема 1. Категории зависимостей и семантическое версионирование (SemVer)](#тема-1-категории-зависимостей-и-семантическое-версионирование-semver)
3. [Тема 2. Источники пакетов: pub.dev, Git, локальные пути и приватные реестры](#тема-2-источники-пакетов-pubdev-git-локальные-пути-и-приватные-реестры)
4. [Тема 3. Алгоритм разрешения конфликтов и роль pubspec.lock](#тема-3-алгоритм-разрешения-конфликтов-и-роль-pubspeclock)
5. [Тема 4. Кодогенерация и dev-инструментарий: связка build_runner](#тема-4-кодогенерация-и-dev-инструментарий-связка-build_runner)
6. [Тема 5. Нативные плагины и связка с платформами (Gradle / CocoaPods)](#тема-5-нативные-плагины-и-связка-с-платформами-gradle--cocoapods)
7. [50 Смешанных заданий по управлению зависимостями (Dependency Mastery)](#50-смешанных-заданий-по-управлению-зависимостями)

---
## 50 Смешанных заданий по управлению зависимостями

Задания моделируют практические кейсы настройки зависимостей в коммерческих проектах, монорепозиториях и CI/CD пайплайнах.

### Блок 1: Версионирование, SemVer и разрешение конфликтов (1–10)

1. **Разрешение тупика зависимостей (Version Incompatibility):** Пакет `A` требует `intl: ^0.18.0`, а пакет `B` требует `intl: ^0.19.0`. Решите проблему через `dependency_overrides` и оцените риски рантайм-крашей.
<img width="1859" height="1091" alt="image" src="https://github.com/user-attachments/assets/85f4ca85-dc57-41d4-97d3-d97c58e10c97" />

2. **Снятие ограничения каретки для пре-релиза:** Подключите альфа-версию библиотеки `flutter_bloc: 9.0.0-alpha.1` с правильной фиксацией пре-релизного тега.
<img width="1719" height="1098" alt="image" src="https://github.com/user-attachments/assets/857a816c-7f76-4fc1-8d6b-9247093e2145" />

3. **Аудит безопасности зависимостей:** Проверьте зависимости проекта на наличие известных уязвимостей с помощью сторонних сканеров или встроенного `dart pub audit`.
<img width="1795" height="1088" alt="image" src="https://github.com/user-attachments/assets/76046a94-699d-4a1a-8dbe-2af39b7a4d4b" />

4. **Откат версии пакета:** Понизьте версию сетевого клиента `dio` на один минорный релиз назад через файл манифеста и команду `flutter pub downgrade`.
<img width="1670" height="1101" alt="image" src="https://github.com/user-attachments/assets/249916be-6e91-468a-a5ee-d0e73922bb5e" />

5. **Блокировка мажорных обновлений в CI:** Настройте команду запуска `flutter pub get --enforce-lockfile` в пайплайне сборщика для запрета неконтролируемого изменения `pubspec.lock`.
<img width="1561" height="1099" alt="image" src="https://github.com/user-attachments/assets/6aab907c-1524-432f-b645-37bf01c5361b" />

6. **Выявление дублирующихся библиотек:** Найдите с помощью `flutter pub deps` пакеты, реализующие схожий функционал (например, одновременное подключение `http` и `dio`).
<img width="1487" height="1110" alt="image" src="https://github.com/user-attachments/assets/a2088e3c-1ab6-4f48-a083-87170f4b69e7" />

7. **Поиск устаревших не-Null-Safe библиотек:** Проверьте зависимости на совместимость с современными стандартами Sound Null Safety.
<img width="1699" height="1106" alt="image" src="https://github.com/user-attachments/assets/3da01ef0-22a5-4248-b655-027174e24e37" />

8. **Ограничение платформенной совместимости:** Объявите в манифесте секцию `platforms:` с указанием поддержки только `android` и `ios`.
<img width="1444" height="1099" alt="image" src="https://github.com/user-attachments/assets/798aab14-6a37-4e3c-be1c-dd6666cea61c" />

9. **Контроль размера бандла (App Size Analysis):** Соберите приложение с флагом `--analyze-size` и определите, какая библиотека занимает наибольший объем в мегабайтах.
<img width="1849" height="1098" alt="image" src="https://github.com/user-attachments/assets/2913697d-5234-44e4-9c8e-d1ed438ee9bf" />

10. **Миграция с устаревшего пакета:** Замените заброшенный пакет сохранения настроек на актуальный `shared_preferences`, написав адаптер совместимости интерфейсов.
<img width="1748" height="1111" alt="image" src="https://github.com/user-attachments/assets/d321b3a6-1f13-4e88-82e2-755c948f630f" />

### Блок 2: Мультимодульные монорепозитории и Git-пакеты (11–20)

11. **Проектирование монорепозитория:** Создайте проект с корневым приложением `app/` и тремя локальными пакетами в папке `packages/`: `api_client`, `ui_kit`, `core_utils`.|
<img width="1787" height="1083" alt="image" src="https://github.com/user-attachments/assets/647bdeb1-acd4-4e95-9ae6-a486bb779ab4" />

12. **Сквозные относительные пути:** Свяжите локальный пакет `ui_kit` с локальным пакетом `core_utils` через относительный путь `path: ../core_utils`.
<img width="1859" height="1104" alt="image" src="https://github.com/user-attachments/assets/5e2fd59b-3a7b-4b80-b7fc-bce21bd5bfe1" />

13. **Git-пакет с авторизацией по SSH-ключу:** Сконфигурируйте подключение закрытого репозитория GitLab по протоколу `git@gitlab.com:...`.
<img width="1788" height="1073" alt="image" src="https://github.com/user-attachments/assets/26936b85-9b54-4a9c-80c7-6311436c7814" />

14. **Интеграция утилиты Melos:** Подключите инструмент `melos` для синхронного запуска команд `pub get` и тестирования во всех пакетах монорепозитория.
<img width="1511" height="1112" alt="image" src="https://github.com/user-attachments/assets/27e0a811-89aa-4be4-b30f-9ad89629659f" />

15. **Публикация пакета в сухом режиме (Dry Run):** Проверьте готовность собственного пакета к публикации на pub.dev командой `dart pub publish --dry-run`.
<img width="1839" height="1084" alt="image" src="https://github.com/user-attachments/assets/24840062-0f1d-4a10-b24d-23a2f9ed1212" />

16. **Исключение служебных файлов пакета:** Настройте файл `.pubignore` в разрабатываемом пакете, чтобы исключить тестовые ассеты и локальные скрипты.
<img width="1633" height="987" alt="image" src="https://github.com/user-attachments/assets/a420aaeb-6be2-4e07-992f-e1e8b07657a7" />

17. **Спецификация README и CHANGELOG:** Оформите файлы документации пакета в строгом соответствии с правилами начисления рейтинга Pub Points.
<img width="1633" height="947" alt="image" src="https://github.com/user-attachments/assets/057c3363-4043-4bb4-b5e8-ff3a83970bcb" />

18. **Настройка сквозного версионирования в монорепозитории:** Реализуйте единый скрипт обновления версий всех взаимосвязанных локальных пакетов.
<img width="1767" height="1064" alt="image" src="https://github.com/user-attachments/assets/2214c86e-df09-47da-951d-6dfc79b897f5" />

19. **Тестирование локального плагина на примере:** Создайте в папке плагина директорию `example/` и свяжите её с родительским плагином через путь `path: ../`.
<img width="1896" height="1101" alt="image" src="https://github.com/user-attachments/assets/869a25b6-e779-4c22-bc59-0abafcfd0456" />

20. **Конфликт транзитивного Git-пакета:** Разрешите конфликт, когда два локальных модуля ссылаются на разные ветки одного и того же внешнего Git-репозитория.
<img width="1851" height="1104" alt="image" src="https://github.com/user-attachments/assets/31e4d0e7-867d-4827-a3fb-7aa8087bc53e" />

### Блок 3: Кодогенерация, build_runner и метапрограммирование (21–30)

21. **Генерация неизменяемых сущностей Freezed:** Настройте пакеты `freezed` и `freezed_annotation`, создав модель пользователя с методами `copyWith` и сопоставлением паттернов.
<img width="1830" height="1079" alt="image" src="https://github.com/user-attachments/assets/368bc11d-0bbc-48eb-bbcc-eccfd32254c9" />

22. **Автоматический генератор роутинга:** Подключите библиотеку `auto_route` и сгенерируйте типобезопасный конфигуратор навигации `app_router.gr.dart`.
<img width="1656" height="1110" alt="image" src="https://github.com/user-attachments/assets/c22e6063-f9e7-42bb-8ad9-809af8eaa7e2" />

23. **Генератор ассетов FlutterGen:** Подключите плагин `flutter_gen` для автоматического создания строго типизированных ссылок на картинки вместо строковых путей.
<img width="1837" height="1086" alt="image" src="https://github.com/user-attachments/assets/ac9a295c-6c20-4cd6-95ac-1c977694805f" />

24. **Оптимизация скорости build_runner:** Настройте файл `build.yaml` с фильтром `generate_for`, ограничив область сканирования только папками моделей.
<img width="1768" height="1103" alt="image" src="https://github.com/user-attachments/assets/0c0cb68d-d15c-4325-914b-1bdfbbe80e38" />

25. **Генерация REST-клиента через Retrofit:** Настройте генерацию сетевых запросов интерфейса через связку `retrofit` и `retrofit_generator`.
<img width="1919" height="1088" alt="image" src="https://github.com/user-attachments/assets/4bdb01b0-c1cc-4a97-bcbc-c6e0820d174f" />

26. **Внедрение зависимостей через Injectable:** Настройте автоматическую регистрацию сервисов в `GetIt` с помощью кодогенератора `injectable_generator`.
<img width="1795" height="1101" alt="image" src="https://github.com/user-attachments/assets/72b2484e-3462-4aec-b6c3-078a4380a721" />

27. **Генерация базы данных Floor / Drift:** Сконфигурируйте ORM-генератор локальной базы данных SQLite на основе аннотаций сущностей.
<img width="1828" height="1087" alt="image" src="https://github.com/user-attachments/assets/f149795e-efcb-44b1-9cfb-f2ef3aeda953" />

28. **Параллельный запуск генераторов на многоядерном процессоре:** Замерьте ускорение сборки при использовании флага `--performance`.
<img width="1806" height="1098" alt="image" src="https://github.com/user-attachments/assets/4b3a102d-dc4f-41f4-a56c-98129929ca71" />

29. **Устранение конфликта сгенерированных файлов при слиянии веток:** Разрешите Git-конфликт в файле `*.g.dart` путем его удаления и повторной генерации через build_runner.
<img width="1822" height="1110" alt="image" src="https://github.com/user-attachments/assets/f52b001b-a91b-4b01-a391-409e74b73490" />

30. **Полноценный CI-скрипт проверки актуальности генерации:** Напишите проверку, гарантирующую, что разработчик не забыл запустить `build_runner` перед отправкой Pull Request.
<img width="1750" height="1090" alt="image" src="https://github.com/user-attachments/assets/9ec8f91c-53eb-471a-9f31-06254b3c6c40" />

### Блок 4: Нативные плагины, CocoaPods и Gradle-конфликты (31–40)

31. **Устранение ошибки Execution failed for task ':app:checkDebugAarMetadata':** Решите конфликт версий скомпилированных AAR-библиотек в Android.
<img width="1888" height="941" alt="image" src="https://github.com/user-attachments/assets/5dc70b62-48c0-4d88-b93b-86f82ab9ad9a" />

32. **Конфликт дубликатов Dex-файлов (MultiDex):** Включите поддержку `multiDexEnabled true` в Gradle для преодоления лимита 64k методов при подключении тяжелых SDK.
<img width="1873" height="975" alt="image" src="https://github.com/user-attachments/assets/f76c28fe-c603-4e22-9426-46d3e3c22eb6" />

33. **Сброс кэша CocoaPods на Apple Silicon (M1/M2/M3):** Напишите терминальный скрипт устранения архитектурных несовместимостей `arch -x86_64 pod install`.
34. **Интеграция плагина Google Maps:** Подключите нативные ключи API карт в XML-манифест Android и файл `AppDelegate.swift` в iOS.
<img width="1796" height="1108" alt="image" src="https://github.com/user-attachments/assets/f2ca32eb-47fd-498f-8ca7-d0590d6c23e4" />

35. **Смена версии языка Kotlin в проекте:** Обновите версию плагина `org.jetbrains.kotlin.android` в корневом файле `android/build.gradle` для поддержки современного плагина.
<img width="1841" height="946" alt="image" src="https://github.com/user-attachments/assets/de7af6eb-c9e9-49fe-a4dd-81d3f8406bc0" />

36. **Настройка статических фреймворков в Podfile:** Добавьте директиву `use_frameworks! :linkage => :static` для решения конфликта динамических библиотек iOS.
platform :ios, '13.0'

target 'Runner' do use_frameworks! :linkage => :static use_modular_headers!
flutter_install_all_ios_pods File.dirname(File.realpath(FILE)) end 37

37. **Настройка фоновых разрешений для плагина геолокации:** Сконфигурируйте фоновый режим `UIBackgroundModes` в файле `Info.plist`.
<img width="1709" height="1047" alt="image" src="https://github.com/user-attachments/assets/e2da5a79-c4c4-4895-b222-6cc46a0f4f08" />

38. **Отключение конфликтующего плагина на неподдерживаемой ОС:** Настройте условный вызов методов плагина с предварительной проверкой `kIsWeb` или `Platform.isAndroid`.
<img width="1771" height="1111" alt="image" src="https://github.com/user-attachments/assets/4438b059-f547-4470-96b6-7b0cedd69ad8" />

39. **Интеграция Push-уведомлений Firebase:** Настройте плагины `firebase_core` и `firebase_messaging` со связкой файлов `google-services.json` и `GoogleService-Info.plist`.
<img width="1874" height="996" alt="image" src="https://github.com/user-attachments/assets/df14d6f4-d1ae-43e5-81b4-2d8f8e77d01c" />

40. **Переход на декларативный Gradle Plugins DSL:** Перепишите подключение зависимостей в `android/settings.gradle` на современный блок `plugins { id ... }`.
<img width="1881" height="929" alt="image" src="https://github.com/user-attachments/assets/e6df2383-91fe-4a47-af2a-443a452d2e55" />

### Блок 5: Безопасность, лицензирование, аудит и CI/CD (41–50)

41. **Генерация экрана системных лицензий:** Используйте стандартный метод `showLicensePage()` и зарегистрируйте кастомные лицензии сторонних шрифтов через `LicenseRegistry`.
<img width="1908" height="1091" alt="image" src="https://github.com/user-attachments/assets/b7a82601-0bfd-43c1-a7d5-d5917f21cb5f" />

42. **Аудит открытых лицензий пакетов:** Напишите скрипт с использованием утилиты `flutter_oss_licenses` для автоматического извлечения текста лицензий всех зависимостей в JSON.
<img width="1838" height="1101" alt="image" src="https://github.com/user-attachments/assets/61b6d78e-fd0b-4509-8eee-5abdaa15bd52" />

43. **Блокировка копилефтных лицензий (GPL):** Проверьте граф зависимостей на отсутствие библиотек с вирусными лицензиями GPL/AGPL, запрещенными в коммерческом ПО.
<img width="1919" height="1098" alt="image" src="https://github.com/user-attachments/assets/645575b5-5977-4bc5-be80-6073b5e696ae" />

44. **Кэширование каталога Pub Cache в GitHub Actions:** Настройте шаг воркфлоу для сохранения папки `~/.pub-cache` между запусками сборщика для ускорения CI в 3 раза.
<img width="1871" height="1128" alt="image" src="https://github.com/user-attachments/assets/f1150c10-0e32-4da6-a8fa-799a8a64b09d" />

45. **Аутентификация в приватном репозитории через переменные окружения:** Настройте передачу токена доступа `PUB_TOKEN` в headless-режиме сборки на сервере.
<img width="1673" height="1032" alt="image" src="https://github.com/user-attachments/assets/633baa51-bb79-41bb-8d6c-177df54076e9" />

46. **Защита от подмены пакетов (Typosquatting):** Проведите проверку названий библиотек на опечатки относительно популярных брендов (например, `provider` против поддельного `providar`).
<img width="1487" height="1138" alt="image" src="https://github.com/user-attachments/assets/cc12b7ea-efa6-4d03-9e54-cc37221e14db" />

47. **Анализ зависимостей без интернета (Offline mode):** Запустите команду `flutter pub get --offline` и объясните условия успешного прохождения оффлайн-сборки.
<img width="1623" height="1110" alt="image" src="https://github.com/user-attachments/assets/b452ac33-b461-45de-8da1-b704d5d4a759" />

48. **Проверка совместимости с новыми версиями Flutter:** Проанализируйте готовность графа библиотек к миграции на мажорную версию SDK с помощью `dart pub outdated --mode=null-safety`.
<img width="1843" height="1113" alt="image" src="https://github.com/user-attachments/assets/4a5a711c-8ec1-46b5-98f2-0b728cf30521" />

49. **Автоматический бот обновления зависимостей (Dependabot / Renovate):** Напишите конфигурационный файл `dependabot.yml` для еженедельного сканирования устаревших версий.
<img width="1511" height="1039" alt="image" src="https://github.com/user-attachments/assets/90fd7bba-066b-460e-acf2-6c1c9cf1c694" />

50. **Комплексный стресс-тест архитектуры зависимостей:**
<img width="1843" height="1069" alt="image" src="https://github.com/user-attachments/assets/1e3c14bb-8630-4fc8-845b-0d1f03ea134e" />

    - Соберите проект со связкой: 1 локальный модуль, 1 Git-зависимость, 1 плагин с кодогенерацией и 3 публичных пакета.
    - Продемонстрируйте успешное разрешение конфликта версий через `dependency_overrides`.
    - Добейтесь нулевого времени сборки в watch-режиме build_runner.
    - Убедитесь в полной компиляции проекта без предупреждений с флагом `--fatal-warnings`.

---
