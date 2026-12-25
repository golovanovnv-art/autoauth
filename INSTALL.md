# AutoAuth 0.9.3 — Installation / Установка

[English](#english) · [Русский](#русский)

- [Chromium ZIP](https://github.com/golovanovnv-art/autoauth/releases/download/v0.9.3/AutoAuth-chromium-v0.9.3.zip)
- [Firefox ZIP](https://github.com/golovanovnv-art/autoauth/releases/download/v0.9.3/AutoAuth-firefox-v0.9.3.zip)
- [SHA256SUMS.txt](https://github.com/golovanovnv-art/autoauth/releases/download/v0.9.3/SHA256SUMS.txt)

## Русский

### Google Chrome (127 и новее)

1. Скачайте Chromium ZIP по ссылке выше.
2. Распакуйте архив в постоянную папку, например C:\AutoAuth.
3. Введите chrome://extensions/ в адресной строке.
4. Включите «Режим разработчика».
5. Нажмите «Загрузить распакованное расширение».
6. Выберите папку, содержащую manifest.json.
7. Откройте меню расширений (значок пазла) и закрепите AutoAuth.

Не удаляйте и не перемещайте папку. Автоматические обновления при такой установке не предусмотрены.

### Opera, Opera GX, Microsoft Edge, Brave, Vivaldi и Chromium

Для каждого из этих настольных браузеров используется один и тот же Chromium ZIP.

| Браузер | Адрес страницы расширений | Кнопка установки |
| --- | --- | --- |
| Opera / Opera GX | `opera://extensions/` | Загрузить распакованное расширение |
| Microsoft Edge | `edge://extensions/` | Загрузить распакованное |
| Brave | `brave://extensions/` | Load unpacked |
| Vivaldi | `vivaldi://extensions/` | Load unpacked |
| Chromium | `chrome://extensions/` | Load unpacked |

1. Скачайте Chromium ZIP и распакуйте в постоянную папку.
2. Откройте адрес из таблицы в выбранном браузере.
3. Включите режим разработчика (Developer mode).
4. Нажмите кнопку загрузки распакованного расширения и выберите папку с manifest.json.
5. Убедитесь, что AutoAuth включён, и закрепите значок через меню расширений, если доступно.

В Edge переключатель режима разработчика может находиться слева; в Opera и Vivaldi — в верхней части страницы. Названия кнопок зависят от языка и версии браузера.

Opera проверялась на предыдущей версии AutoAuth. Совместимость 0.9.3 с Opera GX, Edge, Brave, Vivaldi и отдельным Chromium пока не подтверждена. Используйте актуальный браузер с поддержкой необходимых API Manifest V3.

### Яндекс Браузер

Рекомендуемый путь — установка из Chrome Web Store или Opera Add-ons после публикации AutoAuth. Откройте меню → Расширения → каталог расширений и найдите AutoAuth от Nikpole. Текущий ZIP не является готовым CRX3-пакетом; ручная установка и совместимость не подтверждены.

### Safari и мобильные браузеры

Отдельной сборки Safari нет. Мобильные браузеры не тестировались; настольные ZIP не следует считать официально поддерживаемыми мобильными сборками.

### Документация браузеров

- [Opera](https://help.opera.com/en/extensions/testing/)
- [Vivaldi](https://help.vivaldi.com/desktop/appearance-customization/extensions/)
- [Яндекс Браузер](https://yandex.com/support/browser/en/personalization/extension.html)


### Firefox (140 и новее)

1. Скачайте Firefox ZIP.
2. Откройте about:debugging#/runtime/this-firefox.
3. Нажмите «Загрузить временное дополнение».
4. Выберите ZIP-файл или manifest.json из распакованного архива.

Это временная установка для тестирования: после перезапуска Firefox дополнение удаляется. Для постоянной установки дождитесь подписанной версии.

### Первое использование

1. Откройте AutoAuth и добавьте аккаунт: название, логин и пароль.
2. Сохраните аккаунт и откройте нужный сайт.
3. Откройте AutoAuth и проверьте адрес назначения и предупреждение HTTP до выбора аккаунта.
4. Нажмите на аккаунт: заполнение выполняется без дополнительного подтверждения. HTML-форму отправьте самостоятельно.

Если адрес не отображается или браузер показывает страницу ошибки, откройте рабочую страницу авторизации и заново откройте AutoAuth.

### Обновление и переход в магазин

Сначала экспортируйте все аккаунты с паролем защиты. При ручном обновлении замените файлы в прежней папке и нажмите «Обновить» на карточке расширения. При переходе на магазинную версию импортируйте резервную копию и проверьте аккаунты перед удалением старого расширения.

### Безопасность

Локальное хранилище не шифруется AutoAuth. Используйте HTTPS, где возможно. Экспорт без пароля содержит открытые данные. Не отправляйте пароли и резервные копии в сообщения об ошибках. Широкий доступ к сайтам нужен для обнаружения форм и авторизации. На управляемых компьютерах ручная установка может быть запрещена администратором.

## English

### Google Chrome (127 or later)

1. Download the Chromium ZIP above.
2. Extract it to a permanent folder.
3. Open chrome://extensions/ in the address bar.
4. Enable Developer mode.
5. Click Load unpacked.
6. Select the folder containing manifest.json.
7. Pin AutoAuth from the extensions menu.

Keep the folder in place. Manual installations do not update automatically.

### Opera, Opera GX, Microsoft Edge, Brave, Vivaldi and Chromium

Use the same Chromium ZIP for these desktop browsers.

| Browser | Extensions page | Install button |
| --- | --- | --- |
| Opera / Opera GX | `opera://extensions/` | Load unpacked extension |
| Microsoft Edge | `edge://extensions/` | Load unpacked |
| Brave | `brave://extensions/` | Load unpacked |
| Vivaldi | `vivaldi://extensions/` | Load unpacked |
| Chromium | `chrome://extensions/` | Load unpacked |

1. Download and extract the Chromium ZIP to a permanent folder.
2. Open the extensions page listed above.
3. Enable Developer mode.
4. Click the unpacked installation button and select the folder containing manifest.json.
5. Ensure AutoAuth is enabled and pin its icon if available.

In Edge the developer toggle may be in the sidebar; in Opera and Vivaldi it is typically near the top. Labels may vary by version and language.

Opera was tested with an earlier AutoAuth version. AutoAuth 0.9.3 compatibility with Opera GX, Edge, Brave, Vivaldi and standalone Chromium has not been verified. Use an up-to-date browser with the required Manifest V3 APIs.

### Yandex Browser

Prefer installation from Chrome Web Store or Opera Add-ons once AutoAuth is published there. Open Menu → Extensions → extension catalog and look for AutoAuth by Nikpole. The current ZIP is not a ready-to-install CRX3 package; manual installation and compatibility remain unverified.

### Safari and mobile browsers

No Safari build is available. Mobile browsers have not been tested; desktop ZIPs are not officially supported mobile builds.

### Browser documentation

- [Opera](https://help.opera.com/en/extensions/testing/)
- [Vivaldi](https://help.vivaldi.com/desktop/appearance-customization/extensions/)
- [Yandex Browser](https://yandex.com/support/browser/en/personalization/extension.html)


### Firefox (140 or later)

1. Download the Firefox ZIP.
2. Open about:debugging#/runtime/this-firefox.
3. Select Load Temporary Add-on.
4. Choose the ZIP or the extracted manifest.json.

This is a temporary test installation, removed when Firefox restarts. Wait for a signed version for permanent installation.

### First use

1. Open AutoAuth and add an account with a name, username and password.
2. Save it and open the intended website.
3. Open AutoAuth and verify the destination and HTTP warning before selecting an account.
4. Select the account to autofill without an additional confirmation. Submit HTML forms yourself.

If no destination is shown or the browser displays an error page, open the working login page and reopen AutoAuth.

### Updating and switching to a store version

Export all accounts with password protection first. For manual updates, replace files in the existing folder and reload the extension. When switching to a store version, import the backup and verify accounts before removing the old extension.

### Security

AutoAuth does not encrypt local credential storage. Prefer HTTPS. Exports without passwords contain plaintext credentials. Never attach credentials or backups to issue reports. Broad site access supports form detection and authentication. Managed browsers may prohibit manual installation.

[License](LICENSE) · [Privacy](PRIVACY.md) · [Issues](https://github.com/golovanovnv-art/autoauth/issues)
