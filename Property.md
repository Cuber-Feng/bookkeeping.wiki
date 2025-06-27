## 功能

* 财产购买记录(名称, 价格(货币种类), 日期, 备注)
* 自动实时计算总价值, 本月消费, 每日花费
* 删除财产记录
* 切换总金额货币类型

## 代码逻辑
主要js: [addCard.js](https://github.com/Cuber-Feng/bookkeeping/blob/main/js/addCard.js)

### 🧮 全局变量

| 变量名            | 用途说明                                  |
| -------------- | ------------------------------------- |
| `properties`   | 存储所有卡片的数组（每项包含标题、内容、金额、币种、日期）         |
| `exchangeRate` | 汇率数据对象，用于币种转换                         |
| `addBtn`       | “添加”按钮的 DOM 元素                        |
| `modal`        | 弹窗 DOM 元素                             |
| `modalContent` | 弹窗内容区域 |
| `confirmBtn`   | 添加资产弹窗中的“确认”按钮                            |
| `cancelBtn`    | 添加资产弹窗中的“取消”按钮                            |
| `deleteBtn`    | 删除确认框中的“删除”按钮                         |
| `cancel`       | 删除确认框中的“取消”按钮                         |
| `today`        | 当前日期字符串（格式为 YYYY-MM-DD）               |
| `cur`          | 当前选择的目标币种（由 select 元素获取）              |
| `dateDiff`     | 日期差（天），某些函数中临时定义但未声明为局部变量，默认提升为全局变量   |

---

### 🔧 函数

**导入导出**

| 函数名                                                   | 用途说明                                            |
| ----------------------------------------------------- | ----------------------------------------------- |
| `getExchangeRate()`                                   | 获取汇率数据（优先从本地缓存获取，否则从 API 获取）并赋值给 `exchangeRate` |
| `loadDateFromLocalStorage()`                          | 从 localStorage 加载数据并更新页面                        |

**计算**

| 函数名                                                   | 用途说明                                            |
| ----------------------------------------------------- | ----------------------------------------------- |
| `calculateData()`                                     | 执行所有计算汇总（总资产、日均花费、当月消费）                         |
| `calculateTotal(cur)`                                 | 计算所有条目的金额总和（转换为选定币种）                            |
| `calculateAmountPerDay()`                             | 计算所有记录的日均花费                                     |
| `calculateMonth()`                                    | 计算当月的消费总额                                       |

**汇率相关**

| 函数名                                                   | 用途说明                                            |
| ----------------------------------------------------- | ----------------------------------------------- |
| `getExchangeRate()`                                   | 获取汇率数据（优先从本地缓存获取，否则从 API 获取）并赋值给 `exchangeRate` |
| `convertCurrency(from, to, amount)`                   | 根据汇率将金额从一种币种转换为另一种                              |

**日期相关**

| 函数名                                                   | 用途说明                                            |
| ----------------------------------------------------- | ----------------------------------------------- |
| `getDateDiffInDays(date1, date2)`                     | 计算两个日期之间相差的天数                                   |
| `isSameMonth(date1, date2)`                           | 判断两个日期是否在同一月份                                   |
| `describeDate(inputDate)`                             | 返回某个日期相对今天的描述（如“3天前”、“1个月前”等）                   |

**全部**

| 函数名                                                   | 用途说明                                            |
| ----------------------------------------------------- | ----------------------------------------------- |
| `getExchangeRate()`                                   | 获取汇率数据（优先从本地缓存获取，否则从 API 获取）并赋值给 `exchangeRate` |
| `removeAllByClass(className)`                         | 删除所有指定 class 的元素并重新计算数据                         |
| `addProperty(title, content, amount, currency, date)` | 向 `properties` 添加一项并更新数据                        |
| `addCard(title, content, amount, currency, date)`     | 根据传入信息在界面添加一张卡片                                 |
| `deleteByTitle(array, titleToDelete)`                 | 返回删除指定标题后的数组（不修改原数组）                            |
| `loadDateFromLocalStorage()`                          | 从 localStorage 加载数据并更新页面                        |
| `calculateData()`                                     | 执行所有计算汇总（总资产、日均花费、当月消费）                         |
| `calculateTotal(cur)`                                 | 计算所有条目的金额总和（转换为选定币种）                            |
| `calculateAmountPerDay()`                             | 计算所有记录的日均花费                                     |
| `calculateMonth()`                                    | 计算当月的消费总额                                       |
| `getDateDiffInDays(date1, date2)`                     | 计算两个日期之间相差的天数                                   |
| `isSameMonth(date1, date2)`                           | 判断两个日期是否在同一月份                                   |
| `convertCurrency(from, to, amount)`                   | 根据汇率将金额从一种币种转换为另一种                              |
| `describeDate(inputDate)`                             | 返回某个日期相对今天的描述（如“3天前”、“1个月前”等）                   |
