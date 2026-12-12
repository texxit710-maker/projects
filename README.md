# Проекты

Витрина проектов: приложения и боты. Скриншоты сняты с рабочих сборок, а не собраны в фотошопе.

| Проект | Платформа | Что это |
|---|---|---|
| [Zalt](#zalt--обход-dpi-на-windows) | Windows | Обход DPI в один клик |
| [Zalt Mobile](#zalt-mobile--обход-dpi-на-android) | Android | То же самое на телефоне |
| [TempBox](#tempbox--одноразовая-почта) | Web | Временная почта на localhost |
| [DeviceLab](#devicelab--сайт-как-с-телефона) | Windows | Сайты в окне случайного телефона |
| [xStrapp](#xstrapp--лаунчер-roblox) | Windows | Лаунчер Roblox с FastFlags |
| [Guardian](#guardian--discord-бот) | Discord | Бот для одного сервера |

---

## Zalt — обход DPI на Windows

**Стек:** C# · .NET 10 · WPF · zapret2  
**Статус:** активный, v1.3.4  
**Репозиторий:** [texxit710-maker/Zalt](https://github.com/texxit710-maker/Zalt)

Графический менеджер zapret2: включает и выключает обход DPI в один клик, хранит стратегии, подбирает рабочую автотестом и умеет стартовать вместе с Windows в трее.

- 6 акцентных цветов и 5 стилей фона, анимации;
- автотест стратегий с проверкой Discord, YouTube, Google и Cloudflare;
- списки доменов для обхода и исключений — без ручного редактирования файлов;
- автозапуск, трей, логи, проверка обновлений;
- находит конфликтующую старую службу zapret и помогает её убрать.

<p align="center">
  <img src="screenshots/zalt-overview.png" width="760" alt="Zalt — главный экран">
  <br><em>Главный экран: статус обхода, текущая стратегия, автозапуск</em>
</p>

<p align="center">
  <img src="screenshots/zalt-autotest.png" width="760" alt="Zalt — автотест">
  <br><em>Автотест: перебор стратегий и проверка сервисов</em>
</p>

---

## Zalt Mobile — обход DPI на Android

**Стек:** Android · Kotlin/Java · движок ByeByeDPI  
**Статус:** v0.4.1, APK в Releases  
**Репозиторий:** [texxit710-maker/zalt-mobile](https://github.com/texxit710-maker/zalt-mobile)  
**Скачать:** [APK v0.4.1](https://github.com/texxit710-maker/zalt-mobile/releases/tag/v0.4.1)

Мобильная версия Zalt: локальный VPN-туннель без root, автоподбор рабочей стратегии под сеть, списки доменов и тёмный интерфейс с аврора-градиентами. Работает на Android 5.0+, iOS не поддерживается.

<table align="center">
  <tr>
    <td align="center"><img src="screenshots/zalt-mobile-main.png" width="220"><br><sub>Главный экран</sub></td>
    <td align="center"><img src="screenshots/zalt-mobile-settings.png" width="220"><br><sub>Настройки</sub></td>
    <td align="center"><img src="screenshots/zalt-mobile-autotest.png" width="220"><br><sub>Автотест стратегий</sub></td>
  </tr>
  <tr>
    <td align="center"><img src="screenshots/zalt-mobile-domains.png" width="220"><br><sub>Списки доменов</sub></td>
    <td align="center"><img src="screenshots/zalt-mobile-easter-egg.png" width="220"><br><sub>Пасхалка</sub></td>
    <td></td>
  </tr>
</table>

---

## TempBox — одноразовая почта

**Стек:** Node.js без зависимостей · локальный веб-клиент  
**Статус:** v7, локальный проект

Клиент временной почты, который живёт на `localhost:4173` и не требует регистрации. Адрес выдаётся примерно на 10 минут и продлевается автоматически, письма приходят сами, тело письма открывается в изолированном iframe.

- три провайдера: temp-mail.io, dropmail.me, mail.tm;
- выбор домена и автоматическая смена адреса;
- DoH-резолв — работает даже когда провайдерский DNS фильтрует домены почтовиков;
- повторы при сбоях, понятные ошибки, счётчик жизни ящика.

<p align="center">
  <img src="screenshots/tempbox.png" width="760" alt="TempBox — главный экран">
  <br><em>Главный экран: адрес, таймер жизни и входящие</em>
</p>

---

## DeviceLab — сайт как с телефона

**Стек:** Electron 45 · CDP · Node.js  
**Статус:** v0.2.0, локальный проект

Вставил ссылку — сайт открылся в отдельном окне ровно под случайное устройство. Каждое открытие — новая модель из пула 28 телефонов и планшетов, со своим размером экрана, User-Agent, Client Hints, touch, часовым поясом и локалью.

- окно точно по CSS-размеру устройства;
- отдельная сессия на каждое окно: свои cookies, localStorage и кэш;
- iOS без `sec-ch-*`, как в Safari;
- самопроверка `npm run verify` — 9/9 PASS.

<p align="center">
  <img src="screenshots/devicelab-launcher.png" width="520" alt="DeviceLab — окно запуска">
  <img src="screenshots/devicelab-device.png" width="260" alt="DeviceLab — окно устройства">
  <br><em>Слева — окно запуска, справа — сайт в окне телефона</em>
</p>

---

## xStrapp — лаунчер Roblox

**Стек:** C# · .NET · WPF (форк Bloxstrap, MIT) · Python-прототип  
**Статус:** рабочая сборка, локальный проект

Лаунчер-бустер Roblox: применяет FastFlags через `ClientAppSettings.json`, запускает клиент в один клик и хранит пресеты. Тёмный Fluent UI, редактор флагов с поиском, автобэкапы и откат.

- пресеты `max_fps` / `medium` / `standard`;
- переключатель графического API и allowlist флагов;
- профили-справочники (Leitostrap) только для чтения;
- перехват запуска Roblox как у Bloxstrap;
- восстановление флагов после обновления клиента.

<p align="center">
  <img src="screenshots/xstrapp-settings.png" width="760" alt="xStrapp — настройки">
  <br><em>Настройки xStrapp: интеграции и статус активности</em>
</p>

---

## Guardian — Discord-бот

**Стек:** Node.js · discord.js v14 · JSON-база  
**Статус:** готов, локальный проект

Один бот вместо связки Carl-bot, Ticket Tool, Custom room, ServerStats, Invite Tracker и NeatQueue. Данные лежат в `data/db.json`, настройка — через `/setup`.

| Блок | Что умеет |
|---|---|
| Модерация | `/ban` `/kick` `/timeout` `/warn` `/clear` `/slowmode` |
| Безопасность | антирейд, анти-нюк, верификация новичков |
| Автомод | спам, инвайты, массовые упоминания, капс, мат-фильтр |
| Тикеты и роли | приватные тикеты с транскриптом, панели самовыдачи ролей |
| Активность | уровни, экономика, инвайты, Starboard, гивэвеи |
| Очереди и заявки | кнопки «Встать / Выйти / Старт», формы заявок |

Скриншота нет: это бот, он живёт в Discord, а не в отдельном окне.

---

<p align="center"><sub>Репозитории с исходниками — только там, где они публичны. Остальные проекты живут локально; скриншоты сняты с их рабочих сборок.</sub></p>
