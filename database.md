# database

### campus_user

| field      | type         | content                           | 是否必填 |
| ---------- | ------------ | --------------------------------- | -------- |
| cam_type   | int(11)      | 学生（1），老师（2），黑名单（0） | 是       |
| cam_id     | varchar(20)  | 校内卡号                          | 是       |
| cam_name   | varchar(40)  | 用户名（默认为卡号）              | 是       |
| cam_item   | varchar(500) | 订单，以“-”间隔，存储订单号       | 否       |
| cam_tele   | varchar(11)  | 电话                              | 否       |
| cam_wechat | varchar(40)  | 微信号                            | 否       |

```mysql
CREATE TABLE campus_user(cam_type INT not null, cam_id VARCHAR(20) not null, cam_name VARCHAR(40) not null, cam_item VARCHAR(500), cam_tele VARCHAR(11), cam_wechat VARCHAR(40))ENGINE=InnoDB DEFAULT CHARSET=utf8;
```

### society_user

| field        | type         | content                     | 是否必填 |
| ------------ | ------------ | --------------------------- | -------- |
| sco_type     | int(11)      | 用户（1），黑名单（0）      | 是       |
| sco_id       | varchar(100) | 身份证号（加密之后）        | 是       |
| sco_realname | varchar(40)  | 用户真实姓名（加密之后）    | 是       |
| sco_name     | varchar(40)  | 用户名                      | 是       |
| sco_password | varchar(40)  | 登录密码                    | 是       |
| sco_item     | varchar(500) | 订单，以“-”间隔，存储订单号 | 否       |
| sco_tele     | varchar(11)  | 电话                        | 否       |
| sco_wechat   | varchar(40)  | 微信号                      | 否       |

```mysql
CREATE TABLE society_user(sco_type INT not null, sco_id VARCHAR(100) not null, sco_realname VARCHAR(40) not null, sco_name VARCHAR(40) not null, sco_password VARCHAR(40) not null, sco_item VARCHAR(500), sco_tele VARCHAR(11), sco_wechat VARCHAR(40))ENGINE=InnoDB DEFAULT CHARSET=utf8;
```

### auth_user

| field         | type        | content            | 是否必填 |
| ------------- | ----------- | ------------------ | -------- |
| auth_type     | int(11)     | root(0), sudo(1)   | 是       |
| auth_name     | varchar(40) | 用户名（加密之后） | 是       |
| auth_password | varchar(40) | 密码（加密之后）   | 是       |

```mysql
CREATE TABLE auth_user(auth_type INT not null, auth_name VARCHAR(40) not null, auth_password VARCHAR(40) not null)ENGINE=InnoDB DEFAULT CHARSET=utf8;
```

### item

| field         | type        | content                                                      | 是否必填 |
| ------------- | ----------- | ------------------------------------------------------------ | -------- |
| item_time     | datatime    | 订单时间                                                     | 是       |
| item_username | varchar(20) | 用户id（加密之后/卡号）                                      | 是       |
| item_room     | int(11)     | 房间号                                                       | 是       |
| item_type     | int(11)     | 未使用（1），已使用（2），长期未缴费（-1），长期已缴费（-2），长期已使用（-3） | 是       |
| item_member   | int(11)     | 使用人数                                                     | 是       |
| item_value    | float       | 金额                                                         | 是       |
| item_id       | int(11)     | 自动递增的id(key)                                            | 是       |

```mysql
CREATE TABLE item(item_id INT primary key not null auto_increment, item_time DATETIME not null, item_username INT not null, item_room INT not null, item_type INT not null, item_member INT not null, item_value FLOAT not null)ENGINE=InnoDB DEFAULT CHARSET=utf8;
```

### piano
| field      | type    | content          | 是否必填 |
| ---------- | ------- | ---------------- | -------- |
| piano_list | blob    | 琴房可用时间序列 | 是       |
| piano_id   | int(11) | 琴的id           | 是       |
| piano_room | int(11) | 房间号           | 是       |

```sql
CREATE TABLE piano(piano_list BLOB not null, piano_id INT not null, piano_room INT not null)ENGINE=InnoDB DEFAULT CHARSET=utf8;
```

