# SQLI-Labs Less-7 GET INTO OUTFILE 写入注入 WriteUp

## 一、题目信息
- 平台：SQLI-Labs
- 题目名称：Less-7 GET Into outfile
- 分类：Web-SQL注入
- 考点：into outfile 写文件、WebShell 写入、括号双引号闭合
- 附件：无

## 二、漏洞概述
数据库拥有 FILE 权限，可使用 into outfile 将一句话木马写入网站目录，拿到 Webshell。

## 三、解题思路
1. 测试确定闭合方式
2. 拿到网站物理绝对路径
3. 联合查询写入一句话木马，访问木马 getshell

## 四、解题过程
1. 测试闭合，确认注入可行
2. 确认网站绝对路径、文件写入权限
3. 构造 into outfile 写入 PHP 一句话
4. 连接木马，拿到权限

## 五、总结
写入文件注入依赖 FILE 权限 + 已知物理路径，属于拿 WebShell 的注入方式。
