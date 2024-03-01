# Лабораторная работа №2
Выполнил **Жижин Никита**. Группа **ИУ7-21Б**
## Содержание
- [Лабораторная работа №2](#лабораторная-работа-2)
  - [Содержание](#содержание)
  - [Задание 1](#задание-1)
    - [Создание рабочей директории и репозитория](#создание-рабочей-директории-и-репозитория)
    - [Создание файла `.gitignore`](#создание-файла-gitignore)
    - [Добавление файлов в репозиторий](#добавление-файлов-в-репозиторий)
    - [Создание новой ветви для исправления ошибки](#создание-новой-ветви-для-исправления-ошибки)
    - [Исправление ошибки](#исправление-ошибки)
  - [Задание 2](#задание-2)
    - [Анализ истории изменений в репозитории](#анализ-истории-изменений-в-репозитории)
    - [Попытка слияния ветвей](#попытка-слияния-ветвей)
  - [Задание 3.1](#задание-31)
  - [Задание 3.2](#задание-32)
    - [Создание ветвей](#создание-ветвей)
    - [Работа с файлами в ветви `lab_02_a`](#работа-с-файлами-в-ветви-lab_02_a)
    - [Работа с файлами в ветви `lab_02_b`](#работа-с-файлами-в-ветви-lab_02_b)
    - [Конфликт при слиянии ветвей `lab_02_a` и `main`](#конфликт-при-слиянии-ветвей-lab_02_a-и-main)
    - [Разрешение конфликта](#разрешение-конфликта)
  - [Задание 3.3](#задание-33)
    - [Порядок действий для получения ошибки](#порядок-действий-для-получения-ошибки)
    - [Разрешение ошибки](#разрешение-ошибки)

## Задание 1
### Создание рабочей директории и репозитория
```
nik@nik-virtual-machine:~/Documents/OPI$ mkdir lab_02
nik@nik-virtual-machine:~/Documents/OPI$ cd lab_02/

nik@nik-virtual-machine:~/Documents/OPI/lab_02$ git init
hint: Using 'master' as the name for the initial branch. This default branch name
hint: is subject to change. To configure the initial branch name to use in all
hint: of your new repositories, which will suppress this warning, call:
hint: 
hint:   git config --global init.defaultBranch <name>
hint: 
hint: Names commonly chosen instead of 'master' are 'main', 'trunk' and
hint: 'development'. The just-created branch can be renamed via this command:
hint: 
hint:   git branch -m <name>
Initialized empty Git repository in /home/nik/Documents/OPI/lab_02/.git/

nik@nik-virtual-machine:~/Documents/OPI/lab_02$ ls -la
total 12
drwxrwxr-x 3 nik nik 4096 фев 28 16:48 .
drwxrwxr-x 3 nik nik 4096 фев 28 16:48 ..
drwxrwxr-x 7 nik nik 4096 фев 28 16:48 .git
```

### Создание файла `.gitignore`
```
nik@nik-virtual-machine:~/Documents/OPI/lab_02$ touch .gitignore
nik@nik-virtual-machine:~/Documents/OPI/lab_02$ git add .gitignore 
nik@nik-virtual-machine:~/Documents/OPI/lab_02$ git status
On branch master

No commits yet

Changes to be committed:
  (use "git rm --cached <file>..." to unstage)
        new file:   .gitignore
```
### Добавление файлов в репозиторий
```
nik@nik-virtual-machine:~/Documents/OPI/lab_02$ ls -la
total 20
drwxrwxr-x 3 nik nik 4096 фев 28 16:51 .
drwxrwxr-x 3 nik nik 4096 фев 28 16:48 ..
drwxrwxr-x 7 nik nik 4096 фев 28 16:49 .git
-rw-rw-r-- 1 nik nik    0 фев 28 16:48 .gitignore
-rw-rw-r-- 1 nik nik  302 фев 28 16:51 iarray.py
-rw-rw-r-- 1 nik nik  382 фев 28 16:51 main.py

nik@nik-virtual-machine:~/Documents/OPI/lab_02$ git add iarray.py main.py 
nik@nik-virtual-machine:~/Documents/OPI/lab_02$ git commit -am "Initial commit"
[master (root-commit) 7238eb3] Initial commit
 3 files changed, 49 insertions(+)
 create mode 100644 .gitignore
 create mode 100644 iarray.py
 create mode 100644 main.py

```
### Создание новой ветви для исправления ошибки
```
nik@nik-virtual-machine:~/Documents/OPI/lab_02$ git branch fix
nik@nik-virtual-machine:~/Documents/OPI/lab_02$ git checkout fix
Switched to branch 'fix'
nik@nik-virtual-machine:~/Documents/OPI/lab_02$ git branch 
* fix
  master
```
### Исправление ошибки
Исправленная функция выглядит так:
```py
# Функция для создания массива, состоящего из положительных чисел
def form_array(arr, n):
  new_arr = arr
  
  i = 0
  while (i < n):
    if (new_arr[i] < 0):
      new_arr.pop(i)
      n -= 1
    else: # пропущенная строка в исходном тексте программы
      i += 1
    
  return new_arr, n
```

Фиксируем изменения.
```
nik@nik-virtual-machine:~/Documents/OPI/lab_02$ git add iarray.py
nik@nik-virtual-machine:~/Documents/OPI/lab_02$ git commit -am "Fixed bug"
[fix 4c094e4] Fixed bug
 2 files changed, 3 insertions(+), 3 deletions(-)
```

Необходимо сделать merge, чтобы изменения попали в ветку `master`.
```
nik@nik-virtual-machine:~/Documents/OPI/lab_02$ git checkout master
Switched to branch 'master'
nik@nik-virtual-machine:~/Documents/OPI/lab_02$ git merge fix
Updating 7238eb3..4c094e4
Fast-forward
 .gitignore |  1 +
 iarray.py  |  7 ++++---
 main.py    | 26 +++++++++++++++++++++++++-
 3 files changed, 30 insertions(+), 4 deletions(-)
```
Проверяем, что находимся в ветке `master`
```
nik@nik-virtual-machine:~/Documents/OPI/lab_02$ git branch
  fix
* master
```
Анализ истории изменений
```
nik@nik-virtual-machine:~/Documents/OPI/lab_02$ git log --oneline --graph --all
* 4c094e4 (HEAD -> master, fix) Fixed bug
* 7cdb273 Added a test demonstrating error
* 7238eb3 Initial commit
```
> При слиянии изменений не было конфликтов из-за того, что в ветке `master` не было изменений в момент работы с веткой `fix`

## Задание 2
### Анализ истории изменений в репозитории
Как можно заметить, всего в репозитории находится 2 ветви: `develop` и `master`, в которой мы сейчас находимся.
```
nik@nik-virtual-machine:~/Documents/OPI/small_fir$ git branch 
  develop
* master
```
Чтобы найти всех пользователей, которые когда-либо работали с этим репозиторием можно ввести `git shortlog -sne --all`
```
nik@nik-virtual-machine:~/Downloads/small_fir$ git shortlog --all -sne
     4  Minstrel <minstrel@test>
     2  Songster <songster@test>
```
> Это означает, что всего с этим репозиторием работало два человека **Minstrel** и **Songster**.

Для того, чтобы узнать, какие файлы помещены под версионный контроль и их количество, необходимо ввести
```
nik@nik-virtual-machine:~/Documents/OPI/small_fir$ git ls-files
song.txt <- файлы, находящиеся в нашем репозитории

nik@nik-virtual-machine:~/Documents/OPI/small_fir$ git ls-files | wc -l
1 <- их количество
```

Чтобы узнать в каком порядке изменялись файлы, достаточно ввести в терминал `git log --name-status`
```
nik@nik-virtual-machine:~/Documents/OPI/small_fir$ git log --name-status
commit 1499f10c9d955556930b1894003c28995ba581b7 (HEAD -> master)
Merge: 1295f70 a52c4ec
Author: Songster <songster@test>
Date:   Wed Feb 28 18:42:05 2024 +0300

    Merge branch 'develop'

commit a52c4ec45e14d5b48095e1bc9c569f06f4838362 (develop)
Author: Songster <songster@test>
Date:   Tue Mar 13 17:03:38 2018 +0300

    Couplets #5 and #6.

M       song.txt

commit 1295f707870f0e1c13e9144b03cbef4bd10b52a7
Author: Minstrel <minstrel@test>
Date:   Tue Mar 13 17:01:15 2018 +0300

    Couplet #4.

M       song.txt

и так далее...
```

### Попытка слияния ветвей
Находясь в ветви `master`, выполняем команду `git merge develop`
```
nik@nik-virtual-machine:~/Documents/OPI/small_fir$ git merge develop 
Auto-merging song.txt
CONFLICT (content): Merge conflict in song.txt
Automatic merge failed; fix conflicts and then commit the result.

nik@nik-virtual-machine:~/Documents/OPI/small_fir$ git status
On branch master
You have unmerged paths.
  (fix conflicts and run "git commit")
  (use "git merge --abort" to abort the merge)

Unmerged paths:
  (use "git add <file>..." to mark resolution)
        both modified:   song.txt

no changes added to commit (use "git add" and/or "git commit -a")
```
Возникла ошибка при слиянии веток. 

> Причина: произошло изменение файла в ветви `master` после создания новой ветви `develop`.

Теперь нам необходимо вручную разрешить конфликт. 
Для этого, просто редактируем итоговый файл, и оставляем только то, что нужно.

После изменений, продолжаем слияние.
```
nik@nik-virtual-machine:~/Documents/OPI/small_fir$ git add song.txt 
nik@nik-virtual-machine:~/Documents/OPI/small_fir$ git merge --continue 
[master 1499f10] Merge branch 'develop'

nik@nik-virtual-machine:~/Documents/OPI/small_fir$ git status 
On branch master
nothing to commit, working tree clean
```

Теперь в истории изменений появились записи, включая историю изменений в ветви `develop`, а так же сам merge.
```
nik@nik-virtual-machine:~/Documents/OPI/small_fir$ git log 
commit 1499f10c9d955556930b1894003c28995ba581b7 (HEAD -> master)
Merge: 1295f70 a52c4ec
Author: Songster <songster@test>
Date:   Wed Feb 28 18:42:05 2024 +0300

    Merge branch 'develop'
```

## Задание 3.1
[Merge-request](https://git.iu7.bmstu.ru/iu7-cprog/iu7-cprog-labs-2024/iu7-cprog-labs-2024-zhizhinnikita/-/merge_requests/1)
## Задание 3.2
### Создание ветвей

После клонирования репозитория, переходим в рабочую директорию.

Теперь необходимо создать две ветви `lab_02_a` и `lab_02_b`, затем переключиться на `lab_02_a`.
```
nik@nik-virtual-machine:~/Documents/OPI/iu7-software-engineering-labs-2024-zhizhinnikita$ git branch lab_02_a
nik@nik-virtual-machine:~/Documents/OPI/iu7-software-engineering-labs-2024-zhizhinnikita$ git branch lab_02_b

nik@nik-virtual-machine:~/Documents/OPI/iu7-software-engineering-labs-2024-zhizhinnikita$ git checkout lab_02_a
Switched to branch 'lab_02_a'
```
### Работа с файлами в ветви `lab_02_a`
Создадим файлы `lab_02_a.txt` и `.gitignore`.
```
nik@nik-virtual-machine:~/Documents/OPI/iu7-software-engineering-labs-2024-zhizhinnikita$ echo "lab_02_a" > lab_02_a.txt
nik@nik-virtual-machine:~/Documents/OPI/iu7-software-engineering-labs-2024-zhizhinnikita$ cat lab_02_a.txt 
lab_02_a

nik@nik-virtual-machine:~/Documents/OPI/iu7-software-engineering-labs-2024-zhizhinnikita$ cat .gitignore 
*.exe

nik@nik-virtual-machine:~/Documents/OPI/iu7-software-engineering-labs-2024-zhizhinnikita$ git add lab_02_a.txt
nik@nik-virtual-machine:~/Documents/OPI/iu7-software-engineering-labs-2024-zhizhinnikita$ git commit -am "Initial commit"
[lab_02_a afeea8c] Initial commit
 1 file changed, 1 insertion(+), 4 deletions(-)
```
Теперь необходимо отправить изменения в удаленный репозиторий.
```
nik@nik-virtual-machine:~/Documents/OPI/iu7-software-engineering-labs-2024-zhizhinnikita$ git push --set-upstream origin lab_02_a
Username for 'https://git.iu7.bmstu.ru': zhni23u172
Password for 'https://zhni23u172@git.iu7.bmstu.ru': 
warning: redirecting to https://git.iu7.bmstu.ru/iu7-software-engineering/iu7-software-engineering-labs-2024/iu7-software-engineering-labs-2024-zhizhinnikita.git/
Enumerating objects: 5, done.
Counting objects: 100% (5/5), done.
Writing objects: 100% (3/3), 256 bytes | 256.00 KiB/s, done.
Total 3 (delta 0), reused 0 (delta 0), pack-reused 0
```

Создаем merge-request, находясь в ветви `lab_02_a`.
### Работа с файлами в ветви `lab_02_b`
Создадим файлы `lab_02_b.txt` и `.gitignore`.
```
nik@nik-virtual-machine:~/Documents/OPI/iu7-software-engineering-labs-2024-zhizhinnikita$ echo "lab_02_b" > lab_02_b.txt
nik@nik-virtual-machine:~/Documents/OPI/iu7-software-engineering-labs-2024-zhizhinnikita$ cat lab_02_b.txt 
lab_02_b

nik@nik-virtual-machine:~/Documents/OPI/iu7-software-engineering-labs-2024-zhizhinnikita$ cat .gitignore 
*.o

nik@nik-virtual-machine:~/Documents/OPI/iu7-software-engineering-labs-2024-zhizhinnikita$ git add lab_02_b.txt
nik@nik-virtual-machine:~/Documents/OPI/iu7-software-engineering-labs-2024-zhizhinnikita$ git commit -am "Initial commit"
[lab_02_a afeea8c] Initial commit
 1 file changed, 1 insertion(+), 4 deletions(-)
```
Снова отправляем изменения в удаленный репозиторий.

Создаем merge-request, находясь в ветви `lab_02_b`.
### Конфликт при слиянии ветвей `lab_02_a` и `main`
При попытке слияния этой ветви случился конфликт. Это связано с тем, что был изменен один и тот же файл в двух ветвях.
Были созданы две ветви `lab_02_a` и `lab_02_b` на основе состояния главной ветви.
После отправки изменений из ветви `lab_02_b`, состояние `main` изменилось, а в ветви `lab_02_a` осталось прежним.

Конфликтующий файл: `.gitignore`.

### Разрешение конфликта
 
Для этого нажмем на кнопку **Resolve conflicts**.
В открывшемся окне видим 1 конфликт - это тот самый файл `.gitignore`.

Здесь необходимо выбрать, как решить конфликт. Возможные варианты:
- Использовать версию файла, находящуюся в ветви `lab_02_a`
- Использовать версию файла, находящуюся в ветви `main`
- Вручную отредактировать файл

Был выбран пункт **Use ours**, это означает, что мы будем использовать версию файла из ветви `lab_02_a`.

Нажимаем на кнопку **Commit to source branch**.
## Задание 3.3
### Порядок действий для получения ошибки
1. Получил локальную копию репозитория
2. Создал ветвь `lab_02_c`
3. Создал файл `test.txt` с заданным текстом и зафиксировал изменения в локальном репозитории
4. Отправил изменения в удаленный репозиторий
5. Добавил 3 абзац текста в файл `test.txt` и зафиксировал в локальном репозитории
6. Перешел в новую директорию и клонировал удаленный репозиторий
7. Добавил в файл `test.txt` 2 абзац текста и зафиксировал в удаленном репозитории
8. Перешел в 1 локальный репозиторий и попытался отправить изменения в удаленный репозиторий
9. Возникла ошибка

Почему не удается отправить изменения?

Это связано с тем, что на базе одной ревизии были созданы два репозитория.
Человек, работавший со 2-м репозиторием успел отправить свои изменения раньше нас, что означает, что состояние 1-го локального репозитория отстает от удаленного на 1 ревизию.
Чтобы продолжить работу с 1-ым локальным репозиторием, необходимо сделать слияние ревизии, находящейся на удаленном сервере с локальным.

### Разрешение ошибки
Для начала необходимо изменить конфигурацию git, чтобы все изменения, полученные при вызове команды `git pull` вызывали `merge`

`git config pull.rebase false`

Затем вызываем `git pull`. Вывод команды:
```
Auto-merging text.txt
CONFLICT (content): Merge conflict in text.txt
Automatic merge failed; fix conflicts and then commit the result.
```
Это означает, что автоматическое слияние ревизий произошло с ошибкой.

Чтобы узнать, в каком файле невозможно слить изменения, вводим `git status`
```
nik@nik-virtual-machine:~/Documents/OPI/iu7-software-engineering-labs-2024-zhizhinnikita$ git status
On branch lab_02_c
Your branch and 'origin/lab_02_c' have diverged,
and have 1 and 1 different commits each, respectively.
  (use "git pull" to merge the remote branch into yours)

You have unmerged paths.
  (fix conflicts and run "git commit")
  (use "git merge --abort" to abort the merge)

Unmerged paths:
  (use "git add <file>..." to mark resolution)
        both modified:   text.txt

no changes added to commit (use "git add" and/or "git commit -a")
```
Как видно, файл `test.txt` был изменен в двух ревизиях
Теперь необходимо вручную отредактировать файл. Делается это точно так же, как и при слиянии ветвей.

Содержимое файла: 
```
Вот оно какое, наше лето,
Лето яркой зеленью одето,
Лето жарким солнышком согрето,
Дышит лето ветерком.
Ля-ля-ля ля-ля-ля,
Ля-ля-ля-ля-ля ля-ля-ля-ля.
Ля-ля-ля ля-ля-ля,
Ля-ля-ля-ля-ля ля-ля!

<<<<<<< HEAD
Мы покрыты бронзовым загаром,
Ягоды в лесу горят пожаром.
Лето это жаркое недаром,
Лето — это хорошо!
Ля-ля-ля ля-ля-ля,
Ля-ля-ля-ля-ля ля-ля-ля-ля.
Ля-ля-ля ля-ля-ля,
Ля-ля-ля-ля-ля ля-ля!
========
На зеленой солнечной опушке
Прыгают зеленые лягушки,
И танцуют бабочки-подружки,
Расцветает все кругом.
Мы в дороге с песенкой о лете,
Самой лучшей песенкой на свете,
Мы в лесу ежа, быть может, встретим,
Хорошо, что дождь прошел.
Ля-ля-ля ля-ля-ля,
Ля-ля-ля ля-ля-ля-ля.
>>>>>>> e560138cecaec7c31c1d332931c6fe435d8dd068
```
Все, что находится между < и = - изменения, находящиеся в данный момент в репозитории, а что между = и > - наши.

Вручную редактируем файл. Расставляем строки в нужном порядке.

Теперь, для того чтобы сохранить изменения, пишем:
```
nik@nik-virtual-machine:~/Documents/OPI/iu7-software-engineering-labs-2024-zhizhinnikita$ git add text.txt 
nik@nik-virtual-machine:~/Documents/OPI/iu7-software-engineering-labs-2024-zhizhinnikita$ git commit -m "Resolved conflict"

[lab_02_c e922519] Resolved conflict
nik@nik-virtual-machine:~/Documents/OPI/iu7-software-engineering-labs-2024-zhizhinnikita$ git status 
On branch lab_02_c
Your branch is ahead of 'origin/lab_02_c' by 2 commits.
  (use "git push" to publish your local commits)

nothing to commit, working tree clean
```
После этого, можно отправлять изменения в удаленный репозиторий.