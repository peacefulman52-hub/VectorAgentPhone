# СБИС — пространство знаний для Android

Мобильный APK находится в GitHub Actions artifact после успешной сборки workflow **Build Saby Knowledge Android APK**.

Исходники автономного Android-проекта упакованы в `source.tar.xz.b64.part*` для безопасной передачи через GitHub Contents API. Workflow собирает проект с Android Gradle Plugin 9.5.0, Gradle 9.6.0 и JDK 17.

Сборка debug APK подходит для прямой установки на Android. Перед рабочим внедрением проверьте приложение на своих устройствах, доступность локальной Wi-Fi/VPN-сети и процедуру резервного копирования.
