## Web-интерфейс
![Настройка реле](https://raw.githubusercontent.com/yuri-afanasiev/sonoff-pow-r2/master/doc/2.0_3.jpg)


## Запрос на включение

`/relay/on`
#### Например `http://192.168.1.233/relay/on`
 
#### Ответ
#### activated - откуда было выполнено действие:
- 0-Кнопка
- 1-Web
- 2-Mqtt
- 3-Timer

 `{"status":"1","activated":"1"} `

## Запрос на выключение
`/relay/off `
#### Например `http://192.168.1.233/relay/off`
#### Ответ 
` {"status":"0","activated":"1"} `

## Запрос на включения таймера
`/relay/timer`
- time (время до отключения реле в секундах) 
#### Ответ 
`{"status":"1"} `
#### Например `http://192.168.1.233/relay/timer?time=30`

## Запрос на сброс таймера
`/relay/timer/off`
#### Ответ 
`{"status":"1"} `
#### Например `http://192.168.1.233/relay/timer/off`