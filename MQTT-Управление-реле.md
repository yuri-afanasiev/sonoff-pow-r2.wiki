## Запрос
`/relay`

## Параметры 
- status (0 - OFF 1 - ON)

## Например
![](https://raw.githubusercontent.com/yuri-afanasiev/sonoff-pow-r2/master/doc/2.png)
### (Уровень устройства)
### Включение
`Topic /home/room2/boiler/sonoff-pow2/relay`

`Message  {"status":"1"}`
### Ответ 
` Topic /home/room2/boiler/sonoff-pow2/relay/status `

`Message  {"status":"1","activated":"2"}`

#### activated - откуда было выполнено действие:
- 0-Кнопка
- 1-Web
- 2-Mqtt
- 3-Timer

### Выключение
`Topic /home/room2/boiler/sonoff-pow2/relay  `

`Message  {"status":"0"}`
### Ответ 
`Topic /home/room2/boiler/sonoff-pow2/relay/status  `

` Message  {"status":"0","activated":"2"}`

## (Уровень комнаты)
- На команды реагируют все pow2 которые находятся в комнате
### Включение
` Topic /home/room1/sonoff-pow2/relay `

` Message  {"status":"1"}`
### Ответ
` Topic /home/room2/sonoff-pow2/relay/status  `

` Message  {"status":"1","activated":"2"}`
### Выключение
` Topic /home/room2/sonoff-pow2/relay `   

` Message  {"status":"0"}`
### Ответ
`Topic /home/room2/sonoff-pow2/relay/status`

` Message  {"status":"0","activated":"2"}`

## (Уровень дома)
- На команды реагируют все pow2 которые находятся в доме
### Включение  
` Topic /home/sonoff-pow2/relay`

` Message  {"status":"1"}`
### Ответ 
`Topic /home/sonoff-pow2/relay/status ` 

` Message  {"status":"1","activated":"2"}`
### Выключение 
`Topic /home/sonoff-pow2/relay `      

`Message  {"status":"0"}`
### Ответ 
` Topic /home/sonoff-pow2/relay/status  `

` Message  {"status":"0","activated":"2"}`

# Запрос на включения таймера (Уровень устройства)
`/relay/timer`
- time (время до отключения реле в секундах) 

### Например
` Topic /home/sonoff-pow2/relay/timer`

` Message  {"time":"30"}`
### Ответ 
` Topic /home/sonoff-pow2/relay/status`

` Message  {"status":"1","activated":"3"}`

activated - откуда было выполнено действие:
- 3-Timer

# Запрос на сброс таймера
`/relay/timer/off`
### Например
` Topic /home/sonoff-pow2/relay/timer/off`
### Ответ 
` Topic /home/sonoff-pow2/relay/status`

` Message  {"status":"0","activated":"3"}`