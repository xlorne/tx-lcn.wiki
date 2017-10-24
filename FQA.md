
1. TxManager为什么启动时会有错误？

启动过程中可能会发现一些异常，是由于eureka的启动顺序导致的，可以忽略。只要确保redis配置正确，且可访问index界面即可。

2. TxManager服务使用自己的eureka服务发现吗？

可以的，不过需要调整一下TxManager代码。如下：


修改启动注解
![ ](readme/txmanager1.png)

修改获取地址
![ ](readme/txmanager2.png)