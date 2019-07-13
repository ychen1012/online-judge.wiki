# 关于编译模块的input和output问题
## 一、情况1：
```
#include<stdio.h>
int main(){
int a,b,sum;
scanf("%d %d",&a,&b);
sum=a+b;
printf("%d",sum);
return 0;
}
```
这种情况下，输入的应为两个int类型的数字，输出为 一个int类型的数字，所以输入的格式为：
```
"input":["97 1","99 1","99 1"],
```
输出格式为:
```
"output":["98","100","100"],
```
## 情况二：
```
#include<stdio.h>
int main(){
int a,b,sum;
printf("please input two numbers");
scanf("%d %d",&a,&b);
sum=a+b;
printf("%d",sum);
return 0;
}
```
对比情况1，情况2中多了提示的部分，`printf("please input two numbers")`，所以，其实代码的输出部分也会输出这句话。
所以，输入输出的情况为：
```
	"input":["97 1"],
	"output":["please input two numbers98"],
```
需要注意在output中添加please input two numbers这个输出结果
