# intro-profession

Ноутбук `rest_api_demo.ipynb` ищет фильм через OMDb API, показывает ответ JSON и выводит название, год, жанр, режиссёра, рейтинг и актёров.

Для запуска нужен ключ [OMDb](https://www.omdbapi.com/apikey.aspx). Создайте окружение командой `python3 -m venv .venv`, установите библиотеки командой `.venv/bin/python -m pip install requests ipykernel`, затем откройте ноутбук и выберите ядро `.venv`.

В `master` ключ вводится при запуске. Изменение с выводом актёров сделано в `movie-output-feature` и влито в `master`. В `env-feature` ключ читается из локального файла `.env` в формате `OMDB_API_KEY=ваш_ключ`. Для этого установите `.venv/bin/python -m pip install python-dotenv`. Файл `.env` исключён из Git.
