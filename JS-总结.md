### 字符串反转
1.  ` str.split("").reverse().join("") ;`

2.  `[...str].reverse().join('');`

3.  `[...str].reduceRight( (prev, curr) => prev + curr );`

4.  `const reverse = str => str && reverse(str.substr(1)) + str[0];`

注：2~3 要在ES6中使用

***
### 截取子串
`slice()、substr()、substring()`.这三个方法都返回操纵字符串的一个子字符串，而且都接收一到两个参数。 

参数1：子串起始位置

参数2（可省略）：
`substr()` : 子串长度；
`slice()、substring()` ：子串终止位置（不包含）

#### 区别

参数为负值：
slice()方法会将传入的负值与字符串的长度相加（因此，如果两个参数都会负值，第二个参数必须要大于第一个参数，否则返回的是空字符串）
 
substr()方法会将负的第一个参数加上字符串的长度，将第二个参数转换为0。（如果第二个参数为负值，返回空的字符串） 

substring()方法将所有的负值参数都转换为0，substring始终会将较小的参数作为开始位置。

`var str = "Wearefamily"; //length为11`

`console.log(str.slice(-3,-8));//相当于str.slice(8,3)//返回空字符串`

`console.log(str.slice(-5,-1));//相当于str.slice(6,10)//返回ami`

`console.log(str.substring(3,-4));//相当于str.substring(3,0)//返回Wea`

`console.log(str.substring(-3,-5));//相当于str.substring(0,0)//返回空字符串`

`console.log(str.substr(-4,3));//相当于substr(7,3)//返回mil`

`console.log(str.substr(-4,-3));//相当于substr(7,0)//返回空字符串`