# Minecraft на Kubernetes

**Два независимых мира. Один адрес подключения. Игровые данные на постоянных томах. Метрики в Grafana.**

Практический проект по эксплуатации приложения с состоянием в Kubernetes: Minecraft Java Edition **26.3** развёрнут собственным Helm Chart на одноузловом K3s. Игрок входит через Velocity и переключается между Survival и Creative командой `/server`, а администратор управляет конфигурацией через values и наблюдает оба мира на одном dashboard.

**Стек:** K3s · Helm · Paper · Velocity · Prometheus Operator · TickScope · Grafana.

[Архитектура](#архитектура) · [Запуск](#запуск) · [Мониторинг](#мониторинг) · [Проверки](#что-проверено) · [Обновление](#обновление-и-сохранность-данных) · [Ограничения](#границы-решения)

![Grafana: семь показателей двух миров и переход игрока между серверами](docs/images/dashboard.png)

*Реальный снимок испытаний: RAM, CPU, перезапуски, readiness, TPS, MSPT и игроки. Это сохранённый результат проверки, а не live-панель.*

## Что даёт проект

| Задача | Реализация | Практический результат |
|---|---|---|
| Два игровых режима | Отдельный Paper StatefulSet для каждого мира | Независимые процессы, настройки и данные Survival / Creative |
| Один вход | Minecraft-прокси Velocity | Переход между серверами без выхода в меню клиента |
| Сохранение прогресса | Два независимых PVC, смонтированных в `/data` | Замена игрового Pod не создаёт новый пустой мир |
| Восстановление компонентов | StatefulSet / Deployment и probes | Удалённый Pod создаётся контроллером заново |
| Управляемая конфигурация | Собственный Chart, values, ConfigMap, existing Secret | Образы, ресурсы, JVM и хранилища описаны в файлах |
| Наблюдаемость | TickScope, cAdvisor, kube-state-metrics, Prometheus | Игровые и инфраструктурные показатели в одной Grafana |
| Обнаружение новых Pod | ServiceMonitor и EndpointSlice | Метрики возвращаются после смены IP без ручной правки targets |
| Ограничение доступа | NetworkPolicy и непубликуемые Paper Services | Игровой порт доступен от Velocity, метрики — от выбранного Prometheus |
| Воспроизводимый dashboard | JSON → ConfigMap → Grafana sidecar | Описание панелей не зависит от ручной настройки Grafana PVC |

Проект показывает весь цикл: развернуть приложение, подключить постоянное хранилище, ограничить доступ, собрать метрики и проверить восстановление с сохранением данных. Это учебный стенд; границы отказоустойчивости и профиль аутентификации описаны [ниже](#границы-решения).

## Архитектура

```mermaid
flowchart TD
    Client["Minecraft Java 26.3"]

    subgraph K3s["K3s · один узел"]
        subgraph Game["namespace: minecraft"]
            Entry["Velocity Service · LoadBalancer<br/>TCP 30565 → 25565"] --> Velocity["Velocity Deployment · 1 Pod"]
            Velocity --> SurvivalService["Survival Service · headless"]
            Velocity --> CreativeService["Creative Service · headless"]
            SurvivalService --> Survival["Paper Survival<br/>StatefulSet · 1 Pod"]
            CreativeService --> Creative["Paper Creative<br/>StatefulSet · 1 Pod"]
            Survival --> SurvivalPVC[("PVC · 10Gi")]
            Creative --> CreativePVC[("PVC · 10Gi")]
            Monitor["ServiceMonitor mc-paper-metrics"] -. "выбирает" .-> SurvivalService
            Monitor -. "выбирает" .-> CreativeService
        end

        subgraph Monitoring["namespace: monitoring"]
            Operator["Prometheus Operator"] -. "читает" .-> Monitor
            Operator -. "настраивает discovery" .-> Prometheus["Prometheus · PVC 5Gi"]
            Grafana["Grafana · PVC 1Gi"] -->|PromQL| Prometheus
        end

        Prometheus -. "HTTP :9101/metrics · TickScope" .-> Survival
        Prometheus -. "HTTP :9101/metrics · TickScope" .-> Creative
        Prometheus -. "CPU / RAM / состояние Pod" .-> KubeMetrics["kubelet / cAdvisor<br/>kube-state-metrics"]
    end
    Client --> Entry
```

**Игровой трафик** проходит через Velocity на порт Paper `25565`. **Метрики** Prometheus забирает непосредственно с игровых Pod на `9101`; через Velocity они не идут. ServiceMonitor описывает обнаружение, но сам HTTP-запросы не пересылает.

Для миров используются headless Service: их DNS-имена приводят к актуальным адресам Pod. В конфиге Velocity нет статических Pod IP. У каждого StatefulSet собственный PVC: одинаковое имя шаблона `data` превращается в разные `data-mc-survival-0` и `data-mc-creative-0`.

### Почему Velocity

Для переключения `/server survival` ↔ `/server creative` нужен прокси, понимающий Minecraft-протокол. Velocity сохраняет соединение клиента с прокси, меняя подключённый backend. Обычный TCP-прокси, например Nginx `stream`, может пересылать байты, но сам не выполняет такой игровой переход.

Modern forwarding передаёт сведения об игроке от Velocity к Paper с общим секретом. Настройки forwarding и NetworkPolicy дополняют друг друга.

## Survival и Creative

| Survival | Creative |
|---|---|
| ![Survival: контрольная постройка с табличкой и верстаком](docs/images/survival.png) | ![Creative: маяк на алмазных блоках](docs/images/creative.png) |
| Отдельный мир, режим survival, собственный PVC | Отдельный мир, режим creative, собственный PVC |

В клиенте используются команды:

```text
/server survival
/server creative
```

## Структура репозитория

```text
.
├── charts/minecraft/
│   ├── Chart.yaml                  # собственный Chart 0.4.0
│   ├── values.yaml                 # параметры игры и интеграций
│   ├── templates/
│   │   ├── *-statefulset.yaml      # два Paper-сервера и PVC templates
│   │   ├── *-headless.yaml         # Service миров: 25565 и metrics
│   │   ├── velocity-*.yaml         # прокси, конфигурация и внешний Service
│   │   ├── paper-forwarding-configmap.yaml
│   │   ├── paper-networkpolicy.yaml
│   │   ├── tickscope-configmap.yaml
│   │   ├── servicemonitor.yaml
│   │   └── grafana-dashboard.yaml
│   └── files/
│       ├── velocity.toml
│       └── minecraft-dashboard.json
├── monitoring/values.yaml          # параметры kube-prometheus-stack
├── infra/k3s-config.yaml           # K3s: отключён Traefik
└── docs/
    ├── images/                     # скриншоты испытаний
    ├── progress.md
    └── version.yaml                # исходная запись версий окружения
```

Игровой Chart и стек мониторинга устанавливаются **двумя Helm releases**: `mc` и `monitoring`. Зависимости `kube-prometheus-stack` не встроены в собственный Chart.

## Проверенное окружение

| Компонент | Версия / конфигурация |
|---|---|
| VM | Debian 13, 4 vCPU, около 7,8 GiB RAM, диск 80 GB, swap отключён |
| K3s | `v1.37.3+k3s1`, встроенный containerd, один server node |
| Helm | `v4.3.3` |
| Minecraft / Paper | `26.3` / build `273`, Java 25 |
| Velocity | `4.3.1`, build `45` |
| TickScope | `2.1.0` |
| kube-prometheus-stack | Chart `94.6.0`, Operator `v0.95.2` |
| Grafana / Prometheus | `13.4.0` / `3.16.0` в проверенном развёртывании |

Контейнерные образы Paper и Velocity закреплены по digest, конфиги Paper — по Git commit. Конкретные значения находятся в [values.yaml](charts/minecraft/values.yaml). Версия игрового JAR задаётся отдельно от digest контейнерного образа.

### Бюджет ресурсов

| Компонент | CPU request → limit | RAM request → limit | Данные |
|---|---|---|---|
| Survival | `500m → 1500m` | `1536Mi → 2048Mi` | PVC `10Gi`, heap `512M–1400M` |
| Creative | `500m → 1500m` | `1536Mi → 2048Mi` | PVC `10Gi`, heap `512M–1400M` |
| Velocity | `100m → 500m` | `256Mi → 512Mi` | `emptyDir`, heap `256m` |
| Prometheus | `200m → 750m` | `512Mi → 1Gi` | PVC `5Gi`, retention `2d` |
| Grafana, основной контейнер | `100m → 300m` | `128Mi → 384Mi` | PVC `1Gi` |

Дополнительно работают Operator, reloader, kube-state-metrics, node exporter, sidecar Grafana и системные компоненты K3s. В контрольном снимке после установки мониторинга узел использовал около `5513Mi` RAM (`69%`), а `free -h` показывал `2,7 GiB available`. Это измерение небольшой нагрузки, а не тест максимального числа игроков.

## Запуск

Команды ниже выполняются **на машине с доступом kubectl к целевому кластеру**, из корня репозитория. Подключение игрового клиента и SSH-туннель выполняются отдельно на компьютере пользователя.

### 1. Подготовить кластер

Нужны работающий K3s, Helm, права на создание namespaces/Secret и установку CRD, StorageClass `local-path`, metrics-server и поддержка NetworkPolicy. Для профиля K3s сохранён [infra/k3s-config.yaml](infra/k3s-config.yaml); установка самого кластера выполняется отдельно по [документации K3s](https://docs.k3s.io/quick-start).

```bash
git clone https://github.com/axlet-prog/minecraft-k8s.git
cd minecraft-k8s

kubectl get nodes -o wide
kubectl get storageclass
kubectl top nodes
helm version
```

Узел должен быть `Ready`, а `local-path` — доступен. Для загрузки серверных JAR, плагина и конфигов контейнерам нужен исходящий доступ к соответствующим репозиториям. На K3s внешний Service обслуживает ServiceLB; порт `30565/TCP` должен быть свободен и доступен из нужной сети. В другом Kubernetes потребуется свой механизм LoadBalancer.

В `values.yaml` уже задано `minecraft.eula: true`: запуск предполагает принятие [Minecraft EULA](https://www.minecraft.net/en-us/eula). По умолчанию выбран учебный offline-профиль (`velocity.onlineMode: false`).

### 2. Создать namespaces и секреты

Эти Secret создаются **при первоначальной установке**. При обновлениях используются существующие значения; forwarding secret заново не генерируется.

```bash
kubectl create namespace minecraft --dry-run=client -o yaml | kubectl apply -f -
kubectl create namespace monitoring --dry-run=client -o yaml | kubectl apply -f -
```

**Общий forwarding secret** для Velocity и обоих Paper. Команда не выводит значение и удаляет временный файл:

```bash
(
  set -euo pipefail
  umask 077
  mc_secret_file=$(mktemp)
  trap 'rm -f -- "$mc_secret_file"' EXIT

  head -c 32 /dev/urandom | base64 | tr -d '\n' > "$mc_secret_file"
  kubectl -n minecraft create secret generic mc-forwarding \
    --from-file=forwarding.secret="$mc_secret_file"
)
```

**Учётные данные Grafana**: пароль вводится скрыто, без записи в команду или values. Этот блок предназначен для интерактивного Bash:

```bash
(
  set -euo pipefail
  umask 077
  mc_grafana_secret_dir=$(mktemp -d)
  trap 'rm -rf -- "$mc_grafana_secret_dir"' EXIT

  printf '%s' 'admin' > "$mc_grafana_secret_dir/admin-user"
  read -r -s -p 'Пароль Grafana: ' mc_grafana_password
  printf '\n'
  test -n "$mc_grafana_password"
  printf '%s' "$mc_grafana_password" > "$mc_grafana_secret_dir/admin-password"
  unset mc_grafana_password

  kubectl -n monitoring create secret generic monitoring-grafana-admin \
    --from-file=admin-user="$mc_grafana_secret_dir/admin-user" \
    --from-file=admin-password="$mc_grafana_secret_dir/admin-password"
)
```

### 3. Установить мониторинг и CRD

Сначала устанавливается стек мониторинга, потому что игровой Chart по умолчанию создаёт ServiceMonitor, для которого нужна CRD.

```bash
helm repo add prometheus-community https://prometheus-community.github.io/helm-charts
helm repo update

helm upgrade --install monitoring prometheus-community/kube-prometheus-stack \
  --version 94.6.0 \
  -n monitoring \
  -f monitoring/values.yaml \
  --wait --timeout 10m

kubectl wait --for=condition=Established \
  crd/servicemonitors.monitoring.coreos.com --timeout=90s
kubectl -n monitoring get pods,pvc
```

В Grafana используется existing Secret, Service имеет тип `ClusterIP`, Alertmanager выключен. Настройки ресурсов, хранилищ и retention находятся в [monitoring/values.yaml](monitoring/values.yaml).

### 4. Проверить и установить игровой Chart

```bash
helm lint ./charts/minecraft
helm template mc ./charts/minecraft -n minecraft > /tmp/mc-rendered.yaml
kubectl apply --dry-run=server --validate=strict \
  -n minecraft -f /tmp/mc-rendered.yaml

helm upgrade --install mc ./charts/minecraft \
  -n minecraft --wait --timeout 10m

kubectl -n minecraft get pods,sts,deploy,svc,pvc,servicemonitor
```

Ожидаются три готовых Pod, два игровых PVC `Bound`, внешний Service Velocity и ServiceMonitor `mc-paper-metrics`. Первый старт включает загрузку JAR и генерацию миров; startup probes оставляют время на запуск.

В командах используются имена releases `mc` / `monitoring` и namespaces `minecraft` / `monitoring`. При их замене нужно согласовать labels и значения `monitoring.release`, `monitoring.namespace`, `monitoring.prometheusInstance`; запросы dashboard также содержат namespace `minecraft` и имена `mc-*-0`.

## Подключение

### Игра

В сети, имеющей маршрут до VM, укажи **`<IP-узла>:30565`** в Minecraft Java Edition 26.3. Реальный адрес Service можно посмотреть командой:

```bash
kubectl -n minecraft get svc mc-velocity-service
```

На исходном учебном стенде отдельно подтверждён внешний маршрут:

```text
sergeyhook.ru:30567 → VM 192.168.1.137:30565 → Velocity:25565
```

Перенаправление на внешней сети не создаётся этим Chart. Это пример проверенного стенда, а не адрес, который автоматически появится при клонировании проекта. Порты Paper `25565`, metrics `9101` и RCON наружу не публикуются.

### Grafana

На **VM**, в отдельном терминале:

```bash
kubectl -n monitoring port-forward service/monitoring-grafana \
  3000:80 --address 127.0.0.1
```

Если kubectl запущен на локальном компьютере, открой `http://127.0.0.1:3000` сразу. Если port-forward работает на удалённой VM, создай туннель **на компьютере**; значения SSH-хоста и порта замени своими:

```bash
ssh -p 47 -N -o ExitOnForwardFailure=yes \
  -L 127.0.0.1:3000:127.0.0.1:3000 student@sergeyhook.ru
```

После этого открой `http://127.0.0.1:3000`, войди как `admin` с заданным паролем и выбери **Minecraft Worlds — Git**. Оба процесса должны оставаться запущенными. При пересоздании выбранного Grafana Pod port-forward потребуется запустить повторно.

## Мониторинг

### От игрового процесса до графика

**TickScope внутри Paper → HTTP `/metrics` → Prometheus → PromQL → Grafana.**

TickScope установлен в каждом игровом сервере, получает показатели Paper и отдаёт их на `0.0.0.0:9101/metrics`. Prometheus собирает их каждые `30s`. CPU/RAM контейнеров поступают от kubelet/cAdvisor, readiness и перезапуски — от kube-state-metrics.

| Панель | Метрика / выражение | Единицы |
|---|---|---|
| Paper RAM | `container_memory_working_set_bytes` | Bytes, форматирование в Grafana |
| Paper CPU (m) | `rate(container_cpu_usage_seconds_total[5m]) * 1000` | millicores |
| Paper container restarts | `kube_pod_container_status_restarts_total` | число рестартов текущего Pod |
| Paper readiness | `kube_pod_status_ready{condition="true"}` | `0/1`, Not ready / Ready |
| Paper TPS | `mc_tps{window="1m"}` | ticks/s |
| Paper MSPT | `mc_tick_duration_seconds{statistic="avg"} * 1000` | ms/tick |
| Players online | `mc_players_online` | игроки |

В таблице показана суть выражений. Полные селекторы и единицы находятся в [JSON dashboard](charts/minecraft/files/minecraft-dashboard.json). Readiness характеризует готовность Pod; отдельно успех scrape проверяется запросом:

```promql
up{namespace="minecraft",endpoint="metrics"}
```

Ожидаются две серии со значением `1`. Отсутствие series и `up=0` — разные ситуации; нулём нельзя автоматически подменять отсутствие TPS или памяти. При удалении Pod счётчик рестартов нового контейнера может снова быть `0`.

### Как обнаруживаются игровые серверы

Prometheus выбирает ServiceMonitor по `release: monitoring`. Наш [ServiceMonitor](charts/minecraft/templates/servicemonitor.yaml) выбирает Service с `instance=mc`, `component=paper` и портом `metrics`. Метка `world` переносится в метрики через `targetLabels`. Operator формирует конфигурацию сбора; EndpointSlice даёт текущие адреса Pod.

NetworkPolicy разрешает порт `9101` только Pod с метками Prometheus из namespace `monitoring`. NamespaceSelector и podSelector находятся в одном правиле и проверяются вместе.

### Dashboard как файл

[minecraft-dashboard.json](charts/minecraft/files/minecraft-dashboard.json) экспортирован в формате **V2 Resource** и включается в ConfigMap с меткой `grafana_dashboard=1`. В проверенном стеке sidecar Grafana обнаруживает такие ConfigMap во всех namespaces, включая `minecraft`. Используется datasource `prometheus`.

Чтобы изменить панели, отредактируй dashboard в отдельной копии Grafana, экспортируй JSON обратно в файл и обнови игровой release. Служебные UID, resourceVersion и timestamps исходного экспорта не нужны; устойчивое имя dashboard сохраняется. К JSON применяется `.Files.Get`, без `tpl`, чтобы легенды `{{pod}}` не интерпретировались Helm.

## Что проверено

Проверки выполнялись на учебной VM. Сохранены выводы команд и клиентские подтверждения; здесь перечислены конкретные сценарии, а не результаты автоматического CI.

| Проверка | Наблюдаемый результат |
|---|---|
| Единый вход и переключение | Клиент вошёл через Velocity; `/server` переключал Survival / Creative без повторного подключения |
| Независимые данные | Два PVC/PV и разные контрольные постройки в мирах |
| Helm upgrade и штатный rollout | UID всех трёх Pod изменились, UID обоих PVC сохранились; постройки и прогресс остались |
| Удаление Survival Pod | StatefulSet создал новый Pod без дополнительного Helm upgrade; в тесте 11 декабря Ready достигнут при возрасте Pod `61s` |
| Работа второго мира | Creative оставался Ready и доступен во время восстановления Survival |
| Переобнаружение метрик | IP Survival изменился `10.42.0.32 → 10.42.0.35`; EndpointSlice обновился, scrape возобновился без правки Prometheus |
| Сохранность после delete | После последнего удаления Survival проверены прежняя постройка и инвентарь — сохранились |
| Игровая изоляция | `mc-monitor` из Velocity получил статус обоих миров; обычный Pod получил отказ на `25565` |
| Изоляция metrics | Обычный Pod даже из `monitoring` получил `curl 7 / HTTP 000` на обоих `9101`, настоящий Prometheus продолжал сбор |
| Динамика игроков | Значения Survival / Creative менялись `1/0 → 0/1 → 0/0`; изменения видны в Grafana |

`61s` — возраст нового Pod на момент готовности, а не измеренный полный простой с учётом завершения старого. Удаление выполнялось штатно, без `--force` и без имитации потери питания.

<details>
<summary>Доказательство проверки NetworkPolicy</summary>

![Проверка игровых портов из Velocity и обычного Pod](docs/images/network-policy.png)

В верхней части — успешный `mc-monitor` из Velocity; в нижней — отказ обычному диагностическому Pod. Временные тестовые Pod после проверок удалены.

</details>

## Обновление и сохранность данных

Изменения применяются к **тому же release с прежними именами StatefulSet и PVC**:

```bash
helm lint ./charts/minecraft
helm template mc ./charts/minecraft -n minecraft > /tmp/mc-rendered.yaml
kubectl apply --dry-run=server --validate=strict \
  -n minecraft -f /tmp/mc-rendered.yaml

helm upgrade mc ./charts/minecraft -n minecraft --wait --timeout 10m
helm history mc -n minecraft
```

После изменения только ConfigMap Pod не обязательно пересоздаются. В проекте выбран **ручной rollout restart** для потребителей, которым нужно перечитать настройки при запуске. Перезапускай только нужные компоненты, последовательно ожидая их готовности:

```bash
kubectl -n minecraft rollout restart statefulset/mc-survival
kubectl -n minecraft rollout status statefulset/mc-survival --timeout=10m

kubectl -n minecraft rollout restart statefulset/mc-creative
kubectl -n minecraft rollout status statefulset/mc-creative --timeout=10m

kubectl -n minecraft rollout restart deployment/mc-velocity
kubectl -n minecraft rollout status deployment/mc-velocity --timeout=10m
```

Рестарт Paper временно отключает его игроков; рестарт Velocity может прервать все игровые подключения. `--wait` ожидает готовности ресурсов, но не гарантирует сохранение клиентской сессии и не включает автоматический rollback при ошибке этой команды.

У PVC из `volumeClaimTemplates` выставлено удержание `Retain` при удалении/масштабировании StatefulSet. **Удаление самого PVC или namespace может уничтожить данные:** у `local-path` проверена reclaim policy `Delete`. Новый release или переименование StatefulSet не являются способом автоматического подключения прежних миров. Проверенный сценарий — обновление существующего release; удаление дисков ради повторной установки не требуется.

## Основные параметры

| Путь в игровом values.yaml | Что меняет |
|---|---|
| `platform.motd` | Описание сервера |
| `image.repository`, `image.digest` | Образ Paper |
| `minecraft.version`, `minecraft.paperBuild` | Версия и сборка Paper |
| `minecraft.configRepo` | Закреплённый источник конфигураций Paper |
| `minecraft.forwardingSecret.*` | Имя и ключ existing Secret, без значения |
| `worlds.<world>.gamemode` | Режим конкретного Paper |
| `worlds.<world>.jvm.*` | Начальная и максимальная JVM heap |
| `worlds.<world>.resources`, `probes` | Ресурсы и проверки |
| `worlds.<world>.storage.*` | Параметры создаваемого PVC |
| `velocity.service.port` | Внешний порт Service прокси, сейчас `30565` |
| `velocity.onlineMode` | Аутентификация на Velocity и согласованный Paper forwarding |
| `monitoring.tickscope.*` | URL плагина и порт metrics |
| `monitoring.release`, `namespace`, `prometheusInstance` | Связь со стеком мониторинга и NetworkPolicy |
| `monitoring.scrapeInterval` | Интервал игрового ServiceMonitor |

StorageClass и другие поля существующего StatefulSet/PVC нельзя считать свободно изменяемыми через upgrade: изменения хранилища требуют отдельного плана. В `velocity.toml` список миров задан явно; если отключаешь один из миров через `enabled`, согласуй также `[servers]` и `try`.

## Диагностика

```bash
# Состояние, адреса и ресурсы
kubectl -n minecraft get pods -o wide
kubectl -n minecraft get pvc,svc,servicemonitor,networkpolicy
kubectl top pods -A

# События и логи
kubectl -n minecraft describe pod mc-survival-0
kubectl -n minecraft get events --sort-by=.metadata.creationTimestamp
kubectl -n minecraft logs mc-survival-0 --tail=80
kubectl -n minecraft logs deployment/mc-velocity --tail=80

# Обнаруженный адрес Survival
kubectl -n minecraft get endpointslices \
  -l kubernetes.io/service-name=mc-survival-service

# Настройка сбора
kubectl -n minecraft get servicemonitor mc-paper-metrics -o yaml
```

Если нет игровых метрик, проверяй последовательно: загрузку TickScope → порт и labels Service → ServiceMonitor → selectors Prometheus → NetworkPolicy → запрос Grafana. Если недоступна игра, проверь сначала Service Velocity, endpoints и маршрут до VM. Отсутствие обычного слушателя в `ss` само по себе не доказывает, что опубликованный Kubernetes Service недоступен.

## Границы решения

- **Один узел, без HA.** Восстановление Pod не защищает от потери VM или её диска; local-path остаётся локальным хранилищем.
- **Учебная offline-аутентификация.** В текущем профиле `online-mode=false`. Modern forwarding и NetworkPolicy ограничивают путь к backend, но не подтверждают владение аккаунтом Minecraft.
- **Нет полного backup миров.** Удержание PVC не заменяет резервные копии; сохранены только отдельные архивы настроек в ходе лабораторной.
- **Фиксация артефактов частичная.** Образы закреплены по digest, версия TickScope указана в URL. SHA256 JAR вручную проверена при подготовке, но контейнер не сверяет её автоматически при каждой загрузке.
- **Dashboard отражает текущий набор Pod.** Readiness и restart counter не заменяют проверку игрового входа; исчезнувшая серия может дать `No data`.
- **Нет обещания нулевого простоя.** Проверены штатные обновления и удаление Pod. Массовая нагрузка, аварийное отключение узла и failover игрока при отказе backend отдельно не испытывались.

## Документация компонентов

- [K3s: ServiceLB и NetworkPolicy](https://docs.k3s.io/networking/networking-services)
- [Helm: установка и обновление release](https://helm.sh/docs/helm/helm_upgrade/)
- [Velocity: modern forwarding](https://docs.papermc.io/velocity/player-information-forwarding/)
- [Prometheus Operator: ServiceMonitor и discovery](https://prometheus-operator.dev/docs/developer/getting-started/)
- [kube-prometheus-stack: конфигурация версии 94.6.0](https://github.com/prometheus-community/helm-charts/blob/kube-prometheus-stack-94.6.0/charts/kube-prometheus-stack/values.yaml)
- [TickScope](https://github.com/gzimbric/TickScope)
- [Grafana: файловое provisioning](https://grafana.com/docs/grafana/latest/administration/provisioning/#dashboards)
