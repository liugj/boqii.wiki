####  沟通结果

| 选型名称             | 方案   |     选型结果  |   
| -------------------- |:------:|:-------------:| 
| php版本              | 5 OR 7 | 7.0.11           |   
| 数据库连接方式       | pdo OR mysqli | pdo        |   
| php 开发框架         | lumen or CI| lumen  |
| php编码规范          || psr2          |   
| php编码格式化和检查  || phpcs phpcbf phpmd|
| php组件依赖管理      || composer|
| php单元测试框架(推荐)|| phpunit|
| php 日志框架         || monolog|    
| 日志搜集             || elk (或者graylog)| 
| 接口风格             |restfull api OR  rpc| restfull api|
| 授权方式             || 采用类似微信推送消息机制(暂定)   |   
| 频率控制             || 通过依赖公共组件  |   
| 服务调用             || 提供封装好sdk(支持php5.2+版本)和接口文档 |
| 接口文档             || 波奇文档管理（或者swagger、markdown） |
| 接口协议格式         || 支持json和xml,协议内容待定| 


#### 问题
1. app接口的版本控制方式
2. shop api 接口清单和业务逻辑
3. 开发计划如何确定，以及落地和执行
4. 版本平滑过渡实现？

参考文档

1. [PHP代码规范与质量检查工具] (http://www.phpxy.com/article/3.html)
2. [PHP编码规范] (http://www.php-fig.org/psr/)
3. [lumen开发框架] (https://lumen.laravel.com/docs/5.3)
3. [composer] (https://getcomposer.org/)