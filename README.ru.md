# Vox ITSM

[English](README.md) | [Русский](README.ru.md)

Enterprise-платформа ITSM/ESM в активной разработке.

> **Vox ITSM = глубина ServiceNow + удобство JSM + enterprise-практичность Naumen.**

Этот benchmark задаёт направление продукта. Vox ITSM не должен копировать проприетарные системы; цель — оригинальная архитектура и UX при сохранении их наиболее сильных качеств:

- **глубина ServiceNow** — platform core, CMDB, workflow, automation, metadata, Service Catalog, governance, reporting, extensibility, integrations и enterprise administration;
- **удобство Jira Service Management** — быстрые операторские сценарии, сильные очереди и triage, keyboard productivity, понятная информационная архитектура и низкое трение в ежедневной работе;
- **enterprise-практичность Naumen** — глубокая конфигурируемость, сильная локализация, реалистичное корпоративное внедрение, интеграция с каталогами/внешними системами и удобное администрирование.

Цель проекта — **полностью работоспособная production-grade enterprise ITSM/ESM платформа**, а не MVP, demo или просто ticket tracker.

**На текущем этапе репозиторий ещё не production-ready.**

## Текущее состояние

**Дата статуса:** 2026-09-11

Backend/platform foundation уже содержит существенный объём live-функциональности. Текущий frontend официально рассматривается как **POC / reference по взаимодействиям и идеям**, а не как финальный production UI.

На текущую дату:

- последний значимый implementation milestone в `main` — production-depth wave15 (PR #19);
- master roadmap зафиксирован в Issue #23;
- **Stage 0 / Issue #20** остаётся первым незавершённым блокером;
- Stage 1 identity (#22), Stage 1.5 frontend foundation (#34) и все последующие продуктовые этапы определены, но должны выполняться только в соответствии с dependency gates из #23;
- открытый issue не означает, что этап уже начат.

Текущее позиционирование готовности:

- **backend/platform:** продвинутый фундамент в процессе production hardening;
- **frontend:** POC с широкой функциональной поверхностью;
- **полный продукт:** pre-production / integration-stage;
- **production readiness:** ещё не достигнута.

## Целевая структура продукта

Vox ITSM развивается как три самостоятельных пользовательских контура на общем platform core и едином design system:

```text
Vox ITSM
├── Operator Workspace
│   └── плотный, быстрый, keyboard-oriented, конфигурируемый
├── User Portal
│   └── простой, дружелюбный, брендируемый, mobile-friendly
└── Administration Studio
    └── мощный, безопасный, понятный, no-code где это оправдано
```

### Operator Workspace

Основной Service Desk должен быть оптимизирован под ежедневную работу операторов:

- очереди и сохранённые представления;
- быстрый triage;
- keyboard-first сценарии;
- list/split-pane/detail режимы;
- конфигурируемые колонки и фильтры;
- визуальный приоритет по SLA;
- activity timeline;
- контекст связанных CI / Problem / Change / Knowledge;
- bulk actions;
- только live backend truth, без скрытых mock-fallback.

### User Portal

Портал пользователя должен выглядеть как современный цифровой продукт, а не как внутренняя IT-форма:

- Service Catalog;
- Knowledge Search;
- отслеживание заявок;
- approvals;
- комментарии и вложения;
- адаптивный/mobile UX;
- брендирование организации;
- локализация;
- понятный бизнес-язык без лишнего ITSM-жаргона.

### Administration Studio

Обычное администрирование платформы не должно требовать изменения исходного кода или SQL.

Целевая админка должна включать live-управление:

- пользователями, identity mappings, группами и ролями;
- сервисами и каталогом;
- metadata, объектами и полями;
- формами;
- workflow;
- SLA / OLA / business calendars;
- очередями и правилами назначения;
- automation;
- шаблонами и каналами уведомлений;
- справочниками;
- CMDB-классами и типами связей;
- интеграциями;
- branding/localization;
- security/system settings;
- audit и configuration history.

## Архитектура

Платформа строится как **Java 25 / Spring Boot modular monolith** с web-клиентом на **React + TypeScript**.

Ключевые архитектурные правила:

- modular monolith first;
- PostgreSQL — transactional source of truth;
- server-side authorization и business-rule enforcement;
- API-first contracts;
- metadata-driven capabilities;
- event-driven integration там, где это оправдано;
- derived stores не должны незаметно становиться authoritative;
- никаких скрытых production fallback на mock/in-memory;
- secure defaults;
- audit всех значимых изменений;
- русский интерфейс — основной, i18n встроена в архитектуру;
- accessibility и скорость работы оператора — обязательные требования.

### Инфраструктура

| Сервис | Назначение |
| --- | --- |
| PostgreSQL 17 | Основной transactional source of truth |
| Redis | Cache / transient coordination |
| RabbitMQ | Durable asynchronous events |
| OpenSearch | Search projections / full-text search |
| MinIO | S3-compatible object storage для вложений |
| Keycloak | OIDC identity и federation boundary |

## Что уже реализовано в platform foundation

Backend содержит существенный фундамент для:

- Service Desk work items;
- Change Management;
- Problem Management;
- CMDB;
- Asset Management;
- Knowledge Base;
- Service Catalog;
- metadata/object definitions;
- dynamic forms;
- workflow engine;
- automation rules;
- RBAC / authorization;
- SLA;
- audit trail;
- transactional outbox;
- PostgreSQL-backed notifications;
- OpenSearch-backed search abstraction;
- S3-compatible attachment storage abstraction;
- AI Gateway / Copilot boundary;
- OpenAPI;
- health/actuator endpoints.

PR #19 (`production depth wave15`) добавил, среди прочего:

- PostgreSQL-backed notifications;
- live audit API;
- watchers и related links в Service Desk;
- связи work-item ↔ CI;
- escalation и reopen;
- редактирование CMDB relations, orphan detection и multi-hop impact;
- Problem resolution gates;
- Change schedule conflicts;
- CAB votes API;
- PostgreSQL-backed workload reports;
- live write/publish для Knowledge;
- create paths для Asset и CMDB;
- live read APIs для SLA / automation / workflow / RBAC administration;
- production safety guard против небезопасного dev authentication;
- усиленные content-signature проверки вложений;
- расширенные Flyway migrations и permissions.

Эта функциональность уже находится в `main`, но release acceptance требует проверки в полном live stack.

## Главные оставшиеся пробелы

Основные незакрытые задачи сейчас связаны не с количеством экранов, а с productization и production proof:

- единый one-command Docker runtime;
- обязательный live CI на self-hosted runner;
- production identity и AD/LDAP federation;
- production frontend architecture и design system;
- полный live Service Desk;
- качественный User Portal и Service Catalog;
- полноценная no-code Administration Studio;
- enterprise-depth для CMDB/Asset;
- глубокий Problem/Change/CAB/Knowledge governance;
- Integration Hub и production connectors;
- white-label/rebranding;
- reporting, observability, backup/restore и performance qualification;
- security, HA и финальная release qualification.

## Master Roadmap

Авторитетный roadmap — **Issue #23**:

**`[MASTER ROADMAP] Vox ITSM — ServiceNow depth + JSM usability + Naumen enterprise practicality`**

Порядок этапов и dependency gates из #23 имеют приоритет.

### Обязательный порядок выполнения

```text
#20  Runtime Foundation
  ↓
#22  Production Identity  +  #34 Frontend Product Foundation
  ↓
#24  Service Desk Core
  ↓
#25  User Portal + Service Catalog  +  #26 Administration Studio
  ↓
#27  CMDB + Asset Management  +  #28 Advanced ITSM
  ↓
#29  Enterprise Integration Hub
  ↓
#30  Branding + Productization
  ↓
#31  Analytics + Operations
  ↓
#33  Security + HA + Release Qualification
  ↓
#21  Final production-readiness gate
```

`#32` AI/Copilot запускается только после того, как deterministic core станет достаточно надёжным. AI не должен блокировать первый production release, если отдельно не включён в release scope.

## Этапы разработки

| Issue | Stage | Назначение |
| --- | --- | --- |
| #20 | 0 | Единый full-stack Docker runtime и self-hosted live CI |
| #22 | 1 | AD/LDAP federation, SSO, MFA, production Keycloak, enterprise RBAC |
| #34 | 1.5 | Production frontend architecture, design system и общая UX foundation |
| #24 | 2 | Production Service Desk operator workspace и полный ticket lifecycle |
| #25 | 3 | User Portal и Service Catalog |
| #26 | 4 | No-code Administration Studio |
| #27 | 5 | Enterprise CMDB и Asset Management |
| #28 | 6 | Problem, Change/CAB, Knowledge и governance depth |
| #29 | 7 | Integration Hub — AD, 1C, Bitrix24, email, REST/webhooks, monitoring и будущие connectors |
| #30 | 8 | White-label, rebranding, localization и organization boundaries |
| #31 | 9 | Reporting, analytics, observability, backup/restore и performance |
| #32 | 10 | Governed AI Copilot и intelligent automation |
| #33 | 11 | Security, HA, DR и финальная release qualification |
| #21 | Final gate | Production-readiness acceptance и evidence |
| #23 | Master | Product benchmark, dependency gates и execution order |

## Целевая enterprise identity архитектура

Аутентификация должна проходить через Keycloak/OIDC:

```text
Active Directory / LDAP / Entra ID / external IdP
                      ↓
                   Keycloak
                      ↓ OIDC / PKCE
              frontend / backend
                      ↓
                  ITSM RBAC
```

Production-требования:

- AD/LDAP federation по LDAPS;
- детерминированный user/group mapping;
- AD group → ITSM role mapping;
- MFA для привилегированных ролей;
- строгая проверка JWT issuer/audience/expiry;
- production Keycloak с persistent storage;
- отсутствие demo credentials и fixed secrets;
- break-glass admin procedure;
- audit identity/role изменений.

## Целевая интеграционная архитектура

Vox ITSM не должен превращаться в набор жёстко прошитых point-to-point интеграций.

Stage #29 создаёт полноценный Integration Hub со стабильными connector contracts, retries, idempotency, field mapping, execution history, diagnostics и secure secret handling.

Целевые направления интеграции:

- Active Directory / LDAP;
- 1C;
- Bitrix24;
- inbound/outbound email;
- generic REST и webhooks;
- monitoring/event sources класса Zabbix/Prometheus;
- расширяемость для Teams, Telegram, Slack, телефонии и других enterprise systems.

Customer-specific schemas должны настраиваться через mapping, а не вшиваться в domain model платформы.

## Branding и white-label

Ребрендинг должен выполняться без пересборки frontend images.

Целевая конфигурация включает:

- product/company name;
- logos;
- favicon/app icon;
- primary/secondary/accent colors;
- portal/login hero assets;
- light/dark/high-contrast variants;
- email branding;
- footer/legal/support links;
- localized terminology/content;
- custom domains через поддерживаемую deployment-конфигурацию.

Один и тот же central design-token source должен использоваться в Operator Workspace, User Portal и Administration Studio.

## Как запускать проект сейчас

Репозиторий **ещё не предоставляет проверенный one-command production-shaped runtime**.

Текущую инфраструктуру можно поднять из корня репозитория:

```bash
docker compose up -d
```

Не следует считать отдельно собранные `vox-itsm-backend-check` и `vox-itsm-frontend-check` полноценным deployment.

Если backend падает с ошибкой вида:

```text
Connection to host.docker.internal:15432 refused
SQL State: 08001
```

это признак устаревшей deployment-конфигурации. Целевой Compose runtime должен использовать internal service DNS, например `postgres:5432`.

Issue #20 отвечает за реализацию целевого пути:

```bash
docker compose up -d --build
```

## CI и тестирование

Текущий CI обеспечивает быстрый feedback через backend tests, frontend typecheck/build и mock-mode Playwright smoke.

Этого недостаточно для release qualification.

Целевой pipeline требует обязательного **live full-stack E2E на self-hosted GitHub Actions runners** с Docker Engine и Docker Compose v2.

Live gate должен проверять как минимум:

- clean PostgreSQL startup;
- полный Flyway chain;
- health backend/frontend;
- Keycloak/OIDC;
- RabbitMQ;
- Redis, если включён;
- OpenSearch;
- MinIO и bucket initialization;
- live Service Desk lifecycle;
- notifications и audit;
- attachments;
- persistence после restart;
- safe cleanup;
- сохранение diagnostics/logs при failure.

## Cross-cutting Definition of Done

Каждый этап должен, где применимо, обеспечивать:

- server-side authorization;
- server-side business-rule enforcement;
- PostgreSQL persistence для transactional state;
- безопасные Flyway migrations;
- auditability;
- отсутствие mock/in-memory production-critical paths;
- корректные loading/empty/error/degraded UI states;
- русский интерфейс как основной и полноценную i18n architecture;
- keyboard accessibility и корректный focus behavior;
- realistic live integration tests;
- self-hosted CI там, где требуется полный Docker stack;
- документацию и troubleshooting;
- критический UX review относительно benchmark из #23.

## Production-readiness rules

Vox ITSM нельзя называть production-ready, пока:

- #20 не закрыт с полным runtime evidence;
- обязательные roadmap stages для release scope не закрыты;
- enterprise identity/AD не квалифицированы для production;
- Service Desk и User Portal не работают end-to-end в live mode;
- администраторы не могут настраивать release-critical behavior без source-code/SQL;
- production-critical integrations не доказаны;
- данные не переживают restart и поддерживаемые failure scenarios;
- backup/restore и upgrade paths не протестированы;
- не устранены Critical/High security findings;
- не определены performance/capacity assumptions;
- не пройден browser/accessibility acceptance;
- mandatory self-hosted live CI не зелёный;
- не пройден #33;
- #21 не закрыт на конкретном протестированном release commit.

## Структура репозитория

```text
ITSM/
├── backend/
├── frontend/
├── docs/
├── infra/
├── scripts/
├── docker-compose.yml
├── AGENTS.md
├── INSTRUCTIONS.md
├── README.md
└── README.ru.md
```

## Ключевые ссылки проекта

- **#23** — master roadmap и mandatory execution order;
- **#20** — blocker полного Docker runtime;
- **#22** — production identity / AD / MFA;
- **#34** — production frontend foundation;
- **#24** — Service Desk Core;
- **#25** — User Portal + Service Catalog;
- **#26** — Administration Studio;
- **#29** — Enterprise Integration Hub;
- **#30** — branding/productization;
- **#33** — финальная production qualification;
- **#21** — финальный release gate;
- `INSTRUCTIONS.md` — implementation requirements и Definition of Done;
- `AGENTS.md` — collaboration и ownership rules;
- `docs/architecture/` — architecture decisions;
- `docs/security/` — security requirements;
- `docs/ops/` — runtime/operations documentation;
- `docs/ux/` — UX/design materials.

## Ближайший приоритет

Следующая обязательная задача — **Issue #20**.

До доказательства runtime foundation не следует расширять product surface. Ближайшая последовательность:

1. включить backend + frontend + инфраструктуру в один Compose project;
2. заменить host-based service communication на Compose DNS;
3. реализовать health/readiness и dependency ordering;
4. доказать clean Flyway startup и persistence после restart;
5. провести реальный live smoke flow;
6. сделать full-stack live CI обязательным на self-hosted runners;
7. приложить точный acceptance evidence и закрыть #20 только после прохождения всех критериев.

## Финальная цель

Vox ITSM должен оцениваться по работающим enterprise journeys, а не по количеству реализованных страниц.

Целевой результат — платформа, которая:

- достаточно глубока для enterprise process management;
- быстрее и дружелюбнее для операторов, чем традиционные тяжёлые ITSM-системы;
- проста и привлекательна для пользователей;
- удобна администраторам;
- интегрируется с корпоративными системами;
- поддерживает ребрендинг;
- безопасна;
- наблюдаема;
- восстанавливаема;
- конфигурируется без постоянного участия разработчиков.

> **Vox ITSM = глубина ServiceNow + удобство JSM + enterprise-практичность Naumen.**
