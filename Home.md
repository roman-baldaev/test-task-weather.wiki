# Сервис для получения информации о погоде
> Сервис, запрашивающий текущую температуру воздуха в указанном городе из нескольких источников (Yandex, OpenWeatherMap) и позволяет работать с полученными данными через REST API.
## 1) База данных
_PostgreSQL_<br>
Создается БД со следующими параметрами:<br>
Имя БД: _'django_test'_<br>
Пользователь: _'roman'_<br>
Пароль: _'admin'_<br>

Используется две таблицы: City (таблица со списком городов), History (таблица истории обновлений)<br>
Реализация моделей(Django):<br>
`class City(models.Model):`
   
    `city_name = models.CharField(max_length=256)`

    `def __str__(self):`
        `return str(self.id) + ' ' + str(self.city_name)`


`class History(models.Model):`
    
    `city = models.ForeignKey('City', on_delete = models.CASCADE, null = True, default = None)`
    `temp_values = models.TextField()`
    `created = models.DateTimeField(auto_now_add = True, auto_now = False)`

    `def __str__(self):`
        `return str(self.city) + ' ' + str(self.temp_values) + ' ' + str(self.created)`
## 2) Запуск и структура
Используется виртуальное окружение 'django_test', установленные библиотеки указаны в [requirements.txt](https://github.com/roman-baldaev/test-task-weather/blob/master/requirements.txt).<br>
Функционал сервис реализован в приложении [frontend](https://github.com/roman-baldaev/test-task-weather/tree/master/frontend)<br>
Также стандартные директории [templates](https://github.com/roman-baldaev/test-task-weather/tree/master/templates/frontend) и [static](https://github.com/roman-baldaev/test-task-weather/tree/master/static).<br>
В [templates](https://github.com/roman-baldaev/test-task-weather/tree/master/templates/frontend)
три шаблона:<br>
-[Основной](https://github.com/roman-baldaev/test-task-weather/blob/master/templates/frontend/new-index.html)<br>
-[Ошибка 404](https://github.com/roman-baldaev/test-task-weather/blob/master/templates/frontend/error404.html)<br>
-[Ошибка 500](https://github.com/roman-baldaev/test-task-weather/blob/master/templates/frontend/error500.html)<br>
Запуск сервиса происходит с помощью команды '_python3.6 manage.py runserver_'<br>
По адресу '_http://localhost:8000/index/_' сервис выдает страницу и ждет от пользователя ввод города. Если город есть в базе - выдает страницу с ответом (результаты из источников, среднее значение, дату обновления), иначе - страницу с ошибкой 404. Если произошла внутренняя ошибка сервера (например, отсутствие доступа к БД) - страницу с ошибкой 500. 
## 3) Описание методов
### 3.1) 