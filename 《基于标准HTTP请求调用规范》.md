# 接口HTTP请求规范格式
服务端采用的http协议为标准的http协议，一般市场上各类开发语言所支持标准使
用库，都可以使用。具体格式规则下文将做详细讲述。

## 服务地址及请求方法
请求地址为：http://139.224.91.85:8080/weishu/api/query （由微数提供，并运维更新）                             
请求方法为：HTTP.POST

## 请求参数格式
请求参数为json格式，放到POST请求的Body里面。具体内容如下：
```
{
"developerId": "开发者ID" ,  		【String】
"ciphertext":"查询条件RSA加密密文",	【String】
"md5":"查询条件MD5加密密文"		【String】
}
```
说明如下：

"developerId":
```
开发者ID：由我司为每位用户创建且提供，独一不重复的uuid号
```

"ciphertext":
```
查询条件RSA加密密文：是客户端通过RSA公钥对查询条件字符串进行加密之后生成的密文信息。同样，我司会为每个用户创建一套独立的密钥对。客户端只需要用到公钥。这里面注意下，RSA算法加密之后，实际生成的是byte型数据，需要再进行Base64进行序列化，转成String格式。后文会有代码样例介绍
```              

"md5":
```
查询条件MD5加密密文：是客户端通过MD5加密算法对查询条件字符串格式进行MD5加密，主要是用来进行请求参数防篡改校验
```

## 业务级参数加密处理过程介绍
业务级参数，即为上文提到的查询条件参数。主要包括四个值：
```
	name：姓名
	bankId: 银行卡号
	idNum: 身份证号
	phone：手机号
```
### ciphertext 生成过程
首先，把以上业务参数转成标准JSON字符串格式，举例如下：
```java
String clearText = "{"
		+ "\"bankId\":\"" + bankId + "\","
		+ "\"name\":\"" + name + "\","
		+ "\"phone\":\"" + phone + "\","	
		+ "\"idNum\":\"" + idNum + "\""
+ "}"; 
```
然后，再把以上String格式的字符串，通过公钥进行RSA算法加密生成密文字符串，具体代码如下：（JDK1.8）
```java
	private static String encodeByPublicKey(String clearText, String key){	
		try {
			byte[] keyBytes = Base64.getDecoder().decode(key);
			X509EncodedKeySpec x509KeySpec = new X509EncodedKeySpec(keyBytes);
			KeyFactory keyFactory = KeyFactory.getInstance("RSA");
			Key publicKey = keyFactory.generatePublic(x509KeySpec);
			Cipher cipher = Cipher.getInstance(keyFactory.getAlgorithm());
			cipher.init(Cipher.ENCRYPT_MODE, publicKey);
			
			byte[] encodeData = cipher.doFinal(clearText.getBytes("UTF-8"));
			String ciphertext = Base64.getEncoder().encodeToString(encodeData);

			System.out.println(ciphertext);	
			return ciphertext;
		} catch (NoSuchAlgorithmException 
                         | InvalidKeySpecException 
                         | NoSuchPaddingException 
                         | InvalidKeyException 
                         | IllegalBlockSizeException 
                         | BadPaddingException 
                         | UnsupportedEncodingException e) {
		    e.printStackTrace();
		    System.out.println("通过公钥队请求进行加密：失败！");
		    return null;
		}
	}
```
得到的最终结果String，即为该ciphertext的值

### md5 生成过程
加密前的查询条件字符串格式为：
```java
String conditionStr = SoltKey + " name=" + name + ", bankId=" + bankId + ", idNum=" + idNum + ", phone=" + phone ;
```
SoltKey 为开发这的`标识码`，由微数云平台创建用户的时候生成的唯一不重复的字码。

	
然后把该String字符串格式通过MD5加密算法，生成MD5密文，代码如下：
```java

private String encodeConditionToMD5(String conditionStr){
	try {
			MessageDigest md5 = MessageDigest.getInstance("MD5");
			byte[] newstr = Base64.getEncoder().encode(md5.digest((solt + conditionStr).getBytes("ISO-8859-1")));
			System.out.println(new String(newstr,"ISO-8859-1"));
			return new String(newstr,"ISO-8859-1");			
	} catch (NoSuchAlgorithmException | 
UnsupportedEncodingException e) {
			// TODO Auto-generated catch block
			e.printStackTrace();
	}
		return null;
}
```

生成的字符串，则为"md5"的值。

## 发送请求到服务端
URL ，请求方法，请求Body参数
上文都逐一介绍了，那么发送请求应该就能够完成了

返回数据格式在本项目的首页已做介绍，这里不再重复介绍

## 样例代码

Java : https://github.com/WeishuData/weishu-client/tree/master/java/client                      
Python : https://github.com/WeishuData/weishu-client/blob/master/python/weishu_client_http.py

