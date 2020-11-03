## Запрос (Уровень устройства)
`/update`

## Параметры 
- code (code самой программы)
- fs (файловая система)

## Например
![](https://raw.githubusercontent.com/yuri-afanasiev/sonoff-pow-r2/master/doc/2.png)

`Topic /home/room2/boiler/sonoff-pow2/update` 

`Message  {"code":"http://github.com/yuri-afanasiev/sonoff-pow-r2/raw/master/build/code.bin","fs":"http://github.com/yuri-afanasiev/sonoff-pow-r2/raw/master/build/0xD3000.bin"}`

### Ответ
`Topic /home/room2/boiler/sonoff-pow2/update/status `

`Message  {"status":"1"}`