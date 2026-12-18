# 🚗 Шпаргалка по командам проекта IlCarro (Cheatsheet)

## 🏃‍♂️ Запуск тестов локально (Без Docker)
Перед локальным запуском убедись, что в `.env` стоит `USE_GRID=false`, или задай переменную
в команде: `USE_GRID=false pytest ...` (переменные окружения перекрывают `.env`).

**Сколько тестов собирается (без запуска):**
`pytest --collect-only -q` — печатает id каждого теста, последней строкой — «N tests collected»

**Полный прогон без Grid (как проверяют изменения перед PR):**
`USE_GRID=false ENABLE_CONSOLE_LOGS=false pytest tests/ -n 2 --browser_name=chrome -rfEsxX`
`-rfEsxX` — в итоге перечислить упавшие, ошибки, пропуски, xfail и XPASS. Ожидаемые xfail —
только из реестров `data/known_bugs.py` и `data/observations.py`; XPASS означает, что поведение
приложения изменилось и запись реестра нужно пересмотреть.

**Логи и журналы прогона (`logs/`; при старте следующего прогона переносятся в `logs/archive/<YYYYMMDD-HHMMSS>/`,
хранятся 5 последних архивов, архив в итог не входит):** у каждого процесса свои
файлы — `pytest_gw0.log`, `car_factory_gw0.jsonl`, `registered_users_gw0.jsonl` (без `-n` — `pytest.log`,
`car_factory_main.jsonl`, `registered_users_main.jsonl`). Итог «очистка машин» и «пользователи» в конце
прогона собирается из всех файлов журнала; испорченная строка журнала — красный итог с файлом и номером
строки и ненулевой код выхода. Проверить, что одновременная запись не портит журналы:
`python research/race_journal_append.py` → «Испорченных строк: 0», «Потеряно записей: … 0, … 0».

**Запуск всех тестов параллельно (в 3 потока) с видео и отчетом:**
`pytest tests/ -n 3 --video=on --clean-alluredir --alluredir=allure-results`

**Запуск с выбором конкретного браузера (`chrome`, `firefox`, `edge`):**
`pytest tests/ -n 3 --browser_name=firefox --clean-alluredir --alluredir=allure-results`

**Запуск по категориям (маркеры — в `pytest.ini`; сколько тестов в отборе — `pytest -m <маркер> --collect-only -q`,
последняя строка «N/M tests collected (K deselected)»):**
- `pytest -m "smoke" -n 3` — критический путь (UI и API)
- `pytest -m "regression" -n 3` — полный регресс (UI и API)
- `pytest -m "api" -v` — все API-тесты без запуска браузеров
- `pytest -m "ui" -n 3` — все браузерные тесты Selenium и Playwright
- `pytest -m "playwright" -v` — только тесты на Playwright (маркер ставится автоматически по фикстуре `page`)
- `pytest -m "selenium" -n 3` — только тесты на Selenium (маркер ставится автоматически по фикстуре `driver`/`shared_authenticated_driver`)
- `pytest -m "hybrid" -v` — гибридные тесты API + UI
- `pytest -m "security" -v` — проверки безопасности, BOLA и защит форм
- `pytest -m "contract" -v` — валидация JSON Schema и словарей
- `pytest -m "mutation" -v` — негативные DDT лямбда-мутации

**Комбинированная фильтрация (логическое И / ИЛИ / НЕ):**
`pytest -m "smoke and api" -v`
`pytest -m "api and security" -v`
`pytest -m "ui and not playwright" -n 3`
`pytest -m "smoke and not hybrid" -v`

**Сухая проверка сбора тестов по маркеру (без реального запуска):**
`pytest -m "smoke" --collect-only`
`pytest -m "regression" --collect-only`

**Запуск конкретного тестового файла:**
`pytest tests/test_api_mutations.py -v`
`pytest tests/test_api_security.py -v`
`pytest tests/test_playwright_add_car.py --clean-alluredir --alluredir=allure-results`

**Запуск Playwright тестов в видимом (Headed) режиме для визуального дебага:**
`pytest tests/test_playwright_add_car.py -s --headed`

---

## 📊 Работа с Allure Report
**Сгенерировать и открыть красивый HTML-отчет в браузере:**
`allure serve allure-results`

**Сгенерировать отчет в статичную папку (без открытия браузера):**
`allure generate allure-results -o allure-report --clean`

---

## 🐳 Запуск через Docker Compose (Selenium Grid 4)
Контейнер с тестами сам ставит `USE_GRID=true` и адрес хаба — в `.env` для этого ничего менять не нужно.

Браузер выбирается **двумя** переменными с одинаковым значением:
- `COMPOSE_PROFILES` — какие узлы браузеров запустить (`chrome`, `firefox`, `edge`);
- `BROWSER` — в каком браузере гонять тесты (по умолчанию `chrome`).

Без `COMPOSE_PROFILES` узлы не стартуют, и Selenium-тесты упадут с понятной ошибкой.
Удобно прописать `COMPOSE_PROFILES=chrome` в `.env` — docker compose читает его сам.

**Полный запуск (Сборка образа -> Запуск Grid -> Прогон всех тестов в Chrome -> Выход):**
- В PowerShell (Windows):
  `$env:COMPOSE_PROFILES="chrome"; docker compose up --build --exit-code-from qa-framework`
- В Bash / Linux:
  `COMPOSE_PROFILES=chrome docker compose up --build --exit-code-from qa-framework`

**Запуск в изолированном Firefox (или Edge) через Docker Compose:**
- В PowerShell (Windows):
  `$env:COMPOSE_PROFILES="firefox"; $env:BROWSER="firefox"; docker compose up --build --exit-code-from qa-framework`
- В Bash / Linux:
  `COMPOSE_PROFILES=firefox BROWSER=firefox docker compose up --build --exit-code-from qa-framework`

**Запуск только определенной категории (например, `smoke` или `api`) в Docker Compose:**
- В PowerShell (Windows):
  `$env:COMPOSE_PROFILES="chrome"; $env:TEST_MARKER="smoke"; docker compose up --build --exit-code-from qa-framework`
- В Bash / Linux:
  `COMPOSE_PROFILES=chrome TEST_MARKER=smoke docker compose up --build --exit-code-from qa-framework`

**Поднять только Grid и гонять тесты с хоста (`USE_GRID=true`, адрес хаба — `GRID_URL`):**
`COMPOSE_PROFILES=chrome docker compose up -d selenium-hub chrome`
Видео при этом к отчёту не прикладывается: оно лежит в Docker-томе.

**Grid UI (узлы и идущие сессии):** http://localhost:4444/ui/ (косая черта в конце обязательна)

**Порт 4444 занят другим стендом** — задай другой порт хоста (и тот же порт в `GRID_URL` для запуска с хоста):
`GRID_HOST_PORT=4445 COMPOSE_PROFILES=chrome docker compose up --build --exit-code-from qa-framework`

**Сбросить переменные окружения в PowerShell после кастомного прогона (чтобы вернуть дефолты):**
`Remove-Item Env:\COMPOSE_PROFILES -ErrorAction SilentlyContinue`
`Remove-Item Env:\BROWSER -ErrorAction SilentlyContinue`
`Remove-Item Env:\TEST_MARKER -ErrorAction SilentlyContinue`

**Остановка и удаление контейнеров (после завершения работы):**
`docker compose down`

**Передать pytest любые аргументы (так делает CI):** переменная `PYTEST_ADDOPTS` доходит до контейнера.
Если задан ещё и `TEST_MARKER`, его `-m` стоит в команде позже и побеждает.
`PYTEST_ADDOPTS='-m "selenium"' COMPOSE_PROFILES=chrome docker compose up --build --exit-code-from qa-framework`

---

## 🧽 Качество кода: ruff, pre-commit, gitleaks
**Установить инструменты и хуки (один раз после клонирования):**
```bash
pip install -r requirements.txt -r requirements-dev.txt   # зависимости проекта + ruff и pre-commit
pre-commit install                      # хуки в .git/hooks: запускаются на каждом git commit
```

**Перед коммитом — все хуки на всех файлах (обязательно, см. CLAUDE.md):**
`pre-commit run --all-files`

Хуки: гигиена файлов (пробелы в конце строк, перевод строки в конце файла, синтаксис YAML/TOML,
маркеры конфликтов, большие файлы), ruff, ruff-format, gitleaks и проверка относительных ссылок в изменённых `*.md`
(`scripts/check_links.py`: файл и заголовок `#…` существуют), а при изменениях в `tests/`, `data/`,
`docs/requirements/` и `README.md` — проверка матрицы трассируемости (см. ниже). Если хук исправил файл, коммит
не создаётся: проверь изменения, `git add`, повтори коммит. `git commit --no-verify` — запрещён.

**Матрица трассируемости требований** (`docs/requirements/traceability.md` и сводка в `README.md`
генерируются из тегов тестов и реестров, руками не правятся):
```bash
python scripts/coverage_matrix.py           # пересобрать после изменения тегов, реестров, requirements.md
python scripts/coverage_matrix.py --check   # то, что запускают хук pre-commit и job Lint
```
Код 2 — данные не согласованы (тег с несуществующим ID; ID без теста и без записи
в `data/coverage_exceptions.py` или сразу с тем и другим; тест под `known_bug` / `observation`
без тега своих refs), код 1 — файлы устарели. Тесты только собираются, браузер и Grid не нужны.

**Линтер и форматтер по отдельности:**
```bash
ruff check .               # замечания
ruff check --fix .         # исправить то, что ruff умеет исправлять сам
ruff format --check .      # только проверить форматирование (как в CI)
ruff format .              # отформатировать
```
Файлы открываются только с явным `encoding` (правило PLW1514 в `pyproject.toml`).

**Секреты во всей истории git (как job Lint в CI):** gitleaks ставит сам pre-commit, отдельной
установки не нужно; учитываются `.gitleaks.toml` и `.gitleaksignore`.
`pre-commit run gitleaks --all-files` — только изменения для коммита; вся история — бинарником
gitleaks: `gitleaks git --redact -v .`

**Проверить результаты Allure на секреты (как CI перед публикацией отчёта):**
`python scripts/scan_report_secrets.py allure-results` — JWT и незамаскированные параметры
с `password`/`token`/`secret` в имени; печатает только файл, поле и количество. Код 0 — чисто,
1 — найдено, 2 — нет результатов.

**Обновить версии хуков (осознанно):** `pre-commit autoupdate`. Версия gitleaks — только rev
в `.pre-commit-config.yaml`: job lint читает её оттуда. Хуки ruff — `local` (ruff из venv), их версия —
только в `requirements-dev.in`: меняется там, затем пересборка lock-файлов (ниже, «Обновить файл
зависимостей проекта») и `pip install -r requirements.txt -r requirements-dev.txt`.

---

## 🚦 CI: GitHub Actions (`.github/workflows/tests.yml`)
**Когда запускается:** PR в `main`, push в `main`, вручную (Actions → IlCarro Tests → Run workflow).
Новый запуск PR отменяет предыдущий запуск того же PR; запуски на `main` не отменяются, а ждут
в очереди (иначе быстрый второй пуш сорвал бы выкладку отчёта).

**Схема jobs:**
```
lint ─────────────────────────────────────────────────(что-то упало)──► notify-failure
split-check ─────────────┐
api-and-playwright ──────┼─► report ─► deploy (только main) ─► notify-report
selenium [chrome,        │      │
          firefox, edge] ┘      └──────────────(что-то упало)──► notify-failure
```
- `lint` — ruff check, ruff format --check, gitleaks по всей истории репозитория, матрица
  трассируемости и актуальность lock-файлов зависимостей (по пинам). От тестов не зависит и идёт параллельно с ними.
- `split-check` — собирает тесты без запуска и проверяет, что разбиение дополняющее.
- `api-and-playwright` — `-m "not selenium"`, один раз, в Docker без Grid.
- `selenium` — `-m "selenium"`, матрица браузеров (задана в [`.github/workflows/tests.yml`](.github/workflows/tests.yml)) через Selenium Grid.
- `report` — склеивает результаты, проверяет их на секреты (`scripts/scan_report_secrets.py`: находка —
  job красный, отчёт не генерируется и не публикуется), подтягивает историю с опубликованного отчёта, генерирует отчёт
  и сохраняет его артефактом `allure-report` (для PR — единственный способ его посмотреть:
  скачать, распаковать, `allure open allure-report`). Собирается и при упавших тестах.
- `deploy` — публикует отчёт на GitHub Pages; только из `main` (push или ручной запуск).
- `notify-report` — Telegram со ссылкой на отчёт и цифрами passed / xfailed / failed / broken,
  только после успешной выкладки. `notify-failure` — отдельное сообщение со ссылкой на запуск,
  если упал любой job. Оба — только для запусков на `main`, по PR сообщений нет. Отправка —
  `scripts/send_telegram.sh` (curl к Bot API, токен не попадает ни в командную строку, ни в лог).
  Не заданные секреты `TELEGRAM_TOKEN`/`TELEGRAM_TO`, пустой текст, ответ Telegram `"ok":false`
  или сбой curl — красный job с причиной в логе (на выкладку не влияет).

**Маркер selenium** ставится автоматически (хук в `conftest.py`) каждому тесту с фикстурой
`driver` или `shared_authenticated_driver`. Проверить разбиение локально:
`python scripts/check_ci_split.py` — печатает «Всего тестов: N», размер каждого отбора (`-m 'selenium'`,
`-m 'not selenium'`) и «✅ Разбиение дополняющее: A + B = N»; пустой отбор, пересечение или потерянные тесты —
строки с ❌ и код 1

**Пустой отбор валит job** (pytest возвращает 5). Исключение — ручной запуск с маркером:
например, `test_marker=api` законно не оставляет тестов матрице Selenium.

**Запустить отдельный job вручную** (Run workflow, поле `test_marker`; ветка — любая):
- только матрица Selenium: `selenium` (job API и Playwright завершится зелёным без тестов);
- только API и Playwright: `not selenium`;
- срез внутри обоих: `smoke`, `api and security` и т. п. — к каждому job добавится `(маркер) and …`.

Из консоли то же самое (нужен GitHub CLI):
`gh workflow run tests.yml --ref main -f test_marker=selenium`

Ручной запуск из `main` публикует отчёт на Pages — с фильтром он будет неполным, и точка попадёт
в график трендов. Для экспериментов запускай из другой ветки: отчёт будет только артефактом.
Повторить один упавший браузер: в запуске нажать **Re-run failed jobs**.

**Те же jobs локально в Docker:**
- API и Playwright: `PYTEST_ADDOPTS='-m "not selenium"' docker compose run --rm --no-deps --build qa-framework`
- Selenium в Firefox: `PYTEST_ADDOPTS='-m "selenium"' COMPOSE_PROFILES=firefox BROWSER=firefox docker compose up --build --exit-code-from qa-framework`

---

## 🤖 CI: Jenkins (`Jenkinsfile`)
Jenkins общий с Phonebook: контейнер `jenkins-master` (http://localhost:8081) из репозитория
Phonebook, Docker хоста — через `docker.sock`. Хостовый порт — 8081 (внутри контейнера Jenkins
слушает 8080): хостовый 8080 занят учебным стендом QA Bookings из курса. Job создаётся по [`docs/jenkins-setup.md`](docs/jenkins-setup.md),
сборку запускает вебхук GitHub (через ngrok) на push в `main` или кнопка **Build with Parameters**.

**Параметры:** `BROWSER` — `chrome` / `firefox` / `edge` (по умолчанию `chrome`), только для Selenium;
`TEST_MARKER` — выражение pytest (`smoke`, `api and security`…), пусто — все тесты.

**Стадии:**
```
Prepare ─► Prepare images ─► API and Playwright ─► Selenium (Grid) ─► post: уборка ─► отчёт Allure ─► уборка workspace
```
- `Prepare` — проверка браузера, очистка `allure-results` в workspace, параметры и версия compose в лог,
  браузер и фильтр — в описание сборки.
- `Prepare images` — скачивание образов хаба и узла браузера (`pull --policy missing`) и сборка образа
  с тестами, с повторами и паузой; неудача — `FAILURE` с причиной, тесты не запускаются. Части дальше
  идут с `--no-build --pull never --force-recreate`, каждая — после `down` проекта сборки (чистый лист).
- `API and Playwright` — `-m "not selenium"`, один раз, только контейнер с тестами (`up --no-deps qa-framework`).
- `Selenium (Grid)` — `-m "selenium"`, хаб + 3 узла выбранного браузера + тесты (`up --exit-code-from qa-framework`).
- Маркер добавляется как в GitHub Actions: `(маркер) and selenium` / `(маркер) and not selenium`.
  Пустой отбор (код 5) — ошибка, кроме сборки с заданным маркером.
- Сбой одной части не отменяет другую (`catchError`), как независимые job'ы GitHub Actions.

**Статус сборки (как в Phonebook):** `UNSTABLE` (жёлтая) — только код 1 с результатами части;
0 результатов, неожиданный код, сбой образов, пустой отбор без маркера, не дошедшие до контейнера
параметры — `FAILURE` (красная) с причиной в логе и описании сборки. Таблица — `docs/jenkins-setup.md`, раздел 6.

**Браузер виден трижды:** в логе `Prepare` и в строке «Отбор: … | браузер: …» каждой части,
в описании сборки и в блоке Environment отчёта: `JenkinsBrowser` (выбрано в Jenkins) рядом
с `SeleniumBrowser` (с каким `--browser_name` реально запустился pytest). Если они не совпали —
или `-m` в контейнере не тот, что ожидался (`MarkerFilter`), — сборка красная.

**Изоляция от Phonebook и локального стенда:**
- у каждой сборки свой compose-проект `ilcarro-jenkins-<job>-<номер>`: свои контейнеры, сеть
  и том с видео;
- образ с тестами — один на job: `ilcarro-jenkins-<job>-qa-framework` (переменная `QA_IMAGE`
  в Jenkinsfile, метка `ilcarro.jenkins.image`). Следующая сборка берёт слои из кэша: при правке
  тестов пересобирается только слой с кодом, при правке `requirements.txt` — зависимости и браузер;
- `COMPOSE_FILE` подключает `docker-compose.jenkins-build.yml`: хаб не публикует порт на хост
  (4444 локального Grid и 4445 сборок Phonebook свободны), а `allure-results` не монтируется —
  результаты забирает `docker cp` из остановленного контейнера;
- уборка в `post { always }`: `docker compose down -v --remove-orphans` — только проект
  этой сборки, без `prune`. Затем удаляются старые версии образа этого job: пересборка переносит
  имя на новый образ, прежний остаётся безымянным (dangling) с той же меткой и удаляется по фильтру
  `dangling=true` + `label=ilcarro.jenkins.image=<QA_IMAGE>`. На диске остаётся один образ на job.
  Скачанные образы Selenium и базовый образ Python остаются (общий кэш).

**Отчёт:** перед публикацией — проверка на секреты (`scripts/scan_report_secrets.py`, запускается в образе
с тестами: Python в образ Jenkins не ставится); находка — сборка `FAILURE`, отчёт не публикуется.
Плагин Allure (как в Phonebook), ссылка **Allure Report** на странице сборки; историю
трендов плагин хранит сам. Нет результатов — отчёт не публикуется; сбой отчёта не обрывает `post`;
после отчёта `allure-results` и `allure-report` удаляются из workspace. Ротация сборок и настройки
checkout — `docs/jenkins-setup.md`, разделы 2 и 7. О прогонах на `main` в Telegram сообщает GitHub Actions, Jenkins — нет.

**Найти и убрать остатки упавшей сборки** (обычно не нужно — уборка в `post`):
`docker ps -a --filter "label=com.docker.compose.project=ilcarro-jenkins-<job>-<номер>"`
`QA_IMAGE=ilcarro-jenkins-<job>-qa-framework COMPOSE_PROJECT_NAME=ilcarro-jenkins-<job>-<номер> COMPOSE_PROFILES=chrome docker compose -f docker-compose.yml -f docker-compose.jenkins-build.yml down -v`

**Образы с тестами всех job и их старые версии:**
`docker image ls --filter "label=ilcarro.jenkins.image"`
Удалить образ job целиком (следующая сборка соберёт его с нуля):
`docker image rm ilcarro-jenkins-<job>-qa-framework`

**Посмотреть, во что compose развернёт сборку** (без запуска контейнеров; без `QA_IMAGE` compose
откажется — так задумано):
`QA_IMAGE=ilcarro-jenkins-x-qa-framework COMPOSE_PROJECT_NAME=ilcarro-jenkins-x-1 COMPOSE_PROFILES=firefox docker compose -f docker-compose.yml -f docker-compose.jenkins-build.yml config`

---

## 🧹 Очистка и обслуживание Docker (Если что-то зависло)
**Убить все активные контейнеры проекта и удалить виртуальные тома:**
`docker compose down -v`

**Удалить зависшие "сироты" (orphans) контейнеры:**
`docker compose down --remove-orphans`

**ГЛОБАЛЬНАЯ ОЧИСТКА ДОКЕРА (Осторожно! Удалит все неиспользуемые контейнеры, образы и кэш):**
`docker system prune -a --volumes`

**Заранее скачать образы хаба и узлов Selenium Grid (иначе compose скачает их при первом запуске):**
`COMPOSE_PROFILES=chrome,firefox,edge docker compose pull`

---

## 🐙 Полезные команды Git и утилит проекта
**Заставить Git "забыть" файл, но оставить его на жестком диске (например, `.env` или `logs/`):**
`git rm --cached <путь_к_файлу>`

**Отключить предупреждение Git о замене LF на CRLF в Windows:**
`git config --global core.safecrlf false`

**Обновить файл зависимостей проекта:** прямые зависимости и их версии правятся в `requirements.in`
(тесты) и `requirements-dev.in` (ruff, pre-commit, check-jsonschema). `requirements.txt` и `requirements-dev.txt` —
lock-файлы со всем деревом пакетов: их генерирует `scripts/lock_requirements.sh` (pip-compile),
руками их не правят. Скрипт работает только в контейнере с образом из `Dockerfile` — дерево
разрешается для Linux и той же версии Python, что ставит образ (PowerShell, из корня проекта):
```powershell
$img = (Select-String -Path Dockerfile -Pattern '^FROM\s+(\S+)').Matches[0].Groups[1].Value
docker run --rm -v "${PWD}:/src" -w /src $img bash scripts/lock_requirements.sh
# поднять один транзитивный пакет:  ... bash scripts/lock_requirements.sh --upgrade-package urllib3
```
Без `--upgrade`: остальные пакеты остаются на записанных версиях. Без хэшей: цель — воспроизводимое
дерево версий, а хэши мешали бы слоям (`requirements-dev.txt` поверх `requirements.txt`) и Dependabot.
Изменения `*.in` и lock-файлов коммить вместе: job Lint запускает тот же скрипт с `--check` —
компилирует `*.in` во временный каталог и сравнивает пины «имя==версия» с репозиторием
(`scripts/compare_lock_pins.py`; шапка и «# via» не учитываются — они зависят от версии pip-tools,
а Dependabot пересобирает своей). Расхождение — красный Lint со списком пакетов. Проверка подтверждает
согласованность lock-файла с `*.in` (прямые пины, полное и непротиворечивое дерево, слой dev), а не то,
что транзитивные версии — те, что pip-compile выбрал бы с нуля: любая совместимая версия — корректный
lock-файл (так их поднимает и Dependabot). Проверить локально:
```powershell
docker run --rm -v "${PWD}:/src" -w /src $img bash scripts/lock_requirements.sh --check   # 0 — совпадают, 1 — нет
```

**Обновить локальное окружение и проверить его** (после `git pull` или правки зависимостей):
```bash
pip install -r requirements.txt -r requirements-dev.txt   # приводит пакеты к версиям lock-файлов
pip check                                                 # «No broken requirements found.» — конфликтов нет
```
Пакеты только для Windows (`colorama`, `cffi`, `pycparser`, `tzdata`) в lock-файлах нет — они
разрешаются для Linux, — и на Windows `pip` ставит их сверх lock-файлов по маркерам зависимостей.
`pip install` о конфликте версий только предупреждает, а `pip check` завершается с ошибкой
и называет пакет, например `playwright 1.63.0 has requirement pyee<14,>=13, but you have pyee 14.0.0`.
Тот же `pip check` идёт при сборке Docker-образа — с конфликтом образ не соберётся.

## 📦 Dependabot: обновления зависимостей (`.github/dependabot.yml`)

**Что приходит.** Один PR в месяц (первого числа) на все экосистемы сразу: pip (`requirements*.in`
и lock-файлы), pre-commit (rev внешних хуков; local-хуки бот пропускает), GitHub Actions, Docker
(`Dockerfile`), Docker Compose (образы Selenium Grid). Заголовок — `build(deps): …`. Одна группа и раз
в месяц — потому что каждый PR запускает полный CI, а каждый прогон навсегда оставляет пользователей
на общем бэкенде. Выдержка — 14 дней: версия моложе двух недель в PR не попадает. Для образа `python`
— только патчи (3.14.x): переход на новую минорную Python — отдельное решение, не PR бота.
Образы `selenium/*` — только теги по версии Grid (`4.x-<дата>`): в `ignore` всё `>= 5` — теги
по версии браузера (например `155.0-<дата>`) и Selenium 5. Иначе бот разводит узлы
и хаб по разным схемам тегов. Прежнее условие `>= 100` не закрывало теги браузеров ниже 100: в PR #34
узлы ушли на `99.0-…` — Edge не стартовал, а Chrome и Firefox на старых браузерах прошли зелёными,
то есть откат браузера тесты не ловят. Поэтому теги ещё проверяет `scripts/check_selenium_images.py`
(хук pre-commit и шаг `lint`): все образы `selenium/*` в `docker-compose*.yml` — на одном теге
вида `4.x.y-<дата>`. **Мажор Selenium — вручную:** правило в `dependabot.yml` и шаблон тега
в проверке меняются вместе.
Security updates (если они включены в настройках репозитория) — отдельные PR: вне расписания, без
выдержки и без группировки с обычными обновлениями.

**Как ревьюить PR бота** (ревьюит и сливает пользователь):
1. CI зелёный — весь, включая `lint`: актуальность lock-файлов по пинам и проверку конфигов по схеме.
   Dependabot пересобирает lock-файлы своей версией pip-tools — шапка и «# via» могут отличаться,
   проверка сравнивает только пины.
2. Список обновлений в описании PR — ожидаемые ли пакеты и версии.
3. Даты выпуска (PyPI, Docker Hub, релизы на GitHub): **ловушка групп** — в группе выдержка
   оценивается для группы, а не для каждого пакета, и PR может подтянуть пакет моложе 14 дней.
   Такой пакет — не сливать, пока ему не исполнится две недели (или исключить его, см. ниже).
4. Мажорные версии — читать changelog: ломающие изменения тесты могут и не задеть.

**PR красный.** Чаще всего — lock-файлы (`lint`) или несовместимость версий (`pip check` при сборке
образа). Починить на ветке PR: `git fetch origin`, `git switch <ветка PR>`, пересобрать lock-файлы
в контейнере (команда — «Обновить файл зависимостей проекта» выше), закоммитить, push. После чужого
коммита бот перестаёт сам перебазировать PR. Комментарии в PR:
- `@dependabot rebase` — перебазировать PR;
- `@dependabot recreate` — по документации пересоздаёт PR заново, **затирая** все правки в нём
  (и твою починку). **На нашем групповом PR из нескольких экосистем не работает:** задание запускается
  для одной экосистемы (pip) и откладывает работу — «Detected existing pull request … Deferring creation
  of a new pull request. The existing pull request will update in a separate job», ветка не меняется
  (лог задания 1712580292, 2026-11-17).
Чтобы бот мог перезаписывать ветку поверх твоих коммитов, в их сообщение добавляют `[dependabot skip]`.

**Групповой PR надо поправить** — не ждать `recreate` и не закрывать PR: поправить ветку PR руками,
как с тегами Selenium в PR #32, дождаться зелёного CI и слить.

**Журнал бота** (что сделало задание и почему): Insights → Dependency graph → Dependabot → Recent update
jobs → view logs → View logs.

**Исключить зависимость.** Основной способ — `ignore` в `.github/dependabot.yml` (по задаче): видно
в git, почему пакет не обновляется. Быстрый — комментарий в групповом PR (закрывает PR, условие
хранится в настройках репозитория, а не в файле):
- `@dependabot ignore ИМЯ` — не обновлять пакет; `@dependabot ignore ИМЯ major version` (или `minor`,
  `patch`) — не обновлять эту часть версии;
- `@dependabot show ИМЯ ignore conditions` — какие условия записаны; `@dependabot unignore ИМЯ` — снять.

**Версии вне Dependabot** — бот их не видит, обновлять вручную:
- `PIP_TOOLS_VERSION` в `scripts/lock_requirements.sh` — переменная shell, а не манифест;
- `allure-commandline` в `.github/workflows/tests.yml` — ставится `npm install -g` без `package.json`;
- минорная версия Python в `Dockerfile` — намеренно в `ignore` (патчи бот предлагает).

Документация GitHub: «Dependabot options reference», «Configuring multi-ecosystem updates»,
«Dependabot pull request comment commands».
