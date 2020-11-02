## Запрос для записи данных
 `/api  `
### Параметры
- ssid   (SSID точки доступа к которой будет подключение) 
- password   (Пароль от точки доступа)
- connection_time   (Время в период которого модуль будет подключаться к сети. В секундах)
- time_reconnect    (Время в период которого модуль будет подключаться к сети, если связь прервалась. После окончание времени модуль раздаст свою точку доступа)
- on_off (MESH 0-OFF 1-ON) 
- apssid     (SSID MESH Название точки доступа, которую раздает модуль)
- appassword    (MESH Пароль от точки доступа модуля)
- hidden_ssid   (Скрывать SSID MESH 0-OFF 1-ON)
- max_connection (MESH  Max кол. устройств  которые подключаются к 1 модулю  0-8 ) 
- www_username   (Логин к web-интерфейсу и REST API)
- www_password   (Пароль к web-интерфейсу и REST API)
#### Например 
`http://192.168.1.119/api?ssid=test&password=test&connection_time=30&time_reconnect=600&on_off=1&apssid=mesh&appassword=12345678&hidden_ssid=0&max_connection=8&www_username=admin&www_password=admin`

## Запрос для чтения данных 
 `/config `
### Ответ 
`{"ssid":"test","password":"test","apssid":"mesh","appassword":"12345678","www_username":"admin","www_password":"admin","connection_time":30,"time_reconnect":600,"on_off":1,"hidden_ssid":0,"max_connection":8,"localIP":"192.168.1.119","subnetMask":"255.255.255.0","gatewayIP":"192.168.1.1","macAddress":"2C:F4:32:BF:0F:EE","dnsIP":"192.168.1.1","APnum":0,"rssi":-69,"APmac":"2E:F4:32:BF:0F:EE","APip":"192.168.2.1"}`

## Web-интерфейс
![Настройки подключения](https://raw.githubusercontent.com/yuri-afanasiev/sonoff-pow-r2/master/doc/2.0_1.jpg)
