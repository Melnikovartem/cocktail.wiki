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

#### table poll

|COL    |type|key
|-------|----|--
|id     |int |//setup by db
|user_id|int |
|state  |int |

---

#### table answers

|COL    |type|key
|-------|----|--
|id     |int |//setup by db
|id_user|int |
|quest  |int |
|date   |text|
---

#### table season

|COL        |type|key
|-------    |----|--
|id         |int |//setup by db
|start_point|text|
|end_point  |text|
|chat       |text|
---

#### table quest

|COL  |type|key
|-----|----|--
|id   |int |//setup by db
|quest|text|
---

#### table quest

|COL     |type|key
|--------|----|--
|id      |int |//setup by db
|quest_id|id  |
|ans     |text|
---