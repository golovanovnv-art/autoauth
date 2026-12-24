# AutoAuth 0.9.2 — Installation / Установка

[English](#english) · [Русский](#русский)

- [Chromium ZIP](https://github.com/golovanovnv-art/autoauth/releases/download/v0.9.2/AutoAuth-chromium-v0.9.2.zip)
- [Firefox ZIP](https://github.com/golovanovnv-art/autoauth/releases/download/v0.9.2/AutoAuth-firefox-v0.9.2.zip)
- [SHA256SUMS.txt](https://github.com/golovanovnv-art/autoauth/releases/download/v0.9.2/SHA256SUMS.txt)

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

Для Opera используйте opera://extensions/. Для Edge — edge://extensions/, для Brave — brave://extensions/. Совместимость Edge и Brave пока не подтверждена.

### Firefox (140 и новее)

1. Скачайте Firefox ZIP.
2. Откройте about:debugging#/runtime/this-firefox.
3. Нажмите «Загрузить временное дополнение».
4. Выберите ZIP-файл или manifest.json из распакованного архива.

Это временная установка для тестирования: после перезапуска Firefox дополнение удаляется. Для постоянной установки дождитесь подписанной версии.

### Первое использование

1. Откройте AutoAuth и добавьте аккаунт: название, логин и пароль.
2. Сохраните аккаунт и откройте нужный сайт.
3. Выберите аккаунт в AutoAuth и проверьте адрес назначения.
4. Подтвердите заполнение. Для HTML-форм отправьте форму самостоятельно.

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

For Opera use opera://extensions/, for Edge use edge://extensions/, and for Brave use brave://extensions/. Edge and Brave compatibility has not been verified.

### Firefox (140 or later)

1. Download the Firefox ZIP.
2. Open about:debugging#/runtime/this-firefox.
3. Select Load Temporary Add-on.
4. Choose the ZIP or the extracted manifest.json.

This is a temporary test installation, removed when Firefox restarts. Wait for a signed version for permanent installation.

### First use

1. Open AutoAuth and add an account with a name, username and password.
2. Save it and open the intended website.
3. Select the account and verify the destination.
4. Confirm autofill. Submit HTML forms yourself.

### Updating and switching to a store version

Export all accounts with password protection first. For manual updates, replace files in the existing folder and reload the extension. When switching to a store version, import the backup and verify accounts before removing the old extension.

### Security

AutoAuth does not encrypt local credential storage. Prefer HTTPS. Exports without passwords contain plaintext credentials. Never attach credentials or backups to issue reports. Broad site access supports form detection and authentication. Managed browsers may prohibit manual installation.

[License](LICENSE) · [Privacy](PRIVACY.md) · [Issues](https://github.com/golovanovnv-art/autoauth/issues)
