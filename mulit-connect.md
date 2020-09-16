### 多语言接入  
* sgame/lib/net/ 目录里提供了与SGAME连接服务器的协议封装库文件，目前包括GO,C,JAVA三种，主要是对符合SGAME传输协议的数据进行打解包操作    
  * net_pkg.go 以GO进行封装的API接口  
  * net_pkg.c.api 以C封装的API接口，使用时需重命名为net_pkg.c  
  * net_pkg.java.api 以JAVA封装的API接口,使用时需重命名为net_pkg.java  

* sgame/client/ 目录提供了上述几种语言编写的简单客户端，用于具体数据的打解包演示和连接测试，具体见下  

### 基本说明  
* 测试时需要关闭connect_serv的字符串压缩zlib_on,关闭连接认证valid_conn，关闭连接加密enc_type选项，这样可以方便直接处理json字串。配置文件位于connect_serv文件所在目录的conf/connect_serv.json:  
  ```
  ....
  "zlib_on":0,
  "valid_conn":0,
  "enc_type":0,
  ....
  ```
  然后重新拉起connect_serv或者直接重新加载配置即可

* 使用请求的协议为PING协议，请求的json字符串为结构为：``{"proto":1 , "sub":{"ts":xxx}} ``,具体的结构可以参见sgame/proto/cs/api.go和ping.proto.go  


#### Using Go  
API位于sgame/lib/net/net_pkg.go  
* 主要API
  * **PackPkg** 将有效数据打包为SGAME服务器使用的传输数据包
  ```
  /*
  Pack pkg_data to pkg.
  @pkg_option: ==0 normal pkg.  > 0 PKG_OP_XX means special pkg to server
  @return: -1:failed -2:buff_len not enough >0:success(pkg_len)
  */
  func PackPkg(pkg_buff []byte, pkg_data []byte, pkg_option uint8) int
  ```

  * **UnPackPkg** 将服务器收到的传输包解出有效数据
  ```
  /*
  UnPackPkg from raw data
  @return:(pkg_tag , pkg_data , pkg_len)
  @pkg_tag 0xFF:error , 0:data not ready , else:success and valid tag of pkg
      if tag is valid then will return valid pkg_data and pkg_len
  */
  func UnPackPkg(raw []byte) (uint8, []byte, int)
  ```

GO的简单客户端文件位于sgame/client/simple_cli.go,主要的使用步骤如下：
* 主要步骤
  * 构造请求串
  ```
  //Encode  cmd
  cmd = fmt.Sprintf("{\"proto\":1 , \"sub\":{\"ts\":%d}}" , curr_ts);
  enc_data := []byte(cmd);
  ```

  * 使用API打包  
  ```
  //Pack
  pkg_len := lnet.PackPkg(pkg_buff, enc_data, 0)
  if pkg_len < 0 {
    fmt.Printf("pack failed!\n")
    return
  }
  ```

  * 发送给connect_serv
  ```
  //send
  _, err = conn.Write(pkg_buff[:pkg_len])
  if err != nil {
    fmt.Printf("send cmd pkg failed!  err:%v\n",  err)
  } else {
    fmt.Printf(">> send cmd:%s \n" , cmd)
  }
  ```

  * 从connect_serv接收数据
  ```
  //read
  read_buff := make([]byte , BUFF_LEN);
  n, err := conn.Read(read_buff)
  if err != nil {
    fmt.Printf("read failed! err:%v\n", err)
    return;
  }
  ```

  * API解包
  ```
  //Unpack
  tag , pkg_data, pkg_len := lnet.UnPackPkg(read_buff[:n])
  if(tag==0xFF){
	fmt.Printf("unpack failed!\n");
	return;
  } 
  if(tag == 0xEF){
	fmt.Printf("pkg_buff not enough!\n");
	return;
  }
  if(tag == 0){
	fmt.Printf("data not ready!\n");
	return;
  }
  fmt.Printf("<< from server:%s data_len:%d pkg_len:%d tag:%d\n" , string(pkg_data) ,  len(pkg_data) , pkg_len ,
	tag);
  ```

演示如下，我们连接的connect_serv监听于18909端口  
  * **编译** 进入sgame/client/; go build simple_cli.go; 会生成simple_cli二进制文件
  * **运行**  
  ```
  ./simple_cli -p 18909
  start client...
  >> send cmd:{"proto":1 , "sub":{"ts":1596791021992}} 
  << from server:{"proto":2,"sub":{"ts":1596791021992}} data_len:38 pkg_len:40 tag:1
  ```  

#### Using C  
API位于sgame/lib/net/net_pkg.c.api,使用时需要将该文件重命名为net_pkg.c  
* 主要API
  * **PackPkg** 将有效数据打包为SGAME服务器使用的传输数据包
  ```
  /*
  Pack pkg_data to pkg_buff
  @pkg_buff:dst buff
  @buff_len:dst buff len
  @pkg_data:src data
  @data_len:src data len
  @pkg_option: ==0 normal pkg.  > 0 PKG_OP_XX means special pkg to server
  @return: -1:failed -2:buff_len not enough >0:success(pkg_len)
  */
  int PackPkg(char *pkg_buff, int buff_len , char *pkg_data, int data_len , unsigned char pkg_option)
  ```

  * **UnPackPkg** 将服务器收到的传输包解出有效数据
  ```
  /*
  UnPackPkg from raw data
  @raw:raw data which will unpack from
  @raw_len:raw data len
  @pkg_buff:dst buff which store pkg-data if success
  @buff_len:dst buff len
  @pkg_len:real pkg-len unpacked if success
  @return:pkg_tag
  pkg_tag 0xFF:error , 0xEF:buff_len not enough 0:raw data not ready , else:success and valid tag of pkg
           if success , tag is valid and will copy data to pkg_buff and set pkg_data_len and pkg_len
  */
  unsigned char UnPackPkg(char *raw , int raw_len , char *pkg_buff , int buff_len , int *pkg_data_len , int *pkg_len)
  ```

C的简单客户端文件位于sgame/client/simple_cli.c,主要的使用步骤如下：
* 主要步骤
  * 构造请求串
  ```
  ret = gettimeofday(&tv, NULL);
  curr_ts = tv.tv_sec*1000 + tv.tv_usec/1000;
  snprintf(cmd , sizeof(cmd) , "{\"proto\":1 , \"sub\":{\"ts\":%ld}}" , curr_ts);
  ```

  * 使用API打包  
  ```
  //pack cmd
  pkg_len = PackPkg(pkg_buff, sizeof(pkg_buff) , cmd , strlen(cmd) , 0);
  if(pkg_len <= 0)
  {
      printf("pack pkg failed! ret:%d cmd:%s\n" , pkg_len , cmd);
      return -1;
  }
  ```

  * 发送给connect_serv
  ```
  //send to server
  ret = send(conn_fd , pkg_buff , pkg_len , 0);
  if(ret < 0)
  {
      printf("send %s failed! err:%s\n" , cmd , strerror(errno));
      return -1;
  }
  printf(">>send cmd:%s success!\n" , cmd);
  ```

  * 从connect_serv接收数据
  ```
  //recv
  memset(recv_buff , 0 , sizeof(recv_buff));
  ret = recv(conn_fd , recv_buff , sizeof(recv_buff) , 0);
  if(ret < 0)
  {
      printf("recv failed! ret:%d err:%s\n" , ret , strerror(errno));
      return -1;
  }
  if(ret == 0)
  {
      printf("server closed!\n");
      return -1;
  }
  ```

  * API解包
  ```
  //unpack
  memset(pkg_buff , 0 , sizeof(pkg_buff));
  tag = UnPackPkg(recv_buff , ret , pkg_buff , sizeof(pkg_buff) , &data_len , &pkg_len);
  if(tag==0xFF)
  {
      printf("unpack failed!\n");
      return -1;
  }
  if(tag == 0xEF)
  {
      printf("pkg_buff not enough!\n");
      return -1;
  }
  if(tag == 0)
  {
      printf("data not ready!\n");
      return -1;
  }
  printf("<<recv from server: %s data_len:%d pkg_len:%d tag:%d\n" , pkg_buff , data_len , pkg_len , tag);
  ```
演示如下，我们连接的connect_serv监听于18909端口  
  * **编译** 进入sgame/client/; gcc simple_cli.c ../lib/net/net_pkg.c -o simple_cli_c 会生成simple_cli_c二进制文件
  * **运行**  
  ```
  ./simple_cli_c 18909
  connect to 127.0.0.1:18909 success!
  >>send cmd:{"proto":1 , "sub":{"ts":1596801456282}} success!
  <<recv from server: {"proto":2,"sub":{"ts":1596801456282}} data_len:38 pkg_len:40 tag:1
  ```  

#### Using JAVA  
API位于sgame/lib/net/net_pkg.java.api,使用时需要将该文件重命名为net_pkg.java  
* 主要API
  * **PackPkg** 将有效数据打包为SGAME服务器使用的传输数据包
  ```
  /*
  Pack pkg_data to pkg_buff
  @pkg_buff:dst buff
  @pkg_data:src data
  @pkg_option: ==0 normal pkg.  > 0 PKG_OP_XX means special pkg to server
  @return: -1:failed -2:buff_len not enough >0:success(pkg_len)
  */
  public static int PackPkg(byte[] pkg_buff , byte[] pkg_data, byte pkg_option)
  ```

  * **UnPackPkg** 将服务器收到的传输包解出有效数据
  ```
  /*
  UnPackPkg from raw data
  @raw: src raw data which will unpack from
  @pkg_buff:dst buff which store pkg-data if success
  @pkg_attr:if success will store data_len:pkg_attr[0] pkg_len:pkg_attr[1]; if fail store nothing
  @return:pkg_tag
  pkg_tag 0xFF:error , 0xEF:buff_len not enough 0:raw data not ready , else:success and valid tag of pkg
            if success , tag is valid and will set pkg_attr
  */
  public static int UnPackPkg(byte[] raw , byte[] pkg_buff , int[] pkg_attr)
  ```

JAVA的测试客户端文件位于sgame/client/simple_cli.java,主要的使用步骤如下：
* 主要步骤
  * 构造请求串
  ```
  Date date = new Date();
  long curr_ts = date.getTime();
  String cmd = String.format("{\"proto\":1 , \"sub\":{\"ts\":%d}}" , curr_ts);
  ```

  * 使用API打包  
  ```
  //pack cmd
  pkg_len = net_pkg.PackPkg(pkg_buff , cmd.getBytes() , net_pkg.PKG_OP_NORMAL);
  if(pkg_len <= 0){
       System.out.printf("pack failed! pkg_len:%d" , pkg_len);
       return;
  }
  ```

  * 发送给connect_serv
  ```
  //send
  OutputStream outToServer = client.getOutputStream();
  DataOutputStream out = new DataOutputStream(outToServer);
  out.write(pkg_buff , (int)0 , pkg_len);
  System.out.printf(">>send cmd:%s data_len:%d pkg_len:%d success!\n" , cmd , cmd.length() , pkg_len);
  ```

  * 从connect_serv接收数据
  ```
  //recv
  InputStream inFromServer = client.getInputStream();
  DataInputStream in = new DataInputStream(inFromServer);
  ret = in.read(buff);
  if(ret <= 0) {
        System.out.printf("read failed! ret:%d\n" , ret);
        return;
  }
  ```

  * API解包
  ```
  //unpack
  Arrays.fill(pkg_buff, (byte)0);
  int[] pkg_attr = new int[2];
  tag = net_pkg.UnPackPkg(buff , pkg_buff , pkg_attr);
  if(tag==0xFF){
    System.out.printf("unpack failed!\n");
    return;
  }
  if(tag == 0xEF){
    System.out.printf("pkg_buff not enough!\n");
    return;
  }
  if(tag == 0){
    System.out.printf("data not ready!\n");
    return;
  }
  data_len = pkg_attr[0];
  pkg_len = pkg_attr[1];
  byte[] result = new byte[data_len];
  System.arraycopy(pkg_buff, 0 , result, 0, data_len);
  String resp = new String(result);
  System.out.printf("<<from server: %s data_len:%d pkg_len:%d tag:%d\n" , resp , data_len , pkg_len , tag);
  ```
演示如下，我们连接的connect_serv监听于18909端口  
  * **编译** 进入sgame/client/; javac simple_cli.java -sourcepath ../lib/net ../lib/net/net_pkg.java -d . 会生成对应的class文件
  * **运行**  
  ```
  java simple_cli 18909
  target:127.0.0.1port:18909
  target_addr:/127.0.0.1:18909
  >>send success! cmd:{"proto":1 , "sub":{"ts":1596802730976}} data_len:40 pkg_len:42
  << recv from server: {"proto":2,"sub":{"ts":1596802730976}} data_len:38 pkg_len:40 tag:1
  ```  

### 总结
这些客户端只是演示了json协议字符串与服务器交互的基本过程，至于协议的json格式需要参考sgame/proto/cs/api约束；json相对于上一层数据结构的序列与反序列化需要参考本身语言提供的相应支持库。同时connect_serv关闭了zlib压缩，如果需要打开压缩的话也需要本身语言提供的相应支持库来处理