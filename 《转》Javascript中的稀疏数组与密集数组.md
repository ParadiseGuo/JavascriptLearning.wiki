原文：http://www.cnblogs.com/ziyunfei/archive/2012/09/16/2687165.html

一般来说Javascript中的数组是稀疏的，也就是说，数组中的元素之间可以有空隙，因为一个数组其实就是一个键值映射。

1.稀疏数组
创建一个指定长度的稀疏数组：

`var a = new Array(3);``>> a = [ , , ]`