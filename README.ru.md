<p align="center">
  <a href="README.md">English</a> · <strong>Русский</strong>
</p>

# Samsung DeX Pro — Galaxy A55 (One UI 8.5 / Android 16)

Окружение рабочего стола для **Samsung Galaxy A55 5G** на базе виртуального второго дисплея `scrcpy`, нативного многооконного режима Android Freeform и аппаратного ускорения **HEVC (H.265)**.

[![Device](https://img.shields.io/badge/Device-Galaxy%20A55%205G-1428A0?style=flat-square)](https://www.samsung.com)
[![SoC](https://img.shields.io/badge/SoC-Exynos%201480%20(Xclipse%20530)-2ea44f?style=flat-square)](https://semiconductor.samsung.com)
[![Engine](https://img.shields.io/badge/Engine-scrcpy%20v3.3%2B-e67e22?style=flat-square)](https://github.com/Genymobile/scrcpy)
[![License](https://img.shields.io/github/license/dizofdx/dex?style=flat-square)](LICENSE)

<!-- Скриншоты: добавьте чистый кадр сессии рабочего стола с несколькими окнами Freeform -->

## Предыстория и аппаратные особенности

В смартфонах серии Galaxy A (включая A55 5G) Samsung программно убрала флагманский лончер Samsung DeX (`com.sec.android.app.desktoplauncher`), а порт Type-C работает по стандарту USB 2.0 без **DisplayPort Alternate Mode**.

### Как решена задача в DeX Pro
1. **Проводной режим (USB):** видеопоток 1080p 60fps транслируется с минимальной задержкой (**~15 мс**) через ADB-туннель.
2. **Беспроводной режим (Wi-Fi TCP/IP):** видео передаётся по локальной сети через порт `5555`. Скрипт сам определяет IP-адрес смартфона.
3. **Роль Bluetooth:** передача видео по Bluetooth невозможна из-за лимита пропускной способности (1.5–2 Мбит/с), поэтому он используется для:
   - подключения мыши и клавиатуры напрямую к смартфону;
   - подключения беспроводных наушников (Galaxy Buds) без задержки звука (`--no-audio`).

## Ключевые возможности

| Функция | Преимущество |
| :--- | :--- |
| **Аппаратный энкодер Exynos 1480** | Используется `c2.exynos.hevc.encoder` (H.265) на битрейте 16 Mbps 60 FPS — чёткий текст |
| **Автозапуск Smart Launcher** | Автоматически стартует рабочий стол Smart Launcher (`ginlemon.flowerfree`) на виртуальном мониторе |
| **Плотность 160 DPI (MDPI)** | Масштабирование 1:1 (`1920x1080/160`) без замыливания интерфейса |
| **Защита батареи и экрана** | Экран смартфона выключается (`--turn-screen-off`), снижая нагрев и энергопотребление |
| **Защита от засыпания** | Телефон не уходит в спящий режим во время работы (`--stay-awake`) |
| **Быстрый запуск с ярлыка** | Ярлык `Samsung DeX (USB Fast)` на рабочем столе запускает сессию в 1 клик |

## Требования

1. Смартфон **Samsung Galaxy A55 5G** (или любой Galaxy серии A / M / S).
2. Включённая **Отладка по USB** (USB Debugging) в меню разработчика.
3. Установленный [scrcpy v3.3+](https://github.com/Genymobile/scrcpy) для Windows.
4. Рабочий стол на смартфоне: **Smart Launcher 6** или **Taskbar** (Farmerbb).

## Быстрый старт

### Вариант 1: Запуск по кабелю (USB)
1. Подключите телефон кабелем USB к компьютеру.
2. Запустите ярлык **`Samsung DeX (USB Fast)`** на рабочем столе (или выберите пункт `1` в `Samsung DeX Pro.bat`).
3. Экран телефона погаснет, а на компьютере откроется рабочий стол DeX.

### Вариант 2: Беспроводной режим (Wi-Fi)
1. Убедитесь, что телефон и ПК подключены к одной сети Wi-Fi.
2. Запустите **`Samsung DeX`** и выберите пункт `4` (первичная активация порта `5555` через USB).
3. Отключите USB-кабель и выберите пункт `2` (Запуск по Wi-Fi).

## Горячие клавиши

- `Alt + F` — полноэкранный режим / оконный режим.
- `Alt + H` — кнопка **Домой** (Home).
- `Alt + B` — кнопка **Назад** (Back).
- `Alt + S` — список недавних приложений (многозадачность).
- `Ctrl + Пробел` или `Shift + Пробел` — переключение языка физической клавиатуры (RU / EN).

## Структура проекта

```text
dex/
├── Samsung DeX Pro.bat   # Главный скрипт запуска и управления
├── create_shortcuts.ps1  # Скрипт генерации ярлыков Windows
├── samsungdex.ico        # Фирменная иконка для ярлыков
├── .gitignore
├── LICENSE
├── README.md
└── README.ru.md
```

## Лицензия

MIT — см. [LICENSE](LICENSE). Движок трансляции разработан командой [Genymobile/scrcpy](https://github.com/Genymobile/scrcpy).
