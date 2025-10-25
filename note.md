# My study notes about Python

## 要求输入一行的时候
a,b,c = map(int, input().split())
## 要求输出为左对齐8位字符的时候
print(f"{a:<8} {b:<8} {c:<8}")
print(f"{a:*<8} {b:*<8} {c:*<8}")   # 左对齐，用 * 填充
# 每个整数占 8 个字符宽度，居中对齐输出，之间一个空格
print(f"{a:^8} {b:^8} {c:^8}")
