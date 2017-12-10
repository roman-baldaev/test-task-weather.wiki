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
## 3) Описание модулей
### 3.1) [Модуль](https://github.com/roman-baldaev/test-task-weather/blob/master/frontend/database.py) для обновления значений температуры и запись данных в БД<br>
**Методы:<br>**
1) **_yandex_**<br>
Метод для получения температуры от Яндекс Погода.
Принимает название города.
Температура извлекается непосредственно из HTML-страницы.
Возвращает список с двумя значениями - 
в случае успеха - значение температуры и URL, иначе - ошибка и URL.
2) **_open_weather_map_**<br>
Метод для получения температуры от OpenWeatherMap.
На вход - название города.
Температура извлекается из файла JSON, полученного с помощью OpenWeatherMap API.
Возвращает список с двумя значениями - 
в случае успеха - значение температуры и URL, иначе - ошибка и URL.
3) _**auto_update_function**_<br>
Основной метод, реализующий обновления данных в сервисе. Принимает на вход список городов для обновления. Если ошибка подключения к источникам - ошибка со статусом 500 и JSON с причиной ошибки и URL-адресами. Если соединение выполнено успешно, записывает в БД результат - id города, результаты (в JSON, поле History.temp_values), время и возвращает пустой ответ с кодом 200.<br>
### 3.2) [Модуль](https://github.com/roman-baldaev/test-task-weather/blob/master/frontend/last_update.py) для извлечения последних данных о погоде из БД<br>
Единственный метод **_last_update_temperature_**:<br>
Метод начинает работу с проверки наличия города в базе данных - если его там нет,тогда ошибка 404 и JSON с ошибкой и причиной. Если город находится в базе данных - сортирует результаты по времени добавления и выбирает последнюю запись. Возвращает JSON с результатами и кодом 200. Если ошибка на сервере (например, с БД), возвращается ответ с кодом 500 и причиной ошибки в JSON.
