# Репозитории и интеграции

Практика по Git, веткам и REST API. Ноутбук `rest_api_demo.ipynb` запрашивает фильм через OMDb и выводит отдельные поля JSON.

## Запуск

1. Получите личный API-ключ на [OMDb API](https://www.omdbapi.com/apikey.aspx).
2. Создайте окружение и установите зависимости: `python3 -m venv .venv`, затем `.venv/bin/python -m pip install -r requirements.txt`.
3. Откройте ноутбук в VS Code и выберите ядро `.venv`.
4. В `master` ключ вводится скрыто через `getpass`. В `env-feature` создайте локальный `.env` по образцу `.env.example`.
5. Выполните ячейки сверху вниз. Для новой попытки перезапустите ядро.

Ветка `movie-output-feature` добавляет вывод актёров и объединяется с `master`. Ветка `env-feature` хранит вариант с чтением ключа из `.env` и остаётся отдельной.
