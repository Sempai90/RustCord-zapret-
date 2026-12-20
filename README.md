# RustCord + Zapret
Неофициальная сборка для Windows x64 на основе RustCord 0.4.51-beta.1. Установщик содержит клиент, управление Zapret и автоподбор стратегии перед открытием окна входа. Для запуска сетевого фильтра Windows запросит права администратора.

Проверены сборка и содержимое установщика. Вход в аккаунт, регистрация и голосовые каналы тестировались. Автоподбор проверяет доступность API Discord.

## Исходные проекты

- [RustCord](https://github.com/VRonGitHub/RustCord/tree/d991045ff66cb505406a5b6ec7c4b905bedb8d85), PolyForm Noncommercial 1.0.0. См. LICENSE-RustCord.txt и THIRD_PARTY_NOTICES.md.
- [Flowseal](https://github.com/flowseal/zapret-discord-youtube/tree/25e5ea9d7ac0938bbfbce8e13537cb15f14d227e), MIT. См. LICENSE-Flowseal.txt.

Required Notice: Copyright (c) 2026 VRonGitHub (https://github.com/VRonGitHub/RustCord)

## Как собрать из исходников

Возьмите RustCord по указанной ревизии и скопируйте поверх него содержимое архива с изменениями, сохраняя пути. В корне проекта скомпилируйте вспомогательный EXE из Filter.cs с помощью компилятора .NET Framework 4.x:

    csc.exe /target:winexe /platform:x64 /out:Filter.exe /r:System.IO.Compression.dll /r:System.IO.Compression.FileSystem.dll /resource:filter.zip Filter.cs

Запустите штатный build-installer.cmd в командной строке разработчика Visual Studio x64 с Rust, CMake, NASM и libclang. Архив filter.zip содержит снимок Flowseal. Из сценариев general*.bat убраны вызовы проверки обновлений и изменения глобальной настройки TCP.
