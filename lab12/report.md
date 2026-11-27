Отчёт по лабораторной работе №12
Усиление безопасности Kubernetes: RBAC, Network Policies и CIS Benchmarks
Ход работы
Был проведён всесторонний аудит защищённости кластера K3s с использованием инструмента kube-bench (CIS Benchmarks). Для изоляции экспериментов создан namespace security-lab. Реализована модель RBAC: созданы ServiceAccount monitor-sa, Role pod-reader (права только на чтение подов) и соответствующий RoleBinding. На практике подтверждено, что данная учётная запись может просматривать поды (auth can-i list pods → yes), но не имеет права их удалять (auth can-i delete pods → no, возвращается ошибка Forbidden). Настроены Network Policies: политика Default Deny заблокировала весь входящий трафик, после чего было добавлено разрешающее правило, пропускающее трафик только от frontend к backend на порт 80. Активирован Pod Security Admission в режиме restricted: небезопасный под (без securityContext) был отклонён, а безопасный под с настройками runAsNonRoot, readOnlyRootFilesystem, capabilities: drop: [ALL] и emptyDir volumes успешно запустился и отвечал на HTTP-запросы.

Ответы на контрольные вопросы
1. CIS Benchmarks: критичные FAIL и их исправление
Согласно отчёту kube-bench для K3s, наиболее серьёзными являются следующие FAIL:

[FAIL] 1.2.1 Ensure that the API server pod specification file permissions are set to 644 or more restrictive — в K3s манифесты располагаются в /var/lib/rancher/k3s/server/manifests/, а не в /etc/kubernetes/manifests/. Для продакшена требуется выполнить: chmod 644 /var/lib/rancher/k3s/server/manifests/*.yaml.

[FAIL] 4.1.1 Ensure that the kubelet service file permissions are set to 644 or more restrictive — файл сервиса kubelet должен обладать строгими правами доступа. Исправление: chmod 644 /etc/systemd/system/kubelet.service.d/10-k3s.conf.

[FAIL] 5.1.5 Ensure that default service accounts are not actively used — поды задействуют default SA. В продакшене необходимо создавать отдельный SA для каждого приложения (как это было сделано с monitor-sa) и явно прописывать serviceAccountName в спецификации пода.

В учебном K3s многие FAIL обусловлены тем, что K3s — облегчённый дистрибутив с иной структурой файлов, нежели kubeadm. В продакшене обычно применяется kubeadm или managed K8s (EKS, GKE), где уровень соответствия CIS выше.

2. RBAC: Role vs ClusterRole
Role действует в пределах одного namespace и предоставляет права только на ресурсы этого namespace. ClusterRole работает на уровне всего кластера и может давать права на cluster-scoped ресурсы (nodes, namespaces) либо на ресурсы во всех namespace одновременно.

Мы задействовали Role, поскольку мониторинговому приложению требуется читать поды исключительно в namespace security-lab. Это реализует принцип least privilege: при компрометации SA ущерб ограничивается одним namespace.

Если бы мы создали ClusterRole с аналогичными правилами (get/watch/list pods), SA получил бы возможность читать поды во всех namespace кластера — включая kube-system с системными подами и секретами. Это нарушает изоляцию и расширяет поверхность атаки.

3. Network Policies как "файрвол для подов"
Network Policies называют файрволом, поскольку они фильтруют сетевой трафик на уровне L3/L4 между подами по меткам, портам и протоколам — по аналогии с iptables, но декларативно через Kubernetes API.

Поведение по умолчанию:

Если в namespace отсутствует хотя бы одна NetworkPolicy → весь трафик разрешён (flat network).

Если в namespace появляется хотя бы одна NetworkPolicy с podSelector → для выбранных подов активируется default deny на указанный тип трафика (Ingress/Egress). Весь трафик, не разрешённый явно, блокируется.

В нашем эксперименте: до создания default-deny-ingress frontend свободно обращался к backend. После применения политики с пустым podSelector: {} (все поды) и без секции ingress — весь входящий трафик был заблокирован. Затем политика allow-frontend-to-backend явно разрешила трафик только от подов с меткой app: frontend на порт 80 подов app: backend.

4. Запуск от root и Container Escape
Запуск контейнера от root (UID 0) критичен, так как предоставляет злоумышленнику полный контроль внутри контейнера. При наличии уязвимости в container runtime (например, CVE-2019-5736 в runc) или ядре Linux, атакующий может осуществить Container Escape — "выбраться" из контейнера и получить доступ к хостовой системе: читать данные других контейнеров, модифицировать системные файлы, устанавливать бэкдоры.

readOnlyRootFilesystem защищает от Container Escape тем, что делает корневую файловую систему контейнера неизменяемой. Даже если злоумышленник получит контроль над процессом, он не сможет:

Записать вредоносный бинарник в /usr/local/bin

Модифицировать конфиги в /etc/

Установить persistence-механизмы

Для легитимной работы приложения (Nginx пишет в /tmp, /var/run, /var/cache/nginx) монтируются emptyDir volumes — временные тома, существующие только в рамках жизни пода.

5. Zero Trust через комбинацию RBAC + Network Policies + PSA
Zero Trust ("никому не доверяй, проверяй каждый запрос") реализуется многоуровнево:

Механизм	Что защищает	Пример остановленной атаки
RBAC	API-запросы к Kubernetes	Злоумышленник компрометирует под мониторинга, пытается kubectl delete pods --all-namespaces → Forbidden, у SA нет прав на delete
Network Policies	Сетевой трафик между подами	Злоумышленник в поде frontend пытается сканировать базу данных в другом namespace → трафик заблокирован default-deny
PSA (restricted)	Конфигурация пода	Злоумышленник пытается запустить под с privileged: true и hostNetwork: true для escape на хост → PSA блокирует создание пода
Пример полной атаки, остановленной всеми тремя:

Атакующий получает RCE в веб-приложении (frontend).

Пытается через API удалить поды backend → RBAC блокирует (нет прав).

Пытается по сети обратиться к базе данных в namespace database → Network Policy блокирует (нет разрешающего правила).

Пытается запустить новый привилегированный под для escape на хост → PSA блокирует (нарушает restricted).

Таким образом, даже при компрометации одного компонента атака останавливается на следующем уровне защиты — это и есть Defense in Depth.
