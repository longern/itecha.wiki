## 题目描述
见下

## 代码模板
```py
def numberToBase(n, k):
    # 将正整数n转换为对应的k进制字符串表示
    result = ""
    while n:
        result += ____1____
        n //= b
    return ____2____

def baseToNumber(s, k):
    # 字符串s为k进制表示的正整数，将其转换为int类型
    # 其中k不大于16
    digits = "0123456789ABCDEF"
    dm = {}
    for i in range(len(digits)):
        ____3____

    result = 0
    for ch in s:
        ____4____
        result += dm[ch]
```

## 样例输入
