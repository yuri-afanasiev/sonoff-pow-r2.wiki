## Web-интерфейс
![Управление кнопкой](https://raw.githubusercontent.com/yuri-afanasiev/sonoff-pow-r2/master/doc/2.0_5.jpg)

## Запрос на включение
 `/button/on `
#### Например  `http://192.168.1.233/button/on `

### Ответ
#### activated - откуда было выполнено действие:

- 1-Web
- 2-Mqtt

 `{"status":"1","activated":"1"} `

## Запрос на выключение
`/button/off`
#### Например  `http://192.168.1.233/button/off `

### Ответ 
 ` {"status":"0","activated":"1"}  `