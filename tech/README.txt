AMTECH · Grafana dashboards v2

Импорт: Grafana → Dashboards → New → Import → Upload JSON file.
JSON рассчитаны на Grafana 10.4.0 (schemaVersion 39), datasource UID victoriametrics.
Импортировать Kubernetes, API и Istio, затем Светофор. При совпадении UID выбрать
Overwrite, только если действительно хотите заменить старый дашборд. Сначала
экспортируйте текущие версии. Новый API dashboard имеет отдельный UID.
Встроенные ссылки используют /grafana/d/<uid> (текущий subpath Grafana).

Файлы:
- amtech-cluster-traffic-light.json — 8 компактных панелей, UID исходного светофора.
- amtech-cluster-overview.json — Kubernetes / ресурсы, UID предыдущего overview.
- amtech-api-overview.json — новый dashboard для 20 внутренних HTTP-проб.
- amtech-istio-overview.json — Istiod, Gateway и Sidecars, UID предыдущего Istio overview.
Старый amtech-cluster-compact не изменён и не входит в пакет.

Принципы:
- up — успешность сбора, probe_success — успешность HTTP healthcheck.
- Свежесть instant статусов: 180 секунд, при интервалах 30/60 секунд.
- Серый = нет данных; жёлтый = частичная деградация или неполное покрытие;
  красный = критичный сигнал. Нет трафика не приравнивается к нулю ошибок.
- Baseline: API 20, ноды 18, kubelet 72, control-plane по 3, CoreDNS 2,
  KSM 1, Istiod 1, gateway 3+3+2+2, VMInsert/VMSelect/VMStorage по 2,
  прочие компоненты VM и Blackbox по 1. Sidecar count динамический.
  При изменении inventory обновить числа в queries и описаниях, а также список
  URL в API dashboard; новый target может появиться в динамических графиках
  раньше, чем в статических карточках. stats-ui не включён в текущие 20.
- Пороги CPU/RAM/FS: 80/90%; API/HTTP 5xx: 1/5% (стартовые, не SLA).
- Node Exporter: ресурсные панели покрывают только ноды с данными.
- Не добавлены отдельные Argo CD, Grafana, Metrics Server, Adapter, внешние API.
- Нет гарантий наличия каждой серии: cAdvisor, volume stats, VM queue и rules
  проверить после импорта. VMAlert healthy rule status не гарантирует доставку.
- Проверено локально: JSON, UID, ID, сетка, datasource и баланс скобок в запросах.
  PromQL не исполнялся на кластере и рендер Grafana не проверялся.

Быстрые проверки через Explore:
  count(up{job="app-api-probe"})
  sum(up{job="app-api-probe"})
  count(probe_success{job="app-api-probe"})
  sum(probe_success{job="app-api-probe"})
  sum by(namespace)(up{job="istio-sidecars"})
  count(container_cpu_usage_seconds_total{job="kubelet",container!="",container!="POD"})
  count(container_memory_working_set_bytes{job="kubelet",container!="",container!="POD"})
