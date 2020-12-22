



## Глоссарий

**Блок (block)** - Минимальная территория на карте (список точек) 

**Зона (area)** - Набор блоков, в которых находятся, привязанные к ней Пункты выдачи и к которой привязан определенный Пункт базирования 

**Пункт базирования (home point)** - место, принадлежащее конкретной Локации, где курьеры отмечают о выходе и закрытии смены, получают и сдают инвентарь для доставки заказов.  (Сокращенно **ПБ**)

**Пункт выдачи (shop)** - место передачи курьеру готовой продукции для доставки. Пункты выдачи привязаны к определенной Локации.   (Сокращенно **ПВ**)

**Курьер** **(agent)** - физическое лицо, осуществляющее доставку готовой продукции до клиента. Привязаны к определенной Локации.



##  homePoint_schedule

**Описание** 

Сервис предназначен для формирования режима, графика работы пункта базирования и курьера

#### Пункты базирования 

Модель данных

| Поле             | Тип       | Описание                         | Пример                                               |
| ---------------- | --------- | -------------------------------- | ---------------------------------------------------- |
| id               | uuid      | Уникальный идентификатор         | 72637ff2-443f-11e7-80e5-005056ae40e3                 |
| cityId           | uuid      | Уникальный идентификатор города  | 72637ff2-443f-11e7-80e5-005056ae40e3                 |
| areaId           | uuid      | Уникальный идентификатор локации | 72637ff2-443f-11e7-80e5-005056ae40e3                 |
|                  |           |                                  |                                                      |
| homePointName    | char(255) | Наименование пункта базирования  | Автовская                                            |
| homePointAddress | char(255) | Адрес пункта базирования         | САНКТ-ПЕТЕРБУРГ, НОВГОРОДСКАЯ УЛ., дом № 12, кв. 123 |

##### API

###### Получение пунктов базирования

GET /home_points{?cityId, limit,page,sort}

**response**

body 

```
 [{
   "Id": "50972ada-7f16-4e4d-b310-fcf51be43f7a",
   "cityId": "50972ada-7f16-4e4d-b310-fcf51be43f7a",
   "areaId": "50972ada-7f16-4e4d-b310-fcf51be43f7a",
   "shopId": "50972ada-7f16-4e4d-b310-fcf51be43f7a",
   "homePointName": "Автовская",
   "homePointAddress": "САНКТ-ПЕТЕРБУРГ, НОВГОРОДСКАЯ УЛ., дом № 12, кв. 123",
    "homePoinCoordinates": {
    "lat": 54.21328,
    "lng": 24.759645
  },
 }]
```

###### Получение пункта базирования

GET /home_points{?homePointId}

**response**

```
 {
   "Id": "50972ada-7f16-4e4d-b310-fcf51be43f7a",
   "cityId": "50972ada-7f16-4e4d-b310-fcf51be43f7a",
   "areaId": "50972ada-7f16-4e4d-b310-fcf51be43f7a",
   "shopId": "50972ada-7f16-4e4d-b310-fcf51be43f7a",
   "homePointName": "Автовская",
   "homePointAddress": "САНКТ-ПЕТЕРБУРГ, НОВГОРОДСКАЯ УЛ., дом № 12, кв. 123",
 }
```

###### Передача пункта базирования

POST /home_points{?homePointId}

request

```
 {
   "Id": "50972ada-7f16-4e4d-b310-fcf51be43f7a",
   "cityId": "50972ada-7f16-4e4d-b310-fcf51be43f7a",
   "areaId": "50972ada-7f16-4e4d-b310-fcf51be43f7a",
   "shopId": "50972ada-7f16-4e4d-b310-fcf51be43f7a",
   "homePointName": "Автовская",
   "homePointAddress": "САНКТ-ПЕТЕРБУРГ, НОВГОРОДСКАЯ УЛ., дом № 12, кв. 123",
 }
```

###### Удаление пункта базирования

DELETE /home_points{?homePointId}

#### Режим работы пункта базирования (homePointShedule)

**Модель данных**

| Поле             | Тип       | Описание                                    | Пример                               |
| ---------------- | --------- | ------------------------------------------- | ------------------------------------ |
| homePointId      | uuid      | Уникальный идентификатор пункта базирования | 72637ff2-443f-11e7-80e5-005056ae40e3 |
| homePointName    | char(255) | Наименование пункта базирования             | Автовская                            |
| dayOfWeek        | char(255) | День недели                                 | monday                               |
| shiftName        | char(255) | Название рабочей смены                      | morning                              |
| workingHoursFrom | datetime  | Время начала смены                          | 2017-05-29T11:58:59.000Z             |
| workingHoursTo   | datetime  | Время завершения смены                      | 2017-05-29T11:58:59.000Z             |

##### API

###### Получение режимов работ пунктов базирования

GET /homePoint_schedule{?cityId, limit,page,sort}

**response**

Body

```
 [{
   "homePointId": "50972ada-7f16-4e4d-b310-fcf51be43f7a",
   "homePointName": "Автовская",
   "homePointAddress": "САНКТ-ПЕТЕРБУРГ, НОВГОРОДСКАЯ УЛ., дом № 12, кв. 123",
   "homePointShedule": [{
   "dayOfWeek": "monday",
     "shifts": [{
       "shiftName": "morning",
       "workingHoursFrom": "2017-05-29T12:28:53.000Z",
       "workingHoursTo": "2017-05-29T19:28:53.000Z"
     }]     
   }]
 }]
```

###### Получение режима работы пункта базирования

GET /homePoint_schedule{?homePointId} 

**response**

Body

```
 {
   "homePointId": "50972ada-7f16-4e4d-b310-fcf51be43f7a",
   "homePointShedule": [{
   "dayOfWeek": "monday",
     "shifts": [{
       "shiftName": "morning",
       "workingHoursFrom": "2017-05-29T12:28:53.000Z",
       "workingHoursTo": "2017-05-29T19:28:53.000Z"
     }]
   }]
 }
```

###### Передача режима работы пункта базирования

POST /homePoint_schedule{?homePointId} 

request  

```
 {
   "homePointId": "50972ada-7f16-4e4d-b310-fcf51be43f7a",
   "homePointShedule": [{
   "dayOfWeek": "monday",
     "shifts": [{
       "shiftName": "morning",
       "workingHoursFrom": "2017-05-29T12:28:53.000Z",
       "workingHoursTo": "2017-05-29T19:28:53.000Z"
     }]
   }]
 }
```



###### Изменение режима работы пункта базирования

PUT /homePoint_schedule{?homePointId} 

**request** 

Body

```
 {
   "homePoint": "50972ada-7f16-4e4d-b310-fcf51be43f7a",
   "homePointShedule": [{
   "dayOfWeek": "monday",
     "shifts": [{
       "shiftName": "morning",
       "workingHoursFrom": "2017-05-29T12:28:53.000Z",
       "workingHoursTo": "2017-05-29T19:28:53.000Z"
     }]
   }]
 }
```

###### Удаление режима работы пункта базирования

DELETE /homePoint_shedule({?homePointId})

#### Режим работы курьера 

**Модель данных**

| Поле             | Тип       | Описание                                    | Пример                               |
| ---------------- | --------- | ------------------------------------------- | ------------------------------------ |
| agentId          | uuid      | Уникальный идентификатор курьера            | 72637ff2-443f-11e7-80e5-005056ae40e3 |
| dayOfWeek        | char(255) | День недели                                 | monday                               |
| shiftName        | char(255) | Название смены                              | morning                              |
| workingHoursFrom | datetime  | Время начала смены                          | 2017-05-29T11:58:59.000Z             |
| workingHoursTo   | datetime  | Время завершения смены                      | 2017-05-29T11:58:59.000Z             |
| updateAt         | datetime  | Дата редактирования графика работы магазина | 2017-05-29T11:58:59.000Z             |

##### API

###### Получение режимов работ работы курьеров для пункта базирования

GET /agent_schedule{?homePointId, limit,page,sort}

Body

```
 {
   "agentId": "50972ada-7f16-4e4d-b310-fcf51be43f7a",
   "ФИО"
   "Телефон"
   "agentShedule": [{
   "dayOfWeek": "monday",
     "shifts": [{
       "shiftName": "morning",
       "workingHoursFrom": "2017-05-29T12:28:53.000Z",
       "workingHoursTo": "2017-05-29T19:28:53.000Z"
     }]
   }]
 }
```

###### 

###### Получение режима работы курьера

GET /agent_schedule{?agentId} 

**response**

Body

```
 {
   "agentId": "50972ada-7f16-4e4d-b310-fcf51be43f7a",
   "ФИО"
   "Телефон"
   "agentShedule": [{
   "dayOfWeek": "monday",
     "shifts": [{
       "shiftName": "morning",
       "workingHoursFrom": "2017-05-29T12:28:53.000Z",
       "workingHoursTo": "2017-05-29T19:28:53.000Z"
     }]
   }]
 }
```

###### Изменение режима работы курьера

PUT /agent_schedule{?agentId} 

```
 {
   "agentId": "50972ada-7f16-4e4d-b310-fcf51be43f7a",
   "agentShedule": [{
   "dayOfWeek": "monday",
     "shifts": [{
       "shiftName": "morning",
       "workingHoursFrom": "2017-05-29T12:28:53.000Z",
       "workingHoursTo": "2017-05-29T19:28:53.000Z"
     }]
   }]
 }
```

###### Передача режима работы курьера

POST /agent_schedule{?agentId} 

request 

```
 {
   "agentId": "50972ada-7f16-4e4d-b310-fcf51be43f7a",
   "agentShedule": [{
   "dayOfWeek": "monday",
     "shifts": [{
       "shiftName": "morning",
       "workingHoursFrom": "2017-05-29T12:28:53.000Z",
       "workingHoursTo": "2017-05-29T19:28:53.000Z"
     }]
   }]
 }
```

###### Удаление режима работы курьера

DELETE /agent_schedule{?agentId}

#### График работы пункта выдачи по дням (homePointPlans)

Модель данных

| Поле                   | Тип       | Описание                                      | Пример                               |
| ---------------------- | --------- | --------------------------------------------- | ------------------------------------ |
| homePointId            | uuid      | Уникальный идентификатор пункта выдачи        | 72637ff2-443f-11e7-80e5-005056ae40e3 |
| homePointDate          | datetime  | Дата работы пункта выдачи                     | 2017-06-17T21:00:00Z                 |
| homePointAgentsBalance | num       | Потребность в курьерах                        | -2                                   |
| swiftId                | uuid      | Уникальный идентификатор смены графика работы | 37829de0-4459-11e7-80e3-005056ae0185 |
| swiftName              | char(255) | Название смены                                | morning                              |
| workingHoursFrom       | num       | Время начала работы по графику                | 72637ff2-443f-11e7-80e5-005056ae40e3 |
| workingHoursTo         | num       | Время завершения работы по графику            | 72637ff2-443f-11e7-80e5-005056ae40e3 |

##### Алгоритм работы

Генерация расписания работы магазина на след неделю(пт по умолчанию)

1. Получить режим работы магазина 
2. Получить последний созданный день графика работы
3. Создать график работы на homePoint_SETTING/homePoint_PLAN_PERIOD

##### API

###### Получение графиков работ пунктов базирования по дням с фильтром по городу

GET /homePoint_plan{?cityId, homePointStartDate, homePointEndDate}

**response**

Body

```
 [{
  homePointId: "50972ada-7f16-4e4d-b310-fcf51be43f7a",
  homePointDate: "2017-06-17T21:00:00Z",
  homePointAgentsBalance: -2,
  homePointAgentsTotal: 100,
  homePointPlanShifts: [{
    shiftId: "50972ada-7f16-4e4d-b310-fcf51be43f7a",
    swiftName: "morning",
    workingHoursFrom: "2017-05-29T12:28:53.000Z",
    workingHoursTo: "2017-05-29T12:28:53.000Z"
  }]
}]
```

###### Получение графика работы пункта базирования по дням

GET /homePoint_plan_day{?homePointId, homePointStartDate, homePointEndDate}

**response**

Body

```
{
  homePointId: "50972ada-7f16-4e4d-b310-fcf51be43f7a",
  homePointDate: "2017-06-17T21:00:00Z",
  homePointAgentsBalance: -2,
  homePointAgentsTotal: 100,
  homePointPlanShifts: [{
    shiftId: "50972ada-7f16-4e4d-b310-fcf51be43f7a",
    swiftName: "morning",
    workingHoursFrom: "2017-05-29T12:28:53.000Z",
    workingHoursTo: "2017-05-29T12:28:53.000Z"
  }]
}
```

###### Изменение смены графика пункты базирования 

PUT /homePoint{?shiftId} 

```
{
  homePointPlanShifts: [{
  	shiftId: "50972ada-7f16-4e4d-b310-fcf51be43f7a",
    swiftName: "morning",
    workingHoursFrom: "2017-05-29T12:28:53.000Z",
    workingHoursTo: "2017-05-29T12:28:53.000Z"
  }],
}
```



#### График работы пункта выдачи по часам 

##### API

| Поле                | Тип      | Описание                                         | Пример                               |
| ------------------- | -------- | ------------------------------------------------ | ------------------------------------ |
| homePointId         | uuid     | Уникальный идентификатор пункта выдачи           | 37829de0-4459-11e7-80e3-005056ae0185 |
| homePointDate       | datetime | Дата работы пункта выдачи                        | 2017-05-29T11:58:59.000Z             |
| hourId              | uuid     | Уникальный идентификатор рабочего часа           | 37829de0-4459-11e7-80e3-005056ae0185 |
| hour                | num      | Рабочий час (от 1 до 24)                         | 3                                    |
| hourAgentsBalance   | num      | Потребность в курьерах на час                    | -5                                   |
| expectedOrdersCount | num      | Ожидаемое количество заказов                     | 10                                   |
| factAgentsCount     | num      | Количество агентов в графике                     | 5                                    |
| needAgentsCount     | num      | Необходимое количество агентов                   | 6                                    |
| statAgentsCount     | num      | Статистически зафиксированное количество агентов | 6                                    |
| agentWorkLoad       | float    | Коэффициент загруженности агента                 | 3.5                                  |

###### Получение графика работы пункта базирования по часам дня

GET /homePoint_plan_hours{?homePointId, homePointDateId}

```
{
  homePointId: "50972ada-7f16-4e4d-b310-fcf51be43f7a",
  homePointDate: "2017-06-17T21:00:00Z",
  homePointPlanHours: [{
    hourId: "50972ada-7f16-4e4d-b310-fcf51be43f7a",
    hour: 1,
    hourAgentsBalance: 1,
    expectedOrders: 10,
    factAgentsCount: 3,
    needAgentsCount: 5,
    statAgentsCount: 3,
    agentWorkload: 3,2
  }]
}
```

###### Изменение настроек количества курьеров на конкретный час пункта выдачи

PUT /homePoint_plan_hour_couriers{?hourId} 

```
{
 homePointPlanHours: [{
    hourId: "50972ada-7f16-4e4d-b310-fcf51be43f7a",
    hour: 1,
    hourAgentsBalance: 1,
    expectedOrdersCount: 10,
    factAgentsCount: 3,
    needAgentsCount: 5,
    statAgentsCount: 3,
    agentWorkload: 3,2
  },
}

```

###### Удаление графика работы пункта выдачи по дням

###### Удаление графика работы пункта выдачи по часам

#### График работы курьера

| Поле             | Тип       | Описание                        | Пример                               |
| ---------------- | --------- | ------------------------------- | ------------------------------------ |
| agentId          | uuid      | Уникальный идентификатор агента | 37829de0-4459-11e7-80e3-005056ae0185 |
| agentPlanDate    | datetime  | Дата (день по графику)          | 2017-06-17T21:00:00Z                 |
| dayOfWeek        | char(255) | День недели                     | monday                               |
| shiftName        | char(255) | Название смены                  | morning                              |
| workingHoursFrom | num       | Время начала смены              | 72637ff2-443f-11e7-80e5-005056ae40e3 |
| workingHoursTo   | num       | Время завершения смены          | 72637ff2-443f-11e7-80e5-005056ae40e3 |

##### API

###### Получение графика работы курьера

GET /agent_plan{?agentId} 

**response**

body

```
 { 
 "agentId": "50972ada-7f16-4e4d-b310-fcf51be43f7a",
  "agentPlanDate": "2017-06-17T21:00:00Z",
   "plan": [{
   "dayOfWeek": "monday",
     "shifts": [{
       "shiftName": "morning",
       "workingHoursFrom": "2017-05-29T12:28:53.000Z",
       "workingHoursTo": "2017-05-29T19:28:53.000Z"
     }]
   }]
 }
```

###### Передача графика работы курьера 

POST  /agent_plan{?agentId} 

request 

```
 {
   "agentId": "50972ada-7f16-4e4d-b310-fcf51be43f7a",
   "agentPlanDate": "2017-06-17T21:00:00Z",
   "plan": [{
     "dayOfWeek": "monday",
     "shifts": [{
       "shiftName": "morning",
       "workingHoursFrom": "2017-05-29T12:28:53.000Z",
       "workingHoursTo": "2017-05-29T19:28:53.000Z"
     }]
   }]
 }
```

###### Изменение графика работы курьера 

PUT /agent_plan{?agentId} 

```
 {
   "agentId": "50972ada-7f16-4e4d-b310-fcf51be43f7a",
   "agentPlanDate": "2017-06-17T21:00:00Z",
   "plan": [{
     "dayOfWeek": "monday",
     "shifts": [{
       "shiftName": "morning",
       "workingHoursFrom": "2017-05-29T12:28:53.000Z",
       "workingHoursTo": "2017-05-29T19:28:53.000Z"
     }]
   }]
 }
```

###### Удаление графика работы курьера

DELETE  /agent_plan{?agentId} 



## Статистика выполнения заказов на период

## Shop_statistic

### Описание 

Назначение сервиса - создание статистик по различным показателям количества заказов и количеству курьеров на смену по часам

### Модели данных

**Журнал запуска статистики** **(log) в Timer2**

| Поле    | Тип      | Описание                               | Пример                                 |
| ------- | -------- | -------------------------------------- | -------------------------------------- |
| shopId  | uuid     | Уникальный идентификатор пункта выдачи | "72637ff2-443f-11e7-80e5-005056ae40e3" |
| lastRun | datetime | Время последнего запуска               | 2017-05-29T11:58:59.000Z               |
| nextRun | datetime | Время следующего запуска               | 2017-05-29T11:58:59.000Z               |

**Статистика по заказам и курьерам пункта выдачи**

| Поле                                       | Тип       | Описание                                                     | Пример                                 |
| ------------------------------------------ | --------- | ------------------------------------------------------------ | -------------------------------------- |
| id                                         | uuid      | Уникальный идентификатор                                     | “37829de0-4459-11e7-80e3-005056ae0185" |
| areaId                                     | uuid      | Уникальный идентификатор локации                             | “37829de0-4459-11e7-80e3-005056ae0185" |
| shoptId                                    | uuid      | Уникальный идентификатор пункта выдачи                       | “37829de0-4459-11e7-80e3-005056ae0185" |
| dayOfWeek                                  | char(255) | День недели                                                  | monday                                 |
| hour                                       | int       | Конкретный час дня недели                                    | 01                                     |
| expectedOrdersCount                        | int       | Нормативное (Ожидаемое) количество заказов на конкретный час | 12                                     |
| needAgentsCount                            | int       | Нормативное (Необходимое) количество курьеров на конкретный час | 12                                     |
| statOrdersCount (будет ли использоваться?) | int       | Статистика количества  выполненных заказов на конкретный час | 12                                     |
| statAgentsCount                            | int       | Статистика количества курьеров на конкретный час по выполненным заказам | 8                                      |
| changeNormAt                               | datetime  | Дата внесения нормативов                                     | 2017-05-29T11:58:59.000Z               |
| statAt                                     | datetime  | Дата записи статистики                                       | 2017-05-29T11:58:59.000Z               |
|                                            |           |                                                              |                                        |

### API

Получение списка статистик по пункту выдачи

GET /homePoint_statstic{?homePointid} 

**URI Parameters** 

**shop_id**  Уникальный идентификатор пункта выдачи **Example:** 23601e27-c067-4c98-91f9-2f52b07a2215

**Response**

```
[{
  "id": "37829de0-4459-11e7-80e3-005056ae0185",
  "shopId": "50972ada-7f16-4e4d-b310-fcf51be43f7a",
  "statistics": {
    "hours": [{
      "hour": 11, 
      "expectedOrdersCount": 2,
      "needAgentsCount": 4,
      "statOrdersCount ": 4,
      "statAgentsCount": 7
    }],
    "dayOfWeek": "monday"
  }
  "changeNormAt": "2017-05-29T12:28:53.000Z",
  "statAt": "2017-05-29T12:28:53.000Z",
}]
```

##  

## Timer2 

**Описание**

Назначение сервиса - генерация статистики по количеству заказов и загруженности курьеров по сменам 

**Алгоритм работы**

1. Каждый день выбрать из SHOP_STAT.LOG все SHOP_ID требующий статистики NEXT_RUN <= текущему дню или пусто

2. Запускать /set_statistic

3. Рассчитывать след. Дату запуска статистика SHOP_STAT.LOG Записывать или создавать запись в журнал LAST_RUN = текущая датаNEXT_RUN = LAST_RUN + SETTING. STAT_SHOP_PERIOD INT * 30

   Генерация расписания работы магазина на след неделю(пт по умолчанию)

   1. Получить режим работы магазина. 
   2. Получить последний созданный день графика работы. 
   3. Создать график работы на SHOP_SETTING/SHOP_PLAN_PERIOD

## Алгоритм расчета статистики

1. Получить список заказов по пункту выдачи за определенный период

 2. Сгруппировать данные поshopId, DayOfWeek(deliveredAt), HourOfDay(deliveredAt)И получить значенияAVG(agentId) - среднее кол-во курьеров в час и день неделиAVG(ID) - - среднее кол-во заказов в час и день недели

 3. Рассчитывать след. Дату запуска статистика SHOP_STAT.LOGЗаписывать или создавать запись в журналLAST_RUN = текущая датаNEXT_RUN = LAST_RUN + SETTING. STAT_SHOP_PERIOD INT * 30

    







