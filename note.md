# My study notes about Python

## 要求输入一行的时候
a,b,c = map(int, input().split())
## 要求输出为左对齐8位字符的时候
print(f"{a:<8} {b:<8} {c:<8}")
print(f"{a:*<8} {b:*<8} {c:*<8}")   # 左对齐，用 * 填充
# 每个整数占 8 个字符宽度，居中对齐输出，之间一个空格
print(f"{a:^8} {b:^8} {c:^8}")
## 用整数除法就行
s = (a + b) // c   # 整数（向下取整）除法
print(f"{b/a*100:.3f}%") ##保留三位小数的带%的输出
## 直接舍弃x的小数部分
int(x) 
math.floor(x) ##向下取整（取不大于 x 的最大整数）
math.floor(2.9)=2，math.floor(-2.3)=-3

math.ceil(x) ##向上取整（取不小于 x 的最小整数）
math.ceil(2.3)=3，math.ceil(-2.3)

round(x) ##最接近的整数 遇到.5 取最近的偶数
round(x, n) n保留的小数位（可选）
 ##内置函数 ord() 就可以直接把字符转成它的 ASCII 码，把 ASCII 码转回字符——就是用 chr()
 strip()：只是把头尾的空格去掉。 split()：直接把三个数字分开成列表
# 第三行：%e 科学计数法：print(f"{x:e}")
# 第四行：%g 自动选择最简表示：print(f"{x:g}")
