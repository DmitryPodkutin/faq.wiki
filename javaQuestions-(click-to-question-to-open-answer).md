 <details><summary>Нормализация базы данных (3 нормальных формы)</summary>

###  Первая нормальная форма  

*  В таблице не должно быть дублирующих строк
*  В каждой ячейке таблицы хранится атомарное значение (одно не составное значение)
*  В столбце хранятся данные одного типа
*  Отсутствуют массивы и списки в любом виде




Сотрудник | Контакт
-- | --
Иванов И.И. | 123-456-789, 987-654-321
Сергеев С.С. | Рабочий телефон 555-666-777, Домашний телефон 777-888-999
John Smith | 123-456-789
John Smith | 123-456-789



Сотрудник | Телефон | Тип телефона
-- | -- | --
Иванов И.И. | 123-456-789 |  
Иванов И.И. | 987-654-321 |  
Сергеев С.С. | 555-666-777 | Рабочий телефон
Сергеев С.С. | 777-888-999 | Домашний телефон
John Smith | 123-456-789

<br class="Apple-interchange-newline" style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; font-weight: normal; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-size-adjust: auto; -webkit-text-stroke-width: 0px; text-decoration: none;">



</details>

