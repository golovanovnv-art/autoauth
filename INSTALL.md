# Installation / Установка

Download only official archives from [Releases](https://github.com/golovanovnv-art/autoauth/releases) once published. Back up accounts before updating.

## Chromium / Chrome, Edge
Extract the browser ZIP to a permanent folder. Open `chrome://extensions` (Edge: `edge://extensions`), enable Developer mode, select Load unpacked and choose the folder containing manifest.json. For updates retain the existing folder and reload the extension.

Распакуйте архив в постоянную папку, откройте страницу расширений, включите режим разработчика, нажмите «Загрузить распакованное расширение» и выберите папку с manifest.json. При обновлении сохраните прежнюю папку и перезагрузите расширение.

## Firefox
Extract the ZIP, open `about:debugging#/runtime/this-firefox`, choose Load Temporary Add-on and select manifest.json. Temporary installation is removed when Firefox restarts. Permanent installation requires a signed package.

Распакуйте архив, откройте `about:debugging#/runtime/this-firefox`, нажмите «Загрузить временное дополнение» и выберите manifest.json. После перезапуска Firefox временное дополнение удаляется. Для постоянной установки нужна подписанная сборка.

## Security / Безопасность
Local credential storage is not encrypted by AutoAuth. Use HTTPS where possible. Do not share exports or credentials in issue reports. / Локальное хранилище не шифруется AutoAuth. Используйте HTTPS, где возможно. Не прикладывайте пароли и экспорт к сообщениям об ошибках.
