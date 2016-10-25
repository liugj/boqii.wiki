#### 安全方案

#####  流程

* 类似微信消息推送

   加密/校验流程如下：
   1. 将token、timestamp、nonce三个参数进行字典序排序
   2. 将三个参数字符串拼接成一个字符串进行sha1加密
   3. 开发者获得加密后的字符串可与signature对比，标识该请求来源于授权客户端
   ```
    private function checkSignature()
    {
        $signature = $_GET["signature"];
        $timestamp = $_GET["timestamp"];
        $nonce = $_GET["nonce"];	
        		
	$token = TOKEN;
	$tmpArr = array($token, $timestamp, $nonce);
	sort($tmpArr, SORT_STRING);
	$tmpStr = implode( $tmpArr );
	$tmpStr = sha1( $tmpStr );
	
	if( $tmpStr == $signature ){
		return true;
	}else{
		return false;
	}
   }
   ```

* 采用非对称加密算法 比如aes
  
   加密/校验流程如下：
    1. 根据公钥对加密串进行解密
    2. 对比解密后的字符串和query_string, 如果等于true 则信任客户端

    
#####　 方案对比

|方案名称|优势|不足|推荐采用方案|
|:------:|:------:|:--------:|:--------:|
|方案1|简单，效率高，速度快|签名没有过期时间，考虑到内网使用，这点问题不大||
|方案2|复杂，安全级别高|效率稍微低||