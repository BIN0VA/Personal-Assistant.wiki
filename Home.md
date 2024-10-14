# Development

**Note:** The Docker command is optional since the project can work with `SQLite` when environment variables for `PostgreSQL` are not defined.

```bash
$ git clone git@github.com:BIN0VA/Personal-Assistant.git
$ cd Personal-Assistant
$ docker compose up -d
$ poetry export --without-hashes --format=requirements.txt > personal_assistant/requirements.txt
$ django-admin startproject personal_assistant
$ cd personal_assistant
$ python manage.py startapp pa_core
$ python manage.py startapp pa_user
$ python manage.py startapp pa_contacts
$ python manage.py startapp pa_note
$ python manage.py startapp pa_news
$ python manage.py startapp pa_tag
$ python manage.py startapp pa_file
$ python manage.py makemigrations
$ python manage.py collectstatic
```
