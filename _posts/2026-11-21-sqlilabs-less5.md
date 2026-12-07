# SQLI-Labs Less-5 GET 单引号报错注入 WriteUp

## 一、题目信息
- 平台：SQLI-Labs
- 题目名称：Less-5 GET Double Injection-Single quotes
- 分类：Web-SQL注入
- 考点：双查询报错注入、floor+group by、无联合回显取数
- 附件：无

## 二、漏洞概述
页面没有联合查询回显，只有 SQL 报错时输出内容，利用 MySQL 报错机制带出数据。

## 三、解题思路
1. 单引号确认闭合
2. 无法使用 Union 回显，使用 floor 双查询报错注入
3. 把库、表、字段拼进报错信息读出

## 四、解题过程
1. 测试单引号确认闭合
2. 构造报错 payload 带出 database()
3. 继续爆出表名、字段名、账号密码

## 五、总结
无回显时使用报错注入，floor+group by 是经典 MySQL 报错取数方式。
