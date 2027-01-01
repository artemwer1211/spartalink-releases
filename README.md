# SpartaLink releases

Готовые сборки SpartaLink Server (теги `v*`) и приложение Android (теги `android-v*`).

## Установка сервера

На чистом Linux VPS от root (нужен `curl`):

```sh
bash <(curl -fsSL https://github.com/artemwer1211/spartalink-releases/releases/latest/download/install.sh)
```

Автоматическая установка без вопросов:

```sh
bash <(curl -fsSL https://github.com/artemwer1211/spartalink-releases/releases/latest/download/install.sh) install --non-interactive
```

Контрольные суммы находятся в `SHA256SUMS` каждого серверного релиза.
