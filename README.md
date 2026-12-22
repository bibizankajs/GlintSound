# GlintSound
Лёгкий неофициальный SoundCloud-плеер для Windows на Tauri v2. Эквалайзер, тексты, Discord RPC, статистика и кэш
## Что умеет
- Быстрая работа и маленький вес установщика (~2.6 МБ)
- Эквалайзер и локальный LRU-кэш треков
- Тексты песен
- Discord RPC
- Локальная статистика прослушиваний (мини-Wrapped)
- Мини-плеер и трей
- Русский и английский интерфейс (переключается в настройках)
- Автообновления через GitHub Releases

## Установка
Скачай последний `GlintSound_*_x64-setup.exe` из раздела [Releases](../../releases) и установи.
## Требования (Windows 10/11)
    winget install OpenJS.NodeJS.LTS
    winget install Rustlang.Rustup
    winget install Microsoft.VisualStudio.2022.BuildTools --override "--add Microsoft.VisualStudio.Workload.VCTools --includeRecommended --passive"
WebView2 в Windows 11 уже есть. Если `link.exe` не найден, доустановите в Build Tools нагрузку «Разработка классических приложений на C++».
