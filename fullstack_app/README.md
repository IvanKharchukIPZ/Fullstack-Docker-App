# Fullstack Docker App

Система з трьох контейнерів: Frontend, Backend та Database.

## Структура
1. **Frontend**: Nginx, віддає статичний HTML. Доступний на порту 8080.
2. **Backend**: Node.js + Express. Доступний на порту 3000.
3. **Database**: PostgreSQL 15. Зберігає дані у volume `fullstack_pg_data`.

## Як запустити
1. Переконайтеся, що встановлено `podman` та `podman-compose`.
2. Запустіть проєкт:
   podman-compose up -d --build