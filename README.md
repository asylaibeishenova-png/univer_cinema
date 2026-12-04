# UNIVER_CINEMA (Django)

Запуск (Windows): `python -m venv venv` → `venv\Scripts\activate` → `pip install -r requirements.txt` → `python manage.py migrate` → `python manage.py runserver`
(после обновления обязательно `pip install -r requirements.txt` — нужен Pillow — и `python manage.py migrate` — новое поле «Эл. почта»)
(Linux/macOS: `source venv/bin/activate`)

- Сайт: `/`, бронирование: `/booking/`
- Админ-панель: `/panel/` (на сайте ссылок нет). Пароль по умолчанию `Beishenova`; сменить: ввести слово `new_password` в окне пароля → текущий пароль → новый дважды
- Демо-брони для просмотра панели: `python manage.py seed_demo` (удалить: `python manage.py seed_demo --clear`)
- Билет на почту: в форме брони есть необязательное поле «Эл. почта». Если оно заполнено, после брони сервер рисует PNG-билет (`booking/tickets.py`: обложка фильма, дата, зал, места, сумма, код брони, на языке сайта RU/KY/EN) и отправляет его вложением. По умолчанию письма **печатаются в консоль** с `runserver` (наружу не уходят). Чтобы слать настоящие: в терминале до запуска задать `EMAIL_HOST_USER` (адрес Gmail) и `EMAIL_HOST_PASSWORD` ([пароль приложения](https://myaccount.google.com/apppasswords), не обычный пароль); для другого почтовика ещё `EMAIL_HOST`, `EMAIL_PORT`. Windows (PowerShell): `$env:EMAIL_HOST_USER="you@gmail.com"; $env:EMAIL_HOST_PASSWORD="xxxx xxxx xxxx xxxx"`
- Схема зала: `HALL_ROWS` в `cinema_project/settings.py` (сейчас 4+5+5+6 мест)
- Фильмы и тексты: `booking/data/movies.json` (+ редактируются в Django-admin `/admin/`)

## Маршруты (URL)

Корневой `cinema_project/urls.py`: `admin/` → Django-admin, всё остальное (`''`) → `booking/urls.py`.
Все пути ниже указаны от корня сайта. Вложенных путей `booking/panel/` или `booking/panel_gate/` **нет**: панель живёт отдельно, под префиксом `panel/`.

### Публичные

| Путь | Имя | Метод | Назначение |
|---|---|---|---|
| `/` | `index` | GET | Главная: афиша и сеансы |
| `/booking/` | `booking` | GET | Страница выбора места. Параметры: `movie_id`, `date` (YYYY-MM-DD), `time` (HH:MM) |
| `/api/booked-seats/` | `get_booked_seats` | GET | JSON с занятыми местами. Параметры: `movie_id`, `date`, `session_time` |
| `/api/book/` | `book_tickets` | POST (JSON: `movie_id`, `date`, `session_time`, `seats`, `name`, `phone`, `email` — необязательно, `lang`) | Создание брони; если указан `email`, билет-картинка отправляется на почту |

### Панель кинотеатра (`/panel/…`)

| Путь | Имя | Метод | Доступ | Назначение |
|---|---|---|---|---|
| `/panel/` | `panel` | GET | открыт | Без пароля показывает страницу ввода пароля (шаблон `panel_gate.html`), после входа — саму панель. Параметры: `q`, `movie`, `date`, `status`, `sd`, `page` |
| `/panel/login/` | `panel_login` | POST (JSON `password`) | открыт | Вход; ответы `ok` / `wrong` (403) / `locked` (429) |
| `/panel/password/` | `panel_password` | POST (JSON `current`, `new`, `confirm`) | открыт (нужен текущий пароль) | Смена пароля |
| `/panel/logout/` | `panel_logout` | POST | открыт | Выход, редирект на `/panel/` |
| `/panel/export.csv` | `panel_export` | GET | после входа | Выгрузка броней в CSV (те же фильтры `q`, `movie`, `date`, `status`) |
| `/panel/booking/<code>/<action>/` | `panel_booking_action` | POST | после входа | `action` = `cancel` или `restore`; `code` — код брони (или `T<id>` для старых броней без кода) |

Без входа все защищённые пути панели перенаправляют на `/panel/`.

### Служебные

| Путь | Назначение |
|---|---|
| `/admin/` | Django-admin (фильмы, билеты, тексты) |
