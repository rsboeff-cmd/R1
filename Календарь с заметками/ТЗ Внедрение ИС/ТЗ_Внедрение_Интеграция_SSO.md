# Техническое задание: Подключение единого входа (SSO)

## 1. Цель
Интегрировать LifeFlow с корпоративными системами аутентификации.

## 2. Поддерживаемые протоколы
- OIDC (OpenID Connect) — приоритет
- SAML 2.0
- LDAP (Active Directory)

## 3. Параметры настройки OIDC (пример для Keycloak)
```yaml
OIDC_CLIENT_ID: lifeflow
OIDC_CLIENT_SECRET: <secret>
OIDC_DISCOVERY_URL: https://keycloak.company.com/auth/realms/master/.well-known/openid-configuration
OIDC_SCOPES: openid profile email
```
[← Вернуться к содержанию](./Содержание%20ТЗ%20внедрение.md) | [➡ Следующий файл](./ТЗ_Внедрение_Обучение_Пользователей.md)