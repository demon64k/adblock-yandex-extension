# 🛡️ Яндекс AdBlock — Блокировщик рекламы в Яндекс Играх и Видео

Браузерное расширение для Chromium-браузеров (Chrome, Edge, Opera, Yandex Browser, Brave), которое **пред-блокирует** рекламу в Яндекс Играх и видеорекламу **до её показа** — на сетевом уровне, до отправки запроса на сервер.

## ✨ Возможности

- **Pre-blocking на сетевом уровне** через `declarativeNetRequest` (MV3)
- **Блокировка видеорекламы**: VAST/VMAP, ima3.js, yandex-ads-player
- **Блокировка рекламы в Яндекс Играх**: rewarded, interstitial, баннеры
- **Перехват fetch/XHR** в MAIN world — синхронная блокировка до отправки
- **MutationObserver** — удаление рекламных контейнеров до рендера
- **Горячая замена правил** без перезагрузки расширения
- **Поддержка внешних фильтров**: RU AdList, EasyList (с конвертацией в DNR)
- **Статистика** заблокированных запросов
- **Настраиваемые категории**: Игры / Видео / Общая реклама

## 📦 Установка в режиме разработчика

### 1. Скачайте или клонируйте проект

```bash
git clone <repo-url>
cd adblock-yandex-extension
```

### 2. Загрузите в браузер

**Chrome / Edge / Brave / Vivaldi:**
1. Откройте `chrome://extensions/` (или `edge://extensions/`)
2. Включите **«Режим разработчика»** (справа сверху)
3. Нажмите **«Загрузить распакованное расширение»**
4. Выберите папку `adblock-yandex-extension`

**Opera:**
1. Откройте `opera://extensions/`
2. Включите **«Режим разработчика»**
3. «Загрузить распакованное расширение» → выберите папку

**Яндекс Браузер:**
1. Откройте `browser://extensions/`
2. Включите режим разработчика
3. Загрузите распакованное расширение

### 3. Настройка

Кликните по иконке расширения в панели браузера:
- Включите/отключите блокировку
- Выберите категории (Игры / Видео / Общая)
- Нажмите **«Обновить правила»** для загрузки внешних фильтров

## 🛠️ Отладка

### Просмотр логов service worker
1. `chrome://extensions/`
2. Найдите «Яндекс AdBlock»
3. Кликните **«Inspect views: service worker»**
4. Откроется DevTools — смотрите вкладку Console

### Просмотр сработавших правил
```javascript
// В консоли service worker:
chrome.declarativeNetRequest.getDynamicRules().then(console.log);
chrome.declarativeNetRequest.getAvailableStaticRuleCount().then(console.log);
```

### Включение подробного логирования
В popup включите опцию «Логировать запросы» (если доступна) или выполните:
```javascript
chrome.storage.local.set({ log_enabled: true });
```

### Проверка блокировки конкретного URL
1. Откройте DevTools на странице с рекламой
2. Вкладка **Network** → фильтр по домену (например, `yandex.ru/adv`)
3. Заблокированные запросы будут иметь статус `(blocked:devtools)` или `(blocked:other)`

## 🔄 Обновление правил

### Ручное обновление
В popup нажмите **«🔄 Обновить правила»** — расширение скачает RU AdList и EasyList, отфильтрует правила, относящиеся к Яндексу, и применит их.

### Автоматическое обновление
Раз в сутки service worker автоматически подтягивает свежие фильтры (альарм `update-rules`).

### Подключение собственного фильтра
1. Подготовьте файл в формате ABP (одна строка — одно правило)
2. В `background/service-worker.js` добавьте URL в `FILTER_SOURCES`
3. Или используйте `chrome.storage.local.set({ custom_rules: [...] })` с массивом DNR-правил

### Конвертация ABP → DNR
Модуль `rules/dynamic-rules-updater.js` содержит функцию `convertABPToDNR()`:

```javascript
import { convertABPToDNR, applyDynamicRules } from './rules/dynamic-rules-updater.js';

const text = await (await fetch('https://.../filter.txt')).text();
const rules = convertABPToDNR(text, 300000);
await applyDynamicRules(rules);
```

**Ограничения конвертера:**
- Не поддерживает `$third-party`, `$popup`, `$elemhide`
- Не поддерживает lookahead/lookbehind в regex
- Лимит: 5000 правил на источник (защита от переполнения DNR)

Для продакшена используйте официальный [ruleset_converter](https://chromium.googlesource.com/chromium/src/+/main/components/ruleset/) от Chromium.

## ⚠️ Известные ограничения

### 1. Лимит declarativeNetRequest
- **Статические правила**: 5000 на расширение (можно расширить до 10 наборов по 5000)
- **Динамические правила**: 5000 на всё расширение
- **Regex-правила**: 1000 на расширение
- **Решение**: используйте несколько `rule_resources` в manifest.json

### 2. Cross-origin iframe
- Если реклама загружается в cross-origin iframe (например, `yandex.net` внутри `yandex.ru`), content script **не имеет доступа** к DOM этого iframe.
- **Решение**: `declarativeNetRequest` блокирует на сетевом уровне — это работает независимо от origin.

### 3. Динамические URL
- Яндекс может менять URL-паттерны рекламы.
- **Решение**: механизм горячей замены правил + внешние фильтры (RU AdList обновляется ежедневно).

### 4. Публикация в Chrome Web Store
- Для публикации потребуется аудит.
- `host_permissions: <all_urls>` может вызвать вопросы — лучше сузить до конкретных доменов.
- Aggressive DOM-patching (переопределение `fetch`, `XHR`, `eval`) может быть расценено как «вмешательство в работу страниц».
- **Решение**: для CWS используйте только `declarativeNetRequest` без MAIN-world инжекта.

### 5. Ложные срабатывания
- Если блокируется нужный контент (например, превью видео):
  1. Откройте DevTools → Network
  2. Найдите заблокированный запрос
  3. Добавьте исключение в `custom_rules` с `action: 'allow'`
  4. Или отключите категорию в popup

### 6. Производительность
- `MutationObserver` на каждой странице — дополнительная нагрузка.
- **Решение**: observer запускается только на доменах Яндекса (см. `matches` в manifest.json).

## 🧪 Чек-лист тестирования

### Яндекс Игры (https://yandex.ru/games/)
- [ ] Запустить любую игру с rewarded-рекламой (например, «2048»)
- [ ] Нажать «Получить награду за рекламу» — реклама НЕ должна показаться
- [ ] Проверить Network: запросы к `/games/api/adv` должны быть заблокированы
- [ ] Открыть игру с interstitial (межуровневая реклама) — реклама не показывается

### Яндекс Видео (https://yandex.ru/video/)
- [ ] Открыть любое видео
- [ ] Preroll-реклама НЕ должна показываться
- [ ] Проверить Network: запросы к `vast`, `vmap`, `ima3.js` заблокированы
- [ ] Midroll-рекламма в середине видео не показывается
- [ ] Overlay-баннеры поверх видео отсутствуют

### Общие сценарии
- [ ] Яндекс Поиск: рекламные блоки справа/снизу не отображаются
- [ ] Яндекс Турбо: реклама в статьях заблокирована
- [ ] Включение/отключение расширения в popup — изменения применяются мгновенно
- [ ] Счётчик в badge увеличивается после блокировки
- [ ] Статистика в popup показывает топ доменов

### Отладка
- [ ] Service worker не падает после 5 минут бездействия
- [ ] Логи в консоли service worker информативны
- [ ] При ошибке показывается toast в popup

## 📄 Лицензия

Код предоставлен «как есть» для образовательных и личных целей. Использование для обхода платных сервисов может нарушать условия предоставления услуг Яндекса.

## 🤝 Вклад

Pull requests приветствуются. Перед отправкой:
- Проверьте, что расширение работает в Chrome 110+
- Убедитесь, что нет ошибок в консоли service worker
- Добавьте тестовые сценарии в README

## 🔗 Полезные ссылки

- [Manifest V3 миграция](https://developer.chrome.com/docs/extensions/develop/migrate)
- [declarativeNetRequest API](https://developer.chrome.com/docs/extensions/reference/api/declarativeNetRequest)
- [RU AdList](https://forums.lanik.us/viewforum.php?f=102)
- [ABP Filter Syntax](https://adblockplus.org/filter-cheatsheet)