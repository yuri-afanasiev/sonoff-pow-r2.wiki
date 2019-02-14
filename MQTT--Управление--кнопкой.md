- Кнопку можно выключить и тогда она не будет реагировать на нажатие
- Состояние кнопки не сохраняется при перезагрузке 

## Нажатие на кнопку  при подключенном mqtt

### activated - откуда было выполнено действие:
- 0-Кнопка
- 1-Web
- 2-Mqtt
#### Включение  
` Topic /home/room2/boiler/sonoff-pow2/relay/status`

`Message  {"status":"1","activated":"0"} `
#### Выключение
` Topic /home/room2/boiler/sonoff-pow2/relay/status`  

`Message  {"status":"0","activated":"0"}`

## Управление  кнопкой
## Запрос
`/button`

## Параметры 
- status 0 - OFF 1 - ON

## Например
![](https://raw.githubusercontent.com/yuri-afanasiev/sonoff-pow-r2/master/doc/2.png)

### (Уровень устройства)
#### Включение 
``` Topic /home/room2/boiler/sonoff-pow2/button ```

``` Message {"status":"1"} ```

#### Ответ
``` Topic /home/room2/boiler/sonoff-pow2/button/status ```
   
``` Message {"status":"1","activated":"2"} ```

#### Выключение
``` Topic /home/room2/boiler/sonoff-pow2/button  ```    

``` Message {"status":"0"} ```

#### Ответ
``` Topic /home/room2/boiler/sonoff-pow2/button/status  ```

``` Message {"status":"0","activated":"2"} ```

### (Уровень комнаты)
#### Включение 
``` Topic /home/room2/sonoff-pow2/button ``` 
  
``` Message {"status":"1"} ```

#### Ответ
``` Topic /home/room2/boiler/sonoff-pow2/button/status ```

``` Message {"status":"1","activated":"2"} ```

#### Выключение 
``` Topic /home/room2/sonoff-pow2/button ```     

``` Message {"status":"0"} ```

#### Ответ 
``` Topic /home/room2/boiler/sonoff-pow2/button/status ``` 
  
``` Message {"status":"0","activated":"2"} ```

###  (Уровень дома)
#### Включение 
```Topic /home/sonoff-pow2/button ``` 
  
``` Message {"status":"1"}```

#### Ответ 
``` Topic /home/room2/boiler/sonoff-pow2/button/status ``` 

``` Message {"status":"1","activated":"2"} ```

#### Выключение
` Topic /home/sonoff-pow2/button  `

``` Message {"status":"0"} ```

#### Ответ 
` Topic /home/room2/boiler/sonoff-pow2/button/status  `

` Message {"status":"0","activated":"2"} `
