// Пайплайн Jenkins для IlCarro. Устройство и запуск — commands.md (раздел Jenkins),
// настройка job и вебхука — docs/jenkins-setup.md.
//
// Разбиение тестов то же, что в GitHub Actions (.github/workflows/tests.yml):
//   * "not selenium" — API и Playwright, один раз, без Grid;
//   * "selenium"     — Selenium-тесты в выбранном браузере через Selenium Grid.
// Маркер selenium ставит хук в conftest.py по фикстурам; полноту разбиения проверяет
// scripts/check_ci_split.py в job split-check GitHub Actions.
// В отличие от GitHub Actions, браузер один (параметр BROWSER), части идут друг за другом
// в одном compose-проекте, а о прогонах на main сообщает GitHub Actions, не Jenkins.

pipeline {
    agent any

    options {
        timeout(time: 60, unit: 'MINUTES')               // образы (с повторами) + две части тестов; зависший Grid не повесит сборку навсегда
        // История сборок не копится в jobs/ на диске Jenkins. Отчёт Allure (allure-report.zip
        // в каталоге сборки) — основной вес сборки, поэтому он хранится только у самых свежих
        // сборок, у остальных удаляется, а сама сборка и её лог остаются. Удаление необратимо;
        // что хранится и когда удаляется — docs/jenkins-setup.md, раздел «Хранение сборок»
        buildDiscarder(logRotator(numToKeepStr: '20', artifactNumToKeepStr: '10'))
        // Изоляция сборок обеспечена именами compose-проектов, но три узла браузера и тесты
        // в три потока — тяжёлая нагрузка; вторая сборка IlCarro ждёт в очереди, а не делит машину
        disableConcurrentBuilds()
    }

    parameters {
        choice(name: 'BROWSER', choices: ['chrome', 'firefox', 'edge'], description: 'Браузер для Selenium-тестов (API и Playwright от него не зависят)')
        string(name: 'TEST_MARKER', defaultValue: '', description: 'Маркеры pytest: smoke, api, "api and security"... Пусто — все тесты')
    }

    environment {
        // Первая сборка нового job (в том числе от вебхука) может прийти без параметров:
        // Jenkins узнаёт о них из Jenkinsfile только во время этой сборки
        SELECTED_BROWSER = "${params.BROWSER ?: 'chrome'}"
        // Узлы какого браузера поднимает compose (у каждого узла свой профиль). Задано здесь,
        // а не в стадии: docker compose down в post тоже должен видеть узлы этого профиля
        COMPOSE_PROFILES = "${params.BROWSER ?: 'chrome'}"
        // Уникальный compose-проект на каждую сборку: свои контейнеры, сеть и том с видео.
        // Не пересекается ни с локальным стендом (ilcarro-tests), ни с Phonebook, ни с другой
        // сборкой; down в post удаляет только этот проект. Имя проекта compose допускает только
        // строчные буквы, цифры, «-» и «_» — имя job приводится к этому виду
        COMPOSE_PROJECT_NAME = "ilcarro-jenkins-${env.JOB_NAME.toLowerCase().replaceAll('[^a-z0-9]+', '-')}-${env.BUILD_NUMBER}"
        // Образ с тестами — общий для всех сборок job (без номера сборки): следующая сборка
        // берёт его слои из кэша и пересобирает только изменившееся (обычно — слой с кодом).
        // Им пользуется docker-compose.jenkins-build.yml; там же образ получает метку
        // ilcarro.jenkins.image=<это имя>, по которой post удаляет старые версии образа этого job
        QA_IMAGE = "ilcarro-jenkins-${env.JOB_NAME.toLowerCase().replaceAll('[^a-z0-9]+', '-')}-qa-framework"
        // Второй файл убирает публикацию порта хаба и bind-монтирование allure-results
        // (почему — в его шапке). Через переменную его видят все команды, включая down в post
        COMPOSE_FILE = 'docker-compose.yml:docker-compose.jenkins-build.yml'
    }

    stages {
        stage('Prepare') {
            steps {
                script {
                    if (!['chrome', 'firefox', 'edge'].contains(env.SELECTED_BROWSER)) {
                        failBuild("неизвестный браузер '${env.SELECTED_BROWSER}', допустимо: chrome, firefox, edge")
                    }
                    // Браузер и фильтр — в описании сборки: видно в списке сборок, не открывая лог
                    currentBuild.description = "${env.SELECTED_BROWSER} · ${params.TEST_MARKER?.trim() ?: 'все тесты'}"
                }
                // Workspace Jenkins переживает сборку: без очистки в отчёт попали бы результаты
                // прошлых сборок (урок Phonebook)
                sh 'rm -rf allure-results && mkdir -p allure-results'
                sh '''
                    echo "================ Параметры сборки ================"
                    echo "Браузер Selenium (BROWSER):  $SELECTED_BROWSER"
                    echo "Узлы Grid (COMPOSE_PROFILES): $COMPOSE_PROFILES"
                    echo "Маркер (TEST_MARKER):        ${TEST_MARKER:-<пусто — все тесты>}"
                    echo "Compose-проект сборки:       $COMPOSE_PROJECT_NAME"
                    echo "Образ с тестами (кэш job):   $QA_IMAGE"
                    echo "=================================================="
                    docker compose version
                '''
            }
        }

        // Образы готовятся ДО тестов и отдельно от них (как в Phonebook, PR #51). Раньше их
        // скачивал и собирал сам `docker compose up --build`: обрыв сети при скачивании давал
        // код 1 — тот же, что у упавших тестов. Здесь сбой — сразу FAILURE с причиной, а стадии
        // тестов не начинаются: без образов любая из частей упала бы по той же причине
        stage('Prepare images') {
            steps {
                script {
                    // Только образы, которые скачиваются: хаб и узел выбранного браузера (имя
                    // сервиса узла совпадает с браузером). Части API и Playwright они не нужны,
                    // но без них не пройдёт вторая часть, а сборка без неё неполная.
                    // --policy missing: качать только отсутствующие, как делал up; закреплённый
                    // тег уже скачанного образа не меняется, лишний поход в реестр — лишний шанс сбоя
                    for (String service : ['selenium-hub', env.SELECTED_BROWSER]) {
                        if (!retryWithPause("Скачивание образа сервиса ${service}",
                                "docker compose pull --policy missing ${service}")) {
                            failBuild("не скачан образ сервиса ${service} после ${IMAGE_ATTEMPTS} попыток " +
                                    '(сеть или реестр Docker недоступны) — тесты не запускались')
                        }
                    }
                    // Образ с тестами (QA_IMAGE) собирается из кэша слоёв job
                    if (!retryWithPause('Сборка образа тестов', 'docker compose build qa-framework')) {
                        failBuild("не собран образ тестов (qa-framework) после ${IMAGE_ATTEMPTS} попыток " +
                                '(сеть, базовый образ или зависимости — смотри лог стадии Prepare images) — тесты не запускались')
                    }
                }
            }
        }

        stage('API and Playwright') {
            steps {
                // catchError: сбой этой части красит стадию и сборку, но Selenium-часть всё равно
                // идёт — как независимые job'ы GitHub Actions
                catchError(buildResult: 'FAILURE', stageResult: 'FAILURE') {
                    script {
                        // up qa-framework --no-deps: стартует только контейнер с тестами, без хаба
                        // и узлов. Не run --rm, как в GitHub Actions: контейнер должен остаться,
                        // чтобы забрать из него результаты
                        int code = runPart('not selenium', '--no-deps --exit-code-from qa-framework qa-framework', 'allure-results/not-selenium')
                        judgePart('API and Playwright', 'not selenium', code, 'allure-results/not-selenium')
                    }
                }
            }
        }

        stage('Selenium (Grid)') {
            steps {
                catchError(buildResult: 'FAILURE', stageResult: 'FAILURE') {
                    script {
                        // up без списка сервисов: хаб, узлы профиля COMPOSE_PROFILES и тесты.
                        // --exit-code-from останавливает стенд после тестов и возвращает код pytest.
                        // Хаб или узлы не стартовали — тесты не идут, результатов нет: FAILURE в judgePart
                        int code = runPart('selenium', '--exit-code-from qa-framework', 'allure-results/selenium')
                        judgePart("Selenium (${env.SELECTED_BROWSER})", 'selenium', code, 'allure-results/selenium')
                    }
                }
            }
        }
    }

    post {
        always {
            // Сначала уборка, потом отчёт: результаты уже в workspace, а сбой генерации отчёта
            // не должен оставить контейнеры висеть. Образ QA_IMAGE остаётся — это кэш для
            // следующей сборки (--rmi не нужен) и он же запускает проверку на секреты ниже
            removeComposeProject()
            // Старые версии образа этого job. Пересборка переносит имя QA_IMAGE на новый образ,
            // прежний остаётся без имени (dangling), но с меткой ilcarro.jenkins.image — по ней
            // и удаляем. Сам QA_IMAGE (у него есть имя) и чужие образы фильтр не выбирает.
            // Образ, который ещё держит контейнер, docker image rm без -f не удалит — это не ошибка
            sh '''
                case "$QA_IMAGE" in
                    ilcarro-jenkins-*)
                        old="$(docker image ls -q --filter dangling=true --filter "label=ilcarro.jenkins.image=$QA_IMAGE")"
                        if [ -n "$old" ]; then
                            echo "Удаляем старые версии образа $QA_IMAGE: $old"
                            docker image rm $old || echo "ВНИМАНИЕ: часть старых версий $QA_IMAGE удалить не удалось"
                        fi
                        docker image ls --filter "label=ilcarro.jenkins.image=$QA_IMAGE" ;;
                    *) echo "ВНИМАНИЕ: неожиданное имя образа '$QA_IMAGE' — уборка старых версий пропущена" ;;
                esac
            '''

            script {
                // Сбой отчёта не должен оборвать post: без try уборка workspace ниже
                // не выполнилась бы (как в Phonebook)
                try {
                    collectAllureResults(['allure-results/not-selenium', 'allure-results/selenium'], 'allure-results/report')
                    int results = countResults('allure-results/report')
                    if (results == 0) {
                        // Пустой отчёт («0 тестов») выглядит как прогон без тестов и становится
                        // точкой-провалом в истории трендов. Почему тестов нет — в причине FAILURE
                        // (или маркер не отобрал тестов ни в одной части)
                        echo 'Файлов результатов нет — отчёт Allure не публикуется'
                    } else if (reportHasNoSecrets('allure-results/report')) {
                        // Как в Phonebook: плагин Allure генерирует отчёт и сам хранит историю сборок (график трендов)
                        allure([
                            includeProperties: false,
                            jdk: '',
                            properties: [],
                            reportBuildPolicy: 'ALWAYS',
                            results: [[path: 'allure-results/report']]
                        ])
                    } else {
                        // Секреты в результатах — отчёт не публикуется, сборка FAILURE (как в GitHub Actions)
                        failResult('секреты в результатах тестов или проверка на секреты не выполнена — ' +
                                'отчёт Allure не опубликован, смотри лог')
                    }
                } catch (org.jenkinsci.plugins.workflow.steps.FlowInterruptedException e) {
                    // Сборку остановили (вручную или timeout) во время отчёта: это не сбой отчёта.
                    // Статус ABORTED ставим сами — исключение дальше не идёт, чтобы уборка выполнилась
                    echo 'Сборку остановили во время формирования отчёта Allure'
                    currentBuild.result = 'ABORTED'
                } catch (Exception e) {
                    echo "Отчёт Allure сформировать не удалось: ${e}"
                    failResult('не удалось сформировать отчёт Allure — смотри лог')
                }

                if (currentBuild.currentResult == 'FAILURE') {
                    // Причину ставит failBuild / failResult. Её нет, если сборку уронило что-то
                    // другое (исключение в шаге, ошибка Jenkins) — тогда честно говорим, где искать
                    String reason = env.FAIL_REASON ?: 'не определена — смотри лог сборки'
                    echo "Причина FAILURE: ${reason}"
                    currentBuild.description = "${currentBuild.description ?: ''} · FAILURE: ${reason}"
                }
            }
            // Результаты (с видео) и сгенерированный отчёт в workspace больше не нужны: плагин
            // Allure уже скопировал отчёт в каталог сборки, а следующая сборка всё равно начнёт
            // с чистой папки. Без этого workspace хранил бы их до следующей сборки
            sh 'rm -rf allure-results allure-report'
        }
    }
}

// ==========================================
// ВСПОМОГАТЕЛЬНЫЕ ФУНКЦИИ
// ==========================================

/**
 * Выражение -m для части. Маркер пользователя добавляется через and и берётся в скобки:
 * без них "smoke or api and selenium" читается как "smoke or (api and selenium)" (как в GitHub Actions).
 */
String selectionFor(String expression) {
    String marker = params.TEST_MARKER?.trim()
    return marker ? "(${marker}) and ${expression}".toString() : expression
}

/**
 * Удаляет контейнеры, сеть и тома compose-проекта ЭТОЙ сборки. Никаких prune: они глобальны.
 * Проверка имени — страховка: пустое имя означало бы проект ilcarro-tests
 * из docker-compose.yml, то есть локальный стенд. Сбой уборки сборку не роняет.
 */
void removeComposeProject() {
    sh '''
        case "$COMPOSE_PROJECT_NAME" in
            ilcarro-jenkins-*) docker compose down -v --remove-orphans \
                || echo "ВНИМАНИЕ: уборка проекта $COMPOSE_PROJECT_NAME не удалась — проверь docker ps -a" ;;
            *) echo "ВНИМАНИЕ: неожиданное имя compose-проекта '$COMPOSE_PROJECT_NAME' — уборка пропущена" ;;
        esac
    '''
}

/**
 * Запускает одну часть тестов в docker compose и забирает её результаты Allure в resultsDir.
 * Возвращает код выхода docker compose (с --exit-code-from — код pytest).
 *
 * Каждая часть начинается с чистого листа. Части идут в одном compose-проекте, и раньше
 * остановленный контейнер qa-framework первой части доживал до второй: если вторая не создавала
 * свой контейнер (например, не нашлось образа узла), docker cp забирал из старого результаты
 * первой части, и judgePart винил отбор («Отбор не дошёл до контейнера») вместо настоящей причины.
 * Теперь перед запуском проект удаляется (down: результаты прошлой части уже в workspace),
 * а папка результатов части создаётся заново. Не создался контейнер — забирать нечего,
 * результатов 0, и это FAILURE «тесты не запускались».
 */
int runPart(String expression, String upArgs, String resultsDir) {
    String addopts = "-m \"${selectionFor(expression)}\""
    int code = 0
    removeComposeProject()
    // Уборка не роняет сборку, поэтому её итог проверяем: уцелевший контейнер вернул бы дефект
    if (sh(script: 'docker compose ps -a -q qa-framework', returnStdout: true).trim()) {
        failBuild("контейнер qa-framework прошлой части не удалён — часть '${expression}' не запускалась, " +
                'чтобы не забрать чужие результаты')
    }
    sh "rm -rf '${resultsDir}' && mkdir -p '${resultsDir}'"
    // Значения — только через переменные окружения, не вклейкой в текст команды.
    // BROWSER задаётся явно: compose передаёт его в контейнер, а без него тесты молча шли бы
    // в chrome (урок Phonebook). TEST_MARKER обнуляется: Jenkins экспортирует параметры
    // в окружение, compose передал бы его в контейнер, и команда qa-framework поставила бы
    // его -m после PYTEST_ADDOPTS — отбор части был бы потерян
    withEnv(["BROWSER=${env.SELECTED_BROWSER}", "PYTEST_ADDOPTS=${addopts}", 'TEST_MARKER=']) {
        sh 'echo "Отбор: $PYTEST_ADDOPTS | браузер: $BROWSER | узлы Grid: $COMPOSE_PROFILES"'
        // --no-build, --pull never: образы уже подготовлены стадией Prepare images. Сбой сети здесь
        // не выдаст себя за упавшие тесты: нет образа — up падает сразу, без результатов, и это
        // FAILURE. --force-recreate: контейнеры только новые — страховка к down выше
        code = sh(script: "docker compose up --no-build --pull never --force-recreate ${upArgs}", returnStatus: true)
    }
    // Результаты забираем ВСЕГДА — отчёт нужнее всего при упавших тестах. Контейнер
    // остановлен, но не удалён: docker cp работает и с остановленным. Неудача здесь
    // сборку не роняет — её покажет подсчёт результатов в judgePart
    sh """
        id="\$(docker compose ps -a -q qa-framework)"
        if [ -n "\$id" ]; then
            docker cp "\$id":/app/allure-results/. '${resultsDir}/' || echo "Результаты из контейнера забрать не удалось"
        else
            echo "Контейнер qa-framework не найден — результатов нет"
        fi
    """
    echo "Код выхода части '${expression}': ${code}"
    return code
}

/**
 * Переводит код выхода и число результатов ЭТОЙ части в статус стадии и сборки — как в Phonebook.
 * Код 1 бывает и у pytest (упавшие тесты), и у docker compose (не поднялся Grid, нет образа):
 * различить их можно только по результатам — без них тестов не было, это сбой инфраструктуры.
 * Поэтому UNSTABLE — только код 1 с результатами; всё остальное, кроме кода 0 с результатами
 * и допустимого пустого отбора, — FAILURE с причиной. Правило GitHub Actions: пустой отбор (5) —
 * ошибка, кроме явно заданного маркера. Параметры сверяются только там, где pytest точно
 * запускался (0 или 1 с результатами, 5) — иначе environment.properties взяться неоткуда.
 */
void judgePart(String title, String expression, int code, String resultsDir) {
    int results = countResults(resultsDir)
    echo "${title}: код выхода ${code}, файлов результатов ${results}"

    if (code == 5) {
        checkParamsReachedContainer(resultsDir, selectionFor(expression))
        if (params.TEST_MARKER?.trim()) {
            echo "${title}: маркер не отобрал тестов для этой части — пропуск (так бывает, например, с маркером api)"
        } else {
            failBuild("${title}: не отобрано ни одного теста (код 5) — проверь выражение отбора")
        }
    } else if (results == 0) {
        // В том числе код 0 без результатов: тесты «прошли», но подтвердить это нечем
        failBuild("${title}: тесты не запускались или их результаты не забраны (код выхода ${code}, " +
                'файлов результатов 0) — смотри лог стадии')
    } else if (code == 0 || code == 1) {
        checkParamsReachedContainer(resultsDir, selectionFor(expression))
        if (code == 0) {
            echo "${title}: все тесты прошли"
        } else {
            unstable("${title}: есть упавшие тесты — смотри Allure Report")
        }
    } else {
        // 2 — прервано, 3 — внутренняя ошибка pytest, 4 — ошибка аргументов, 137 — контейнер убит…
        failBuild("${title}: сбой запуска тестов (код выхода ${code}, файлов результатов ${results}) — смотри лог стадии")
    }
}

/**
 * Защита от урока Phonebook «параметр браузера молча игнорировался». environment.properties
 * пишет pytest_sessionfinish в conftest.py внутри контейнера: SeleniumBrowser — --browser_name,
 * MarkerFilter — выражение -m, с которыми pytest реально запустился. Расхождение — FAILURE.
 */
void checkParamsReachedContainer(String resultsDir, String expectedSelection) {
    String path = "${resultsDir}/environment.properties"
    if (!fileExists(path)) {
        failBuild("В ${resultsDir} нет environment.properties — не видно, в каком браузере и с каким отбором шли тесты")
    }
    String browser = propertyFromFile(path, 'SeleniumBrowser')
    if (browser != env.SELECTED_BROWSER) {
        failBuild("Параметр BROWSER=${env.SELECTED_BROWSER} не дошёл до контейнера: pytest запущен с --browser_name='${browser}'")
    }
    String selection = propertyFromFile(path, 'MarkerFilter')
    if (selection != expectedSelection) {
        failBuild("Отбор не дошёл до контейнера: ожидался -m '${expectedSelection}', pytest запущен с '${selection}'")
    }
    echo "Параметры в контейнере подтверждены: SeleniumBrowser=${browser}, MarkerFilter=${selection}"
}

String propertyFromFile(String path, String key) {
    return sh(script: "sed -n 's/^${key}=//p' '${path}' | tr -d '\\r'", returnStdout: true).trim()
}

/**
 * Собирает результаты частей в одну папку для плагина Allure. Файлы результатов уникальны
 * (UUID в имени), а environment.properties у каждой части свой — их значения склеиваются
 * через «; », как в scripts/merge_allure_results.py, и дополняются данными сборки Jenkins.
 */
void collectAllureResults(List<String> parts, String target) {
    sh "rm -rf '${target}' && mkdir -p '${target}'"
    List<String> texts = []
    for (String dir : parts) {
        if (!fileExists(dir)) {
            continue
        }
        sh "cp -R '${dir}/.' '${target}/'"
        if (fileExists("${dir}/environment.properties")) {
            texts.add(readFile(file: "${dir}/environment.properties", encoding: 'UTF-8'))
        }
    }
    // JenkinsBrowser — то, что выбрали в Jenkins; SeleniumBrowser (из контейнера) — то, с чем
    // реально запустился pytest. В отчёте они стоят рядом
    Map<String, String> extra = [
        'CI'            : 'Jenkins',
        'JenkinsBuild'  : "${env.JOB_NAME} #${env.BUILD_NUMBER}".toString(),
        'JenkinsBrowser': env.SELECTED_BROWSER,
        'JenkinsMarker' : (params.TEST_MARKER?.trim() ?: '(все тесты)'),
    ]
    writeFile(file: "${target}/environment.properties", text: mergeProperties(texts, extra), encoding: 'UTF-8')
}

/**
 * Проверка результатов на секреты (scripts/scan_report_secrets.py) перед публикацией отчёта.
 * Python в образ Jenkins не ставится (Dockerfile.jenkins в Phonebook), поэтому сканер запускается в образе с тестами этой сборки
 * (QA_IMAGE: в нём тот же код, что и в сборке). Bind-монтирование не годится — пути workspace
 * внутри контейнера Jenkins и на хосте разные, — поэтому результаты копируются через docker cp,
 * как и забираются из контейнера тестов. true — только если сканер отработал и секретов не нашёл.
 * Вызывается только при наличии результатов: на пустой папке «нечего проверять» не означает
 * «секретов нет», а публиковать пустой отчёт и так не нужно (см. post).
 */
boolean reportHasNoSecrets(String resultsDir) {
    int code = sh(returnStatus: true, script: """
        id="\$(docker create "\$QA_IMAGE" python scripts/scan_report_secrets.py /tmp/scan)" || exit 3
        # Код сканера — через if: Jenkins запускает sh с -e, и голый «docker start» с кодом 1
        # оборвал бы скрипт до docker rm, оставив контейнер
        if docker cp '${resultsDir}/.' "\$id":/tmp/scan; then
            if docker start -a "\$id"; then code=0; else code=\$?; fi
        else
            code=3
        fi
        docker rm "\$id" > /dev/null || true
        exit \$code
    """)
    if (code == 0) {
        return true
    }
    echo(code == 1
        ? 'ВНИМАНИЕ: в результатах найдены секреты (список выше) — отчёт Allure не публикуется'
        : "ВНИМАНИЕ: проверка на секреты не выполнена (код ${code}) — отчёт Allure не публикуется")
    return false
}

// Попыток скачать или собрать образ и пауза между ними
@groovy.transform.Field int IMAGE_ATTEMPTS = 3
@groovy.transform.Field int IMAGE_RETRY_PAUSE_SECONDS = 30

/**
 * Выполняет команду до IMAGE_ATTEMPTS раз; true — если хоть одна попытка удалась.
 * Пауза между попытками нужна потому, что обрыв сети или отказ реестра (в том числе лимит
 * запросов Docker Hub) не проходят за доли секунды: мгновенный повтор почти наверняка
 * упрётся в тот же сбой и потратит все попытки впустую. Наблюдаемого состояния «сеть
 * вернулась» у Jenkins нет — поэтому фиксированная пауза, а не ожидание.
 */
boolean retryWithPause(String what, String command) {
    for (int attempt = 1; attempt <= IMAGE_ATTEMPTS; attempt++) {
        if (sh(script: command, returnStatus: true) == 0) {
            return true
        }
        if (attempt < IMAGE_ATTEMPTS) {
            echo "${what}: попытка ${attempt} из ${IMAGE_ATTEMPTS} не удалась, повтор через ${IMAGE_RETRY_PAUSE_SECONDS} с"
            sleep(time: IMAGE_RETRY_PAUSE_SECONDS, unit: 'SECONDS')
        }
    }
    echo "${what}: все ${IMAGE_ATTEMPTS} попытки не удались"
    return false
}

/**
 * Ставит сборке FAILURE и запоминает причину, не прерывая выполнение (для post).
 * Первая причина важнее: если сборка уже упала по своей причине, её не перетираем.
 * env.FAIL_REASON переживает error() и доступен в post — там причина идёт в лог и в описание сборки.
 */
void failResult(String reason) {
    if (!env.FAIL_REASON) {
        env.FAIL_REASON = reason
    }
    currentBuild.result = 'FAILURE'
}

/** Ставит FAILURE с причиной и прерывает стадию: error() (внутри catchError — только эту часть). */
void failBuild(String reason) {
    failResult(reason)
    error(reason)
}

/** Сколько тестов оставили результат: по одному *-result.json на тест (вложения и контейнеры — другие файлы). */
int countResults(String dir) {
    return Integer.parseInt(sh(
            script: "find '${dir}' -maxdepth 1 -name '*-result.json' 2>/dev/null | wc -l",
            returnStdout: true).trim())
}

// @NonCPS: чистая обработка строк без шагов Jenkins; LinkedHashMap и его итераторы
// не сериализуются и не переживут точку сохранения CPS
@NonCPS
String mergeProperties(List<String> texts, Map<String, String> extra) {
    Map<String, List<String>> merged = [:]   // литерал Groovy — LinkedHashMap: порядок ключей сохраняется
    for (String text : texts) {
        for (String line : text.split('\n')) {
            int eq = line.indexOf('=')
            if (eq <= 0 || line.trim().startsWith('#')) {
                continue
            }
            String key = line.substring(0, eq).trim()
            String value = line.substring(eq + 1).trim()
            if (!merged.containsKey(key)) {
                merged.put(key, [])
            }
            if (!merged.get(key).contains(value)) {
                merged.get(key).add(value)
            }
        }
    }
    for (Map.Entry<String, String> entry : extra.entrySet()) {
        merged.put(entry.key, [entry.value])
    }
    StringBuilder out = new StringBuilder()
    for (Map.Entry<String, List<String>> entry : merged.entrySet()) {
        out.append(entry.key).append('=').append(entry.value.join('; ')).append('\n')
    }
    return out.toString()
}
