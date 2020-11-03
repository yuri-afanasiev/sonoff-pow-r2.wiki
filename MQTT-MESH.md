# Запрос для записи данных (Уровень устройства)
`/mesh/set`

## Параметры 
- on_off (Mesh 0 - OFF 1 - ON)
- apssid (SSID MESH Название точки доступа, которую раздает модуль)
- appassword (MESH Пароль от точки доступа модуля)
- hidden_ssid (Скрывать SSID MESH 0-OFF 1-ON)
- max_connection (MESH Max кол. устройств которые подключаются к 1 модулю 0-8 )


# Запрос для чтения данных (Уровень устройства)
`/mesh/get`

## Например

### Запрос
`Topic /home/room2/boiler/sonoff-pow2/mesh/get`

### Ответ
`Topic /home/room2/boiler/sonoff-pow2/mesh/get/status`

`Message {
  "ssid": "AFYU_MESH",
  "password": "12345678",
  "apssid": "AFYU_MESH",
  "appassword": "12345678",
  "www_username": "admin",
  "www_password": "admin",
  "connection_time": 30,
  "time_reconnect": 600,
  "on_off": 0,
  "hidden_ssid": 0,
  "max_connection": 8,
  "localIP": "192.168.1.7",
  "subnetMask": "255.255.255.0",
  "gatewayIP": "192.168.1.1",
  "macAddress": "3C:CF:7F:54:AF:A8",
  "dnsIP": "192.168.1.1",
  "APnum": 0,
  "rssi": -47,
  "APmac": "3C:CF:7F:54:AF:A3",
  "APip": "0.0.0.0"
}`

### Параметры 
- ssid (SSID точки доступа к которой будет подключение)
- password (Пароль от точки доступа)
- apssid (SSID MESH Название точки доступа, которую раздает модуль)
- appassword (MESH Пароль от точки доступа модуля)
- www_username (Логин к web-интерфейсу и REST API)
- www_password (Пароль к web-интерфейсу и REST API)
- connection_time (Время в период которого модуль будет подключаться к сети. В секундах)
- time_reconnect (Время в период которого модуль будет подключаться к сети, если связь прервалась. После окончание времени модуль раздаст свою точку доступа)
- on_off (MESH 0-OFF 1-ON)
- hidden_ssid (Скрывать SSID MESH 0-OFF 1-ON)
- max_connection (MESH Max кол. устройств которые подключаются к 1 модулю 0-8 )
- localIP (IP-адрес клиент)
- subnetMask (Маска подсети)
- gatewayIP (Шлюз по умолчанию)
- macAddress (MAC-адрес клиент)
- dnsIP (DNS)
- APnum (Число подключенных устройств)
- rssi (Rssi)
- APmac (MAC-адрес точка доступа)
- APip (IP-адрес точка доступа)
 
