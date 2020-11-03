## Web-интерфейс
![Настройки MQTT](https://raw.githubusercontent.com/yuri-afanasiev/sonoff-pow-r2/master/doc/2.0_8.jpg)

## Запрос 
`/energy`

### Параметры 
- voltage (Напряжение) 
- current (Ток)
- active_power (Активная мощность)
- apparent_power (Полная мощность)
- reactive_power (Реактивная мощность)
- power_factor (Коэффициент мощности)
- energy_kwh (Энергия kWh)

### Например 
`http://192.168.1.233/energy`

### Ответ

`{"voltage":214.683,"current":0,"active_power":0,"apparent_power":0,"reactive_power":0,"power_factor":100,"energy_kwh":0.074226}`

[Библиотека для считывания показаний ingeniuske/CSE7766](https://github.com/ingeniuske/CSE7766)
