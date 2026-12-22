# skam

Неофициальный клиент мессенджера MAX для старых Android-устройств.

- **Минимальный Android:** 4.1 (API 16)
- Без AndroidX, без Compose, без Ktor — только фреймворковые API + OkHttp 3.12
- Протокол: мобильный (сырой TLS + MessagePack), вход по номеру + SMS

> Дисклеймер. Сторонний клиент, не связанный с владельцами MAX.
> Использование может нарушать условия сервиса. Публикуется как есть.

## Сборка
./gradlew :app:assembleDebug
./gradlew :app:testDebugUnitTest

## Атрибуция
Основан на [Авенариусе](https://github.com/eizemazal/avenarius).