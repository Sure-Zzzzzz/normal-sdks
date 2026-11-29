# Changelog - smart-redis-limiter-management-policy-mutation-aksk-resttemplate-client-starter 1.1.1

## [1.1.1] - 2026-11-27

### Dependencies

- AKSK RestTemplate 底座升级到 3.1.1，级联 SmartCache 2.2.1。

### Compatibility

- 公开 API、配置键、错误语义和业务调用契约不变。
- 旧版本固定坐标继续可用；升级时只需替换本模块固定坐标。

### Validation

- Spring Boot 2.7.9 / Java 8 全量回归通过：`13` tests、`0` skipped、`0` failures、`0` errors；已核对 JUnit XML。
