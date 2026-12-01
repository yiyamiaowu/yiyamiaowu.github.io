# 命令行参数读取<br>
1. 首先导入argparse库
2. 然后最好是写一个用来获取命令行参数的函数get_args()
3. 在函数中定义一个自己的`self_parser=argparse.ArgumentParser(description="程序说明")`
4. 之后在函数中写`parser.add_argument("--name",type="")`下面是可填的参数<br>

    |参数|	作用|
    |---|---|
    |--name|	参数名|	
    |type|	类型转换|
    |default|	默认值|
    |required|	是否必填|
    |choices|	限定可选值|
    |help|	帮助说明|
    |action|	特殊行为|
    |nargs|接受值数量|

    布尔值不能直接写，要使用`parser.add_argument("--name",action="store_true")`<br>
6. 调用该函数
```
def get_args():
    self_parser=argparse.ArgumentParser(description="程序说明")

    parser.add_argument("--name",type="")


args = get_args()
```
调用args.name获得输入

# map()、filter() 和 reduce()
1. map(function(x,y,...), X, Y, ...) 
接收两个参数，一个是函数，一个是序列，将传入的函数依次作用到序列的每个元素，并返回一个新的序列
2. filter(function(x), X)
用于过滤序列，过滤掉不符合function条件的元素，返回由符合条件元素组成的新序列
3. reduce(function(x,y), X) 
用于对序列进行累积操作(上一次操作的值传入下一次)，将序列缩减为单个值,接收一个函数和一个序列，函数必须接收两个参数

# 匿名函数
`lambda arguments: expression`
arguments参数列表，可以包含零个或多个参数
expression一个表达式，用于计算并返回函数的结果
