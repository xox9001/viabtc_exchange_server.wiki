//某次快照的资产快照
CREATE TABLE slice_balance_example (
id INT UNSIGNED NOT NULL PRIMARY KEY AUTO_INCREMENT,
user_id INT UNSIGNED NOT NULL,
asset VARCHAR(30) NOT NULL, //资产名，也就是币种名
t TINYINT UNSIGNED NOT NULL, //时间
balance DECIMAL(30,16) NOT NULL //余额
) ENGINE=InnoDB DEFAULT CHARSET=utf8;

//某次快照的订单簿，和内存中的order_t结构一致
CREATE TABLE slice_order_example (
id BIGINT UNSIGNED NOT NULL PRIMARY KEY,
t TINYINT UNSIGNED NOT NULL,
side TINYINT UNSIGNED NOT NULL,
create_time DOUBLE NOT NULL,
update_time DOUBLE NOT NULL,
user_id INT UNSIGNED NOT NULL,
market VARCHAR(30) NOT NULL,
price DECIMAL(30,8) NOT NULL,
amount DECIMAL(30,8) NOT NULL,
taker_fee DECIMAL(30,4) NOT NULL,
maker_fee DECIMAL(30,4) NOT NULL,
left DECIMAL(30,8) NOT NULL,
freeze DECIMAL(30,8) NOT NULL,
deal_stock DECIMAL(30,8) NOT NULL,
deal_money DECIMAL(30,16) NOT NULL,
deal_fee DECIMAL(30,12) NOT NULL
) ENGINE=InnoDB DEFAULT CHARSET=utf8;

//快照表，撮合引擎是一个状态机，订单fork出进程对当前状态机进行状态记录
CREATE TABLE slice_history (
id INT UNSIGNED NOT NULL PRIMARY KEY AUTO_INCREMENT,
time BIGINT NOT NULL, //时间，和本次快照的订单簿的时间相同，比如时间是100，订单簿的表名是slice_order_100，资产的表名是slice_balance_100
end_oper_id BIGINT UNSIGNED NOT NULL, //当前操作号
end_order_id BIGINT UNSIGNED NOT NULL, //当前订单号
end_deals_id BIGINT UNSIGNED NOT NULL //当前成交号
) ENGINE=InnoDB DEFAULT CHARSET=utf8;

//操作表，故障恢复时可以用于重演，确保撮合恢复到和操作相同的状态
CREATE TABLE operlog_example (
id BIGINT UNSIGNED NOT NULL PRIMARY KEY,
time DOUBLE NOT NULL,
detail TEXT
) ENGINE=InnoDB DEFAULT CHARSET=utf8;

/资产变更表，以用户id分表
CREATE TABLE balance_history_example (
id BIGINT UNSIGNED NOT NULL PRIMARY KEY AUTO_INCREMENT,
time DOUBLE NOT NULL,
user_id INT UNSIGNED NOT NULL,
asset VARCHAR(30) NOT NULL, //资产名
business VARCHAR(30) NOT NULL, //变更原因，trade表示交易，充提用其他字符串表示
change DECIMAL(30,8) NOT NULL, //变更
balance DECIMAL(30,16) NOT NULL, //余额
detail TEXT NOT NULL, //额外记录的信息，比如充值提现id
INDEX idx_user_asset (user_id, asset),
INDEX idx_user_asset_business (user_id, asset, business)
) ENGINE=InnoDB DEFAULT CHARSET=utf8;

//订单表，以用户id分表
-- split by user_id
CREATE TABLE order_history_example (
id BIGINT UNSIGNED NOT NULL PRIMARY KEY,
create_time DOUBLE NOT NULL,
finish_time DOUBLE NOT NULL,
user_id INT UNSIGNED NOT NULL,
market VARCHAR(30) NOT NULL,
source VARCHAR(30) NOT NULL,
t TINYINT UNSIGNED NOT NULL,
side TINYINT UNSIGNED NOT NULL,
price DECIMAL(30,8) NOT NULL,
amount DECIMAL(30,8) NOT NULL,
taker_fee DECIMAL(30,4) NOT NULL,
maker_fee DECIMAL(30,4) NOT NULL,
deal_stock DECIMAL(30,8) NOT NULL,
deal_money DECIMAL(30,16) NOT NULL,
deal_fee DECIMAL(30,16) NOT NULL,
INDEX idx_user_market (user_id, market)
) ENGINE=InnoDB DEFAULT CHARSET=utf8;

//订单表，以订单id分表
-- split by id, aka orer_id
CREATE TABLE order_detail_example (
id BIGINT UNSIGNED NOT NULL PRIMARY KEY,
create_time DOUBLE NOT NULL,
finish_time DOUBLE NOT NULL,
user_id INT UNSIGNED NOT NULL,
market VARCHAR(30) NOT NULL,
source VARCHAR(30) NOT NULL,
t TINYINT UNSIGNED NOT NULL,
side TINYINT UNSIGNED NOT NULL,
price DECIMAL(30,8) NOT NULL,
amount DECIMAL(30,8) NOT NULL,
taker_fee DECIMAL(30,4) NOT NULL,
maker_fee DECIMAL(30,4) NOT NULL,
deal_stock DECIMAL(30,8) NOT NULL,
deal_money DECIMAL(30,16) NOT NULL,
deal_fee DECIMAL(30,16) NOT NULL,
INDEX idx_user_market (user_id, market)
) ENGINE=InnoDB DEFAULT CHARSET=utf8;

//成交表，以订单id分表，方便从订单id的角度快速查询到对应的成交。
-- split by order_id
CREATE TABLE deal_history_example (
id BIGINT UNSIGNED NOT NULL PRIMARY KEY AUTO_INCREMENT,
time DOUBLE NOT NULL,
user_id INT UNSIGNED NOT NULL,
deal_id BIGINT UNSIGNED NOT NULL,
order_id BIGINT UNSIGNED NOT NULL,
deal_order_id BIGINT UNSIGNED NOT NULL,
role TINYINT UNSIGNED NOT NULL,//主动方被动方
price DECIMAL(30,8) NOT NULL,
amount DECIMAL(30,8) NOT NULL,
deal DECIMAL(30,16) NOT NULL,
fee DECIMAL(30,16) NOT NULL,
deal_fee DECIMAL(30,16) NOT NULL,
INDEX idx_order_id (order_id)
) ENGINE=InnoDB DEFAULT CHARSET=utf8;

//成交表，以订单id分表，方便从用户id的角度快速查询到成交。
-- split by user_id
CREATE TABLE user_deal_history_example (
id BIGINT UNSIGNED NOT NULL PRIMARY KEY AUTO_INCREMENT,
time DOUBLE NOT NULL,
user_id INT UNSIGNED NOT NULL,
market VARCHAR(30) NOT NULL,
deal_id BIGINT UNSIGNED NOT NULL,
order_id BIGINT UNSIGNED NOT NULL,
deal_order_id BIGINT UNSIGNED NOT NULL,
side TINYINT UNSIGNED NOT NULL,
role TINYINT UNSIGNED NOT NULL,
price DECIMAL(30,8) NOT NULL,
amount DECIMAL(30,8) NOT NULL,
deal DECIMAL(30,16) NOT NULL,
fee DECIMAL(30,16) NOT NULL,
deal_fee DECIMAL(30,16) NOT NULL,
INDEX idx_user_market (user_id, market)
) ENGINE=InnoDB DEFAULT CHARSET=utf8;

