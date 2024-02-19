
# Отчет по ЛР 1 по ОПИ
Выполнил **Жижин Никита**. Группа **ИУ7-21Б**. **1 вариант**.
## Содержание
- [Отчет по ЛР 1 по ОПИ](#отчет-по-лр-1-по-опи)
  - [Содержание](#содержание)
  - [Создание рабочей директории](#создание-рабочей-директории)
  - [Создание локального репозитория](#создание-локального-репозитория)
  - [Настройка репозитория](#настройка-репозитория)
  - [Создание *.gitignore* файла](#создание-gitignore-файла)
  - [Добавление файлов в репозиторий](#добавление-файлов-в-репозиторий)
  - [Назначение программы](#назначение-программы)
  - [Поиск ошибки и добавление теста](#поиск-ошибки-и-добавление-теста)
    - [Просмотр изменений](#просмотр-изменений)
    - [Сохранение изменений](#сохранение-изменений)
  - [Исправление ошибки](#исправление-ошибки)
    - [Просмотр изменений](#просмотр-изменений-1)
    - [Сохранение изменений](#сохранение-изменений-1)
    - [Анализ истории](#анализ-истории)
  - [Анализ истории изменений между двумя ревизиями](#анализ-истории-изменений-между-двумя-ревизиями)
  - [Анализ истории изменений файла между двумя ревизиями](#анализ-истории-изменений-файла-между-двумя-ревизиями)


## Создание рабочей директории
```
User@lvm-01 MINGW64 ~
$ pwd
/d/temp

User@lvm-01 MINGW64 ~
$ mkdir zhizhin_lab_01

User@lvm-01 MINGW64 ~
$ cd zhizhin_lab_01/

User@lvm-01 MINGW64 ~/zhizhin_lab_01
$ pwd
/d/temp/zhizhin_lab_01
```
## Создание локального репозитория
```
User@lvm-01 MINGW64 ~/zhizhin_lab_01
$ git init
hint: Using 'master' as the name for the initial branch. This default branch 
name
hint: is subject to change. To configure the initial branch name to use in all
hint: of your new repositories, which will suppress this warning, call:
hint:
hint:   git config --global init.defaultBranch <name>
hint:
hint: Names commonly chosen instead of 'master' are 'main', 'trunk' and
hint: 'development'. The just-created branch can be renamed via this command:
hint:
hint:   git branch -m <name>
Initialized empty Git repository in /d/temp/zhizhin_lab_01/.git/
```
## Настройка репозитория
```
User@lvm-01 MINGW64 ~/zhizhin_lab_01
$ git config user.name zhni23u172

User@lvm-01 MINGW64 ~/zhizhin_lab_01
$ git config user.email zhni23u172@student.bmstu.ru

User@lvm-01 MINGW64 ~/zhizhin_lab_01
$ git config --list
core.repositoryformatversion=0
core.filemode=false
core.bare=false
core.logallrefupdates=true
core.symlinks=false
core.ignorecase=true
user.name=zhni23u172
user.email=zhni23u172@student.bmstu.ru
```

## Создание *.gitignore* файла
```
User@lvm-01 MINGW64 ~/zhizhin_lab_01
$ echo "**/__qwe__/**" > .gitignore

User@lvm-01 MINGW64 ~/zhizhin_lab_01
$ cat .gitignore
**/__pycache__/**
```
Теперь необходимо добавить файл .gitignore в репозиторий.
```
User@lvm-01 MINGW64 ~/zhizhin_lab_01
$ git add .gitignore

User@lvm-01 MINGW64 ~/zhizhin_lab_01
$ git status
On branch master

No commits yet

Changes to be committed:
  (use "git rm --cached <file>..." to unstage)
        new file:   .gitignore

Untracked files:
  (use "git add <file>..." to include in what will be committed)
        iarray.py
        main.py
```
Затем фиксируем изменения.
```
$ git commit -m ".gitignore was added"
[master (root-commit) 89b9c47] .gitignore was added
 1 file changed, 1 insertion(+)
 create mode 100644 .gitignore
```
## Добавление файлов в репозиторий
Структура проекта:
```
User@lvm-01 MINGW64 ~/zhizhin_lab_01
$ ls -lah
total 551K
drwxr-xr-x 1 User None   0 Feb 17 14:26 .
drwxr-xr-x 1 User None   0 Feb 17 14:23 ..
drwxr-xr-x 1 User None   0 Feb 17 14:22 .git
-rw-r--r-- 1 User None  15 Feb 17 14:25 .gitignore
drwxr-xr-x 1 User None   0 Feb 17 14:25 __pycache__
-rw-r--r-- 1 User None 302 Feb 17 14:24 iarray.py
-rw-r--r-- 1 User None 382 Feb 17 14:24 main.py
```
Для того, чтобы начать отслеживать изменения файлов, необходимо их добавить в репозиторий:
```
User@lvm-01 MINGW64 ~/zhizhin_lab_01
$ git add iarray.py main.py

User@lvm-01 MINGW64 ~/zhizhin_lab_01
$ git status
On branch master
Changes to be committed:
  (use "git restore --staged <file>..." to unstage)
        new file:   iarray.py
        new file:   main.py

Changes not staged for commit:
  (use "git add <file>..." to update what will be committed)
  (use "git restore <file>..." to discard changes in working directory)
        modified:   .gitignore
```
Создаем новый коммит с начальными версиями файлов:
```
User@lvm-01 MINGW64 ~/zhizhin_lab_01
$ git commit -m "Initial version of program was added."
[master 00e45f9] Initial version of program was added.
 3 files changed, 50 insertions(+), 1 deletion(-)
 create mode 100644 iarray.py
 create mode 100644 main.py
```

## Назначение программы
Программа создана для вывода всех неотрицательных чисел в введенном списке

Пример работы программы:
```
User@lvm-01 MINGW64 ~/zhizhin_lab_01
$ python main.py
Source
0 -1 3 -2 5
Result
0 3 5
```
- Функция *form_array* используется для формирования списка неотрицательных чисел на основе списка.
- Функция *print_array* используется для вывода списка.
## Поиск ошибки и добавление теста
Пример теста, где вывод является ошибочным:
```
User@lvm-01 MINGW64 ~/zhizhin_lab_01
$ python main.py
Source
0 -1 3 -2 5
Result
0 3 5

Err array source
-1 -1 -1 -1
Result error array
-1 -1
```
### Просмотр изменений
```
User@lvm-01 MINGW64 ~/zhizhin_lab_01
$ git status
On branch master
Changes not staged for commit:
  (use "git add <file>..." to update what will be committed)
  (use "git restore <file>..." to discard changes in working directory)
        modified:   main.py

no changes added to commit (use "git add" and/or "git commit -a")

User@lvm-01 MINGW64 ~/zhizhin_lab_01
$ git diff
diff --git a/main.py b/main.py
index 3a33132..1e1a9b6 100644
--- a/main.py
+++ b/main.py
@@ -11,6 +11,16 @@ def test_1():

   return arr, 5

+def err_test():^M
+  arr = list()^M
+  ^M
+  arr.append(-1)^M
+  arr.append(-1)^M
+  arr.append(-1)^M
+  arr.append(-1)^M
+  ^M
+  return arr, 4^M
+^M
 def main():
   arr, n = test_1()

@@ -18,10 +28,20 @@ def main():
   print_array(arr, n)

   new_arr, new_n = form_array(arr, n)
-
+  ^M
   print("Result")
   print_array(new_arr, new_n)
-
+  ^M
+  err_arr, err_n = err_test()^M
+  ^M
+  print("Error array source")^M
+  print_array(err_arr, err_n)^M
+  ^M
+  new_err_array, new_err_n = form_array(err_arr, err_n)^M
+  ^M
+  print("Result error array")^M
+  print_array(new_err_array, new_err_n)^M
+  ^M

 if __name__ == '__main__':
   main()
\ No newline at end of file
```
### Сохранение изменений
```
User@lvm-01 MINGW64 ~/zhizhin_lab_01
$ git add main.py

User@lvm-01 MINGW64 ~/zhizhin_lab_01
$ git commit -m "Added a test demonstrating an error."
[master 8941223] Added a test demonstrating an error.
 1 file changed, 22 insertions(+), 2 deletions(-)

User@lvm-01 MINGW64 ~/zhizhin_lab_01
$ git status
On branch master
nothing to commit, working tree clean
```

## Исправление ошибки
Вывод программы с исправленным кодом:
```
User@lvm-01 MINGW64 ~/zhizhin_lab_01
$ python main.py
Source
0 -1 3 -2 5
Result
0 3 5
Error array source
-1 -1 -1 -1
Result error array

```
### Просмотр изменений
```
User@lvm-01 MINGW64 ~/zhizhin_lab_01
$ git status
On branch master
Changes not staged for commit:
  (use "git add <file>..." to update what will be committed)
  (use "git restore <file>..." to discard changes in working directory)
        modified:   iarray.py

no changes added to commit (use "git add" and/or "git commit -a")

User@lvm-01 MINGW64 ~/zhizhin_lab_01
$ git diff
diff --git a/iarray.py b/iarray.py
index 63b016d..7581585 100644
--- a/iarray.py
+++ b/iarray.py
@@ -1,15 +1,10 @@
 def form_array(arr, n):
-  new_arr = arr
-
-  i = 0
-  while (i < n):
-    if (new_arr[i] < 0):
-      new_arr.pop(i)
-      n -= 1
-
-    i += 1
-
-  return new_arr, n
+  new_arr = []^M
+  for el in arr:^M
+    if el >= 0:^M
+      new_arr.append(el)^M
+         ^M
+  return new_arr, len(new_arr)^M


 def print_array(arr, n):
```
### Сохранение изменений
```
User@lvm-01 MINGW64 ~/zhizhin_lab_01
$ git add iarray.py

User@lvm-01 MINGW64 ~/zhizhin_lab_01
$ git commit -m "Fix of an error."
[master 33db0a2] Fix of an error.
 1 file changed, 6 insertions(+), 11 deletions(-)
```
### Анализ истории
```
User@lvm-01 MINGW64 ~/zhizhin_lab_01
$ git log
commit 33db0a2bd0ea5deff08c1f1503f49c91d0351928 (HEAD -> master)
Author: zhni23u172 <zhni23u172@student.bmstu.ru>
Date:   Sat Feb 17 15:07:29 2024 +0300

    Fix of an error.

commit 8941223e5e307c8d655a12c4f2b45b4965cec542
Author: zhni23u172 <zhni23u172@student.bmstu.ru>
Date:   Sat Feb 17 15:03:23 2024 +0300

    Added a test demonstrating an error.

commit 00e45f9454f8bfa2057207edf73153342413b1ef
Author: zhni23u172 <zhni23u172@student.bmstu.ru>
Date:   Sat Feb 17 14:49:13 2024 +0300

    Initial version of program was added.

commit 89b9c477765c168b323f87df415d18285204980f
Author: zhni23u172 <zhni23u172@student.bmstu.ru>
Date:   Sat Feb 17 14:48:14 2024 +0300

    .gitignore was added
```
Параметр *--name-status* позволяет показать историю коммитов репозитория с отображением затронутых файлов с метками (добавлен, изменен, удален)

Пример вывода:
```
User@lvm-01 MINGW64 ~/zhizhin_lab_01
$ git log --name-status
commit 33db0a2bd0ea5deff08c1f1503f49c91d0351928 (HEAD -> master)
Author: zhni23u172 <zhni23u172@student.bmstu.ru>
Date:   Sat Feb 17 15:07:29 2024 +0300

    Fix of an error.

M       iarray.py

commit 8941223e5e307c8d655a12c4f2b45b4965cec542
Author: zhni23u172 <zhni23u172@student.bmstu.ru>
Date:   Sat Feb 17 15:03:23 2024 +0300

    Added a test demonstrating an error.

M       main.py

commit 00e45f9454f8bfa2057207edf73153342413b1ef
Author: zhni23u172 <zhni23u172@student.bmstu.ru>
Date:   Sat Feb 17 14:49:13 2024 +0300

    Initial version of program was added.

M       .gitignore
A       iarray.py
A       main.py

commit 89b9c477765c168b323f87df415d18285204980f
Author: zhni23u172 <zhni23u172@student.bmstu.ru>
Date:   Sat Feb 17 14:48:14 2024 +0300

    .gitignore was added

A       .gitignore
```
## Анализ истории изменений между двумя ревизиями
`git log {hist_start}..{hist_end}`, где hist_start и hist_end - хэши ревизий, между которыми нужно просмотреть историю изменений.

## Анализ истории изменений файла между двумя ревизиями
`git log {hist_start}..{hist_end} {filename}`, где hist_start и hist_end - хэши ревизий, а filename - название файла.