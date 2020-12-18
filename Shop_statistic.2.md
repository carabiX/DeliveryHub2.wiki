##  **Shop_schedule**

**Описание** 

Сервис предназначен для формирования режима, графика работы пункта выдачи и курьера

#### Режим работы пункта выдачи (shopShedule)

**Модель данных**

| Поле             | Тип       | Описание                               | Пример                               |
| ---------------- | --------- | -------------------------------------- | ------------------------------------ |
| shopId           | uuid      | Уникальный идентификатор пункта выдачи | 72637ff2-443f-11e7-80e5-005056ae40e3 |
| dayOfWeek        | char(255) | День недели                            | monday                               |
| shiftName        | char(255) | Название рабочей смены                 | morning                              |
| workingHoursFrom | datetime  | Время начала смены                     | 2017-05-29T11:58:59.000Z             |
| workingHoursTo   | datetime  | Время завершения смены                 | 2017-05-29T11:58:59.000Z             |

##### API

###### Получение режимов работ пунктов выдачи

GET /shop_schedule/{?merchantId,cityId,areaId, shopId,limit,page,sort}

**response**

Body

```
 [{
   "shopId": "50972ada-7f16-4e4d-b310-fcf51be43f7a",
   "shedule": [{
   "dayOfWeek": "monday",
     "shifts": [{
       "shiftName": "morning",
       "workingHoursFrom": "2017-05-29T12:28:53.000Z",
       "workingHoursTo": "2017-05-29T19:28:53.000Z"
     }]     
   }]
 }]
```

###### Получение режима работы пункта выдачи

GET /shop_schedule/{?shopId} 

**response**

Body

```
 {
   "shopId": "50972ada-7f16-4e4d-b310-fcf51be43f7a",
   "shedule": [{
   "dayOfWeek": "monday",
     "workShifts": [{
       "workShift": "morning",
       "workingHoursFrom": "2017-05-29T12:28:53.000Z",
       "workingHoursTo": "2017-05-29T19:28:53.000Z"
     }]
   }]
 }
```

###### Передача режима работы пункта выдачи

POST /shop_schedule/{?shopId} 

request  

```
 {
   "shopId": "50972ada-7f16-4e4d-b310-fcf51be43f7a",
   "shedule": [{
   "dayOfWeek": "monday",
     "workShifts": [{
       "workShift": "morning",
       "workingHoursFrom": "2017-05-29T12:28:53.000Z",
       "workingHoursTo": "2017-05-29T19:28:53.000Z"
     }]
   }]
 }
```



###### Изменение режима работы пункта выдачи

PUT /shop_schedule/{?shopId} 

**request** 

Body

```
 {
   "shopId": "50972ada-7f16-4e4d-b310-fcf51be43f7a",
   "shopShedule": [{
   "dayOfWeek": "monday",
     "workShifts": [{
       "workShift": "morning",
       "workingHoursFrom": "2017-05-29T12:28:53.000Z",
       "workingHoursTo": "2017-05-29T19:28:53.000Z"
     }]
   }]
 }
```

###### Удаление режима работы пункта выдачи 

DELETE /shop_shedule({?shopId})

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

###### Получение режима работы курьера

GET /agent_schedule/{?agentId} 

**response**

Body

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

###### Изменение режима работы курьера

PUT /agent_schedule/{?agentId} 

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

POST /agent_schedule/{?agentId} 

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

DELETE /agent_schedule/{?agentId}



#### График работы пункта выдачи по дням (shopPlans)

Модель данных

| Поле              | Тип       | Описание                                      | Пример                               |
| ----------------- | --------- | --------------------------------------------- | ------------------------------------ |
| shopId            | uuid      | Уникальный идентификатор пункта выдачи        | 72637ff2-443f-11e7-80e5-005056ae40e3 |
| shopDate          | datetime  | Дата работы пункта выдачи                     | 2017-06-17T21:00:00Z                 |
| shopAgentsBalance | num       | Потребность в курьерах                        | -2                                   |
| swiftId           | uuid      | Уникальный идентификатор смены графика работы | 37829de0-4459-11e7-80e3-005056ae0185 |
| swiftName         | char(255) | Название смены                                | morning                              |
| workingHoursFrom  | num       | Время начала работы по графику                | 72637ff2-443f-11e7-80e5-005056ae40e3 |
| workingHoursTo    | num       | Время завершения работы по графику            | 72637ff2-443f-11e7-80e5-005056ae40e3 |

##### API

###### Получение графиков работ пунктов выдачи по дням с фильтром

GET /shop_plans/{?merchantId, cityId, areaId, shopId,  shopStartDate, shopEndDate}

**response**

Body

```
 [{
  shopId: "50972ada-7f16-4e4d-b310-fcf51be43f7a",
  shopDate: "2017-06-17T21:00:00Z",
  shopAgentsBalance: -2,
  planShopShifts: [{
    shiftId: "50972ada-7f16-4e4d-b310-fcf51be43f7a",
    swiftName: "morning",
    workingHoursFrom: "2017-05-29T12:28:53.000Z",
    workingHoursTo: "2017-05-29T12:28:53.000Z"
  }]
}]
```

###### Получение графика работы пункта выдачи по дням

GET /shop_plans_day/{?shopId, shopStartDate, shopEndDate}

**response**

Body

```
{
  shopId: "50972ada-7f16-4e4d-b310-fcf51be43f7a",
  shopDate: "2017-06-17T21:00:00Z",
  shopAgentsBalance: -2,
  planShopShifts: [{
    shiftId: "50972ada-7f16-4e4d-b310-fcf51be43f7a",
    swiftName: "morning",
    workingHoursFrom: "2017-05-29T12:28:53.000Z",
    workingHoursTo: "2017-05-29T12:28:53.000Z"
  }]
}
```

###### Изменение смены графика пункты выдачи

PUT /shop_plan_swift/{?shiftId} 

```
{
  planShopShifts: [{
  	shiftId: "50972ada-7f16-4e4d-b310-fcf51be43f7a",
    swiftName: "morning",
    workingHoursFrom: "2017-05-29T12:28:53.000Z",
    workingHoursTo: "2017-05-29T12:28:53.000Z"
  }],
}
```



#### График работы пункта выдачи по часам 

##### API

| Поле              | Тип      | Описание                                         | Пример                               |
| ----------------- | -------- | ------------------------------------------------ | ------------------------------------ |
| shopId            | uuid     | Уникальный идентификатор пункта выдачи           | 37829de0-4459-11e7-80e3-005056ae0185 |
| shopDate          | datetime | Дата работы пункта выдачи                        | 2017-05-29T11:58:59.000Z             |
| hourId            | uuid     | Уникальный идентификатор рабочего часа           | 37829de0-4459-11e7-80e3-005056ae0185 |
| hour              | num      | Рабочий час (от 1 до 24)                         | 3                                    |
| hourAgentsBalance | num      | Потребность в курьерах на час                    | -5                                   |
| expectedOrders    | num      | Ожидаемое количество заказов                     | 10                                   |
| factAgents        | num      | Количество агентов в графике                     | 5                                    |
| needAgents        | num      | Необходимое количество агентов                   | 6                                    |
| statAgents        | num      | Статистически зафиксированное количество агентов | 6                                    |
| agentWorkLoad     | float    | Коэффициент загруженности агента                 | 3.5                                  |

###### Получение графика работы пункта выдачи по часам дня

GET /shop_plans_hours/{?shopId, shopDateId}

```
{
  shopId: "50972ada-7f16-4e4d-b310-fcf51be43f7a",
  shopDate: "2017-06-17T21:00:00Z",
  planShopHours: [{
    hourId: "50972ada-7f16-4e4d-b310-fcf51be43f7a",
    hour: 1,
    hourAgentsBalance: 1,
    expectedOrders: 10,
    factAgents: 3,
    needAgents: 5,
    statAgents: 3,
    agentWorkload: 3,2
  }]
}
```

###### Изменение настроек количества курьеров на конкретный час пункта выдачи

PUT /shop_plan_hour_couriers/{?hourId} 

```
{
 planShopHours: [{
    hourId: "50972ada-7f16-4e4d-b310-fcf51be43f7a",
    hour: 1,
    hourAgentsBalance: 1,
    expectedOrders: 10,
    factAgents: 3,
    needAgents: 5,
    statAgents: 3,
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

GET /agent_plan/{?agentId} 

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

POST  /agent_plan/{?agentId} 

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

PUT /agent_plan/{?agentId} 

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

DELETE  /agent_plan/{?agentId} 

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

| Поле            | Тип       | Описание                                                     | Пример                                 |
| --------------- | --------- | ------------------------------------------------------------ | -------------------------------------- |
| id              | uuid      | Уникальный идентификатор                                     | “37829de0-4459-11e7-80e3-005056ae0185" |
| areaId          | uuid      | Уникальный идентификатор локации                             | “37829de0-4459-11e7-80e3-005056ae0185" |
| shopId          | uuid      | Уникальный идентификатор пункта выдачи                       | “37829de0-4459-11e7-80e3-005056ae0185" |
| dayOfWeek       | char(255) | День недели                                                  | monday                                 |
| hour            | int       | Конкретный час дня недели                                    | 01                                     |
| normOrdersCount | int       | Нормативное количество заказов на конкретный час             | 12                                     |
| normAgentsCount | int       | Нормативное количество потребности в курьерах на конкретный час | 12                                     |
| statOrdersCount | int       | Статистика количества  выполненных заказов на конкретный час | 12                                     |
| statAgentsCount | int       | Статистика количества курьеров на конкретный час по выполненным заказам | 8                                      |
| changeNormAt    | datetime  | Дата внесения нормативов                                     | 2017-05-29T11:58:59.000Z               |
| statAt          | datetime  | Дата записи статистики                                       | 2017-05-29T11:58:59.000Z               |

### API

**Получение списка статистик по пункту выдачи**

GET /shop_statstic{?shopid} 

**URI Parameters** 

**shop_id**  Уникальный идентификатор пункта выдачи **Example:** 23601e27-c067-4c98-91f9-2f52b07a2215

**Response**

```
[{
  "id": "37829de0-4459-11e7-80e3-005056ae0185",
  "shopId": "50972ada-7f16-4e4d-b310-fcf51be43f7a",
  "areId": "50972ada-7f16-4e4d-b310-fcf51be43f7a",
  "statistics": {
    "hours": [{
      "hour": 11, 
      "normAgentsCount": 2,
      "normOrdersCount": 5,
      "statAgentsCount": 4,
      "statOrdersCount": 7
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







