# ☸️ DO11_AdvK8s – Продвинутый Kubernetes

**Проект по углублённому изучению Kubernetes: Ingress, TLS-сертификаты, Persistent Volumes, мониторинг с Prometheus Stack и Helm**

[![Kubernetes](https://img.shields.io/badge/Kubernetes-326CE5?logo=kubernetes&logoColor=white)](https://kubernetes.io/)
[![k3s](https://img.shields.io/badge/k3s-FFC61A?logo=kubernetes&logoColor=black)](https://k3s.io/)
[![Helm](https://img.shields.io/badge/Helm-0F1689?logo=helm&logoColor=white)](https://helm.sh/)
[![Prometheus](https://img.shields.io/badge/Prometheus-E6522C?logo=prometheus&logoColor=white)](https://prometheus.io/)
[![Grafana](https://img.shields.io/badge/Grafana-F46800?logo=grafana&logoColor=white)](https://grafana.com/)
[![cert-manager](https://img.shields.io/badge/cert--manager-1A73E8?logo=kubernetes&logoColor=white)](https://cert-manager.io/)

## 📋 О проекте

Проект по развёртыванию микросервисного приложения в продвинутом Kubernetes-кластере (k3s) с использованием:

- **Ingress Controller** (nginx) и маршрутизация по доменным именам
- **TLS/SSL** с самоподписанными сертификатами через cert-manager
- **Persistent Volumes** (PV/PVC) для PostgreSQL
- **Мониторинг** с помощью kube-prometheus-stack (Prometheus, Grafana, Alertmanager)
- **Управление приложениями** через Helm

Проект базируется на предыдущих работах (DO10_BasicK8s) и расширяет их функциональностью для production-сред.

## 📚 Документация

- [**Описание задания**](docs/README_RUS.md) – детальное описание задач
- [**Отчёт о выполнении**](src/Report.md) – подробный отчёт с описанием всех этапов и скриншотами

## 🏗️ Структура проекта

```
DO11_AdvK8s/
├── README.md
├── docs/
│ └── README_RUS.md
├── src/
│ ├── report.md
│ ├── screen/ # Скриншоты выполнения
│ ├── manifests/ # Манифесты Kubernetes
│ │ ├── configmap.yaml
│ │ ├── secret.yaml
│ │ ├── postgres-pv.yaml
│ │ ├── postgres-pvc.yaml
│ │ ├── postgres-deploy.yaml
│ │ ├── rabbitmq-deploy.yaml
│ │ ├── *-deploy.yaml # Микросервисы
│ │ ├── ingress-gateway.yaml # Ingress
│ │ ├── selfsigned-issuer.yaml # ClusterIssuer для cert-manager
│ │ └── wildcard-cert.yaml # Сертификат
│ ├── services/ # Dockerfile для микросервисов
│ │ ├── booking-service/
│ │ │ ├── Dockerfile
│ │ │ └── wait-for-it.sh
│ │ ├── gateway-service/
│ │ ├── ...
│ │ └── database/
│ │ ├── Dockerfile
│ │ └── init.sql
│ ├── Vagrantfile # Виртуальные машины (k3s)
│ └── application_tests.postman_collection.json

```

## 🛠️ Выполненные задачи

### ✅ **Подготовка инфраструктуры**
- Запуск кластера **k3s** на трёх виртуальных машинах (master, worker1, worker2) с помощью Vagrant
- Настройка локального DNS для доступа по доменным именам (например, `app.local`)

### ✅ **Persistent Storage**
- Создание **PersistentVolume** и **PersistentVolumeClaim** для PostgreSQL
- Проверка сохранения данных после перезапуска пода

### ✅ **Ingress и TLS**
- Установка **NGINX Ingress Controller**
- Создание **ClusterIssuer** с самоподписанным сертификатом (cert-manager)
- Генерация **wildcard-сертификата** для домена `*.app.local`
- Настройка **Ingress** для gateway-сервиса с TLS-терминацией

### ✅ **Мониторинг**
- Установка **kube-prometheus-stack** через Helm
- Настройка доступа к Prometheus и Grafana
- Просмотр метрик и дашбордов

### ✅ **Микросервисы**
- Сборка образов микросервисов внутри кластера
- Применение манифестов с использованием ConfigMap и Secret
- Проверка работы через Postman

## 💡 Приобретённые навыки

- **Развёртывание кластера k3s** в виртуальных машинах
- **Ingress Controller** и маршрутизация трафика
- **Управление сертификатами** с cert-manager
- **Persistent Volumes** в Kubernetes
- **Установка сложных Helm-чартов** (kube-prometheus-stack)
- **Мониторинг** приложений и инфраструктуры

## 🚀 Как использовать этот проект

### Предварительные требования
- Установленные **Vagrant**, **VirtualBox**
- **kubectl** для управления кластером
- **Helm** (для установки Prometheus Stack)

### Запуск кластера
```bash
# Клонируем репозиторий
git clone https://github.com/Swarthma/DO11_AdvK8s.git
cd DO11_AdvK8s

# Запускаем виртуальные машины (master, worker1, worker2)
vagrant up

# Копируем kubeconfig с мастера
vagrant ssh master -c "sudo cat /etc/rancher/k3s/k3s.yaml" > kubeconfig
export KUBECONFIG=$(pwd)/kubeconfig

# Проверяем узлы
kubectl get nodes
```

## Установка приложения

```bash
# Применяем манифесты (PV, PVC, ConfigMap, Secret и т.д.)
kubectl apply -f src/manifests/

# Собираем образы микросервисов внутри кластера (через Docker на мастере)
# (подробнее в отчёте)

# Проверяем поды
kubectl get pods
```
## Доступ к приложению

После настройки Ingress приложение будет доступно по адресу `https://app.local` (после добавления записи в `/etc/hosts`).

## 📊 Результаты проекта

- **Рабочий кластер k3s** с тремя узлами
- **Ingress** с TLS-сертификатом для gateway-сервиса
- **PersistentVolume** для PostgreSQL (данные сохраняются после перезапуска)
- **Мониторинг** Prometheus + Grafana с готовыми дашбордами
- **Успешное прохождение** Postman-тестов для микросервисов

## 🔗 Связанные проекты

- [**DO10 – Основы Kubernetes**](https://github.com/Swarthma/DO10_BasicK8s) – базовое развёртывание
- [**D09 – Мониторинг**](https://github.com/Swarthma/DO9_Monitoring) – observability
- [**D07 – Docker Compose & Swarm**](https://github.com/Swarthma/D07_Docker_Compose) – основа микросервисов
- [**D08 – Ansible & Consul**](https://github.com/Swarthma/D08_AutomationTools) – автоматизация

---

**Проект выполнен в образовательных целях для освоения продвинутых возможностей Kubernetes.**

## 👨‍💻 Автор

**Галиуллин Линар** – начинающий DevOps инженер

[![Email](https://img.shields.io/badge/Email-linar.9207@gmail.com-D14836?logo=gmail)](mailto:linar.9207@gmail.com)
[![Telegram](https://img.shields.io/badge/Telegram-@Linar9207-2CA5E0?logo=telegram&logoColor=white)](https://t.me/Linar9207)
[![GitHub](https://img.shields.io/badge/GitHub-Swarthma-181717?logo=github)](https://github.com/Swarthma)

---

**Технологии:** Kubernetes, k3s, Helm, Ingress, cert-manager, Prometheus, Grafana, PostgreSQL, Java, Vagrant
