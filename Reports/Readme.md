# Введение

1. Создаю новый репозиторий на GitHub https://github.com/SUPER-PAU/git-practice
<img width="1567" height="431" alt="image" src="https://github.com/user-attachments/assets/f85ceac9-870a-4ac0-9ba2-7c5f625b7556" />
2. Клонирую репозиторий в папку на компьютере. 
<img width="1361" height="373" alt="image" src="https://github.com/user-attachments/assets/76cf4410-6160-4eb4-8469-ea53028402e5" />

3. Создам новый файл `example.txt` в папке репозитория
<img width="714" height="450" alt="image" src="https://github.com/user-attachments/assets/9d5eeccc-6b8b-485a-870e-73d897ea1a11" />

4. Добавляю новый файл в коммит, делаю коммит и пушу в удаленный репозиторий
<img width="555" height="273" alt="image" src="https://github.com/user-attachments/assets/45762186-5cdc-4495-b111-6836ac8f1e41" />

5. Создам новую ветку под названием `feature-branch` и переключусь на нее
<img width="558" height="122" alt="image" src="https://github.com/user-attachments/assets/987c6671-5c8b-48af-a818-ccecab8d0489" />

6. Отредактировал файл `example.txt` и сделал коммит в ветке
<img width="451" height="299" alt="image" src="https://github.com/user-attachments/assets/92fa3aab-eb26-47c5-8a2a-7aa5c9c3f712" />
<img width="556" height="104" alt="image" src="https://github.com/user-attachments/assets/de366f4d-4057-43cb-ad8d-4ba328073334" />

7. Переключаюсь обратно на main ветку и делаю `merge` с `feature-branch`
<img width="551" height="332" alt="image" src="https://github.com/user-attachments/assets/95a9b5bb-f009-4822-81b8-4f6eabc9aeef" />

8. Коммит появился на GitHub репозитории.
<img width="699" height="733" alt="image" src="https://github.com/user-attachments/assets/90df87ee-8063-413b-bcf1-6ea0d8a0a4a4" />

# Работа с ветками

1. Создам новый новый текстовый файл со структурой книги
```
# Название книги

## Глава 1: Введение
Здесь будет введение в тему книги.

## Глава 2: Основы Git
Основные понятия и команды Git.
```
<img width="369" height="347" alt="image" src="https://github.com/user-attachments/assets/facd0deb-3f06-4d2b-9e39-949e9c0f3024" />

2. Создам новую ветку `feature-login` и переключусь на нее
<img width="549" height="176" alt="image" src="https://github.com/user-attachments/assets/1cf74334-a672-4a1f-ba8a-f37f74bd4c84" />

3. находясь в ветке изменю файл, добавив в него новую главу
```
## Глава 3: Вход в систему
Раздел по новой функциональности входа в систему.
```

4. Сохраняю файл и пушу новый коммит с ветки в удаленный репозиторий.
<img width="552" height="357" alt="image" src="https://github.com/user-attachments/assets/0fa7c1b4-ef16-4995-b13c-560fefd3d9bf" />
<img width="1763" height="758" alt="image" src="https://github.com/user-attachments/assets/9cd2058b-ed44-4fc1-abda-440210405368" />

# Работа с удаленным репозиторием

1. Переключился обратно на main и сделал изменение в файле `book.txt`, добавив описание книги

<img width="491" height="317" alt="image" src="https://github.com/user-attachments/assets/d7fba904-9bc2-4754-bd3c-0b9921c1beed" />

2. Сделал коммит с изменениями и запушил в GitHub
<img width="540" height="292" alt="image" src="https://github.com/user-attachments/assets/473fbb26-a8eb-4e25-a508-05185c9de67e" />

# Моделирование Конфликта

1. Переключился на ветку `feature-login`, где я добавил 3-ю главу. Изменил в файле главу 2.
<img width="671" height="361" alt="image" src="https://github.com/user-attachments/assets/a44bf60b-fd85-4da9-9a55-f6366fdf07ee" />
2. Делаю коммит изменения, пушу в GitHub.
<img width="545" height="271" alt="image" src="https://github.com/user-attachments/assets/eed1199c-995d-4678-93ea-e94c9536bdac" />

# Разрешение конфликта
1. Пробую слить изменения в ветке main. Появился конфликт
<img width="1248" height="477" alt="image" src="https://github.com/user-attachments/assets/548b7332-0f61-4aa8-90dc-50119327c596" />

2. разрешил конфликт, удалив метки и оставив только нужные изменения.
<img width="622" height="282" alt="image" src="https://github.com/user-attachments/assets/0437bf71-1b65-45bf-ad03-1724dc9426ad" />

3. Запушил разрешение конфликта в удаленный репозиторий.
<img width="570" height="575" alt="image" src="https://github.com/user-attachments/assets/b9ecc768-a677-4958-a1e1-5edf8c1e956c" />

# Автоматизация проверки формата файлов при коммите
Необходимо создать автоматическую проверку на формат .txt файлов перед каждым коммитом

1. Создам bash скрипт с названием `check_format.sh`.
<img width="541" height="439" alt="image" src="https://github.com/user-attachments/assets/c36c9ad9-2576-4141-8797-7d9438efd948" />

Этот скрипт будет проверять все файлы .txt, которые коммитятся, и искать в них пустые строки и знаки табуляции. Если он их нашел, то после проверки всех файлов коммит отменится

2. Сделаю файл исполняемым
<img width="494" height="32" alt="image" src="https://github.com/user-attachments/assets/b89cb7b1-f445-4e2f-ac57-90d5c38a7494" />

3. Проверю работу скрипта. Создам файл с ошибками, которые я ловлю
<img width="757" height="197" alt="image" src="https://github.com/user-attachments/assets/a2a6c4e5-238c-4bf3-9bda-813ba5f14cb0" />

<img width="528" height="62" alt="image" src="https://github.com/user-attachments/assets/8170810d-827b-4b4b-9514-5a7d94d25d75" />

4. Теперь исправлю файл
<img width="194" height="76" alt="image" src="https://github.com/user-attachments/assets/a3b84691-1aee-44ca-93e9-03edcd3de21f" />

<img width="481" height="95" alt="image" src="https://github.com/user-attachments/assets/ff278dc0-8a36-4c04-b9e5-5f9979809305" />

# Использование Git Flow в проекте

1. Необходимо интегрировать Git Flow в проект. делаю `git flow init` и выбираю новую ветку `task-management`
<img width="657" height="293" alt="image" src="https://github.com/user-attachments/assets/ec84391b-ea72-4dc9-87be-d4ad08a93c25" />

2. Создал ветку для новой функциональности "task-management":
<img width="651" height="200" alt="image" src="https://github.com/user-attachments/assets/0b8f9d30-e69c-4f16-8171-aa2bbe7b7479" />

Добавил файл task_manager.py
<img width="404" height="204" alt="image" src="https://github.com/user-attachments/assets/fb7d2be4-ab41-46b5-a80a-cd29865ab7b4" />

3. Сделал коммит изменения
<img width="661" height="159" alt="image" src="https://github.com/user-attachments/assets/2f7f4fe5-f1b9-4473-8e2c-1526c0585d56" />

4. Завершаю разработку фичи и объединяю ее с основной веткой
<img width="661" height="239" alt="image" src="https://github.com/user-attachments/assets/e90591e5-86f3-4a4f-a4de-325505c66e42" />

5. Создал новый релиз v1.0.0
<img width="565" height="240" alt="image" src="https://github.com/user-attachments/assets/a8801d1c-f153-4b5f-ba9f-6199f97ba7c8" />

6. Внес изменения, связанные с релизом в Readme.md и сделал коммит
<img width="287" height="68" alt="image" src="https://github.com/user-attachments/assets/941dc50f-3297-4057-8d8f-bbe1324be036" />

<img width="589" height="149" alt="image" src="https://github.com/user-attachments/assets/ab5c0c87-c64c-4be4-84de-e3a6bc0fea94" />

7. Завершаю релиз v1.0.0
<img width="525" height="557" alt="image" src="https://github.com/user-attachments/assets/324b7061-5927-4c37-a8d2-f92e747958de" />

8. Начнем создание hotfix
<img width="593" height="276" alt="image" src="https://github.com/user-attachments/assets/e5583869-6bc3-46e5-9702-5dd587335518" />

9. Обновлю файл task_manager и сделаю коммит
<img width="509" height="98" alt="image" src="https://github.com/user-attachments/assets/1a40e1f9-5b2c-4a5e-bd49-5daf8f778a7d" />

<img width="584" height="127" alt="image" src="https://github.com/user-attachments/assets/c34aaadb-557b-4029-9ce7-bcda9e40708b" />

10. Завершаю хотфикс.

<img width="589" height="374" alt="image" src="https://github.com/user-attachments/assets/0820d5f0-f820-4c7a-99ae-cae1a26cda9d" />

11. Завершаю работу и отправляю изменения на удаленный репозиторий.

<img width="501" height="309" alt="image" src="https://github.com/user-attachments/assets/139ea0a5-6316-413e-aa3b-2e5bc82263d0" />
