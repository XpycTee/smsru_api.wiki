<h2 id="getting-started">Начало работы</h2>

Чтобы начать использовать библиотеку, импортируйте класс `Client`:

```python
from smsru_api import Client
```

Создайте экземпляр класса, передав ваш API ключ:

```python
smsru = Client('Your API KEY')
```

Теперь вы можете использовать методы класса для отправки сообщений и выполнения других операций с API `sms.ru`.

Для асинхронной работы используйте класс `AsyncClient()`:

```python
from smsru_api import AsyncClient
```
> Все методы асинхронного класса являются корутинами и идентичны синхронным.

Классам `Client()` или `AsyncClient()` в параметры нужно передать ваш API ключ из личного кабинета:

```python
from smsru_api import Client
from smsru_api import AsyncClient

smsru = Client('Your API KEY')
async_smsru = AsyncClient('Your API KEY')
```

**Старая реализация так же работает:**

```python 
from smsru_api import SmsRu, AsyncSmsRu

smsru = SmsRu('api_key')
async_smsru = AsyncSmsRu('api_key')
```

<h2 id="send-messages">Отправка сообщений</h2>

Метод `send()` отправляет ваше сообщение на номер(а) через `sms.ru`.

Отправить один текст на один или несколько номеров, указанных через запятую:

```python
from smsru_api import Client

smsru = Client('Your API KEY')

response = smsru.send('9XXXXXXXX0', '9XXXXXXXX1', message='Message to sms')
```

Отправить разный текст на разные номера:

```python
from smsru_api import Client

smsru = Client('Your API KEY')

multi_dict = {
    '9XXXXXXXX0': 'Message to sms', 
    '9XXXXXXXX1': 'Another message to sms'
}

response = smsru.send(multi=multi_dict)
```

**Ответ от сервера:**

```json
{
    "status": "OK",
    "status_code": 100,
    "sms": {
        "79XXXXXXXX0": {
            "status": "OK",
            "status_code": 100,
            "sms_id": "000000-10000000"
        },
        "79XXXXXXXX1": {
            "status": "ERROR",
            "status_code": 207,
            "status_text": "На этот номер (или один из номеров) нельзя отправлять сообщения, либо указано более 100 номеров в списке получателей"
        }
    } ,
    "balance": 0
}
```

Метод возвращает `JSON` ответ, полученный от `sms.ru`. Также он имеет 10 параметров:

- `numbers`: Номер телефона получателя (либо несколько номеров до 100 штук за один запрос).
- `message`: Текст сообщения в кодировке UTF-8.
- `multi`: Отправка сообщения на несколько номеров с разными текстами. Если указан этот параметр, то параметры `numbers` и `message` игнорируются.
- `from_name`: Имя отправителя (должно быть согласовано с администрацией).
- `ip_address`: IP адрес вашего пользователя.
- `timestamp`: Время отложенной отправки.
- `ttl`: Срок жизни сообщения в минутах (от 1 до 1440).
- `day_time`: Учитывает часовой пояс получателя. Если указан этот параметр, то параметр `time` игнорируется.
- `test`: Имитирует отправку сообщения для тестирования. `True` или `False`.
- `translit`: Переводит все русские символы в латинские.
- `debug`: Включает режим отладки. Все сообщения отправляются с параметром `test: True`, если он не указан вручную.
- `partner_id`: ID партнера. По умолчанию указан код автора. Прошу, если вы будете использовать мой код, не меняйте его. Это то, что мотивирует меня поддерживать данное API, спасибо ツ.

<h2 id="call-auth">Авторизовать пользователя по звонку с его номера</h2>

### Добавление телефона в список на сервере

Метод `callcheck_add()` добавляет телефон в ожидание на `sms.ru`:

```python
from smsru_api import Client

smsru = Client('Your API KEY')

response = smsru.callcheck_add('9XXXXXXXX0')
```

**Ответ от сервера:**

```json
{
    "status": "OK",
    "status_code": 100,
    "check_id": "201737-542",
    "call_phone": "78005008275",
    "call_phone_pretty": "+7 (800) 500-8275",
    "call_phone_html": "&lt;a href=\"callto:78005008275\"&gt;+7 (800) 500-8275&lt;\a&gt;"
}
```

Метод возвращает `JSON` ответ, полученный от `sms.ru`. Также он имеет один параметр:

- `phone`: Номер телефона пользователя, который необходимо авторизовать (с которого мы будем ожидать звонок).

### Проверка статуса звонка

Метод `callcheck_status()` проверяет, был ли совершен звонок от пользователя.

> `sms.ru` настоятельно рекомендует использовать бесплатную опцию API callback для более быстрого и удобного получения статусов проверок. Она позволяет вам не запрашивать многократно статус проверки - он будет автоматически отправляться на ваш сервер в реальном времени.

```python
from smsru_api import Client

smsru = Client('Your API KEY')

response = smsru.callcheck_status('201737-542')
```

**Ответ от сервера:**

```json
{
    "status": "OK",
    "status_code": 100,
    "check_status": "401",
    "check_status_text": "Авторизация по звонку: номер подтвержден"
}
```

Метод возвращает `JSON` ответ, полученный от `sms.ru`. Также он имеет 1 параметр:

- `check_id`: Идентификатор авторизации, полученный от `sms.ru` при добавлении номера.

<h2 id="status">Получить статус отправленных сообщений</h2>

Метод `status()` узнает статус СМС по его `sms_id`:

```python
from smsru_api import Client

smsru = Client('Your API KEY')

response = smsru.status('1000-100000')
```

**Ответ от сервера:**

```json
{
    "status": "OK",
    "status_code": 100,
    "sms": {
        "1000-100000": {
            "status": "OK",
            "status_code": 102,
            "status_text": "Сообщение отправлено (в пути)", 
            "cost": "X.XX", 
            "send_time": 1651453200, 
            "status_time": 1651453200    
        }
    }
}
```

<h2 id="cost">Узнать стоимость СМС сообщений</h2>

Метод `cost()` запрашивает у сервера стоимость СМС:

```python
from smsru_api import Client

smsru = Client('Your API KEY')

response = smsru.cost('9XXXXXXXX0', '9XXXXXXXX1', message='Message to sms')
```

**Ответ от сервера:**

```json
{
    "status": "OK",
    "status_code": 100,
    "sms": {
        "9XXXXXXXXX":  {
            "status": "OK", 
            "status_code": 100, 
            "cost": 0, 
            "sms": 1
        }
    }, 
    "total_cost": 0, 
    "total_sms": 1
}
```

<h2 id="balance">Узнать баланс</h2>

Метод `balance()` запрашивает у сервера баланс аккаунта:

```python
from smsru_api import Client

smsru = Client('Your API KEY')

response = smsru.balance()
```

**Ответ от сервера:**

```json
{
    "status": "OK",
    "status_code": 100,
    "balance": 0
}
```

<h2 id="limit">Узнать лимит</h2>

Метод `limit()` запрашивает у сервера лимиты по отправке СМС.\
Метод `free()` запрашивает у сервера бесплатные лимиты по отправке СМС:

```python
from smsru_api import Client

smsru = Client('Your API KEY')

response = smsru.limit()
free_response = smsru.free()
```

**Ответ от сервера:**

```json
{
    "status": "OK",
    "status_code": 100,
    "total_limit": 5000,
    "used_today": 50
}

{
    "status": "OK",
    "status_code": 100,
    "total_free": 5,
    "used_today": null
}
```

<h2 id="senders">Получить одобренных отправителей</h2>

Метод `senders()` запрашивает у сервера отправителей:

```python
from smsru_api import Client

smsru = Client('Your API KEY')

response = smsru.senders()
```

**Ответ от сервера:**

```json
{
    "status": "OK",
    "status_code": 100,
    "senders": ["company.com", "Company"]
}
```

<h2 id="stop-list">Стоп-лист</h2>

### Добавить номер в стоп-лист

Метод `add_stop_list()` добавляет номер в стоп-лист:

```python
from smsru_api import Client
smsru = Client('Your API KEY')

response = smsru.add_stop_list('9XXXXXXXXX', 'Comment')
```

**Ответ от сервера:**

```json
{
    "status": "OK",
    "status_code": 100
}
```

### Удалить номер из стоп-листа

Метод `del_stop_list()` удаляет номер из стоп-листа:

```python
from smsru_api import Client
smsru = Client('Your API KEY')

response = smsru.del_stop_list('9XXXXXXXXX')
```

**Ответ от сервера:**

```json
{
    "status": "OK",
    "status_code": 100
}
```

### Получить список номеров в стоп-листе

Метод `stop_list()` получает список номеров в стоп-листе:

```python
from smsru_api import Client
smsru = Client('Your API KEY')

response = smsru.stop_list()
```

**Ответ от сервера:**

```json
{
    "status": "OK",
    "status_code": 100,
    "stoplist": {
        "9XXXXXXXXX": "Comment",
        "9XXXXXXXX1": "Comment"
    }
}
```

<h2 id="callbacks">Callbacks (Webhooks)</h2>

### Добавить callback (webhook)

Метод `add_callback()` добавляет callback (webhook) на аккаунт:

```python
from smsru_api import Client
smsru = Client('Your API KEY')

response = smsru.add_callback('https://company.com/callback')
```

**Ответ от сервера:**

```json
{
    "status": "OK",
    "status_code": 100,
    "callback": [
        "https://company.com/callback",
        "http://anothersite.ru/callback/index.php"
    ]
}
```

### Удалить callback (webhook)

Метод `del_callback()` удаляет callback (webhook) из аккаунта:

```python
from smsru_api import Client
smsru = Client('Your API KEY')

response = smsru.del_callback('https://company.com/callback')
```

**Ответ от сервера:**

```json
{
    "status": "OK",
    "status_code": 100,
    "callback": [
        "http://anothersite.ru/callback/index.php"
    ]
}
```

### Получить список callbacks (webhooks)

Метод `callbacks()` получает список callbacks (webhooks):

```python
from smsru_api import Client
smsru = Client('Your API KEY')

response = smsru.callbacks()
```

**Ответ от сервера:**

```json
{
    "status": "OK",
    "status_code": 100,
    "callback": [
        "https://company.com/callback",
        "http://anothersite.ru/callback/index.php"
    ]
}
```