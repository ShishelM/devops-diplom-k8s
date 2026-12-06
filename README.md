# Дипломный практикум DevOps (Нетология) — Конфигурация Kubernetes и итоговый отчёт

В данном репозитории размещены манифесты развертывания приложения и конфигурации Helm-чартов (`ingress-nginx` и `kube-prometheus-stack`), а также сводная информация по всем этапам дипломного проекта.

---

## 1. Ссылки на репозитории и артефакты

| Компонент | Ссылка / Описание |
| :--- | :--- |
| **Облачная инфраструктура (Terraform + CI/CD)** | `https://github.com/ShishelM/devops-diplom-terraform` |
| **Развертывание кластера Kubernetes (Ansible / Kubespray)** | `https://github.com/ShishelM/devops-diplom-ansible` |
| **Тестовое приложение (Dockerfile + CI/CD по тегу)** | `https://github.com/ShishelM/devops-diplom-app` |
| **Docker Hub (собранные образы приложения)** | `https://hub.docker.com/r/shishelm/diplom-app` |
| **Конфигурация Kubernetes и мониторинг** | `https://github.com/ShishelM/devops-diplom-k8s` |

---

## 2. Доступ к развёрнутым сервисам (порт 80)

* **Тестовое веб-приложение (актуальный релиз `v1.0.4`):**
  * URL: `http://app.153.51.118.210.nip.io/`
* **Веб-интерфейс Grafana (`kube-prometheus-stack`):**
  * URL: `http://grafana.153.51.118.210.nip.io/`
  * **Логин:** `admin`
  * **Пароль:** `diplom2026`

---

## 3. Структура репозитория `devops-diplom-k8s`

* `monitoring/ingress-nginx-values.yaml` — конфигурация `ingress-nginx` в режиме `DaemonSet` (`hostNetwork: true`) для приёма HTTP-трафика на 80 порту worker-нод.
* `monitoring/prometheus-values.yaml` — конфигурация `kube-prometheus-stack` (Prometheus + Grafana с настроенным Ingress).
* `app/deployment.yaml` — Deployment тестового приложения `diplom-app` (2 реплики).
* `app/service.yaml` — внутренний сервис `ClusterIP` для приложения.
* `app/ingress.yaml` — правило маршрутизации Ingress для доступа к приложению по 80 порту.

---

## 4. Команды развертывания в кластере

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
