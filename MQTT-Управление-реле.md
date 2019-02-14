## Запрос
`/relay`

## Параметры 
- status 0 - OFF 1 - ON

## Например
![](https://raw.githubusercontent.com/yuri-afanasiev/sonoff-pow-r2/master/doc/2.png)
### (Уровень устройства)
#### Включение
`Topic /home/room2/boiler/sonoff-pow2/relay`

`Message  {"status":"1"}`
#### Ответ 
` Topic /home/room2/boiler/sonoff-pow2/relay/status `

`Message  {"status":"1","activated":"2"}`
#### Выключение
`Topic /home/room2/boiler/sonoff-pow2/relay  `

`Message  {"status":"0"}`
#### Ответ 
`Topic /home/room2/boiler/sonoff-pow2/relay/status  `

` Message  {"status":"0","activated":"2"}`

### (Уровень комнаты)
- На команды реагируют все выключатели которые находятся в комнате
#### Включение
` Topic /home/room1/sonoff-touch/relay `

` Message  {"status":"1"}`
#### Ответ
` Topic /home/room2/sonoff-pow2/relay/status  `

` Message  {"status":"1","activated":"2"}`
#### Выключение
` Topic /home/room2/sonoff-pow2/relay `   

` Message  {"status":"0"}`
#### Ответ
`Topic /home/room2/sonoff-pow2/relay/status`

` Message  {"status":"0","activated":"2"}`

### (Уровень дома)
- На команды реагируют все выключатели которые находятся в доме
#### Включение  
` Topic /home/sonoff-pow2/relay`

` Message  {"status":"1"}`
#### Ответ 
`Topic /home/sonoff-pow2/relay/status ` 

` Message  {"status":"1","activated":"2"}`
#### Выключение 
`Topic /home/sonoff-pow2/relay `      

`Message  {"status":"0"}`
#### Ответ 
` Topic /home/sonoff-pow2/relay/status  `

` Message  {"status":"0","activated":"2"}`