## Запрос
`/reset`
### Например
![](https://raw.githubusercontent.com/yuri-afanasiev/sonoff-pow-r2/master/doc/2.png)
### (Уровень устройства)
` Topic /home/room2/boiler/sonoff-pow2/reset   `                  

#### (Уровень комнаты)
`Topic /home/room2/sonoff-pow2/reset`

#### (Уровень дома)
- Перезагружаются устройства только sonoff-touch

`Topic /home/sonoff-pow2/reset`

#### Ответ 
` Topic /home/room2/boiler/sonoff-pow2/reset/status`

` Message {"status":"1"}`


 