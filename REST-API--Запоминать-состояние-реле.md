## Web-интерфейс
![Запоминать состояние реле](https://raw.githubusercontent.com/yuri-afanasiev/sonoff-pow-r2/master/doc/2.0_6.jpg)

## Запрос для записи данных
`/api20` 
#### Параметры
- save_state 0-off 1-on
### Например 
`http://192.168.1.233/api20?save_state=1`

### Ответ 
`{"status":"1"}`

## Запрос для чтения данных 
 `/json_20`

### Ответ  
{"save_state":"0"}

 