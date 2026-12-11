<img width="175" height="66" alt="image" src="https://github.com/user-attachments/assets/e1c36eef-f414-46d0-913c-871a3d449c39" /># tiiit10_3

Программа на C++, которая ищет адреса электронной почты в тексте с помощью регулярного выражения (`std::regex`) и выводит их в консоль.

## Как работает
1. В программе задана строка с текстом.
2. Регулярное выражение находит в ней все email-адреса.
3. Найденные адреса выводятся по одному на строку.

## Сборка и запуск
```bash
g++ -o emails emails.cpp
./emails
```

## Пример вывода
```
Found emails:
support@example.com
sales@company.org
john.doe123@gmail.com
```
