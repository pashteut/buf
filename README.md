@startuml
title Рисунок 8 - Технологический домен целевой архитектуры в нотации ArchiMate

left to right direction
skinparam shadowing false
skinparam wrapWidth 180
skinparam maxMessageSize 180
skinparam defaultTextAlignment center
skinparam linetype ortho

' Синтаксис ArchiMate без внешних include:
' https://plantuml.com/ru/archimate-diagram

package "Локальный защищенный контур on-premise" as onprem {
  package "Периметр и сеть" as network {
    archimate #Technology "Кластер межсетевых экранов\nUserGate / эквивалент\nHA active/standby\n(Device)" as firewall
    archimate #Technology "Контур.Коннект\nVPN с MFA\n(Technology Service)" as corp_vpn
    archimate #Technology "Коммутаторы ядра\n2 x Eltex MES5320-24\nMLAG, L3, ACL\n(Device)" as core_switches
    archimate #Technology "Коммутаторы доступа\n3 x Eltex MES3400-48\n(Device)" as access_switches
    archimate #Technology "Корпоративный Wi-Fi\n6 x Eltex WEP-3ax\n(Device)" as wifi
  }

  package "Вычислительный слой" as compute {
    archimate #Technology "Кластер виртуализации\nРЕД Виртуализация\nN+1, 3 сервера\n(System Software)" as virtualization
    archimate #Technology "Вычислительный сервер 1\nРЕД ОС, BMC\n(Node)" as server_1
    archimate #Technology "Вычислительный сервер 2\nРЕД ОС, BMC\n(Node)" as server_2
    archimate #Technology "Вычислительный сервер 3\nРЕД ОС, BMC\n(Node)" as server_3
    archimate #Technology "Kubernetes-платформа\ncontrol plane >= 3 узлов\nworker nodes\n(System Software)" as k8s
    archimate #Technology "Mac mini build nodes\nсборка iOS-приложений\n(Device)" as mac_build_nodes
  }

  package "Хранение и восстановление" as storage {
    archimate #Technology "Основная СХД SAN/NAS\nHA-контроллеры, RAID,\nsnapshots, QoS\n(Device)" as main_storage
    archimate #Technology "Backup-репозиторий\nотдельная СХД / NAS,\nWORM / S3 API\n(Device)" as backup_storage
    archimate #Technology "Блочное/файловое хранилище\nдля VM и Kubernetes PV\n(Technology Service)" as primary_storage_service
    archimate #Technology "Сервис резервного копирования\nRPO <= 24 часа,\nRTO <= 4 часа\n(Technology Service)" as backup_service
  }
}

package "Прикладные сервисы платформы разработки" as platform_apps {
  archimate #Application "VCS / Git-сервис\nисходный код\n(Application Component)" as vcs
  archimate #Application "CI/CD-платформа\nпайплайны и runners\n(Application Component)" as cicd
  archimate #Application "Registry / Artifact Repo\nобразы и артефакты\n(Application Component)" as registry
  archimate #Application "Трекер задач\n(Application Component)" as tracker
  archimate #Application "Wiki / документация\n(Application Component)" as wiki
  archimate #Application "SSO / РЕД АДМ\nLDAP/OIDC/SAML, RBAC\n(Application Component)" as sso
  archimate #Application "Prometheus + Grafana\n+ Alertmanager\n(Application Component)" as monitoring
  archimate #Application "Логирование и аудит\n(Application Component)" as logging
}

package "Проектные контуры заказчиков в IaaS/PaaS" as customer_clouds {
  archimate #Technology "Cloud VPN gateway\nзащищенный канал\n(Technology Service)" as cloud_vpn
  archimate #Technology "Изолированная VPC заказчика\nсетевой контур проекта\n(Node)" as customer_vpc
  archimate #Technology "Project Kubernetes / VM\nсреды dev/test/stage/prod\n(Node)" as project_runtime
  archimate #Application "Backend-сервисы\nклиентских приложений\n(Application Component)" as backend_services
  archimate #Application "Проектная БД\n(Application Component)" as project_db
  archimate #Technology "Облачное off-site хранилище\nрезервная копия 3-2-1\n(Technology Service)" as offsite_backup
}

package "Внешние SaaS-сервисы" as saas {
  archimate #Application "Figma\nдизайн без исходного кода\n(Application Component)" as figma
  archimate #Application "ВКС / коммуникации\n(Application Component)" as video_conf
}

package "Пользователи и роли" as users {
  archimate #Business "Разработчики\n(Business Role)" as developers
  archimate #Business "DevOps / SRE\n(Business Role)" as devops
  archimate #Business "Project Manager\n(Business Role)" as pm
  archimate #Business "Заказчик\n(Business Actor)" as customer
}

' Размещение технологических компонентов.
server_1 --> virtualization : assignment\nузел кластера
server_2 --> virtualization : assignment\nузел кластера
server_3 --> virtualization : assignment\nузел кластера
virtualization --> k8s : assignment\nVM control plane / workers
k8s --> vcs : assignment\nразмещает
k8s --> cicd : assignment\nразмещает
k8s --> registry : assignment\nразмещает
k8s --> tracker : assignment\nразмещает
k8s --> wiki : assignment\nразмещает
k8s --> sso : assignment\nразмещает
k8s --> monitoring : assignment\nразмещает
k8s --> logging : assignment\nразмещает
mac_build_nodes --> cicd : assignment\niOS runners

' Сеть и доступ.
firewall --> corp_vpn : assignment\nтерминация VPN
firewall --> core_switches : flow\nмаршрутизация / фильтрация
core_switches --> access_switches : flow\nOFFICE / WIFI / TEST
access_switches --> wifi : flow\nкорпоративный Wi-Fi
core_switches --> virtualization : flow\nVLAN 20 SRV
core_switches --> main_storage : flow\nVLAN 30 STORAGE\n10/25G
core_switches --> backup_storage : flow\nbackup traffic\n10/25G

developers --> corp_vpn : serving\nудаленный доступ
devops --> corp_vpn : serving\nадминистрирование
pm --> corp_vpn : serving\nдоступ к сервисам

' Хранение и восстановление.
main_storage --> primary_storage_service : realization
primary_storage_service --> virtualization : serving\nдиски VM
primary_storage_service --> k8s : serving\nPersistent Volumes
backup_storage --> backup_service : realization
backup_service --> vcs : access\nрезервные копии
backup_service --> registry : access\nрезервные копии
backup_service --> tracker : access\nрезервные копии
backup_service --> wiki : access\nрезервные копии
backup_service --> offsite_backup : flow\noff-site copy

' Интеграции платформы.
sso --> vcs : serving\nSSO / RBAC
sso --> cicd : serving\nSSO / RBAC
sso --> tracker : serving\nSSO / RBAC
sso --> wiki : serving\nSSO / RBAC
monitoring --> virtualization : access\nметрики
monitoring --> k8s : access\nметрики
monitoring --> project_runtime : access\nметрики проекта
logging --> vcs : access\nаудит
logging --> cicd : access\nаудит
logging --> sso : access\nаудит входов

' Гибридная модель: on-prem платформа + облачные проектные среды.
firewall --> cloud_vpn : flow\nsite-to-site VPN
cloud_vpn --> customer_vpc : assignment
customer_vpc --> project_runtime : assignment
project_runtime --> backend_services : assignment\nразмещает
backend_services --> project_db : access\nрабочие данные
cicd --> customer_vpc : flow\nдеплой через VPN\nAPI / IaC
registry --> project_runtime : flow\nобразы / артефакты

' SaaS используется только для вспомогательных процессов.
developers --> figma : serving\nдизайн UI
developers --> video_conf : serving\nкоммуникации
pm --> video_conf : serving\nдемо / встречи
customer --> video_conf : serving\nприемка / демо

legend right
  Диаграмма соответствует главе 2:
  - ядро платформы разработки остается on-premise;
  - проектные среды заказчиков размещаются в IaaS/PaaS;
  - исходный код, учетные записи и артефакты не выносятся в SaaS;
  - отказоустойчивость строится на N+1, HA-сети, HA-СХД и backup-контуре;
  - связь с облаком выполняется через защищенный VPN.
endlegend

@enduml
