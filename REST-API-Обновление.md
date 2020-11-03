## Web-интерфейс
![Обновление](https://raw.githubusercontent.com/yuri-afanasiev/AFYU/master/doc/img/Обновление.jpg)

## Запрос 
`/esp_update`


### Параметры 
- fs_bin (файловая система)
- code_bin (code самой программы)

Например `http://192.168.1.233/esp_update?fs_bin=http://esptest.esy.es/project6/build/fs.bin&code_bin=http://esptest.esy.es/project6/build/code.bin`

### Ответ
`{"status":"1"}`
