# Devops-P04
Практическая работа №4. Деплой веб-сервера с помощью Ansible

Цель работы: изучение Ansible и автоматизация установки веб-сервера Nginx и размещения индексного HTML-файла на удалённой виртуальной машине.

Ход выполнения работы

1. Для выполнения работы использовала две виртуальные машины Ubuntu в Yandex Cloud: server-1 — управляющий узел, server-2 — управляемый узел. На первой виртуальной машине установила Ansible и проверила его версию.
<img width="1804" height="656" alt="image" src="https://github.com/user-attachments/assets/55c6c057-c10d-4794-abba-ea12817fb3a8" />


2. Сгенерировала SSH-ключ типа ED25519 на первой виртуальной машине. Настроила подключение ко второй машине под пользователем runner. Проверила подключение командами whoami и hostname.

<img width="1232" height="588" alt="image" src="https://github.com/user-attachments/assets/5eb82604-7f76-4202-a224-7532dc38506a" />

<img width="550" height="150" alt="image" src="https://github.com/user-attachments/assets/3266b4ad-8d0f-49c4-a469-cbe19e2aae52" />



3. Проверила доступность второй виртуальной машины с помощью модуля Ansible ping. Получила статус SUCCESS и ответ pong.

<img width="889" height="328" alt="image" src="https://github.com/user-attachments/assets/8bb0581b-2437-4787-a1ad-c58bacfdca89" />



4. Создала рабочий каталог ansible-lab и файл inventory.ini, в котором указала IP-адрес второй виртуальной машины и пользователя runner. Проверила подключение к группе webservers.

<img width="994" height="358" alt="image" src="https://github.com/user-attachments/assets/02f5601b-946d-44de-925b-0208222a74b5" />



5. Создала плейбук для автоматической установки и запуска веб-сервера Nginx. Выполнила плейбук на управляющей виртуальной машине. Установка завершилась успешно.

<img width="1783" height="491" alt="image" src="https://github.com/user-attachments/assets/f0579aa8-4226-4eb0-96fe-e2c9a9016a4e" />


6. Проверила работоспособность веб-сервера с помощью утилиты curl. Получила ответ HTTP/1.1 200 OK. Повторно выполнила плейбук и получила changed=0.

<img width="1080" height="367" alt="image" src="https://github.com/user-attachments/assets/ae6d1e91-b266-4378-b4c6-38ace8385720" />


<img width="1780" height="471" alt="image" src="https://github.com/user-attachments/assets/3192f62a-7b5c-43fc-90cb-be29161730d2" />




7. Создала файл index.html с текстом Hello from Ansible playbook! Выполнила тестовый запуск первоначального плейбука с параметром --check.

<img width="1065" height="198" alt="image" src="https://github.com/user-attachments/assets/667bbb20-8c87-4ae8-991a-81f4266d93c1" />

<img width="1785" height="561" alt="image" src="https://github.com/user-attachments/assets/204d69fc-b968-4fef-8d4b-2e11274d4115" />



8. Добавила в плейбук задачу Copy index для копирования индексного файла на целевую виртуальную машину. Выполнила тестовый запуск дополненного плейбука.

<img width="1777" height="574" alt="image" src="https://github.com/user-attachments/assets/8281ca1e-6729-48ae-b523-8b1092e51c01" />



9. Выполнила итоговый плейбук в обычном режиме. Индексный HTML-файл был успешно скопирован на вторую виртуальную машину. Все задачи выполнены без ошибок.

<img width="1768" height="577" alt="image" src="https://github.com/user-attachments/assets/34acb39c-d7a8-4a5d-a2e5-644f8aa18331" />



10. Проверила содержимое веб-страницы с помощью команды curl. Открыла публичный IP-адрес второй виртуальной машины в браузере. На странице успешно отобразился текст Hello from Ansible playbook!

<img width="829" height="226" alt="image" src="https://github.com/user-attachments/assets/178579bc-fb63-4424-8d4f-bbc2af6eff88" />


<img width="1227" height="302" alt="image" src="https://github.com/user-attachments/assets/74a5e713-7ee1-4dcf-8f7d-eb520f5caf05" />



Вывод: в ходе практической работы освоила основные принципы работы Ansible, научилась настраивать SSH-подключение к удалённой виртуальной машине, создавать файлы inventory и плейбуки, автоматизировать установку и запуск Nginx, а также копирование HTML-файлов. Работоспособность веб-сервера подтвердила с помощью curl и браузера.
