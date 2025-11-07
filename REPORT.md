
Поднятие сервисов (Docker)
nikita@HOME-PC:~/my_project/starter_repo$ docker compose up -d --build
[+] Running 2/2
 ✔ Network starter_repo_default  Created                                                                           0.2s
 ✔ Container starter_repo-app-1  Started                                                                           1.1s
nikita@HOME-PC:~/my_project/starter_repo$ docker compose ps
NAME                 IMAGE              COMMAND                  SERVICE   CREATED              STATUS              PORTS
starter_repo-app-1   python:3.11-slim   "bash -lc 'pip insta…"   app       About a minute ago   Up About a minute

Проверка (Smoke Test)

 ![alt text](image-8.png)

Проверка подписи (Задание 5): 

![alt text](image-7.png)

The Rebase 
 
![alt text](image-6.png)


Демонстрация работы: Сломаем что-нибудь намеренно.
echo -e "\nimport os # unused" >> app/some_file.py

 ![alt text](image-5.png)

Удалили содержимое пайтон файла и делаем коммит
 
![alt text](image-4.png)

Еще одна ошибка 
 

![alt text](image-3.png)


Отредактировал файл , сократил число символом до 79, и коммит прошел 
 
![alt text](image-2.png)

Создание "сломанной" истории 
Bash
bash scripts/bisect_demo_init.sh, не создавались коммиты плохой и хороший, чтобы они добавилисиь надо прописать  true

# Commit GOOD baseline
#cp -f app/calc.py app/calc.py 
git add app/calc.py tests/test_calc.py
git commit -m "good: correct add implementation (baseline)" || true  <-- ДОБАВИТЬ!

git tag -f good_baseline

# Introduce BUGGY change: replace calc.py with buggy variant
cp -f app/calc_buggy.py app/calc.py

git add app/calc.py
git commit -m "bad: regression — add() subtracts" || true  <-- ДОБАВИТЬ!





Запуск автоматического Bisect
Результат: Git будет прыгать по коммитам, запускать pytest и сам найдет первый коммит, где тесты упали. Вывод будет: 77d873... is the first bad commit

 ![alt text](image-1.png)



задание 7 
Альтернатива,      |CapEx (Затраты)  |,OpEx (Поддержка)         |Hidden (Скрытые)                   |Риски,                   |TCO (Итог)
A: Docker Desktop  |0 (Free/Pro),    |"0.1 FTE (обновл.чистка)" |40ч (обучение Docker),             |Docker Desktop is slow"""|Низкий
B: Local Venv      |0,               |"0.5 FTE (решение проблем,|80ч (отладка расхождекний dev/prod)|Высокий (несоотв. prod)  |Высокий
                   |                 |""у меня работает"")"     |
