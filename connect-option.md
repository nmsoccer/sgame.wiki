###  连接选项
conn_serv.tmpl模板包含一些连接配置，这里将主要的进行说明：
```
{
  "logic_serv":$logic_serv,
  "log_file":"conn_serv.log",
  "max_conn":10000,
  "listen_addr":"$listen_addr",
  "manage_addr":["$m_addr"],
  "zlib_on":1,
  "valid_conn":1,
  "enc_type":3,
  "rsa_pub_key_file":"cfg/rsa_public_key.pem",
  "rsa_pri_key_file":"cfg/rsa_private_key.pem",
  "monitor_inv":5
}
```
  * logic_serv:对应的上游logic_serv的proc_id
  * log_file:该进程的本地日志
  * max_conn:最多连接数目
  * listen_addr:监听的地址及端口
  * manage_addr:管理进程的地址
  * zlib_on:是否进行数据压缩1打开. 0:关闭
  * valid_conn:是否进行连接基本验证1:打开 0：关闭
  * enc_type:加密方式 后面说明
  * rsa_xx: 当使用RSA加密时的公私钥文件 后面说明
  * monitor_inv:每次像管理进程汇报的间隔时间(秒)

#### 连接验证
对应于conn_serv.tmpl配置项的valid_conn.如果打开验证则需要连接成功后的第一包客户端使用lib/net/net_pkg.go:VALID_CONN_KEY上行，否则会关闭连接。同时如果使用了加密，在通过验证的回包里会捎带DES&AES的密钥和RSA的公钥.
* 客户端代码如下：(game_cli.go)
  ```
  func ValidConnection(conn *net.TCPConn) bool {
      //pack
      pkg_buff := make([]byte , 128)
      pkg_len := lnet.PackPkg(pkg_buff , []byte(lnet.CONN_VALID_KEY) , lnet.PKG_OP_VALID)
      if pkg_len <= 0 {
        fmt.Printf("valid connection pack failed! pkg_len:%d\n" , pkg_len)
        return false
      }
      ...   
  ```
  需要在连接成功后打一个特殊的包lib/net/net_pkg.go:PKG_OP_VALID验证，获得回包之后就可以获得密钥了：
  ```
  func RecvConnSpecPkg(tag uint8 , data []byte) {
      var _func_ = "<RecvConnSpecPkg>"
      var err error
      //pkg option
      pkg_option := lnet.PkgOption(tag)
      switch pkg_option {
      case lnet.PKG_OP_ECHO:
        v_print("%s echo pkg! content:%s" , _func_ , string(data))
      case lnet.PKG_OP_VALID:
        enc_type = int8(data[0])
        v_print("%s valid pkg! enc_type:%d content:%s data:%v\n" , _func_ , enc_type , string(data) , data)
  ```

#### 连接加密
* sgame/lib/net/enrypt.go提供了三种加密方式：
  * **NET_ENCRYPT_NONE**:0 表示无需加密
  * **NET_ENCRYPT_DES_ECB**:1 使用DES的ECB模式加密 密钥为8位
  * **NET_ENCRYPT_AES_CBC_128**:2 使用AES的CBC模式加密 密钥位16位
  * **NET_ENCRYPT_RSA**: 3 使用RSA协商DES密钥，协商成功之后用DES_ECB模式加密后续数据

* 说明
  * DES和AES在连接认证通过之后会随机生成DES&AES密钥并下发给客户端
  * 使用RSA方式首先需要在connect_serv/cfg目录下执行如下命令生成公私钥文件以供加载：
    * 生成私钥文件: openssl genrsa -out rsa_private_key.pem 1024
    * 生成公钥文件: openssl rsa -in rsa_private_key.pem -pubout -out rsa_pubblic_key.pem

* 演示【加密方式为NET_ENCRYPT_RSA】  
  * CONN_SERV服务器配置如下：
  ```
  ...
  "zlib_on":1,
  "valid_conn":1,
  "enc_type":3,
  "rsa_pub_key_file":"cfg/rsa_public_key.pem",
  "rsa_pri_key_file":"cfg/rsa_private_key.pem",
  ...
  ```
  表示打开压缩，打开验证，加密方式为RSA+DES，公私钥文件为cfg/rsa_public_key.pem 和 cfg/rsa_private_key.pem

  * 客户端使用gam_cli 执行：``./game_cli -m 1 -p 18909 ``
  * 结果如下：
  ```
  start client ...
  send valid success! pkg_len:45 valid_key:c#s..x*.39&suomeI./().32&show+me_tHe_m0ney$
  please input:>>read spec pkg. tag:18 pkg_len:276 pkg_option:2
  <RecvConnSpecPkg> valid pkg! enc_type:3 content:-----BEGIN PUBLIC KEY-----
  MIGfMA0GCSqGSIb3DQEBAQUAA4GNADCBiQKBgQDYFi2yQ/SnWBG0AjIQheGYtIo2
  hsceC8YV52q2/iayHhUfnMRmhYm/C7nHiBOEiDGcS7NLA1c/7MWPvbweSCyiZJHB
  7NXCZGvsJUao6ZnylVXUJiptNr6kgzQNusIMAJjww4QMXvEdEMo1ndqycug28ceK
  N64fhv6/j0B7pBz9mwIDAQAB
  -----END PUBLIC KEY-----
 
  send RsaEnc success! pkg_len:130 inn_key:12345678
  read spec pkg. tag:25 pkg_len:14 pkg_option:3
  <RecvConnSpecPkg> rsa_nego pkg! result:ok
  ping...
  send cmd:ping success! 
  ping:18 ms crr_ts:1600246281683902 req:1600246281664974
  ```
  获得了服务器的公钥，然后客户端随便生成一个DES的密钥12345678进行后续普通协议(这里是PING)的数据加密
  * 客户端代码如下：
  ```
  func RecvConnSpecPkg(tag uint8 , data []byte) {
  ...
  case lnet.PKG_OP_VALID:
		enc_type = int8(data[0])
		v_print("%s valid pkg! enc_type:%d content:%s data:%v\n" , _func_ , enc_type , string(data) , data)
		if enc_type == lnet.NET_ENCRYPT_DES_ECB {
			enc_key = make([]byte , 8)
			copy(enc_key , data[1:9])
			enc_block , err = des.NewCipher(enc_key)
			if err != nil {
				v_print("%s new des block failed! err:%v" , _func_ , err)
			}
			v_print("enc_key:%s\n" , string(enc_key))
			break
		}
		if enc_type == lnet.NET_ENCRYPT_AES_CBC_128 {
			enc_key = make([]byte , 16)
			copy(enc_key , data[1:17])
			enc_block , err = aes.NewCipher(enc_key)
			if err != nil {
				v_print("%s new aes block failed! err:%v" , _func_ , err)
			}
			v_print("enc_key:%s\n" , string(enc_key))
			break
		}
		if enc_type == lnet.NET_ENCRYPT_RSA {
			rsa_pub_key := make([]byte , len(data)-1)
			copy(rsa_pub_key , data[1:])
			//v_print("%s rsa_pub_key:%s\n" , _func_ , string(rsa_pub_key))

			//RSA ENC
			enc_key = []byte("12345678")
			ok := RsaNegotiateDesKey(tcp_conn , enc_key , rsa_pub_key)
			if !ok {
				enc_key = enc_key[:0] //clear
			}
		}
    ...
  ```
  在客户端通过连接认证之后，回包数据里包含了RSA的公钥，然后随机生成了一个DES的密钥12345678通报给服务器：RsaNegotiateDesKey
  ```
  func RsaNegotiateDesKey(conn *net.TCPConn , inn_key []byte , rsa_pub []byte) bool {
	var _func_ = "<RsaNegotiateDesKey>"
	//encrypt by rsa
	encoded , err := lnet.RsaEncrypt(inn_key , rsa_pub)
	if err != nil {
		v_print("%s failed! err:%v\n" , _func_ , err)
		return false
	}


	//pack
	pkg_buff := make([]byte , len(encoded) + 10)
	pkg_len := lnet.PackPkg(pkg_buff , encoded , lnet.PKG_OP_RSA_NEGO)
	if pkg_len <= 0 {
		fmt.Printf("valid connection pack failed! pkg_len:%d\n" , pkg_len)
		return false
	}
  ...
  ```
  之后会收到PKG_OP_RSA_NEGO的回包处理：
  ```
  func RecvConnSpecPkg(tag uint8 , data []byte) {
  ...
  case lnet.PKG_OP_RSA_NEGO:
		v_print("%s rsa_nego pkg! result:%s\n" , _func_ , string(data))
		if bytes.Compare(data[:2] , []byte("ok")) == 0 {
			enc_block , err = des.NewCipher(enc_key)
			if err != nil {
				v_print("%s new des block by rsa-nego failed! err:%v" , _func_ , err)
			}
		} else {
			v_print("%s nego des key failed for:%s" , _func_ , string(data))
		}
  ...
  ```
  如果是"OK"的话表示密钥被服务器接受，就可以后续通信了

  * 服务器日志：
  ```
  [2020-xx-xx 16:51:17.090 info] <tcp_client.handle_spec_pkg> pkg option:2 [valid] key:
  [2020-xx-xx 16:51:17.093 debug] <tcp_client.send> send pkg:1 idx:0
  [2020-xx-xx 16:51:17.107 info] <tcp_client.handle_spec_pkg> pkg option:3 [rsa_nego]
  [2020-xx-xx 16:51:17.108 info] <tcp_client.handle_spec_pkg> accept des key:[49 50 51 52 53 54 55 56] c_key:19192432321506
  ```
  表示收获了DES密钥可以后续通信鸟