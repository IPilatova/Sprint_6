# Sprint_6

# Проект автоматизации тестирования учебного сервиса Самокат

1. Основа для написания автотестов — фреймворк pytest.
2. Установить зависимости — pip install -r requirements.txt.
3. Запуск тестов с отчетом Allure — pytest -v --alluredir=tmp/allure_results
4. Открытие отчета Allure — allure serve tmp/allure_results
5. Удаление отчета Allure и запуск тестов с отчетом заново — rm -r tmp/allure_results; pytest -v
   --alluredir=tmp/allure_results