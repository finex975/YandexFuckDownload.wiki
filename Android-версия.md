# 🤖 Android-версия

Информация о мобильной версии **Yandex Music Downloader** на базе **Kivy** и **Buildozer**.

---

## ⚠️ Статус разработки

> [!WARNING]
> **Android-версия находится в активной разработке.** Сборка APK пока нестабильна — идёт отладка проблем с зависимостями (libthorvg, pip, NDK). Используй десктопную версию для стабильной работы.

| Компонент | Статус |
|-----------|--------|
| Интерфейс (Kivy) | ✅ Готов |
| Авторизация OAuth Device Flow | ✅ Работает |
| Скачивание треков | ✅ Работает |
| Многопоточность | ✅ Работает |
| Сборка APK | 🔄 В отладке |
| Публикация в Google Play | ⏳ Не планируется |

---

## 🎯 О проекте

Android-версия — это **отдельное приложение** на фреймворке **Kivy**, которое не является простым портом десктопной версии. Tkinter, используемый на десктопе, **не работает на Android**, поэтому интерфейс был переписан с нуля.

Однако **логика работы с API** осталась той же — используется та же библиотека `yandex-music` и тот же файл переводов `translations.py`.

---

## 🛠️ Технологии

<div align="center">

![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Kivy](https://img.shields.io/badge/Kivy-1E90FF?style=for-the-badge)
![Android](https://img.shields.io/badge/Android-3DDC84?style=for-the-badge&logo=android&logoColor=white)
![Buildozer](https://img.shields.io/badge/Buildozer-FF6F00?style=for-the-badge)

</div>

| Технология | Назначение |
|-----------|-----------|
| **Kivy 2.2.1** | Кроссплатформенный GUI-фреймворк |
| **Buildozer** | Сборка APK для Android |
| **python-for-android (p4a)** | Компиляция Python под Android |
| **Android NDK 25b** | Нативный тулчейн |
| **yandex-music** | API Яндекс.Музыки |
| **pyjnius** | Мост Python ↔ Java для Android API |

---

## 📁 Структура

```
YandexFuckDownload/
│
├── 📄 android_main.py         # Точка входа Android-версии
├── 📄 translations.py         # Общий файл переводов (14 языков)
├── 🔧 buildozer.spec          # Конфигурация сборки APK
│
└── 📁 .github/
    └── workflows/
        └── android.yml        # GitHub Actions для автосборки
```

> [!NOTE]
> **`translations.py` — общий файл** для обеих версий. Если добавляешь новый язык, он появится и на десктопе, и на Android.

---

## 🚀 Сборка APK через GitHub Actions (рекомендуется)

Самый простой способ получить APK — **не собирать вручную**, а дать GitHub сделать это за тебя.

### Как получить APK

1. Перейди во вкладку **[Actions](https://github.com/finex975/YandexFuckDownload/actions)**
2. Найди последний запуск workflow **«Build Android APK»**
3. Дождись **зелёной галочки** (сборка занимает 20–40 минут)
4. Прокрути вниз до раздела **Artifacts**
5. Скачай **`ymd-apk.zip`** → распакуй → внутри `.apk`

### Ручной запуск

Если автосборка не сработала:

1. Открой **Actions** → **Build Android APK**
2. Нажми **Run workflow** (справа сверху)
3. Выбери ветку `main` → **Run workflow**

---

## 🐧 Локальная сборка (Linux / WSL2)

> [!IMPORTANT]
> **Buildozer не работает на Windows напрямую.** Нужен Linux, WSL2 или Docker.

### 1. Установи зависимости

**Ubuntu / Debian:**

```bash
sudo apt update
sudo apt install -y \
    git zip unzip openjdk-17-jdk \
    autoconf libtool pkg-config zlib1g-dev \
    libncurses5-dev libncursesw5-dev libtinfo6 \
    cmake libffi-dev libssl-dev
```

### 2. Установи Buildozer

```bash
pip install buildozer cython==0.29.36
```

### 3. Собери APK

```bash
buildozer android debug
```

Первый запуск занимает **30–45 минут** — Buildozer скачивает Android SDK (~1 ГБ) и NDK (~600 МБ).

Готовый APK появится в:
```
bin/ymd-1.2.1-debug.apk
```

### 4. Установи на телефон

Перекинь APK на устройство, разреши установку из неизвестных источников и установи.

---

## ⚙️ Конфигурация `buildozer.spec`

Ключевые параметры:

```ini
[app]
title = Yandex Music Downloader
package.name = ymd
package.domain = com.finexstudio

source.dir = .
source.include_exts = py,png,jpg,kv,atlas,json
source.exclude_dirs = screenshots,.git,.github,__pycache__,bin,.buildozer

version = 1.2.1

requirements = hostpython3==3.11.9,python3==3.11.9,kivy==2.2.1,yandex-music,requests,urllib3,certifi,chardet,idna,android,pillow

orientation = portrait
fullscreen = 0

android.permissions = INTERNET,READ_EXTERNAL_STORAGE,WRITE_EXTERNAL_STORAGE
android.api = 33
android.minapi = 24
android.ndk = 25b
android.archs = arm64-v8a, armeabi-v7a
```

> [!IMPORTANT]
> **Версии `hostpython3` и `python3` должны совпадать.** Иначе сборка упадёт с ошибкой `python3 should have same version as hostpython3`.

---

## 🐛 Известные проблемы

### 1. `libthorvg` — IndexError

**Симптом:**
```
File ".../recipes/libthorvg/__init__.py", line 98, in build_arch
    clang_lib_dir = glob(pattern)[0]
IndexError: list index out of range
```

**Причина:** Баг в `develop`-ветке `python-for-android` — рецепт `libthorvg` не находит clang-библиотеки NDK 25b.

**Решение:** Не использовать `p4a.branch = develop`. Использовать `master` (по умолчанию) с `kivy==2.2.1`.

---

### 2. `pip install -U pip` ломается

**Симптом:**
```
ImportError: cannot import name 'open_rich_spinner' from 'pip._internal.cli.spinners'
```

**Причина:** Конфликт версий pip внутри виртуального окружения p4a.

**Решение:** В workflow зафиксировать pip:
```yaml
- name: Install buildozer
  run: |
    python -m pip install --upgrade "pip==24.2"
    pip install buildozer==1.5.0 cython==0.29.36
```

---

### 3. `python3 should have same version as hostpython3`

**Симптом:**
```
[ERROR]: Build failed: python3 should have same version as hostpython3, 3.11.9 != 3.14.2
```

**Причина:** `hostpython3` берёт версию по умолчанию (3.14), а `python3` — указанную в `requirements` (3.11.9).

**Решение:** Указать **обе** версии явно:
```ini
requirements = hostpython3==3.11.9,python3==3.11.9,kivy==2.2.1,...
```

---

### 4. APK не устанавливается

**Причина:** На Android 11+ нужно разрешить установку из неизвестных источников.

**Решение:**
1. **Настройки → Приложения → Специальный доступ → Установка неизвестных приложений**
2. Выбери файловый менеджер (или Chrome, Telegram)
3. Разреши установку

---

### 5. Приложение падает при запуске

**Возможные причины:**
- Несовместимая версия Kivy
- Отсутствуют разрешения на файлы

**Решение:**
1. Проверь `adb logcat` (если есть подключение по USB)
2. Установи [Logcat Reader](https://play.google.com/store/apps/details?id=com.dp.logcatapp) из Play Store
3. Создай [Issue](https://github.com/finex975/YandexFuckDownload/issues) с логом

---

## 📊 Сравнение с десктопной версией

| Функция | Десктоп | Android |
|---------|:-------:|:-------:|
| «Мне нравится» | ✅ | ✅ |
| Плейлисты | ✅ | ✅ |
| Альбомы | ✅ | ✅ |
| Один трек | ✅ | ✅ |
| Выбор качества MP3 | ✅ | ✅ |
| FLAC | ✅ | ⚠️ Ограничено |
| Смена языка (14 шт.) | ✅ | ✅ |
| Retry при 429 | ✅ | ✅ |
| Прогресс-бар | ✅ | ✅ |
| Логирование | ✅ | ✅ |
| Настройки задержки | ✅ | ⚠️ Частично |
| Ko-fi интеграция | ✅ | ❌ |

---

## 🎨 Особенности Android-версии

### Упрощённый интерфейс

Мобильная версия имеет **более простой интерфейс**, адаптированный под сенсорный ввод:

- **Портретная ориентация**
- **Крупные кнопки** для нажатия пальцем
- **Скроллинг** для длинных списков
- **Всплывающие окна** вместо отдельных экранов

### Файловая система

На Android файлы сохраняются в:
```
/storage/emulated/0/Music/YandexMusic/
```

Это **стандартная папка «Музыка»**, доступная любому файловому менеджеру.

### Разрешения

При первом запуске приложение запросит:

- **Интернет** — для работы с API
- **Чтение/запись файлов** — для сохранения треков

> [!NOTE]
> **Обязательно разреши доступ к файлам** — без этого скачивание не сработает.

---

## 🔗 Полезные ссылки

| Ресурс | Ссылка |
|--------|--------|
| **Kivy** | [kivy.org](https://kivy.org/) |
| **Buildozer** | [GitHub](https://github.com/kivy/buildozer) |
| **python-for-android** | [GitHub](https://github.com/kivy/python-for-android) |
| **pyjnius** | [GitHub](https://github.com/kivy/pyjnius) |
| **yandex-music-api** | [GitHub](https://github.com/MarshalX/yandex-music-api) |

---

## ❓ Что дальше

- **[💻 Разработка](Разработка)** — информация для контрибьюторов
- **[🛠️ Устранение неполадок](Устранение-неполадок)** — решение проблем
- **[📥 Установка и запуск](Установка-и-запуск)** — установка десктопной версии
- **[🏠 Главная страница](Home)** — вернуться в оглавление

---

<div align="center">

**Made with ❤️ by [FinexStudio](https://github.com/finex975)**

</div>