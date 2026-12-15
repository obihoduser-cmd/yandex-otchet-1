# yandex-otchet-1
Институт Информационных Технологий и Кибербезопасности
Дисциплина: Введение в backend разработку
Тема: Спринт 1. Основы Python

Выполнил: Ибрагимов Магомед Абдуллаевич
Группа: ПИЖ-б-о-25-2
<br><br>
<img width="800" height="649" alt="image" src="https://github.com/user-attachments/assets/18fe6ac9-e867-47c3-abd7-2c0ba2982b23" />
<br>Рисунок 1 - Отчёт о прохождении курса "Основы Python"
<br><br>
<img width="730" height="497" alt="image" src="https://github.com/user-attachments/assets/15a993a7-b477-4346-aa0f-7f5e1d0ad1c9" />
<br>Рисунок 2 - Условие задания
<br><br>
<img width="718" height="169" alt="image" src="https://github.com/user-attachments/assets/6e8df6de-d7af-4714-85ae-455fb4c61874" />
<br>Рисунок 3 - Реализация функции add
<br><br>
<img width="558" height="391" alt="image" src="https://github.com/user-attachments/assets/d1eb95d7-e321-45b4-9d39-85557278cc73" />
<br>Рисунок 4 - Реализация функции add_by_note
<br><br>
<img width="302" height="141" alt="image" src="https://github.com/user-attachments/assets/11419838-268b-43b7-beea-cd8f8c59077e" />
<br>Рисунок 5 - Реализация функции find
<br><br>
<img width="416" height="129" alt="image" src="https://github.com/user-attachments/assets/f484544d-f52f-4973-becd-0c14eb5cadc5" />
<br>Рисунок 6 - Реализация функции get_amount
<br><br>
<img width="847" height="239" alt="image" src="https://github.com/user-attachments/assets/8e639e26-317b-4a11-8d0a-f8e7afc5163f" />
<br>Рисунок 7 - Реализация функции get_expired
<br>
Код (полностью):
```
import datetime
from decimal import Decimal

DATE_FORMAT = '%Y-%m-%d'

goods = {
    'Пельмени': [
        {'amount': Decimal('0.5'), 'expiration_date': datetime.date(2020, 8, 1)},
    ],
    'Сыр': [
        {'amount': Decimal('2.5'), 'expiration_date': datetime.date(2020, 8, 2)},
        {'amount': Decimal('2.5'), 'expiration_date': datetime.date(2020, 8, 15)},
    ],
}


def add(items, title, amount, expiration_date=None):
    if expiration_date != None:
        expiration_date = datetime.datetime.strptime(expiration_date, DATE_FORMAT).date()
    
    if title in items.keys():
        items[title].append({'amount': amount,'expiration_date': expiration_date})
    else:
        items[title] = [{'amount': amount,'expiration_date': expiration_date}]

def add_by_note(items, note):
    parts = note.split()
    part_len = len(parts)
    amount = Decimal('0.0')
    title = ''
    if len(parts[part_len - 1]) == 10 and parts[-1].count('-') == 2:
        try:
            datetime.datetime.strptime(parts[-1], DATE_FORMAT)
            expiration_date = parts[part_len-1]
            amount = Decimal(parts[part_len-2])
            title = ' '.join(parts[:part_len-2])
        except:
            expiration_date = None
            amount = Decimal(parts[part_len-1])
            title = ' '.join(parts[:part_len-1])
    else:
        expiration_date = None
        amount = Decimal(parts[part_len-1])
        title = ' '.join(parts[:part_len-1])
    
    add(items, title, amount, expiration_date)


def find(items, needle):
    result = []
    needle = needle.lower()
    for title in items.keys(): 
        if needle in title.lower():
            result.append(title)
    return result

def get_amount(items, needle):
    product_amount = Decimal('0')
    for title in find(items, needle):
        for product in items[title]:
            product_amount += product['amount']
    return product_amount

def get_expired(items, in_advance_days=0):
    today = datetime.date.today()
    result = []
    for title, parts in items.items():
        amount = Decimal('0')
        for part in parts:
            if (part['expiration_date'] is not None
                    and today + datetime.timedelta(days=in_advance_days) >= part['expiration_date']):
                amount += part['amount']
        if amount > 0:
            result.append((title, amount))
    return result
```
<br><br>
<img width="1105" height="203" alt="image" src="https://github.com/user-attachments/assets/62b9211c-fec3-4d13-b33b-d10953550a0e" />
<br>Рисунок 8 - Результат выполнения кода
