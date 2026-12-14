# 🧮 Домашняя работа 2.5 — Расчёт ресурсов и sizing кластера

## 📌 Исходные данные

| Компонент | Тип | Реплики | RAM / реплика | CPU / реплика |
|---|---|---|---|---|
| Database | StatefulSet | 3 | 4 GiB | 1 |
| Cache | StatefulSet | 3 | 4 GiB | 1 |
| Frontend | Deployment | 5 | 50 MiB | 0.2 |
| Backend | Deployment | 10 | 600 MiB | 1 |

---

## 1️⃣ Расчёт workload

| Компонент | Σ RAM | Σ CPU |
|---|---|---|
| Database (3 × 4 GiB / 1) | 12 GiB | 3 |
| Cache (3 × 4 GiB / 1) | 12 GiB | 3 |
| Frontend (5 × 50 MiB / 0.2) | 0.25 GiB | 1 |
| Backend (10 × 600 MiB / 1) | 6 GiB | 10 |
| **ИТОГО** | **≈ 30,25 GiB** | **17 CPU** |

**PVC:** 3 × 50 GiB (DB) + 3 × 2 GiB (Cache) = **156 GiB** (сетевое хранилище обязательно)

---

## 2️⃣ Типы нод

| Пул | Компоненты | Профиль | Anti-affinity |
|---|---|---|---|
| **Stateful** | DB + Cache | Memory-heavy | required (реплики на разных нодах) |
| **Stateless** | Frontend + Backend | CPU-heavy | не требуется |

---

## 3️⃣ Размер нод + служебные ресурсы

Служебные на ноду: **~2 GiB RAM / 0,5 CPU** (kubelet, containerd, kube-proxy, CNI, логирование, мониторинг, ОС).

| Пул | Нагрузка на ноду | + служебные | Выбор ноды | Утилизация |
|---|---|---|---|---|
| Stateful | 1 DB + 1 Cache = 8 GiB / 2 CPU | 10 GiB / 2,5 CPU | **16 GiB / 4 vCPU** | 62 % |
| Stateless | ~2 backend + ~1 frontend = 2 GiB / 2,7 CPU | 4 GiB / 3,2 CPU | **16 GiB / 8 vCPU** | 40 % |

---

## 4️⃣ Запас N+1 (отказ одной ноды)

| Пул | Нод | При отказе 1 ноды | Утилизация оставшихся |
|---|---|---|---|
| Stateful | **4** (3 + 1) | 3 ноды: 3 DB + 3 Cache | **62 %** ✅ |
| Stateless | **3** (2 + 1) | 2 ноды: все 15 подов | **75 % CPU** ✅ |

---

## 5️⃣ Итог

### Worker-ноды

| Пул | Кол-во | RAM / нода | vCPU / нода | Диск | Σ RAM | Σ vCPU | Σ Диск |
|---|---|---|---|---|---|---|---|
| **Stateful** | **4** | 16 GiB | 4 | 100 GiB SSD | 64 GiB | 16 | 400 GiB |
| **Stateless** | **3** | 16 GiB | 8 | 50 GiB SSD | 48 GiB | 24 | 150 GiB |
| **ИТОГО** | **7** | | | | **112 GiB** | **40 vCPU** | **550 GiB** |

### Control plane (отдельно, HA)

| Кол-во | RAM / нода | vCPU / нода | Σ |
|---|---|---|---|
| 3 | 8 GiB | 4 | 24 GiB / 12 vCPU |

### Хранилище PVC

156 GiB на сетевом хранилище (EBS / Ceph / Longhorn)

---

## 6️⃣ Отказоустойчивость — что обязательно

| Объект | Назначение |
|---|---|
| **StatefulSet + PVC** | DB и Cache — стабильные имена, диск на реплику |
| **Headless Service** | `db-0.db-headless`, `cache-0.cache-headless` |
| **podAntiAffinity (required)** | DB и Cache — реплики на разных нодах |
| **PodDisruptionBudget** | DB/Cache `maxUnavailable: 1`; Frontend `minAvailable: 3`; Backend `minAvailable: 6` |
| **Ingress / LoadBalancer** | Внешний трафик → frontend |
| **ConfigMap + Secret** | Адреса DB/Cache, пароли, TLS |
| **NetworkPolicy** | frontend → backend → db/cache |

---

## 🧠 Краткий вывод

**7 worker-нод:**
- **4 × 16 GiB / 4 vCPU** — Database + Cache (3 активных + 1 failover)
- **3 × 16 GiB / 8 vCPU** — Frontend + Backend (2 активных + 1 failover)

**+ 3 control-plane ноды** по 8 GiB / 4 vCPU (HA etcd).

**Суммарно:** 112 GiB RAM, 40 vCPU, 550 GiB диска + 156 GiB PVC.  
**Запас:** ~62 % RAM и ~58 % CPU свободно для N+1 и роста.
