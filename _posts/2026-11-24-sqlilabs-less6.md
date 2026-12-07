# SQLI-Labs Less-6 GET 双引号报错注入 WriteUp

## 一、题目信息
- 平台：SQLI-Labs
- 题目名称：Less-6 GET Double Injection-Double quotes
- 分类：Web-SQL注入
- 考点：双引号闭合、双查询报错注入
- 附件：无

## 二、漏洞概述
和 Less5 逻辑完全一致，无联合回显，依靠报错输出数据，闭合改为双引号。

## 三、解题思路
1. 双引号触发报错，确认闭合
2. 使用 floor 双查询报错注入
3. 依次读出库、表、字段、数据

## 四、解题过程
1. `?id=1"` 报错确认闭合
2. 构造报错 payload 带出库名
3. 继续爆出表、字段、账号密码

## 五、总结
Less5 的双引号版本，payload 只需要更换闭合引号。
