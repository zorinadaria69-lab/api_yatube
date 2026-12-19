\# API для Yatube



REST API для социальной сети Yatube: посты, комментарии, группы и подписки.



\## Установка



&#x20;   python -m venv venv

&#x20;   venv\\Scripts\\activate.bat

&#x20;   pip install -r requirements.txt

&#x20;   python manage.py migrate

&#x20;   python manage.py runserver



\## Эндпоинты



\- POST /api/v1/jwt/create/ — получить JWT токен

\- GET, POST /api/v1/posts/ — список и создание постов

\- GET, PATCH, PUT, DELETE /api/v1/posts/{id}/ — работа с постом

\- GET, POST /api/v1/posts/{post\_id}/comments/ — комментарии

\- GET /api/v1/groups/ — список групп

\- GET, POST /api/v1/follow/ — подписки и поиск `?search=`

