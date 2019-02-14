#### Запрос для записи данных
 `/sending_data `
#### Параметры
- on_off_thingspeak           (0-off 1-on) 
- api_key_thingspeak          (Ключ для записи показаний)
- interval_time_thingspeak    (Частота отправки)
- on_off_narodmon             (0-off 1-on)
- interval_time_narodmon      (Частота отправки)
- on_off_your_server          (0-off 1-on)
- interval_time_your_server   (Частота отправки)
- host_your_server 
- port_your_server 
- url_your_server 

#### Например 
`http://192.168.1.7/sending_data?on_off_thingspeak=1&api_key_thingspeak=&interval_time_thingspeak=60&on_off_narodmon=1&interval_time_narodmon=300&on_off_your_server=0&interval_time_your_server=0&host_your_server=&port_your_server=&url_your_server=`

#### Запрос для чтения данных 
 `/sending_data_json `

#### Ответ  `{"on_off_thingspeak":"1","api_key_thingspeak":"","interval_time_thingspeak":"60","on_off_narodmon":"1","interval_time_narodmon":"300","on_off_your_server":"0","interval_time_your_server":"0","host_your_server":"","port_your_server":"","url_your_server":""}`

