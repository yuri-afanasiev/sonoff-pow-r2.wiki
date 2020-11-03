## Web-интерфейс
![Настройки MQTT](https://raw.githubusercontent.com/yuri-afanasiev/sonoff-pow-r2/master/doc/2.0_7.jpg)


## Запрос для записи данных
 ```/api19  ```
### Параметры
- on_off  (0-off 1-on)
- server_mqtt (Cервер MQTT)
- port (Порт)
- username_mqtе (Логин)      
- password_mqtt (Пароль)
- name (Имя устройства)
- group (room1 ... room20)

#### Например 
 ` /api19?on_off=1&server_mqtt=&port=&username_mqtt=&password_mqtt=&name=switch&group=room1  `

### Ответ
 `  {"status":"1"}  `

## Запрос для чтения данных
```/json19``` 

### Ответ

`{"on_off":"1","server_mqtt":"","port":"","username_mqtt":"","password_mqtt":"","name":"boiler","group":"room1","device_level":"/home/room2/boiler/sonoff-pow2","room_level":"/home/room2/sonoff-pow2","house_level":"/home/sonoff-pow2"} `
