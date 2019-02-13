#### Запрос 
`/energy`

Параметры 
- voltage Напряжение 
- current Ток
- active_power Активная мощность
- apparent_power Полная мощность
- reactive_power Реактивная мощность
- power_factor Коэффициент мощности
- energy Энергия

Например `http://192.168.1.233/energy`

#### Ответ
`{"voltage":"215.64","current":"9.38","active_power":"1999.25","apparent_power":"2023.27","reactive_power":"310.88","power_factor":"98.81","energy":"47863.20"}`


[Библиотека для считывания показаний ingeniuske/CSE7766](https://github.com/ingeniuske/CSE7766)


![](https://raw.githubusercontent.com/yuri-afanasiev/sonoff-pow-r2/master/doc/1.png)