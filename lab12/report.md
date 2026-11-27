# Отчёт по лабораторной работе №12
## Hardening Kubernetes: RBAC, Network Policies и CIS Benchmarks


## Ход работы

Проведён комплексный аудит безопасности кластера K3s с помощью kube-bench (CIS Benchmarks). Создан namespace `security-lab` для изоляции экспериментов. Реализован RBAC: ServiceAccount `monitor-sa`, Role `pod-reader` (только чтение подов), RoleBinding. Продемонстрировано, что SA может читать поды (`auth can-i list pods → yes`), но не может удалять (`auth can-i delete pods → no`, ошибка Forbidden). Настроены Network Policies: Default Deny заблокировал весь входящий трафик, затем добавлена разрешающая политика только от frontend к backend на порт 80. Включён Pod Security Admission в режиме `restricted`: небезопасный под (без securityContext) заблокирован, безопасный под с `runAsNonRoot`, `readOnlyRootFilesystem`, `capabilities: drop: [ALL]` и `emptyDir` volumes успешно запущен и отвечает на HTTP-запросы.

---

## Ответы на контрольные вопросы

### 1. CIS Benchmarks: критичные FAIL и их исправление

В отчёте kube-bench для K3s наиболее критичные FAIL:

1. **`[FAIL] 1.2.1 Ensure that the API server pod specification file permissions are set to 644 or more restrictive`** — в K3s манифесты лежат в `/var/lib/rancher/k3s/server/manifests/`, а не в `/etc/kubernetes/manifests/`. В продакшене нужно: `chmod 644 /var/lib/rancher/k3s/server/manifests/*.yaml`.

2. **`[FAIL] 4.1.1 Ensure that the kubelet service file permissions are set to 644 or more restrictive`** — файл сервиса kubelet должен иметь строгие права. Исправление: `chmod 644 /etc/systemd/system/kubelet.service.d/10-k3s.conf`.

3. **`[FAIL] 5.1.5 Ensure that default service accounts are not actively used`** — поды используют `default` SA. В продакшене нужно создавать отдельный SA для каждого приложения (как мы сделали с `monitor-sa`) и явно указывать `serviceAccountName` в спецификации пода.

В учебном K3s много FAIL связаны с тем, что K3s — легковесный дистрибутив с другой структурой файлов, чем kubeadm. В продакшене используется kubeadm или managed K8s (EKS, GKE), где CIS compliance выше.

### 2. RBAC: Role vs ClusterRole

**Role** работает в рамках одного namespace и задаёт права только на ресурсы этого namespace. **ClusterRole** работает на уровне всего кластера и может давать права на cluster-scoped ресурсы (nodes, namespaces) или на ресурсы во всех namespace'ах одновременно.

Мы использовали **Role**, потому что мониторинговому приложению нужно читать поды только в namespace `security-lab`. Это принцип **least privilege**: если SA скомпрометирован, ущерб ограничен одним namespace.

Если бы мы создали ClusterRole с теми же правилами (`get/watch/list pods`), SA смог бы читать поды **во всех namespace'ах кластера** — включая `kube-system` с системными подами и секретами. Это нарушает изоляцию и увеличивает поверхность атаки.

### 3. Network Policies как "файрвол для подов"

Network Policies называют файрволом, потому что они фильтруют сетевой трафик на уровне L3/L4 между подами по меткам, портам и протоколам — аналогично iptables, но декларативно через Kubernetes API.

**Поведение по умолчанию:**
- Если в namespace **нет ни одной NetworkPolicy** → весь трафик разрешён (flat network).
- Если в namespace **появляется хотя бы одна NetworkPolicy** с `podSelector` → для выбранных подов включается **default deny** на указанный тип трафика (Ingress/Egress). Весь трафик, не разрешённый явно, блокируется.

В нашем эксперименте: до создания `default-deny-ingress` frontend свободно обращался к backend. После применения политики с пустым `podSelector: {}` (все поды) и без секции `ingress` — весь входящий трафик заблокирован. Затем политика `allow-frontend-to-backend` явно разрешила трафик только от подов с меткой `app: frontend` на порт 80 подов `app: backend`.

### 4. Запуск от root и Container Escape

Запуск контейнера от root (UID 0) критичен, потому что даёт злоумышленнику полный контроль внутри контейнера. При наличии уязвимости в container runtime (например, CVE-2019-5736 в runc) или ядре Linux, атакующий может выполнить **Container Escape** — "выбраться" из контейнера и получить доступ к хостовой системе: читать данные других контейнеров, модифицировать системные файлы, устанавливать бэкдоры.

**readOnlyRootFilesystem** защищает от Container Escape тем, что делает корневую файловую систему контейнера неизменяемой. Даже если злоумышленник получит контроль над процессом, он не сможет:
- Записать вредоносный бинарник в `/usr/local/bin`
- Модифицировать конфиги в `/etc/`
- Установить persistence-механизмы

Для легитимной работы приложения (Nginx пишет в `/tmp`, `/var/run`, `/var/cache/nginx`) монтируются `emptyDir` volumes — временные тома, которые существуют только в рамках жизни пода.

### 5. Zero Trust через комбинацию RBAC + Network Policies + PSA

**Zero Trust** ("никому не доверяй, проверяй каждый запрос") реализуется многоуровнево:

| Механизм | Что защищает | Пример остановленной атаки |
|----------|--------------|---------------------------|
| **RBAC** | API-запросы к Kubernetes | Злоумышленник компрометирует под мониторинга, пытается `kubectl delete pods --all-namespaces` → Forbidden, у SA нет прав на delete |
| **Network Policies** | Сетевой трафик между подами | Злоумышленник в поде frontend пытается сканировать базу данных в другом namespace → трафик заблокирован default-deny |
| **PSA (restricted)** | Конфигурация пода | Злоумышленник пытается запустить под с `privileged: true` и `hostNetwork: true` для escape на хост → PSA блокирует создание пода |

**Пример полной атаки, остановленной всеми тремя:**
1. Атакующий получает RCE в веб-приложении (frontend).
2. Пытается через API удалить поды backend → **RBAC блокирует** (нет прав).
3. Пытается по сети обратиться к базе данных в namespace `database` → **Network Policy блокирует** (нет разрешающего правила).
4. Пытается запустить новый привилегированный под для escape на хост → **PSA блокирует** (нарушает restricted).

Таким образом, даже при компрометации одного компонента, атака останавливается на следующем уровне защиты — это и есть Defense in Depth.

---

## Выводы

Безопасность Kubernetes требует многоуровневого подхода. CIS Benchmarks выявляют конфигурационные ошибки, RBAC ограничивает права доступа к API, Network Policies изолируют сетевой трафик, PSA гарантирует безопасную конфигурацию подов. В учебном K3s-кластере многие CIS-проверки fail из-за отличий от kubeadm, но ключевые механизмы (RBAC, Network Policies, PSA) работают корректно и демонстрируют принципы Zero Trust на практике.
