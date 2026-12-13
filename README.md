# Вакансии и отклики

Мой дипломный проект в колледже и первая попытка в Django 👋

Хотелось пройти весь путь одного резюме. Вот человек нашёл вакансию в своём городе, прикрепил файл и нажал «Отправить». А что дальше? В этом проекте отклик попадает в админку, а рекрутеру в Telegram прилетает «Новый тикет!».

**Python · Django 4.2.1 · SQLite · python-telegram-bot 20.3**

## Как это работает

| Кто | Что можно сделать |
| --- | --- |
| Соискатель | Выбрать регион, посмотреть зарплату, условия и требования, оставить контакты и прикрепить резюме в формате `.docx`. |
| Рекрутер | Добавлять и скрывать вакансии в каталоге, искать отклики по имени, фильтровать их по вакансии и отмечать решение по кандидату. |

У отклика три статуса — **Новый отклик → В процессе рассмотрения → Закрытый отклик**. В админке отклики называются «Тикеты».

## Запуск на своём компьютере

Проверял на Python 3.12.7 с чистой базой и тестовыми данными. Для локального запуска в PowerShell выполни команды ниже.

```powershell
git clone https://github.com/iamshiro/recruiting_service.git
cd recruiting_service
python -m venv ../recruit-env
../recruit-env/Scripts/python.exe -m pip install -r requirements.txt
```

<details>
<summary>Linux и macOS</summary>

```bash
git clone https://github.com/iamshiro/recruiting_service.git
cd recruiting_service
python3 -m venv ../recruit-env
source ../recruit-env/bin/activate
python -m pip install -r requirements.txt
```

После активации окружения в командах ниже используй `python` вместо `../recruit-env/Scripts/python.exe`.

</details>

Перед запуском сделай две локальные правки.

1. В [vaca/settings.py](vaca/settings.py) замени `BASE_DIR / 'db.sqlite3'` на `BASE_DIR / 'local.sqlite3'`. Так миграции создадут чистую базу, а файл из репозитория останется как есть.
2. В [job/views.py](job/views.py) внутри `JobApplication.post` закомментируй строку `self.send_telegram_message(message)`. Так можно отправить отклик без настройки бота.

```powershell
../recruit-env/Scripts/python.exe manage.py migrate
../recruit-env/Scripts/python.exe manage.py createsuperuser
../recruit-env/Scripts/python.exe manage.py runserver
```

## От первой вакансии до первого отклика

1. Зайди в [админку](http://127.0.0.1:8000/admin/) под созданной учётной записью. Добавь регион «Приморье» с URL `primorye`.
2. Создай вакансию в этом регионе и оставь включённым «Отображать вакансию».
3. Открой [каталог](http://127.0.0.1:8000/careers/), выбери регион и перейди в карточку вакансии.
4. Укажи вымышленные имя, фамилию, телефон и почту. Прикрепи тестовый `.docx` и отправь форму.
5. Вернись в админку и открой «Тикеты». Найди свой отклик и поменяй статус на «В процессе рассмотрения».

Резюме сохраняются в `media/Uploaded Files/`. Оставь загруженные файлы и `local.sqlite3` вне коммитов.

## Если хочется подключить Telegram

В [job/views.py](job/views.py) верни вызов `self.send_telegram_message(message)`. В методе `send_telegram_message` нужно задать токен бота и ID чата. Для локальной настройки добавь `import os` в начало файла и замени первые две строки тела метода на следующие.

```python
bot = telegram.Bot(token=os.environ["TELEGRAM_BOT_TOKEN"])
chat_id = os.environ["TELEGRAM_CHAT_ID"]
```

Задай обе переменные в окружении, из которого запускаешь сервер. Сам токен в репозиторий не добавляй.

> Если бот недоступен и после отправки появилась ошибка, сначала проверь «Тикеты». Django сохраняет отклик **до** отправки уведомления. Повторная отправка формы может создать дубль.
