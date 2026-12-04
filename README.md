# antigravity-lean-coding

**Русский** | [English](./README.en.md)

[![Google Antigravity](https://img.shields.io/badge/Google%20Antigravity-Skill%20%26%20Plugin-4285F4?style=flat-square)](https://github.com/Tamat21/antigravity-lean-coding)
[![License: MIT](https://img.shields.io/badge/License-MIT-green?style=flat-square)](./LICENSE)
[![CI](https://github.com/Tamat21/antigravity-lean-coding/actions/workflows/ci.yml/badge.svg)](https://github.com/Tamat21/antigravity-lean-coding/actions/workflows/ci.yml)
[![Release](https://img.shields.io/github/v/release/Tamat21/antigravity-lean-coding?style=flat-square)](https://github.com/Tamat21/antigravity-lean-coding/releases/latest)
[![Без зависимостей](https://img.shields.io/badge/%D0%97%D0%B0%D0%B2%D0%B8%D1%81%D0%B8%D0%BC%D0%BE%D1%81%D1%82%D0%B8-Zero-blue?style=flat-square)](./plugin.json)
[![Экономия токенов](https://img.shields.io/badge/A%2FB--18.6%25%20%D0%BA%D0%B2%D0%BE%D1%82%D1%8B%20%7C%20--20.5%25%20%D0%B2%D1%80%D0%B5%D0%BC%D0%B5%D0%BD%D0%B8-1A7F37?style=flat-square)](#реальные-показатели-экономии)

Плагин и скилл `lean-coding-discipline` для экономии токенов и времени при разработке в Google Antigravity. Сокращает лишние шаги, повторные чтения файлов и раздутые правки при написании кода, исправлении багов и рефакторинге.

## Зачем нужна дисциплина

При работе над кодом агент часто тратит контекст и время на чтение файлов целиком, повторные просмотры одних и тех же строк, создание обёрток «на будущее», форматирование чужого кода и многократный перезапуск зелёных тестов. Набор правил из `antigravity-lean-coding` задаёт жёсткий цикл работы: быстро найти нужное место, прочитать один раз, переиспользовать готовое, внести минимальный полный diff и остановиться после одной точной проверки.

## Пять принципов

1. Область действия и приоритеты. Дисциплина применяется только к задачам на реализацию, правку багов и рефакторинг кода. Она не отменяет явные указания пользователя, обязательные шаги по проверке интерфейса и доступности, требования к текстам и специализированные сценарии аудита. Читаемость кода, типы и нужные тесты сохраняются.
2. Минимум шагов и отказ от повторных чтений. Сначала поиск нужных символов и вызовов, затем однократное чтение только нужных диапазонов строк без повторной загрузки того, что уже есть в контексте. Независимые поиски, чтения и правки объединяются в один шаг, правки внутри одного файла идут за один проход, а новый файл записывается целиком сразу.
3. Переиспользование и минимальный полный diff. Сначала проверяется, нужна ли вообще лишняя опция или фича, затем действует порядок: готовый хэлпер в проекте, стандартная библиотека или нативная фича платформы, установленная зависимость, и только в конце новый код. Без лишних абстракций, флагов, обёрток и переформатирования нетронутых строк. При правке бага сначала ищутся все вызывающие места, чтобы исправить первопричину один раз в общем коде; осознанные упрощения помечаются комментарием `shortcut: <предел>, <когда переделать>`. Минимальный diff не означает урезанное поведение: точные имена интерфейсов и все обязательные вызывающие места, варианты и крайние случаи должны быть закрыты полностью.
4. Одна точная проверка и стоп. Новая нетривиальная логика (ветвления, циклы, парсеры, деньги, безопасность или новый скрипт) оставляет один короткий тест или `assert`-проверку; тривиальным правкам тесты не нужны. После правок запускается самый узкий подходящий тест или проверка типов на реальных фикстурах и типах проекта, а при необходимости один раз прогоняется более широкий набор. Вывод команды держится коротким (без потери строки ошибки). Перед ответом дифф сверяется с требованиями, в конце ответа указываются 1–2 строки о том, что осталось непроверенным и какой риск нужно знать, после чего работа завершается без перезапуска зелёных тестов.
5. Защита границ безопасности. При любом упрощении кода сохраняются проверки на границах доверия, авторизация и права доступа, параметризованные запросы и экранирование, защита от обхода путей, проверки границ и переполнения, а также обработка ошибок с риском потери данных.

## Реальные показатели экономии

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/savings-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="./assets/savings-light.svg">
  <img alt="График экономии токенов и времени antigravity-lean-coding для Google Antigravity (token-saving skill)" src="./assets/savings-dark.svg" width="100%">
</picture>

Контрольный A/B-замер проведён на `gemini-4-neon-xhigh` на задаче из 4 backend-фич на Python (поиск, скачивание вложений, теги, транзакционный CSV-импорт) с прогоном по 48 скрытым тестам (27 функциональных и 21 на безопасность: SQLi, path traversal, IDOR, валидация CSV). Оба запуска шли с одинаковым набором инструментов и перезапуском Antigravity между прогонами; изоляция подтверждена разницей стартового префикса в `+393` токена (`29 933` → `30 326`).

| Метрика | Без дисциплины | С дисциплиной | Разница |
| :--- | :--- | :--- | :--- |
| Вызовы модели | `7` | `8` | `+1 ход` |
| Свежий ввод (`in`) | `103 214` | `90 790` | `−12.0%` |
| Чтение кэша (`cr`) | `369 923` | `406 744` | `+10.0%` |
| Вывод и рассуждения (`out`) | `54 718` | `42 115` | `−23.0%` |
| Итоговая стоимость (API-экв.) | `395 300 ед. ($1.19)` | `321 702 ед. ($0.97)` | `−18.6%` |
| Время выполнения | `7 мин 38 с (458 с)` | `6 мин 04 с (364 с)` | `−20.5% (−1 мин 34 с)` |
| Объём кода и тестов | `+238 / +424 строк (+7 781 ток)` | `+206 / +222 строк (+5 233 ток)` | `−32.7%` |
| Скрытые функциональные тесты | `27/27` | `27/27` | паритет |
| Скрытые тесты безопасности | `21/21` | `21/21` | паритет |

Заметнее всего сокращаются объём генерации и лишние правки. На других проектах и моделях итоговый процент зависит от сложности задачи и размера кодовой базы.

## Структура репозитория

```text
antigravity-lean-coding/
├── plugin.json                              # Манифест плагина Antigravity
├── LICENSE                                  # Лицензия MIT
├── README.md                                # Документация и инструкция по установке (RU)
├── README.en.md                             # Документация на английском (EN)
├── CHANGELOG.md                             # История версий
├── assets/
│   ├── savings-dark.svg                     # График экономии для тёмной темы GitHub
│   └── savings-light.svg                    # График экономии для светлой темы GitHub
├── rules/
│   └── AGENTS.md                            # Компактное постоянное правило для плагина
└── skills/
    └── lean-coding-discipline/
        ├── SKILL.md                         # Навык с пошаговым циклом работы
        └── references/
            └── checklist-and-examples.md    # Примеры, команды и чеклист перед ответом
```

## Установка

Подключить инструмент можно тремя способами в зависимости от того, хотите ли вы держать правило включённым постоянно или подключать его только в нужных задачах.

### Способ 1: глобальный плагин (рекомендуется)

Подключает одновременно постоянное правило `rules/AGENTS.md` и навык `lean-coding-discipline` во всех проектах.

Windows (PowerShell):

```powershell
$pluginsDir = Join-Path $HOME ".gemini\config\plugins"
New-Item -ItemType Directory -Force -Path $pluginsDir | Out-Null
git clone https://github.com/Tamat21/antigravity-lean-coding.git (Join-Path $pluginsDir "lean-coding-discipline")
```

macOS и Linux:

```bash
mkdir -p ~/.gemini/config/plugins
git clone https://github.com/Tamat21/antigravity-lean-coding.git ~/.gemini/config/plugins/lean-coding-discipline
```

### Способ 2: локальный плагин внутри проекта

Подходит, если правило нужно только в одном репозитории или для всей команды разработки.

```bash
mkdir -p .agents/plugins
git clone https://github.com/Tamat21/antigravity-lean-coding.git .agents/plugins/lean-coding-discipline
```

### Способ 3: только навык (без постоянного правила)

Если постоянное правило в контексте не нужно и вы хотите, чтобы агент подгружал инструкцию только для кодовых задач, скопируйте каталог `skills/lean-coding-discipline`:

Windows (PowerShell):

```powershell
git clone --depth 1 https://github.com/Tamat21/antigravity-lean-coding.git "$env:TEMP\agy-lean"
Copy-Item -Recurse -Force "$env:TEMP\agy-lean\skills\lean-coding-discipline" "$HOME\.gemini\config\skills\lean-coding-discipline"
Remove-Item -Recurse -Force "$env:TEMP\agy-lean"
```

macOS и Linux:

```bash
tmp_dir=$(mktemp -d)
git clone --depth 1 https://github.com/Tamat21/antigravity-lean-coding.git "$tmp_dir"
mkdir -p ~/.gemini/config/skills
cp -R "$tmp_dir/skills/lean-coding-discipline" ~/.gemini/config/skills/lean-coding-discipline
rm -rf "$tmp_dir"
```

Для одного проекта навык можно положить по пути `.agents/skills/lean-coding-discipline`. При желании содержимое `rules/AGENTS.md` можно вставить напрямую в глобальный файл `~/.gemini/GEMINI.md`.

## Проверка, обновление и удаление

После установки откройте новую сессию в Antigravity и перейдите на страницу `Customizations`: в списке должен появиться плагин `lean-coding-discipline` (или одноимённый навык при установке третьим способом).

Обновление плагина:

```bash
cd ~/.gemini/config/plugins/lean-coding-discipline
git pull
```

Чтобы отключить дисциплину без удаления файлов, выключите `lean-coding-discipline` на странице Customizations. Для полного удаления достаточно удалить папку `plugins/lean-coding-discipline` (или `skills/lean-coding-discipline`).

## Совместимость

Репозиторий состоит только из правил и Markdown-описаний, поэтому не требует сборки, Node.js, Python или сторонних зависимостей.

## Серия скиллов экономии токенов для Google Antigravity

| Репозиторий | Задача | Подтверждённый эффект |
| :--- | :--- | :--- |
| [antigravity-codemode](https://github.com/Tamat21/antigravity-codemode) | QuickJS WASM REPL и ленивый MCP-шлюз | `−24.9%` ходов, `−12.6%` квоты, `~2.7–4.1 ч` за 10 дней |
| [antigravity-lean-coding](https://github.com/Tamat21/antigravity-lean-coding) | Минимальные полные правки без лишних чтений | `−18.6%` стоимости, `−20.5%` времени, `−32.7%` кода и тестов |
| [antigravity-read-guard-lite](https://github.com/Tamat21/antigravity-read-guard-lite) | Тихий `PreToolUse`-хук на `read_file` и правила контекста | `−5–8%` квоты и `~1–1.5 ч` авто (`−10–15%` с `/compact`) |
| [antigravity-ast-grep](https://github.com/Tamat21/antigravity-ast-grep) | Tree-sitter `outline`, AST-поиск и пакетные codemod без MCP | `−35–60` ходов, `~8–15M` кэша и `~16–30 мин` за 7 дней |
| [antigravity-lean-review](https://github.com/Tamat21/antigravity-lean-review) | On-demand ревью diff, аудит репо (поломки вне diff) и учёт `shortcut:` | `100%` багов вне diff (vs `78%`), `~5–15 мин/нед`, 0 правил в `AGENTS.md` |
| [antigravity-cache-shield](https://github.com/Tamat21/antigravity-cache-shield) | Защита Prompt Cache: Plan Mode `>=80K`, картинки `>=150K`, баннер TTL | `−5.4–7.6%` квоты авто (до `−10.1%` с TTL-подсказками) |
| [antigravity-token-audit](https://github.com/Tamat21/antigravity-token-audit) | On-demand профайлер сессий, MCP-диета и замер «до / после» | Read-only аудит за 2 с, `0` правил в `AGENTS.md`, `0` хуков |

Для заметного эффекта лучше поставить серию целиком: `antigravity-codemode` убирает лишние ходы в многошаговых задачах, `antigravity-lean-coding` режет лишнюю генерацию и переделки, `antigravity-read-guard-lite` не даёт большим файлам забивать контекст, `antigravity-ast-grep` заменяет слепое чтение папок и массовые диффы локальным Tree-sitter CLI, а `antigravity-lean-review` подключается по запросу для жёсткого ревью и аудита.

## Частые вопросы (FAQ)

**Не пропустит ли агент крайние случаи и проверки безопасности ради короткого diff?**
Нет. Правило прямо запрещает урезать поведение и отключать защитные проверки. На контрольном A/B-замере все 48 скрытых тестов (27 функциональных и 21 на безопасность) прошли при сокращении объёма кода и тестов на `32.7%`.

**Нужны ли сторонние пакеты или Node.js для работы плагина?**
Нет, внутри только Markdown-инструкции и `plugin.json`.

**Не мешает ли правило интерфейсным и текстовым задачам?**
Нет. Первый принцип ограничивает область действия только задачами на код и уступает явным правилам интерфейса, доступности и редактуры.

## Лицензия

Часть улучшений версии `1.1.0` (ступень проверки необходимости, правило одного теста для сложной логики, пометки `shortcut:` и короткий итог рисков) адаптирована на основе идей [DietrichGebert/ponytail](https://github.com/DietrichGebert/ponytail) (MIT).

Проект распространяется под лицензией [MIT](LICENSE).
