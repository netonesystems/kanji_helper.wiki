# DB設計
## personテーブル
| Table  | Field    | Type         | Null | Key | Default | 備考    |
|--------|----------|--------------|------|-----|---------|---------|
| person | id       | int(11)      | NO   | PK  | NULL    |         |
|        | username | varchar(32)  | NO   |     | NULL    |         |
|        | email   | varchar(255) | NO   |     | NULL    | RFC2821 |

## eventテーブル
| Table | Field       | Type         | Null | Key | Default | 備考 |
|-------|-------------|--------------|------|-----|---------|------|
| event | id          | int(11)      | NO   | PK  | NULL    |      |
|       | eventname  | varchar(255) | NO   |     | NULL    |      |
|       | description | varchar(255) | NO   |     | NULL    |      |
|       | area        | varchar(255) | NO   |     | NULL    |      |
|       | start_time  | datetime     | NO   |     | NULL    |      |
|       | end_time    | datetme      | NO   |     | NULL    |      |
   
## scheduleテーブル
| Table    | Field      | Type     | Null | Key           | Default | 備考 |
|----------|------------|----------|------|---------------|---------|------|
| schedule | id         | int(11)  | NO   | PK            | NULL    |      |
|          | date       | datetime | NO   |               | NULL    |      |
|          | personid  | int(11)  | NO   | FK(person.id) | NULL    |      |
|          | eventid   | int(11)  | NO   | FK(event.id)  | NULL    |      |
|          | attendance | bit(1)   | NO   |               | NULL    |      |

## weightテーブル
| Table  | Field    | Type    | Null | Key           | Default | 備考                                 |
|--------|----------|---------|------|---------------|---------|--------------------------------------|
| weight | id       | int(11) | NO   | PK            | NULL    |                                      |
|        | peronid | int(11) | NO   | FK(person.id) | NULL    |                                      |
|        | eventid | int(11) | NO   | FK(event.id)  | NULL    |                                      |
|        | weight   | tinyint | NO   |               | NULL    | 初期値Weight=1などとする場合は要変更 |

