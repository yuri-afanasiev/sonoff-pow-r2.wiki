## Web-интерфейс
![Настройка led](https://raw.githubusercontent.com/yuri-afanasiev/sonoff-pow-r2/master/doc/2.0_4.jpg)

## Запрос на включение 
`/led/on`
#### Например `http://192.168.1.233/led/on`

### Ответ
#### activated - откуда было выполнено действие:

- 1-Web
- 2-Mqtt

 `{"status":"1","activated":"1"} `


## Запрос на выключение
`/led/off`
#### Например `http://192.168.1.233/led/off`

### Ответ
 `{"status":"0","activated":"1"} `