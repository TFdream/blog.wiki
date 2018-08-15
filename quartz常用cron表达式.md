Quartz cron 表达式的格式十分类似于 UNIX cron 格式，但还是有少许明显的区别。区别之一就是 Quartz 的格式向下支持到秒级别的计划，而 UNIX cron 计划仅支持至分钟级。许多我们的触发计划要基于秒级递增的(例如，每45秒)，因此这是一个非常好的差异。
## Cron Expressions
cron的表达式被用来配置CronTrigger实例。 cron的表达式是字符串，实际上是由七子表达式，描述个别细节的时间表。这些子表达式是分开的空白，代表：<br>

| level | 含义 |
|---|----|
| 1 | Seconds |
| 2 | Minutes |
| 3 | Hours |
| 4 Day-of-Month|
| 5 | Month |
| 6 | Day-of-Week |
| 7 |Year (可选字段) |

例  "0 0 12 ? * WED" 在每星期三下午12:00 执行,
