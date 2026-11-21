# Возможности

## Сетевое сканирование

### TCP-сканер портов
- Многопоточное сканирование (10–500 потоков)
- Захват баннеров и определение версий сервисов
- Stealth-режим: подмена исходящего порта (53, 80, 443), обход файрволов
- Маршрутизация через прокси

### UDP-сканирование
Покрывает ключевые UDP-сервисы: DNS (53), NTP (123), SNMP (161/162), mDNS (5353), TFTP (69), DHCP (67/68), NetBIOS (137), SSDP/UPnP (1900).

### Определение сервисов и fingerprinting
- Определение ОС по TTL и баннерам
- Пассивный fingerprinting (Nmap-стиль)
- Обнаружение CDN, WAF, Cloudflare
- Детектор IoT-устройств и IP-камер (RTSP, ONVIF) *(в разработке)*
- Детектор контейнеров (Docker, Kubernetes)
- Определение Identity Providers (Keycloak и др.)

## Реконгносировка

### Пассивная реконгносировка
- HTTP-заголовки, статус, финальный URL
- Meta-теги, email-адреса на странице
- `robots.txt`, `sitemap.xml`
- Fingerprint фавикона (SHA-256)
- Аудит флагов cookie
- Парсинг CSP-заголовка
- CSRF-токен

### Subdomain Enumeration
- **Пассивно**: Certificate Transparency logs (crt.sh, до 500 записей)
- **Активно**: DNS brute-force по встроенному вордлисту (~80 ключевых слов: www, api, admin, vpn, k8s, redis, grafana…)
- Поддержка кастомного вордлиста
- DNS-верификация всех найденных поддоменов

### DNS и сеть
- DNS Zone Transfer (AXFR)
- WHOIS Lookup
- ASN Lookup
- Traceroute с визуализацией топологии (граф hop→hop)
- HTTP/2 и HTTP/3 Detection

### SSL/TLS Audit
- Обнаружение устаревших протоколов (SSLv2, SSLv3, TLS 1.0/1.1)
- Обнаружение слабых шифров (NULL, EXPORT, RC4, DES, 3DES, MD5)
- Анализ цепочки сертификатов: истёкшие, самоподписанные, истекающие в течение 30 дней
- Heartbleed checker

## Веб-уязвимости

| Модуль | Описание |
|--------|----------|
| SQL Injection | Полный скан с кастомными payload-листами, извлечение метаданных БД |
| XSS (Reflected) | Скан на цели и на эндпоинтах из JS-анализа |
| CORS Misconfiguration | Проверка CORS-политик |
| SSRF | Out-of-band детектор с локальным callback-сервером |
| XXE | XML External Entity |
| SSTI | Server-Side Template Injection |
| Path Traversal / LFI | Обход директорий |
| Command Injection | Инъекция команд |
| HTTP Request Smuggling | Контрабанда HTTP-запросов |
| Host Header Injection | Инъекция в Host-заголовок |
| IDOR Fuzzer | Перебор идентификаторов |
| NoSQL Injection | MongoDB и др. |
| Cache Poisoning | Отравление кэша |
| Race Condition | Состояние гонки |
| Mass Assignment | Массовое присвоение |
| CRLF Injection | Инъекция CRLF |
| OAuth/OIDC Misconfiguration | Ошибки конфигурации OAuth |
| Prototype Pollution | Загрязнение прототипа (JS) |
| Business Logic Audit | Аудит бизнес-логики |
| Rate Limit Audit | Проверка ограничений частоты запросов |
| Sensitive Data Exposure | Утечка чувствительных данных |
| Clickjacking | Проверка X-Frame-Options |
| Security Headers Audit | Аудит заголовков безопасности |
| HTTP Methods Enumeration | Перечисление HTTP-методов |
| WAF Bypass Test | Попытки обхода WAF |
| Subdomain Takeover | Перехват поддоменов |

## API и специализированные сканы

- **GraphQL** — introspection и анализ схемы
- **OpenAPI/Swagger** — API Security Mode по спецификации
- **WebSocket** — детектор и аудит безопасности
- **Directory Bruteforcer** — перебор путей
- **Param Miner** — обнаружение скрытых HTTP-параметров
- **Authenticated Crawl** — краулинг с аутентификацией (Basic, Bearer, Digest, Form, OAuth2, NTLM)
- **HAR/Postman Parser** — импорт трафика из HAR-файлов и коллекций Postman
- **Cloud Metadata Probe** — проверка метаданных облачных инстансов (AWS, GCP, Azure)

## CVE и уязвимости

- **CVE Lookup** — локальный кэш, запросы к NVD 2.0 API с CVSS v3-оценкой
- **EPSS Scoring** — вероятность эксплуатации CVE в течение 30 дней
- **CISA KEV** — список реально эксплуатируемых уязвимостей
- **Service Misconfiguration** — Redis, MongoDB, Elasticsearch, Docker
- **Container Exposure** — Docker API, Kubernetes API, Kubelet, etcd

## Планировщик и история

- **Scan Scheduler** — повторяющиеся сканы с заданным интервалом
- **Scan History** — хранение истории сканов
- **Scan Diff** — сравнение текущих результатов с ранее сохранёнными в XML
