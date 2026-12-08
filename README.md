# Devops-P04
Практическая работа №4. Деплой веб-сервера с помощью Ansible

Цель работы: изучение Ansible и автоматизация установки веб-сервера Nginx и размещения индексного HTML-файла на удалённой виртуальной машине.

Ход выполнения работы

1. Для выполнения работы использовала две виртуальные машины Ubuntu в Yandex Cloud: server-1 — управляющий узел, server-2 — управляемый узел. На первой виртуальной машине установила Ansible и проверила его версию.
<img width="1804" height="656" alt="image" src="https://github.com/user-attachments/assets/764d9a0d-0008-496a-ba53-8f8041493a26" />

2. Сгенерировала SSH-ключ типа ED25519 на первой виртуальной машине. Настроила подключение ко второй машине под пользователем runner. Проверила подключение командами whoami и hostname.

<img width="1232" height="588" alt="image" src="https://github.com/user-attachments/assets/398f84b3-066b-4590-99e5-fc154e1cb651" />

<img width="550" height="150" alt="image" src="https://github.com/user-attachments/assets/a0b59656-b30d-43ec-b5ce-3597eacd6075" />


3. Проверила доступность второй виртуальной машины с помощью модуля Ansible ping. Получила статус SUCCESS и ответ pong.

<img width="889" height="328" alt="image" src="https://github.com/user-attachments/assets/050d437c-00f2-4267-9fb9-f9de9baab08f" />


4. Создала рабочий каталог ansible-lab и файл inventory.ini, в котором указала IP-адрес второй виртуальной машины и пользователя runner. Проверила подключение к группе webservers.

<img width="994" height="358" alt="image" src="https://github.com/user-attachments/assets/63da0298-432a-4b19-85cd-f616fc594d15" />


5. Создала плейбук для автоматической установки и запуска веб-сервера Nginx. Выполнила плейбук на управляющей виртуальной машине. Установка завершилась успешно.

<img width="1783" height="491" alt="image" src="https://github.com/user-attachments/assets/652e7123-1d7f-4e54-8e4b-34c2133bc95b" />


6. Проверила работоспособность веб-сервера с помощью утилиты curl. Получила ответ HTTP/1.1 200 OK. Повторно выполнила плейбук и получила changed=0.

<img width="1080" height="367" alt="image" src="https://github.com/user-attachments/assets/c26b3500-0caf-4019-8666-9dde3f7f009e" />

<img width="1780" height="471" alt="image" src="https://github.com/user-attachments/assets/ceccaf24-5836-4778-8b19-7e23f4061f0f" />



7. Создала файл index.html с текстом Hello from Ansible playbook! Выполнила тестовый запуск первоначального плейбука с параметром --check.

<img width="1065" height="198" alt="image" src="https://github.com/user-attachments/assets/49dcaa3c-d802-4148-8f5e-e03a079d6095" />
<img width="1785" height="561" alt="image" src="https://github.com/user-attachments/assets/0b4aaf7b-39a0-4f8d-a7ba-227e4c89507d" />


8. Добавила в плейбук задачу Copy index для копирования индексного файла на целевую виртуальную машину. Выполнила тестовый запуск дополненного плейбука.

<img width="1777" height="574" alt="image" src="https://github.com/user-attachments/assets/9ae41cdd-9b21-4637-878d-51bdf72b0ac8" />


9. Выполнила итоговый плейбук в обычном режиме. Индексный HTML-файл был успешно скопирован на вторую виртуальную машину. Все задачи выполнены без ошибок.

<img width="1768" height="577" alt="image" src="https://github.com/user-attachments/assets/2b354f90-ebb0-4350-b9d6-c7dd4350965e" />


10. Проверила содержимое веб-страницы с помощью команды curl. Открыла публичный IP-адрес второй виртуальной машины в браузере. На странице успешно отобразился текст Hello from Ansible playbook!

<img width="829" height="226" alt="image" src="https://github.com/user-attachments/assets/74df9d88-1269-4a2f-9e01-2abd719d5d74" />

<img width="1227" height="302" alt="image" src="https://github.com/user-attachments/assets/2dcde284-1d7d-4d63-a9db-70fbf36ec384" />

Ссылка на репозиторий: https://github.com/dusya-tolstik-13/Devops--04

Вывод: в ходе практической работы освоила основные принципы работы Ansible, научилась настраивать SSH-подключение к удалённой виртуальной машине, создавать файлы inventory и плейбуки, автоматизировать установку и запуск Nginx, а также копирование HTML-файлов. Работоспособность веб-сервера подтвердила с помощью curl и браузера.
