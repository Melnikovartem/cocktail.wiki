##  Welcome to the cocktail wiki!

Some proj info:

### DB_SETUP

#### table users

|COL   |type|key
|------|----|--
|id    |int |//setup by db
|tel_id|text|unique
|name  |text|

---

#### table answers

|COL    |type|key
|-------|----|--
|id     |int |//setup by db
|id_user|int |
|quest  |int |
|date   |text|
---


#### table question

|COL  |type|key
|-----|----|--
|id   |int |//setup by db
|quest|text|
---

#### table user_answer

|COL     |type|key
|--------|----|--
|id      |int |//setup by db
|quest_id|id  |foreign key
|ans_id  |id  |foreign key
|time    |text|
---

#### table user_answer

|COL        |type|key
|-------    |----|--
|id         |int |//setup by db
|start_point|timestamp|
|end_point  |timestamp|
|chat       |text|
---

#### table season

|COL        |type|key
|-------    |----|--
|id         |int |//setup by db
|start_point|timestamp|
|end_point  |timestamp|
|chat       |text|
---