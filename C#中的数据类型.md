### 类型推断
编译器可以根据变量的初始化值推断变量的类型

`var someNumber = 0;`
### 声明常量
`const int SalesTax = 0.06;`
### 整数
```
int i = 10, y = 20;//有符号的32位整数
uint i = 10, y = 20;//无符号的32位整数
```
### 浮点数
`double a = 12.3`
### 布尔类型
只能用true和false，不能用0和1

`bool isMan = true;`
### 字符类型
必须用单引号

`char a = 'A';`
### 字符串类型
```
string str1 = "Hello ";
string str2 = "World";
string str3 = str1 + str2;
```
如果不需要把反斜杠（\）解释为转义字符，则在最开始加上一个@,所有的符号都会被解释为本来的含义

`string filepath = @"C:\ProCSharp";`
### 整数转成字符串
`string s = i.ToString();`