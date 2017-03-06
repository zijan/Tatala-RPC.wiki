## 概述
Tatala是一个简单易用的RPC中间件，并且跨语言跨平台。它将调用方法转变成字节数组（包括被调用类名，目标方法名，参数序列和返回值），在socket基础上实现客户端和服务器之间的互相通信。

目前，Tatala支持Java的客户端与服务器端，和C#的客户端。
## Download
https://repo1.maven.org/maven2/com/github/zijan/tatala/
## Maven
```xml
<dependency>
	<groupId>com.github.zijan</groupId>
	<artifactId>tatala</artifactId>
	<version>0.3.0</version>
</dependency>
```
## 特性
* 简单易用可以快速开发和建立网络组件
* 跨语言跨平台
* 高性能和分布式
* 传输协议为短小精悍的二进制
* 支持socket长连接
* 客户端与服务器端多线程处理
* 支持异步请求
* 对于大数据支持压缩传输
* 支持客户端单向调用和服务器端主动推送消息
* 客户端程序可以捕获服务端抛出的异常，使客户端支持事务回滚
* 支持Google Protocol Buffers作为对象序列化进行网络传输
* 支持在服务端注册多个filter，在调用业务代码之前预处理传入的数据，注入业务逻辑，如权限检查等
* 用zookeeper注册服务，实现负载均衡和故障转移
* 能够用于跨语言的远程方法调用RPC，高性能的缓存服务器，分布式的消息服务，多人在线游戏服务器，等等

## 目录
[一般开发步骤](https://github.com/zijan/Tatala-RPC/wiki/Tatala-%E4%B8%AD%E6%96%87%E6%95%99%E7%A8%8B#%E4%B8%80%E8%88%AC%E5%BC%80%E5%8F%91%E6%AD%A5%E9%AA%A4)<br>
[序列化类型](https://github.com/zijan/Tatala-RPC/wiki/Tatala-%E4%B8%AD%E6%96%87%E6%95%99%E7%A8%8B#%E5%BA%8F%E5%88%97%E5%8C%96%E7%B1%BB%E5%9E%8B)<br>
[自定义类型参数Wrapper Class](https://github.com/zijan/Tatala-RPC/wiki/Tatala-%E4%B8%AD%E6%96%87%E6%95%99%E7%A8%8B#%E8%87%AA%E5%AE%9A%E4%B9%89%E7%B1%BB%E5%9E%8B%E5%8F%82%E6%95%B0wrapper-class)<br>
[异步](https://github.com/zijan/Tatala-RPC/wiki/Tatala-%E4%B8%AD%E6%96%87%E6%95%99%E7%A8%8B#%E5%BC%82%E6%AD%A5)<br>
[压缩传输](https://github.com/zijan/Tatala-RPC/wiki/Tatala-%E4%B8%AD%E6%96%87%E6%95%99%E7%A8%8B#%E5%8E%8B%E7%BC%A9%E4%BC%A0%E8%BE%93)<br>
[非反射调用Default Server Proxy](https://github.com/zijan/Tatala-RPC/wiki/Tatala-%E4%B8%AD%E6%96%87%E6%95%99%E7%A8%8B#%E9%9D%9E%E5%8F%8D%E5%B0%84%E8%B0%83%E7%94%A8default-server-proxy)<br>
[无Proxy调用](https://github.com/zijan/Tatala-RPC/wiki/Tatala-%E4%B8%AD%E6%96%87%E6%95%99%E7%A8%8B#%E6%97%A0proxy%E8%B0%83%E7%94%A8)<br>
[客户端单向调用](https://github.com/zijan/Tatala-RPC/wiki/Tatala-%E4%B8%AD%E6%96%87%E6%95%99%E7%A8%8B#%E5%AE%A2%E6%88%B7%E7%AB%AF%E5%8D%95%E5%90%91%E8%B0%83%E7%94%A8)<br>
[服务端推送](https://github.com/zijan/Tatala-RPC/wiki/Tatala-%E4%B8%AD%E6%96%87%E6%95%99%E7%A8%8B#%E6%9C%8D%E5%8A%A1%E7%AB%AF%E6%8E%A8%E9%80%81)<br>
[传输截获与注入Session Filter](https://github.com/zijan/Tatala-RPC/wiki/Tatala-%E4%B8%AD%E6%96%87%E6%95%99%E7%A8%8B#%E4%BC%A0%E8%BE%93%E6%88%AA%E8%8E%B7%E4%B8%8E%E6%B3%A8%E5%85%A5session-filter)<br>
[捕获服务端抛出的异常](https://github.com/zijan/Tatala-RPC/wiki/Tatala-%E4%B8%AD%E6%96%87%E6%95%99%E7%A8%8B#%E6%8D%95%E8%8E%B7%E6%9C%8D%E5%8A%A1%E7%AB%AF%E6%8A%9B%E5%87%BA%E7%9A%84%E5%BC%82%E5%B8%B8)<br>
[Google Protocol Buffer](https://github.com/zijan/Tatala-RPC/wiki/Tatala-%E4%B8%AD%E6%96%87%E6%95%99%E7%A8%8B#google-protocol-buffer)<br>
[Zookeeper实现负载均衡](https://github.com/zijan/Tatala-RPC/wiki/Tatala-%E4%B8%AD%E6%96%87%E6%95%99%E7%A8%8B#zookeeper%E5%AE%9E%E7%8E%B0%E8%B4%9F%E8%BD%BD%E5%9D%87%E8%A1%A1)
## 快速开始
下载tatala.jar 包含在你项目的classpath中。

简单编程是Tatala第一考虑因素，所以用它建立RPC的方式，让开发者感觉就像调用本地普通方法一样简单。不用考虑网络，线程这些东西。

现在举一个例子，假如我们有个服务器端的服务ExampleManager接口 和 ExampleManagerImpl实现类。

ExampleManager.java
```java
public interface ExampleManager{
    public String sayHello(int Id, String name);
}
```

ExampleManagerImpl.java
```java
public class ExampleManagerImpl implements ExampleManager{
	public String sayHello(int Id, String name) {
		return "["+Id+"]"+"Hello "+name+" !";
	}
}
```
我们还需要在服务端建立一个socket服务类来部署我们的业务逻辑，在这个例子中socket服务监听端口是10001。
ExampleServer.java
```java
public class ExampleServer {
	public static void main(String args[]) {
		int listenPort = 10001;
		int poolSize = 10;
		AioSocketServer server = new AioSocketServer(listenPort, poolSize);
		server.start();
	}
}
```
然后客户端的代码类似这样:

EasyClient.java
```java
public class EasyClient {
    private static TransferObjectFactory transferObjectFactory;
    private static ExampleManager manager;

    public static void main(String[] args) {
        transferObjectFactory = new TransferObjectFactory("127.0.0.1", 10001, 5000);
        transferObjectFactory.setImplClass(ExampleManagerImpl.class);
        manager = (ExampleManager)ClientProxyFactory.create(ExampleManager.class, transferObjectFactory);

        String result = manager.sayHello(18, "JimT");
        System.out.println("result: "+result);
    }
}
```
创建一个TransferObjectFactory对象，设置server端的IP地址，端口号和超时时间。设置被调用的实现类的类名，建立proxy，调用方法。当然我们需要把接口类(ExampleManager.class) 加入到客户端的classpath里。这就是建立一个Tatala RPC的所有代码，不需要任何配置文件，是不是很简单？

更多例子请看教程。

## 教程
### 一般开发步骤
[Top](https://github.com/zijan/Tatala-RPC/wiki/Tatala-%E4%B8%AD%E6%96%87%E6%95%99%E7%A8%8B#%E7%9B%AE%E5%BD%95)

对于建立一个Tatala RPC，大致需要三个步骤：
* 建立服务端业务逻辑和socket服务类

* 建立Tatala代理类, 它是介于客户与服务器端之间的中介类。

* 客户端代码

建立服务器端业务逻辑，包括接口（非必须）和实现类。
```java
public interface ExampleManager {
	public String sayHello(int Id, String name);
}
```
```java
public class ExampleManagerImpl implements ExampleManager{
    public String sayHello(int Id, String name) {
        return "["+Id+"]"+"Hello "+name+" !";
    }
}
```
建立socket 服务类，用于部署业务逻辑。
```java
public class ExampleServer {
    public static void main(String args[]) {
        int listenPort = 10001;
        int poolSize = 10;
        AioSocketServer server = new AioSocketServer(listenPort, poolSize);
        server.start();
    }
}
```
建立客户端Proxy。
```java
public class ExampleClientProxy {
    public String sayHello(int Id, String name) {
        TransferObjectFactory transferObjectFactory = new TransferObjectFactory("127.0.0.1", 10001, 5000);
        TransferObject to = transferObjectFactory.createTransferObject();
        //to.setCalleeClass(ExampleServerProxy.class);
        //set class full name, for some case client can't load server class
        to.setCalleeClass("com.qileyuan.tatala.example.proxy.ExampleServerProxy");
        to.setCalleeMethod("sayHello");
        to.registerReturnType(TransferObject.DATATYPE_STRING);
        to.putInt(Id);
        to.putString(name);
        Object resultObj = ServerExecutor.execute(to);
        String result = (String) resultObj;
        return result;
    }
}
```
创建一个TransferObjectFactory对象，设置server端的IP地址，端口号和超时时间。由TransferObjectFactory创建一个transfer object，设置被调用类（这里是server proxy。对于某些客户端不能加载服务端代码情况下，设置被调用的包名加类名），目标方法和返回类型。向transfer object顺序放入参数值。最后调用ServerExecutor。

建立服务器端Proxy。
```java
public class ExampleServerProxy {
    private ExampleManager manager = new ExampleManagerImpl();
    public String sayHello(TransferObject to) {
        int Id = to.getInt();
        String name = to.getString();
        String result = manager.sayHello(Id, name);
        return result;
    }
}
```
在服务器端建立接收类和方法。从transfer object中得到参数值（注意顺序要和客户端放入参数的顺序一致），再调用真正的业务逻辑。

最后建立客户端代码，向Client Proxy发出调用并得到返回结果。
```java
public class ExampleClient {
    public static void main(String[] args) throws Exception {
        ExampleClientProxy proxy= new ExampleClientProxy();
        String result = proxy.sayHello(18, "JimT");
    }
}
```
### 序列化类型
[Top](https://github.com/zijan/Tatala-RPC/wiki/Tatala-%E4%B8%AD%E6%96%87%E6%95%99%E7%A8%8B#%E7%9B%AE%E5%BD%95)

可以使用序列化的对象作为参数。
```java
to.putSerializable("account", account);
```
### 自定义类型参数Wrapper Class
[Top](https://github.com/zijan/Tatala-RPC/wiki/Tatala-%E4%B8%AD%E6%96%87%E6%95%99%E7%A8%8B#%E7%9B%AE%E5%BD%95)

出于性能考虑，可以用wrapper类代替序列化对象。Wrapper类是用户自定义类，手动转化各种属性类型。
```java
AccountWrapper accountWrapper = new AccountWrapper(account);
to.putWrapper("account", accountWrapper);
```
AccountWrapper 类包含了 Account
```java
public class AccountWrapper implements TransferObjectWrapper {
    private Account account;
    public AccountWrapper(Account account) {
        this.account = account;
    }
    public int getLength(){
        return TransferUtil.getLengthOfInt() + 
               TransferUtil.getLengthOfString(account.getName()) +
               TransferUtil.getLengthOfString(account.getAddress());
    }
    public void getByteArray(TransferOutputStream touts) {
        touts.writeInt(account.getId());
        touts.writeString(account.getName());
        touts.writeString(account.getAddress());
    }
    public TestAccountWrapper getObjectWrapper(TransferInputStream tins){
        account = new TestAccount();
        account.setId(tins.readInt());
        account.setName(tins.readString());
        account.setAddress(tins.readString());
        return this;
    }
}
```
有三个实现方法：<br>
getLength - get customization object byte array length<br>
getByteArray - convert customization object into byte array<br>
getObjectWrapper - convert byte array back to customization object<br>

### 异步
[Top](https://github.com/zijan/Tatala-RPC/wiki/Tatala-%E4%B8%AD%E6%96%87%E6%95%99%E7%A8%8B#%E7%9B%AE%E5%BD%95)

在客户端Proxy，Tatala支持异步调用。
```java
to.setAsynchronous(true);
Future<AccountWrapper> future = (Future<AccountWrapper>) ServerExecutor.execute(to);
accountWrapper = future.get();
```
### 压缩传输
[Top](https://github.com/zijan/Tatala-RPC/wiki/Tatala-%E4%B8%AD%E6%96%87%E6%95%99%E7%A8%8B#%E7%9B%AE%E5%BD%95)

Tatala支持压缩传输数据。不管向服务器传输大数据还是要从服务器得到大数据，都可以在client proxy设置压缩标志。
```java
to.setCompress(true);
```
### 非反射调用Default Server Proxy
[Top](https://github.com/zijan/Tatala-RPC/wiki/Tatala-%E4%B8%AD%E6%96%87%E6%95%99%E7%A8%8B#%E7%9B%AE%E5%BD%95)

在服务器端执行被调用类是通过反射来完成的，如果不希望用反射，可以让server Proxy继承DefaultProxy 并且注册到socket server中。而在client Proxy 不需要设置任何被调用类名。

把default proxy注册到socket server中。
```java
DefaultProxy defaultProxy = new ExampleDefaultProxy();
server.registerProxy(defaultProxy);
server.start();
```
建立自己的Default Proxy 
ExampleDefaultProxy.java
```java
public class ExampleDefaultProxy extends DefaultProxy{
    private ExampleManager manager = new ExampleManagerImpl();
    public Object execute(TransferObject to){
        String calleeMethod = to.getCalleeMethod();
        if(calleeMethod.equals("sayHello")){
            int Id = to.getInt();
            String name = to.getString();
            String result = manager.sayHello(Id, name);
            return result;
        }
        return null;
    }
}
```
### 无Proxy调用
[Top](https://github.com/zijan/Tatala-RPC/wiki/Tatala-%E4%B8%AD%E6%96%87%E6%95%99%E7%A8%8B#%E7%9B%AE%E5%BD%95)

如果你觉得写Proxy很烦，那你可以试试创建无Proxy的调用方式。这种方式让你不需要编写任何client 和 server proxy代码。因为它是基于Java动态代理技术的，所以性能会有一点点影响，并且不支持wrapper类和C#的版本。

在前面，“快速开始”里第一个例子EasyClient就是无Proxy调用。

### 客户端单向调用
[Top](https://github.com/zijan/Tatala-RPC/wiki/Tatala-%E4%B8%AD%E6%96%87%E6%95%99%E7%A8%8B#%E7%9B%AE%E5%BD%95)

有时客户端调用没有返回值，那么就不需要等待服务器返回数据。客户端代码在注册调用返回值时，用DATATYPE_NORETURN，服务端不会返回任何数据，有助于提高性能。
Client code:
```java
  TransferObject to = transferObjectFactory.createTransferObject();
  to.setCalleeClass(ExampleServerProxy.class);
  to.setCalleeMethod("sayHello");
  to.putInt(0);
  to.putString("Jim");
  to.registerReturnType(TransferObject.DATATYPE_NORETURN);
  ServerExecutor.execute(to);
```
对于客户端多线程，使用DATATYPE_NORETURN，服务端的执行顺序可能和客户端的调用顺序不一致。如果要避免这种情况发生，可以用DATATYPE_VOID代替。这样客户端总是会等待服务端结果，即使是void值。性能有所损失，但保证执行顺序一致。

### 服务端推送
[Top](https://github.com/zijan/Tatala-RPC/wiki/Tatala-%E4%B8%AD%E6%96%87%E6%95%99%E7%A8%8B#%E7%9B%AE%E5%BD%95)

对于长连接，有时需要服务端主动推送消息给客户端，例如在聊天室中广播聊天内容给所有用户。只要我们在建立长连接后，保持client session，就可以在业务逻辑中，通过session直接发送消息或方法调用到客户端。有了这个功能可以用Tatala建立简单易用的网络游戏服务器。

详细的例子看聊天室的演示代码。（tatala-java-example里的chatroom）

### 传输截获与注入Session Filter
[Top](https://github.com/zijan/Tatala-RPC/wiki/Tatala-%E4%B8%AD%E6%96%87%E6%95%99%E7%A8%8B#%E7%9B%AE%E5%BD%95)

Tatala支持在服务器端在调用业务代码之前，截获每次数据传输，预处理传入的二进制字节流或者注入业务逻辑，比如访问权限检查等。

建立session filter
```java
public class MyFilter implements SessionFilter {
	public void onClose(ServerSession session) {
		//on connection close, do something
	}
	public boolean onReceive(ServerSession session, byte[] receiveData) {
		//after each receive, do something
		return true;
	}
}
```
把新建的filter注册到socket server中。
```java
AioSocketServer server = new AioSocketServer(listenPort, poolSize);
MyFilter filter = new MyFilter();
server.registerSessionFilter(filter);
```
### 捕获服务端抛出的异常
[Top](https://github.com/zijan/Tatala-RPC/wiki/Tatala-%E4%B8%AD%E6%96%87%E6%95%99%E7%A8%8B#%E7%9B%AE%E5%BD%95)

在某些情况，客户端需要捕获服务端抛出的异常，使得客户端可以事务回滚。
创建ExampleReturnException继承TatalaRollbackException
```java
public class ExampleReturnException extends TatalaRollbackException{
    private static final long serialVersionUID = 1L;
    public ExampleReturnException() {
        super();
    }
    public ExampleReturnException(String msg) {
        super(msg);
    }
}
```
在ExampleManagerImpl中创建一个需要被客户端捕获异常的方法。
```java
    public void exceptionCall(int Id) {
        if(Id < 0){
            throw new ExampleReturnException("Server error: id < 0");
        }
    }
```

ExampleServerProxy
```java
    public void exceptionCall(TransferObject to) {
        int Id = to.getInt();
        manager.exceptionCall(Id);
    }
```

Client
```java
    public void returnExceptionTest() {
        TransferObject to = transferObjectFactory.createTransferObject();
        to.setCalleeClass(ExampleServerProxy.class);
        to.setCalleeMethod("exceptionCall");
        to.putInt(-1);
        to.registerReturnType(TransferObject.DATATYPE_VOID);
        ServerExecutor.execute(to);
    }
```
因为TatalaRollbackException继承自RuntimeException，所以在代码中是否需要try-catch是可选项，让代码更简单。
### Google Protocol Buffer
[Top](https://github.com/zijan/Tatala-RPC/wiki/Tatala-%E4%B8%AD%E6%96%87%E6%95%99%E7%A8%8B#%E7%9B%AE%E5%BD%95)

既然Tatala支持二进制数组作为参数传输，我们就可用Protobuf作为对象序列化解决方案，代替Serializable和WrapperClass。

Client Proxy
```java
    public Account getAccountProto (Account account) throws InvalidProtocolBufferException{
        TransferObject to = transferObjectFactory.createTransferObject();
        to.setCalleeClass(ExampleServerProxy.class);
        to.setCalleeMethod("getAccountProto");
        to.registerReturnType(TransferObject.DATATYPE_BYTEARRAY);

        AccountProto.Account.Builder accountProtoBuilder = AccountProto.Account.newBuilder();
        accountProtoBuilder.setId(account.getId());
        accountProtoBuilder.setName(account.getName());
        to.putByteArray(accountProtoBuilder.build().toByteArray());

        byte[] returnByteArray = (byte[]) ServerExecutor.execute(to);

        AccountProto.Account accountProto = AccountProto.Account.parseFrom(returnByteArray);
        if(accountProto != null){
            Account returnAccount = new Account();
            returnAccount.setId(accountProto.getId());
            returnAccount.setName(accountProto.getName());
            returnAccount.setAddress(accountProto.getAddress());
            return returnAccount;
        }else{
            return null;
        }
    }
```

Server Proxy
```java
    public byte[] getAccountProto(TransferObject to) throws InvalidProtocolBufferException {
        byte[] byteArray = to.getByteArray();
        AccountProto.Account accountProto = AccountProto.Account.parseFrom(byteArray);
        Account account = new Account();
        account.setId(accountProto.getId());
        account.setName(accountProto.getName());
        account.setAddress(accountProto.getAddress());

        Account returnAccount = manager.getAccount(account);

        AccountProto.Account.Builder accountProtoBuilder = AccountProto.Account.newBuilder();
        accountProtoBuilder.setId(returnAccount.getId());
        accountProtoBuilder.setName(returnAccount.getName());
        accountProtoBuilder.setAddress(returnAccount.getAddress());

        return accountProtoBuilder.build().toByteArray();
    }
```

### Zookeeper实现负载均衡
[Top](https://github.com/zijan/Tatala-RPC/wiki/Tatala-%E4%B8%AD%E6%96%87%E6%95%99%E7%A8%8B#%E7%9B%AE%E5%BD%95)

我们可以设置多个服务端，当每个服务器启动时把自己注册到zookeeper。客户端向服务端发送请求时，会从zookeeper中随机找到一个可用的服务地址作为目标地址。如果某个服务端宕机，zookeeper会马上把它从自己的列表中剔除。这让我们的系统有了负载均衡，高可扩展性和高可用性，性能进一步提高。

首先启动zookeeper作为注册服务器。在服务端代码，创建AioSocketServer对象，并设置zookeeker的地址(ip:port)。当服务端启动时，Tatala会把地址注册到zookeeper中。
```java
  AioSocketServer server = new AioSocketServer("127.0.0.1", "10001", 16);
  //set zookeeper address, as load balancer
  server.setZKRegistryAddress("127.0.0.1:2181");
  server.start();
```
在客户端代码，创建TransferObjectFactory对象并设置zookeeper的地址(ip:port)和超时数值。
```java
  String zookeeperRegistryAddress = "127.0.0.1:2181";
  TransferObjectFactory transferObjectFactory = new TransferObjectFactory(zookeeperRegistryAddress, 5000);
  transferObjectFactory.setImplClass(ExampleManagerImpl.class);
  ExampleManager manager = (ExampleManager)ClientProxyFactory.create(ExampleManager.class, transferObjectFactory);
  manager.sayHello(1, "Jim");
```

## 传输协议
在客户端把调用的方法信息设置到transfer object里, Tatala把transfer object转换成字节数组并且发送给服务器。在服务器端把接收到的字节数组再还原成包含调用信息的transfer object。包括被调用类名，目标方法名，参数值和返回类型等。Tatala 执行器获得调用信息执行目标方法。
## 支持类型
Tatala支持的参数和返回类型表格

<table>
<tbody>
<tr><td><em>Type</em></td><td><em>Java</em></td><td><em>C#</em></td></tr>
<tr><td>bool</td><td>Y</td><td>Y</td></tr>
<tr><td>byte</td><td>Y</td><td>Y</td></tr>
<tr><td>short</td><td>Y</td><td>Y</td></tr>
<tr><td>chat</td><td>Y</td><td>Y</td></tr>
<tr><td>int</td><td>Y</td><td>Y</td></tr>
<tr><td>long</td><td>Y</td><td>Y</td></tr>
<tr><td>float</td><td>Y</td><td>Y</td></tr>
<tr><td>double</td><td>Y</td><td>Y</td></tr>
<tr><td>Date</td><td>Y</td><td>Y</td></tr>
<tr><td>String</td><td>Y</td><td>Y</td></tr>
<tr><td>byte[]</td><td>Y</td><td>Y</td></tr>
<tr><td>int[]</td><td>Y</td><td>Y</td></tr>
<tr><td>long[]</td><td>Y</td><td>Y</td></tr>
<tr><td>float[]</td><td>Y</td><td>Y</td></tr>
<tr><td>double[]</td><td>Y</td><td>Y</td></tr>
<tr><td>String[]</td><td>Y</td><td>Y</td></tr>
<tr><td>Serializable</td><td>Y</td><td>N</td></tr>
<tr><td>Protobuf</td><td>Y</td><td>Y</td></tr>
<tr><td>WrapperClass</td><td>Y</td><td>Y</td></tr>
</tbody>
</table>

## 其它描述
需要JDK1.7，因为使用了Java AIO。

第三方类库包括Protobuf，Log4j。
## License
Apache License Version 2.0
## 联系
jimtang@hotmail.ca

QQ：37287685