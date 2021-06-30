### awk 命令的基本格式
```
awk [options] 'program' file
```

### awk 内置变量的使用

> 1.  这个表示文本处理时的当前行
> 1.  表示文本行被分隔后的第 1 个字段列
> 1.  表示文本行被分割后的第 2 个字段列
> 1.  表示文本行被分割后的第 3 个字段列
> 1. $n 表示文本行被分割后的第 n 个字段列
> 1. NR 表示文件中的行号，表示当前是第几行
> 1. NF 表示文件中的当前行列的个数，类似于 mysql 数据表里面每一条记录有多少个字段
> 1. FS 表示 awk 的输入分隔符，默认分隔符为空格和制表符，你可以对其进行自定义设置
> 1. OFS 表示 awk 的输出分隔符，默认为空格，你也可以对其进行自定义设置
> 1. FILENAME 表示当前文件的文件名称，如果同时处理多个文件，它也表示当前文件名称

### 文件的每一行的每一列的内容除了可以用 print 命令打印输出以外，还可以对其进行赋值
```
awk '{$2 = "***"; print $0}' some.log
```
### 在参数列表中加入一些字符串或者转义字符之类的东东
```
awk '{print $1 "\t" $2 "\t" $3}' some.log
```
### awk 内置 NR 变量表示每一行的行号
### awk 内置 NF 变量表示每一行的列数
### awk 中 $NF 变量的使用
### awk 还支持其他的数学运算符
### awk 同时处理多个文件
```
awk '{print FILENAME, $0}' some.log filter.log
```
会合并文件打印
### BEGIN 关键字的使用 END 关键字使用方法
```
awk 'BEGIN {print "start read file"} {print $0} END {print "end read file"}' filter.log
```
### awk 中使用变量
```
awk 'BEGIN {msg="欢迎使用"} {print msg}' filter.log
```
### 测试代码
```
echo "iPhone11(128G)1908\niPhoneX(64G)1000\niPhone12(256G)2500" > some.log
awk '{print $0}' /etc/passwd
awk -F ':' '{print $1}' /etc/passwd
awk -F '[()]' '{print $1, $2, $3}' some.log > filter.log
awk '{print NR "\t" $0}' some.log
awk '{print $NF}' filter.log
awk '{print NR}' qrcode.text
awk '{print $0}' some.log filter.log
awk 'BEGIN {print "start read file"} {print $NF}' filter.log 
awk 'END {print "end file"}'
awk 'BEGIN {print "start read file"} {print $0} END {print "end read file"}' filter.log
awk 'BEGIN {msg="欢迎使用"} {print msg}' filter.log
awk '{a=12;b=24;print a+b}' some.log
awk '{print FILENAME, $0}' some.log filter.log
```

[正则表达式中awk使用方法](https://www.huaweicloud.com/articles/45e62d42aa8580dc9d3356c32ba411bd.html)