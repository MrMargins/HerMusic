# HerMusic

Версия 0.0.6 F1

Веб-плеер в одном HTML-файле. Без сборки и зависимостей для установки.

## Возможности
- Поиск: Audius, Jamendo, Wikimedia, Internet Archive, радио
- YouTube (нужен свой API-ключ) и Spotify (нужны Client ID и Premium)
- Встроенные плееры по ссылке: Spotify, SoundCloud, Apple Music, Deezer, Яндекс Музыка
- Свои файлы, «Любимое», история, очередь, таймер сна
- Управление из уведомлений, темы и настройки

## Запуск
Откройте `index.html` в браузере. Для YouTube и Spotify нужен https.

### GitHub Pages
Settings → Pages → Deploy from a branch → `main` → `/ (root)`.

## Ключи
- YouTube: console.cloud.google.com → YouTube Data API v3 → API key. Вставьте в настройках.
- Spotify: developer.spotify.com → приложение → Redirect URI = адрес плеера. Client ID вводится в окне «Аккаунты».

Ключи хранятся только в браузере. Не добавляйте их в код.

## Обновления
Плеер сравнивает свою версию с `version.json` в репозитории. Чтобы выпустить новую:
1. Измените `VERSION` в `index.html`.
2. Загрузите `index.html`.
3. Затем запишите тот же номер в `version.json`.

## Лицензия
MIT (только код). Музыка и обложки принадлежат их правообладателям; соблюдайте условия сервисов.
