# Python学习笔记

## 1. Python简介

Python是一种高级编程语言，具有语法简洁、易于学习、
跨平台等特点，广泛应用于人工智能、数据分析、
自动化办公和Web开发等领域。

## 2. Python基本数据类型

| 数据类型 | 含义 | 示例 |
|---|---|---|
| int | 整数 | 10 |
| float | 浮点数 | 3.14 |
| str | 字符串 | "Hello" |
| bool | 布尔类型 | True |
| list | 列表 | [1, 2, 3] |
| dict | 字典 | {"name": "Tom"} |

## 3. 变量与输出

Python不需要提前声明变量的数据类型。

```python
name = "Tom"
age = 18
print(name, age)
```

## 4. 条件语句

使用if、elif和else实现条件判断。

```python
age = 18

if age >= 18:
    print("成年")
else:
    print("未成年")
```

## 5. 循环语句

Python支持for循环和while循环。

```python
for i in range(5):
    print(i)
```

while循环示例：

```python
i = 0

while i < 5:
    print(i)
    i += 1
```

## 6. 函数

函数可以将具有特定功能的代码封装起来，
便于重复调用。

```python
def add(a, b):
    return a + b

print(add(3, 5))
```

## 7. 学习资源

Python官方网站：https://www.python.org/
