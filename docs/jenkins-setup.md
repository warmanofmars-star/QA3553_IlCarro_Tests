# Настройка Jenkins для IlCarro

> English version: [jenkins-setup.en.md](jenkins-setup.en.md)

Пошаговая инструкция: как подключить IlCarro к уже работающему Jenkins из Phonebook.
Как устроен сам пайплайн — в [`commands.md`](../commands.md), раздел «CI: Jenkins».

## 0. Что уже должно быть

Jenkins — тот же, что для Phonebook: контейнер `jenkins-master` (версия Jenkins закреплена
в `Dockerfile.jenkins` репозитория Phonebook), запущен из репозитория Phonebook командой
`docker compose -f docker-compose.jenkins.yml up -d --build`.
Отдельный Jenkins для IlCarro не нужен: второй контейнер с именем `jenkins-master` и хостовыми
портами 8081/50000 не запустится рядом с первым.

Веб-интерфейс опубликован на хостовом порту 8081 (`"8081:8080"`: внутри контейнера Jenkins
по-прежнему слушает 8080) — хостовый 8080 занимает учебный стенд QA Bookings из курса.

Проверь:

- http://localhost:8081 открывается, job `Phonebook_Docker_Tests` на месте;
- у Jenkins **2 исполнителя** (Manage Jenkins → Nodes → Built-In Node → Configure → Number of executors):
  сборки IlCarro и Phonebook могут идти одновременно;
- Docker внутри Jenkins видит Docker хоста. В Script Console ничего запускать не нужно: это проверит
  первая сборка — в логе стадии `Prepare` будет вывод `docker compose version`.
  Нужен Docker Compose **2.24.4 или новее** (`docker-compose.jenkins-build.yml` использует теги
  `!reset` и `!override`). Образ Jenkins из Phonebook ставит compose из официального репозитория
  Docker при сборке образа — если версия старая, пересобери его (команда выше).

## 1. Плагины

Те же, что использует Jenkinsfile Phonebook, кроме Telegram-части (Credentials Binding для
`TG_BOT_TOKEN`/`TG_CHAT_ID` IlCarro не нужен). Manage Jenkins → Plugins → Installed plugins — все должны
быть включены:

| Плагин | Зачем |
|---|---|
| **Pipeline** (`workflow-aggregator`) | Declarative Pipeline: `pipeline { … }`, `catchError`, `unstable`, `withEnv` |
| **Git** (`git`) | Pipeline script from SCM: Jenkins сам клонирует репозиторий |
| **GitHub** (`github`) | Триггер «GitHub hook trigger for GITScm polling» и приём вебхука на `/github-webhook/` |
| **Allure Jenkins Plugin** (`allure-jenkins-plugin`) | Шаг `allure(...)`: отчёт и график трендов на странице сборки |

Плагины ставит «Install suggested plugins» при первом запуске Jenkins, кроме Allure. Раз Phonebook
собирается с отчётом Allure, всё это уже установлено.

**Allure Commandline:** Manage Jenkins → Tools → Allure Commandline installations — должна быть
установка (для Phonebook она уже есть). Jenkinsfile не указывает её по имени и берёт имеющуюся.

## 2. Создать job

1. Dashboard → **New Item** → имя, например `IlCarro_Docker_Tests` → тип **Pipeline** → OK.
   Имя войдёт в имя compose-проекта сборки (`ilcarro-jenkins-ilcarro-docker-tests-<N>`, `<N>` — номер
   сборки), ограничений на него нет — Jenkinsfile сам приводит его к допустимому виду.
2. Раздел **Triggers** — поставь галочку **GitHub hook trigger for GITScm polling**.
3. Раздел **Pipeline**:
   - Definition: **Pipeline script from SCM**;
   - SCM: **Git**;
   - Repository URL: `https://github.com/warmanofmars-star/QA3553_IlCarro_Tests.git`;
   - Credentials: **- none -** — репозиторий публичный;
   - Branch Specifier: `*/main`;
   - Script Path: `Jenkinsfile`;
   - Lightweight checkout — можно оставить включённым;
   - настройки checkout — по таблице ниже.
4. **Save**.

Параметры `BROWSER` и `TEST_MARKER` вручную не заводи: Jenkins прочитает их из Jenkinsfile
во время первой сборки. До неё кнопка называется **Build Now**, после — **Build with Parameters**.
Хранение сборок (раздел 7) и запрет одновременных сборок тоже заданы в Jenkinsfile.

### Настройки checkout

Это целевые настройки: в репозитории их нет, они задаются вручную в конфигурации job
(Configure → Pipeline → SCM) после слияния изменения, которое их описывает. До этого job работает
с настройками плагина Git по умолчанию: он забирает все ветки и теги со всей историей и навсегда
оставляет в workspace ветки, удалённые на GitHub, вместе с их объектами.

| Настройка | Значение | Что меняет |
|---|---|---|
| Repository → Advanced → Refspec | `+refs/heads/main:refs/remotes/origin/main` | забирается только `main`, а не все ветки (в том числе ветки PR и Dependabot) |
| Additional Behaviours → Advanced clone behaviours | Shallow clone — вкл., depth `1`; Fetch tags — выкл.; Honor refspec on initial clone — вкл. | только последний коммит, без истории и тегов: пайплайн их не читает. Без Honor refspec первый клон всё равно забрал бы все ветки |
| Additional Behaviours → Prune stale remote-tracking branches | добавлено | ветки, удалённые на GitHub, при следующем fetch удаляются и из workspace |

Lightweight checkout — другое: он забирает только `Jenkinsfile`, чтобы прочитать пайплайн. Настройки
выше относятся к полному checkout workspace, в котором идёт сборка. Разовая очистка уже разросшегося
workspace — в разделе 7.

## 3. Первая сборка

1. Нажми **Build Now**. Первая сборка идёт с параметрами по умолчанию: `chrome`, все тесты.
   Первый раз она дольше обычного: собирается образ с тестами, скачиваются образы Selenium Grid.
2. Открой сборку → **Console Output** и проверь:
   - в стадии `Prepare` — блок `Параметры сборки` (браузер, маркер, имя compose-проекта
     `ilcarro-jenkins-…`) и строка `Docker Compose version …` — версия не ниже 2.24.4;
   - в стадии `Prepare images` — скачивание образов хаба и узла выбранного браузера (только отсутствующих)
     и сборка образа с тестами;
   - в каждой части — строка `Отбор: -m "not selenium" | браузер: chrome | …` и `-m "selenium"`;
   - после каждой части — `Параметры в контейнере подтверждены: SeleniumBrowser=chrome, MarkerFilter=…`;
   - в конце — уборка: `docker compose down -v --remove-orphans` удаляет контейнеры, сеть и тома
     **только** проекта этой сборки (`ilcarro-jenkins-…`). Образ с тестами остаётся намеренно — это кэш
     слоёв для следующей сборки; отдельный шаг удаляет только его старые безымянные версии
     (по метке `ilcarro.jenkins.image`).
3. Цвет сборки: синяя/зелёная — все тесты прошли; **жёлтая (UNSTABLE)** — есть упавшие тесты
   (известные баги в отчёте — xfailed, они сборку не красят); **красная (FAILURE)** — сборка сломана,
   причина — в конце лога и в описании сборки. Подробно — раздел 6.
4. На странице сборки — ссылка **Allure Report**. В блоке **Environment** — `JenkinsBrowser`
   и `SeleniumBrowser` с одинаковым значением, `JenkinsMarker` (параметр `TEST_MARKER`),
   `JenkinsBuild`, `MarkerFilter` (`not selenium; selenium` для полного прогона).
5. Проверь, что после сборки не осталось контейнеров: `docker ps -a --filter "name=ilcarro-jenkins"` —
   пусто.
6. Теперь **Build with Parameters** → `BROWSER=firefox` → в отчёте и логе должно быть `firefox`.
   Это защита от урока Phonebook, где выбор браузера однажды молча игнорировался.

## 4. Вебхук GitHub

Туннель ngrok — тот же, что для Phonebook (`ngrok http 8081`). Если он уже запущен, новый
не нужен: один адрес принимает вебхуки обоих репозиториев, а Jenkins сам находит job по адресу
репозитория.

1. Скопируй HTTPS-адрес из консоли ngrok, например `https://example-name.ngrok-free.dev`.
2. GitHub → репозиторий IlCarro → **Settings → Webhooks → Add webhook**:
   - Payload URL: `https://example-name.ngrok-free.dev/github-webhook/` (косая черта в конце обязательна);
   - Content type: `application/json`;
   - Secret: пусто;
   - Which events: **Just the push event**;
   - Active: ✓ → **Add webhook**.
3. GitHub сразу шлёт пробный ping: в списке вебхуков у него должна быть зелёная галочка
   (Recent Deliveries → ответ 200).
4. Проверка: после следующего push в `main` (например, слияния PR) в job появится новая сборка
   с причиной «Started by GitHub push». Push в другие ветки тоже доходит до Jenkins, но сборку
   не запускает: job следит только за `main`.

У каждого аккаунта ngrok, включая бесплатный, есть постоянный dev-домен на `ngrok-free.dev`:
`ngrok http` использует его при каждом запуске. Поэтому Payload URL настраивается один раз
и после перезапуска туннеля не меняется.

## 5. Если что-то пошло не так

| Симптом | Где смотреть |
|---|---|
| `yaml: unknown tag !reset` / `!override` | старый Docker Compose в образе Jenkins — пересобери образ (раздел 0) |
| `Cannot connect to the Docker daemon` | контейнер Jenkins запущен без `/var/run/docker.sock` или не от root — compose-файл Jenkins в Phonebook |
| `Параметр BROWSER=… не дошёл до контейнера` | сборка красная намеренно: тесты шли не в том браузере — пришли лог сборки |
| `не отобрано ни одного теста` | ошибка в выражении отбора; с заданным маркером пустая часть допустима |
| `не скачан образ сервиса …` / `не собран образ тестов …` | сеть, реестр Docker (в том числе лимит запросов Docker Hub), базовый образ или зависимости — лог стадии `Prepare images`; тесты не запускались |
| `тесты не запускались или их результаты не забраны` | не поднялся стенд части (хаб, узлы, контейнер с тестами) — лог стадии этой части |
| `контейнер qa-framework прошлой части не удалён` | не сработала уборка перед частью — `docker ps -a --filter "name=ilcarro-jenkins"` |
| `ВНИМАНИЕ: в результатах найдены секреты` | сборка красная, отчёт не опубликован намеренно: сканер выше в логе называет файл и поле — убери секрет из кода |
| Нет ссылки Allure Report | плагин Allure или установка Allure Commandline (раздел 1) |
| Сборка не стартует от push | Recent Deliveries вебхука в GitHub, жив ли туннель ngrok, галочка триггера в job |
| Остались контейнеры после сборки | `docker ps -a --filter "name=ilcarro-jenkins"`; команда уборки — в `commands.md` |

## 6. Статусы сборки

Стадии: `Prepare` → `Prepare images` → `API and Playwright` → `Selenium (Grid)` → `post`.
`Prepare images` скачивает образы хаба и узла выбранного браузера (только отсутствующие) и собирает
образ с тестами; каждая команда повторяется с паузой (число попыток и пауза — в конце `Jenkinsfile`).
Части тестов ничего не скачивают и не собирают (`--no-build`, `--pull never`).

Статус каждой части решают код выхода и число файлов результатов этой части (`*-result.json`, по одному
на тест). Одного кода мало: код 1 бывает и у pytest (упавшие тесты), и у `docker compose` (стенд
не поднялся). Каждая часть начинается с чистого листа — проект compose этой сборки удаляется, папка
результатов части создаётся заново, — поэтому результаты одной части не попадут в подсчёт другой.

| Статус | Что значит | Типовые причины |
|---|---|---|
| `SUCCESS` | все отобранные тесты прошли | — |
| `UNSTABLE` | тесты шли, часть упала: код 1 и есть результаты | баг приложения, нестабильный тест, тест, который надо чинить, — смотри отчёт Allure |
| `FAILURE` | сборка сломана, о приложении результат ничего не говорит | образ не скачан или образ с тестами не собран после всех попыток (тестов не было, обе части пропущены); стенд части не поднялся — 0 результатов при любом коде; pytest не отобрал тестов (код 5) без заданного маркера; любой другой код выхода; параметр `BROWSER` или отбор не дошли до контейнера; секреты в результатах; не удалось сформировать отчёт Allure |
| `ABORTED` | сборку остановили | вручную или по `timeout` блока `options` |

- Сбой одной части не отменяет другую (`catchError`), кроме сбоя `Prepare images`: без образов
  обе части упали бы по той же причине.
- `FAILURE`, поставленный пайплайном, несёт причину: строка `Причина FAILURE: …` в конце лога
  и она же в описании сборки. Если сборку уронило что-то другое (исключение в шаге), причина —
  `не определена — смотри лог сборки`.
- Отчёт Allure публикуется, только если есть хотя бы один файл результатов: пустой отчёт выглядел бы
  как прогон без тестов. Сбой шага отчёта не обрывает `post` — уборка выполняется.
- `UNSTABLE` ставится в одном месте — код 1 с результатами, поэтому жёлтая сборка — всегда упавшие тесты.

## 7. Хранение сборок и место на диске

### Ротация сборок

История сборок в `jobs/` каталога `jenkins_home` растёт с каждой сборкой. Её ограничивает строка
`buildDiscarder(logRotator(...))` в блоке `options` [`Jenkinsfile`](../Jenkinsfile); числа меняются
там и только там.

- **Хранится:** последние `numToKeepStr` сборок с логами и результатами; артефакты — среди них отчёт
  Allure — только у последних `artifactNumToKeepStr` из них.
- **Удаляется:** более старые сборки целиком и артефакты сохранённых сборок сверх лимита артефактов
  (сама сборка и её лог остаются, ссылка на отчёт Allure больше не открывается).
- **Когда:** новую настройку Jenkins применяет в конце первой сборки после изменения — эта сборка сразу
  удаляет всё сверх лимита. Дальше каждая сборка удаляет по одной старой.
- **Необратимо:** удалённые сборки возвращает только восстановление резервной копии `jenkins_home`
  (порядок — в документации Jenkins репозитория Phonebook), а оно откатывает и всё остальное в томе.
- Настройка — на job: у `Phonebook_Docker_Tests` свой `Jenkinsfile`.

### Что не остаётся в workspace

`post` после отчёта Allure удаляет из workspace `allure-results` (с видео) и `allure-report`: плагин
Allure уже сохранил отчёт в каталоге сборки, а следующая сборка всё равно начинает с чистой папки.

### Разовая очистка workspace

Настройки checkout (раздел 2) ограничивают то, что забирается дальше, но не уменьшают уже разросшийся
`.git`. Один раз, после того как они заданы:

1. Configure → Additional Behaviours → Add → **Wipe out repository & force clone**, Save.
   Для Pipeline-job Jenkins помечает этот пункт как DEPRECATED — это ожидаемо и на разовую очистку
   не влияет.
2. Запусти одну сборку: она удалит workspace и склонирует его заново с новыми настройками.
3. Убери **Wipe out repository & force clone** и снова Save. Оставленный, он клонирует заново на каждой сборке.
4. Проверь размер (workspace — в `jenkins_home`, внутри контейнера):

```bash
docker exec jenkins-master du -sh /var/jenkins_home/workspace/IlCarro_Docker_Tests/.git
docker exec jenkins-master git -C /var/jenkins_home/workspace/IlCarro_Docker_Tests count-objects -vH
```

Путь — для job `IlCarro_Docker_Tests`; у job с другим именем — своё имя папки. У неглубокого клона
есть файл `.git/shallow`; в `count-objects` смотри `size-pack`.

### Замеры «было»

До этих изменений: `jobs/` job — 806 МБ, почти всё — `allure-report.zip` сборок (ротация хранила
сборки, но не ограничивала их отчёты); workspace — 381 МБ, из них `.git` — 228 МБ (следы удалённой
ветки `gh-pages`), остальное — в основном `allure-results` с видео и `allure-report` последней сборки.
