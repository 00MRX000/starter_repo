

OS: Windows 11 Pro 
Версия WSL: 2.6.1.0
Версия ядра: 6.6.87.2-1
Версия WSLg: 1.0.66
Версия MSRDC: 1.2.6353
Версия Direct3D: 1.611.1-81528511
Версия DXCore: 10.0.26100.1-240331-1435.ge-release
Версия Windows: 10.0.26200.5710
Docker: Docker version 28.4.0, build d8eb465

Hardware:

CPU: ryzen 7 5825u

RAM: ddr4-16gb

Disk: ssd.nvme.m2



команды и выводы 


nikita@HOME-PC:~$ gpg --list-secret-keys --keyid-format=long
gpg: checking the trustdb
gpg: marginals needed: 3  completes needed: 1  trust model: pgp
gpg: depth: 0  valid:   1  signed:   0  trust: 0-, 0q, 0n, 0m, 0f, 1u
/home/nikita/.gnupg/pubring.kbx
-------------------------------
sec   rsa4096/86C865BB97AE945E 2025-11-07 [SC]
      545C5BDCE9B33410758F488D86C865BB97AE945E
uid                 [ultimate] nikita <nikita_derbenev_as@mail.ru>
ssb   rsa4096/21BDF9BE5C22214D 2025-11-07 [E]





nikita@HOME-PC:~/my_project/starter_repo$ export GPG_TTY=$(tty)
nikita@HOME-PC:~/my_project/starter_repo$ git commit -m "feat: add application readme"
[feature/setup-environment 8ad4918] feat: add application readme
 1 file changed, 1 insertion(+)
 create mode 100644 app/README.md



nikita@HOME-PC:~/my_project/starter_repo$ git fetch origin
nikita@HOME-PC:~/my_project/starter_repo$ git rebase origin/master
Current branch feature/setup-environment is up to date.

-----------до------------
nikita@HOME-PC:~/my_project/starter_repo$ git log --oneline --
8ad4918 (HEAD -> feature/setup-environment) feat: add application readme
7a0d650 (origin/master, origin/HEAD, master) First commit

----------после -----------------
nikita@HOME-PC:~/my_project/starter_repo$ git log --oneline --
0b526b6 (HEAD -> feature/setup-environment) style: git full
77d873c bad: regression — add() subtracts
1280283 (tag: good_baseline) style: git full add before bisect
132060c style: git full add before bisect
9fbf37c style: git full add before bisect
2fc42ff style: delete unused import
36061ba style: add unused import
9d5c131 style: add unused import
ed3bbd3 style: add unused import
40e230b style: add unused import
8ad4918 feat: add application readme
7a0d650 (origin/master, origin/HEAD, master) First commit




Поднятие сервисов (Docker)---------------------------
nikita@HOME-PC:~/my_project/starter_repo$ docker compose up -d --build
[+] Running 2/2
 ✔ Network starter_repo_default  Created                                                                           0.2s
 ✔ Container starter_repo-app-1  Started                                                                           1.1s
nikita@HOME-PC:~/my_project/starter_repo$ docker compose ps
NAME                 IMAGE              COMMAND                  SERVICE   CREATED              STATUS              PORTS
starter_repo-app-1   python:3.11-slim   "bash -lc 'pip insta…"   app       About a minute ago   Up About a minute

Проверка (Smoke Test)-----------------------------
nikita@HOME-PC:~/my_project/starter_repo$ docker compose exec app python -m pytest -q
...                                                                                                                           [100%]
3 passed in 0.04s
 ![alt text](image-8.png)


Проверка подписи (Задание 5): ----------------------
ikita@HOME-PC:~/my_project/starter_repo$ git log -1 --show-signature
commit 8ad4918962b05239787f581374f4f997f751703d (HEAD -> feature/setup-environment)
gpg: Signature made Fri Nov  7 17:09:52 2025 +06
gpg:                using RSA key 545C5BDCE9B33410758F488D86C865BB97AE945E
gpg: Good signature from "nikita <nikita_derbenev_as@mail.ru>" [ultimate]
Author: 00MRX000 <nikita_derbenev_as@mail.ru>
Date:   Fri Nov 7 17:09:52 2025 +0600

    feat: add application readme
![alt text](image-7.png)

The Rebase -------------------------------
 nikita@HOME-PC:~/my_project/starter_repo$ git fetch origin
nikita@HOME-PC:~/my_project/starter_repo$ git rebase origin/master
Current branch feature/setup-environment is up to date.
![alt text](image-6.png)


Демонстрация работы: Сломаем что-нибудь намеренно.--------------------------
echo -e "\nimport os # unused" >> app/some_file.py
nikita@HOME-PC:~/my_project/starter_repo$ git add app/some_file.py
nikita@HOME-PC:~/my_project/starter_repo$ git commit -m "style: add unused import"
[WARNING] Unstaged files detected.
[INFO] Stashing unstaged files to /home/nikita/.cache/pre-commit/patch1762515081-16732.
black....................................................................Passed
flake8...................................................................Failed
- hook id: flake8
- exit code: 1

app/some_file.py:1:1: F401 'os' imported but unused

isort....................................................................Passed
bandit...................................................................Failed
- hook id: bandit
- exit code: 1

Traceback (most recent call last):
  File "/home/nikita/.cache/pre-commit/repo8giih3sf/py_env-python3/bin/bandit", line 5, in <module>
    from bandit.cli.main import main
  File "/home/nikita/.cache/pre-commit/repo8giih3sf/py_env-python3/lib/python3.12/site-packages/bandit/__init__.py", line 5, in <module>
    import pbr.version
ModuleNotFoundError: No module named 'pbr'

Detect hardcoded secrets.................................................Passed
[INFO] Restored changes from /home/nikita/.cache/pre-commit/patch1762515081-16732.
 



Удалили содержимое some_file.py и делаем коммит-----------------------------
 
nikita@HOME-PC:~/my_project/starter_repo$ git add app/some_file.py
nikita@HOME-PC:~/my_project/starter_repo$ git add .pre-commit-config.yaml
nikita@HOME-PC:~/my_project/starter_repo$ git commit -m "style: delete unused import"
[WARNING] Unstaged files detected.
[INFO] Stashing unstaged files to /home/nikita/.cache/pre-commit/patch1762515526-17065.
black....................................................................Passed
flake8...................................................................Passed
isort....................................................................Passed
Detect hardcoded secrets.................................................Passed
[INFO] Restored changes from /home/nikita/.cache/pre-commit/patch1762515526-17065.
[feature/setup-environment 2fc42ff] style: delete unused import
 2 files changed, 5 insertions(+), 7 deletions(-)



Еще одна ошибка ----------------------------------------
 nikita@HOME-PC:~/my_project/starter_repo$ git add .
nikita@HOME-PC:~/my_project/starter_repo$ git commit -m "style: git full add before bisect"
black....................................................................Passed
flake8...................................................................Failed
- hook id: flake8
- exit code: 1

app/calc_buggy.py:2:80: E501 line too long (80 > 79 characters)

isort....................................................................Passed
Detect hardcoded secrets.................................................Passed



--------Отредактировал файл , сократил число символом до 79, и коммит прошел 
 nikita@HOME-PC:~/my_project/starter_repo$ cat app/calc_buggy.py
def add(a: int, b: int) -> int:
    """Buggy implementation for bisect demo: subtraction instead of addition."""
    return a - b
nikita@HOME-PC:~/my_project/starter_repo$ nano app/calc_buggy.py
nikita@HOME-PC:~/my_project/starter_repo$ git add .
nikita@HOME-PC:~/my_project/starter_repo$ git commit -m "style: git full add before bisect"
black....................................................................Passed
flake8...................................................................Passed
isort....................................................................Passed
Detect hardcoded secrets.................................................Passed
[feature/setup-environment 9fbf37c] style: git full add before bisect
 9 files changed, 1 insertion(+), 5 deletions(-)
 create mode 100644 REPORT.md
 create mode 100644 app/__pycache__/__init__.cpython-311.pyc
 create mode 100644 app/__pycache__/calc.cpython-311.pyc
 create mode 100644 tests/__pycache__/test_calc.cpython-311-pytest-7.4.4.pyc
 create mode 100644 tests/__pycache__/test_smoke.cpython-311-pytest-7.4.4.pyc


----------Создание "сломанной" истории-------------------- 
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


nikita@HOME-PC:~/my_project/starter_repo$ bash scripts/bisect_demo_init.sh
black................................................(no files to check)Skipped
flake8...............................................(no files to check)Skipped
isort................................................(no files to check)Skipped
Detect hardcoded secrets.............................(no files to check)Skipped
On branch feature/setup-environment
nothing to commit, working tree clean
black....................................................................Passed
flake8...................................................................Passed
isort....................................................................Passed
Detect hardcoded secrets.................................................Passed
[feature/setup-environment 77d873c] bad: regression — add() subtracts
 1 file changed, 2 insertions(+), 4 deletions(-)
[ok] Created demo history: tag 'good_baseline' marks the good state; HEAD is bad.


Запуск автоматического Bisect--------------------------------------------------------------
Результат: Git будет прыгать по коммитам, запускать pytest и сам найдет первый коммит, где тесты упали. Вывод будет: 77d873... is the first bad commit

 nikita@HOME-PC:~/my_project/starter_repo$ git bisect start
status: waiting for both good and bad commits
nikita@HOME-PC:~/my_project/starter_repo$ git bisect bad HEAD
status: waiting for good commit(s), bad commit known
nikita@HOME-PC:~/my_project/starter_repo$ git bisect good good_baseline
77d873ce99c950456afc611f68bdd1be08e93355 is the first bad commit
commit 77d873ce99c950456afc611f68bdd1be08e93355
Author: 00MRX000 <nikita_derbenev_as@mail.ru>
Date:   Fri Nov 7 18:20:52 2025 +0600

    bad: regression — add() subtracts

 app/calc.py | 6 ++----
 1 file changed, 2 insertions(+), 4 deletions(-)



задание 7 
Альтернатива,      |CapEx (Затраты)  |,OpEx (Поддержка)         |Hidden (Скрытые)                   |Риски,                   |TCO (Итог)
A: Docker Desktop  |0 (Free/Pro),    |"0.1 FTE (обновл.чистка)" |40ч (обучение Docker),             |Docker Desktop is slow"""|Низкий
B: Local Venv      |0,               |"0.5 FTE (решение проблем,|80ч (отладка расхождекний dev/prod)|Высокий (несоотв. prod)  |Высокий
                   |                 |""у меня работает"")"     |
