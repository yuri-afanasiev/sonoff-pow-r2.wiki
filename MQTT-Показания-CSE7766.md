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

### Например
![](https://raw.githubusercontent.com/yuri-afanasiev/sonoff-pow-r2/master/doc/2.png)
### (Уровень устройства)
` Topic /home/room2/boiler/sonoff-pow2/energy  `
    
#### Ответ 
`/home/room2/boiler/sonoff-pow2/energy/status`

  `{"voltage":"219.82","current":"0.00","active_power":"0.00","apparent_power":"0.00","reactive_power":"0.00","power_factor":"100.00","energy":"13327.51"}
 `
 	              