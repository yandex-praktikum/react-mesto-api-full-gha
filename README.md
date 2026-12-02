[![Статус тестов](../../actions/workflows/tests.yml/badge.svg)](../../actions/workflows/tests.yml)

# react-mesto-api-full
Репозиторий для приложения проекта `Mesto`, включающий фронтенд и бэкенд части приложения со следующими возможностями: авторизации и регистрации пользователей, операции с карточками и пользователями. Бэкенд расположите в директории `backend/`, а фронтенд - в `frontend/`. 
  
Пожалуйста, прикрепите в это описание ссылку на сайт, размещенный на Яндекс.Облаке.

Адрес репозитория: https://github.com/...

## Ссылки на проект

IP-адрес x.x.x.x

Frontend https://...

Backend https://...

## Проверка API

Запустите backend и отдельную тестовую MongoDB. В другой папке:

```bash
git clone https://git.sourcecraft.dev/practicum/web-autotest-public.git
cd web-autotest-public
MESTO_STAGE=15 BASE_URL=http://localhost:3000/ bash api/run.sh
```

Нужен Node.js 18 или новее. Для задания с регистрацией используйте `MESTO_STAGE=14`; для первого этапа подготовьте тестового пользователя по ТЗ. Проверки создают пользователей и карточки; после прогона пересоздайте тестовую базу.
