## Запрос для записи данных (Уровень устройства)
`/mesh/set`

## Параметры 
- on_off (Mesh 0 - OFF 1 - ON)
- apssid (SSID MESH Название точки доступа, которую раздает модуль)
- appassword (MESH Пароль от точки доступа модуля)
- hidden_ssid (Скрывать SSID MESH 0-OFF 1-ON)
- max_connection (MESH Max кол. устройств которые подключаются к 1 модулю 0-8 )


## Запрос для чтения данных (Уровень устройства)
`/mesh/get`

## Например
![](https://raw.githubusercontent.com/yuri-afanasiev/sonoff-pow-r2/master/doc/2.png)

### Запрос
`Topic /home/room2/boiler/sonoff-pow2/mesh/get`

### Ответ
`Topic /home/room2/boiler/sonoff-pow2/mesh/get/status`

### Параметры 
ssid (SSID точки доступа к которой будет подключение)
password (Пароль от точки доступа)