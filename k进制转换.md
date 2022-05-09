## 题目描述
见下

## 代码模板
```py
def numberToBase(n, k):
    # 将正整数n转换为对应的k进制字符串表示，
    # 其中k不大于36，超过10进制的用大写字母表示
    res = ""
    while n != 0:
        t = n % k
        ____1____
        if t < 10:
            res = str(t) + res
        else:
            ____2____
    return res
```

## 样例输入
```
31 16
```

## 样例输出
```
1A
```