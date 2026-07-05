# Автотесты UI для Stellar Burgers

## Описание

Этот проект содержит UI-автотесты для веб-приложения Stellar Burgers. Тесты покрывают основные сценарии пользовательского взаимодействия, включая переходы по разделам, оформление заказа и проверку ключевых элементов интерфейса.

## Стек технологий

- Python 3
- pytest
- Selenium
- Allure
- Faker
- requests

## Структура проекта

- conftest.py — фикстуры для тестов
- data.py — тестовые данные
- helpers.py — вспомогательные функции
- js_helpers.py — функции для работы с JavaScript
- locators/ — локаторы элементов интерфейса
- pages/ — page object модели
- tests/ — тестовые сценарии
- requirements.txt — зависимости проекта
- allure_results/ — результат выполнения тестов для Allure

## Установка и запуск тестов

1. Клонируйте репозиторий:
   ```bash
   git clone <ссылка_на_репозиторий>
   cd Diplom_3
   ```

2. Создайте и активируйте виртуальное окружение:

   Для Windows:
   ```bash
   python -m venv .venv
   .venv\Scripts\activate
   ```

   Для macOS:
   ```bash
   python3 -m venv .venv
   source .venv/bin/activate
   ```

4. Установите зависимости:

   pip install -r requirements.txt

5. Запустите тесты:

   pytest -v

## Запуск Allure-отчёта

1. Запустите тесты с сохранением результатов в директорию Allure:

   pytest -v --alluredir=allure_results

2. Сформируйте и откройте отчёт:

   allure serve allure_results
