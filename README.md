# Конфигурация Kubernetes и мониторинг (Helm + Manifests)

> **Главный репозиторий дипломного проекта:** [ShishelM/devops-diplom](https://github.com/ShishelM/devops-diplom)

Репозиторий `devops-diplom-k8s` содержит Helm-чарты (`ingress-nginx`, `kube-prometheus-stack`) и Kubernetes-манифесты для развертывания тестового приложения (`diplom-app`) с доступом через Yandex Network Load Balancer.

## Основные компоненты и структура

* **Маршрутизация:** Yandex NLB (`89.169.153.71`) -> Ingress-контроллер (`ingress-nginx` через `DaemonSet` и `hostNetwork: true`) -> приложение `diplom-app` (2 реплики).
* **Мониторинг:** стеки Prometheus и Grafana (`kube-prometheus-stack`).
* **Структура:**
  * `app/` — манифесты приложения (`deployment.yaml`, `ingress.yaml`, `service.yaml`)
  * `monitoring/` — пользовательские `values.yaml` для Helm-чартов
  * `README.md` — описание проекта и инструкции

## Краткий порядок развертывания

```bash
# 1. Установка Ingress NGINX Controller
helm upgrade --install ingress-nginx ingress-nginx/ingress-nginx \
  --namespace ingress-nginx --create-namespace \
  -f monitoring/ingress-nginx-values.yaml

# 2. Установка Prometheus и Grafana
helm upgrade --install monitoring prometheus-community/kube-prometheus-stack \
  --namespace monitoring --create-namespace \
  -f monitoring/prometheus-values.yaml

# 3. Развертывание тестового приложения
kubectl apply -f app/
```

Доступные сервисы:
* **Приложение:** `http://app.89.169.153.71.nip.io/`
* **Grafana:** `http://grafana.89.169.153.71.nip.io/` (логин: `admin`, пароль: `diplom2026`)

---
