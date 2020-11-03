## Запрос
`/save_state`

### Параметры
- status (0-off 1-on)
## Например
![](https://raw.githubusercontent.com/yuri-afanasiev/sonoff-pow-r2/master/doc/2.png)

### Запрос 
`Topic /home/room2/boiler/sonoff-pow2/save_state `  
      
`Message {"status":"1"} 

### Ответ
` Topic /home/room2/boiler/sonoff-pow2/save_state/status `
  
`Message {"status":"1"} ` 