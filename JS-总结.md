### 字符串反转
1.  ` str.split("").reverse().join("") ;`

2.  `[...str].reverse().join('');`

3.  `[...str].reduceRight( (prev, curr) => prev + curr );`

4.  `const reverse = str => str && reverse(str.substr(1)) + str[0];`

注：2~3 要在ES6中使用

***
