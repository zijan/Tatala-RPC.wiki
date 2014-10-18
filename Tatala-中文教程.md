## 概述
Tatala是一个简单易用的RPC中间件，并且跨语言跨平台。它将调用方法转变成字节数组（包括被调用类名，目标方法名，参数序列和返回值），在socket基础上实现客户端和服务器之间的互相通信。

目前，Tatala支持Java的客户端与服务器端，和C#的客户端。

## 特性
* 简单易用可以快速开发和建立网络组件
* 跨语言跨平台
* 高性能和分布式
* 传输协议为短小精悍的二进制
* 支持长短两种socket 连接
* 客户端与服务器端多线程处理
* 支持异步请求
* 对于大数据支持压缩传输
* 支持服务器端主动推送消息
* 能够用于跨语言的远程方法调用RPC，高性能的缓存服务器，分布式的消息服务，多人在线游戏服务器，等等

## 快速开始
下载tatala.jar 包含在你项目的classpath中。

简单是Tatala第一考虑因素，所以用它建立RPC的方式，让开发者感觉就像调用本地普通方法一样简单。不用考虑网络，线程这些东西。

现在举一个例子，假如我们有个服务器端的服务TestManager接口 和 TestManagerImpl实现类。

TestManager.java
```java
public interface TestManager {
    public String sayHello(int Id, String name);
}
```

TestManagerImpl.java
```java
public class TestManagerImpl implements TestManager{
	public String sayHello(int Id, String name) {
		return "["+Id+"]"+"Hello "+name+" !";
	}
}
```
我们还需要在服务端建立一个socket服务类来部署我们的业务逻辑，在这个例子中socket服务监听端口是10001。
TestServer.java
```java
public class TestServer {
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
	private static TestManager manager;
	
	public static void main(String[] args) {
		transferObjectFactory = new TransferObjectFactory("test1", true);
		transferObjectFactory.setImplClass("TestManagerImpl");
		manager = (TestManager)ClientProxyFactory.create(TestManager.class, transferObjectFactory);
		
		int Id = 18;
		String name = "JimT";
		String result = manager.sayHello(Id, name);
		System.out.println("result: "+result);
	}
}
```
当然我们需要把接口类(TestManager.class) 加入到客户端的classpath里。客户端还需要一个配置文件controller.xml列出要被客户端调用的服务器端程序的IP, port和连接名。 (注意连接名“test1”)
controller.xml
```xml
<connections>
  <connection>
    <hostIp>127.0.0.1</hostIp>
    <hostPort>10001</hostPort>
    <timeout>5000</timeout>
    <retryTime>3</retryTime>
    <name>test1</name>
  </connection>
</connections>
```
在配置一个tatala.properties
```properties
####### Server #######
Server.Socket.listenPort=10001
Server.Socket.poolSize=10

####### Client #######
#Client.ServerTarget=Local
Client.ServerTarget=Socket
Client.Socket.poolSize=10
```
这就是所有代码和配置对于建立一个Tatala RPC，是不是很简单？

更多例子请看教程。

## 教程
### 一般开发步骤
对于建立一个Tatala RPC，大致需要三个步骤：
* 建立服务端业务逻辑和socket服务类

* 建立Tatala代理类, 它是介于客户与服务器端之间的中介类。

* 客户端代码

建立服务器端业务逻辑，包括接口（非必须）和实现类。
```java
public interface TestManager {
	public String sayHello(int Id, String name);
}
```
```java
public class TestManagerImpl implements TestManager{
	public String sayHello(int Id, String name) {
		return "["+Id+"]"+"Hello "+name+" !";
	}
}
```
建立socket 服务类，用于部署业务逻辑。
```java
public class TestServer {
	public static void main(String args[]) {
		int listenPort = 10001;
		int poolSize = 10;
		AioSocketServer server = new AioSocketServer(listenPort, poolSize);
		server.start();
	}
}
```
在客户端建立controller.xml文件。指明要调用的服务的IP，port等信息。
controller.xml
```xml
<connections>
  <connection>
    <hostIp>127.0.0.1</hostIp>
    <hostPort>10001</hostPort>
    <timeout>5000</timeout>
    <retryTime>3</retryTime>
    <name>test1</name>
  </connection>
</connections>
```
建立客户端Proxy。
```java
public class TestClientProxy {
	public String sayHello(int Id, String name) {
		TransferObjectFactory transferObjectFactory = new TransferObjectFactory("test1", true);
		StandardTransferObject to = transferObjectFactory.createTransferObject();
		to.setCalleeClass("com.qileyuan.tatala.example.proxy.TestServerProxy");
		to.setCalleeMethod("sayHello");
		to.registerReturnType(TransferObject.DATATYPE_STRING);
		to.putInt("Id", Id);
		to.putString("name", name);
		Object resultObj = ServerExecutor.execute(to);
		String result = (String) resultObj;
		return result;
	}
}
```
通过传入不同的参数，可以创建不同的TransferObjectFactory。第一个参数是连接名，指明要调用哪个服务器的服务，名字必须与controller.xml 文件中的一个连接名一致。第二个参数是否为长连接，如果是，则服务器将保持本socket连接，直到客户主动中断连接。
通过TransferObjectFactory建立transfer object，设置被调用的类名（这里是server proxy），目标方法和返回类型。向transfer object放入参数信息包括参数名和参数值。最后调用 ServerExecutor。

建立服务器端Proxy。
```java
public class TestServerProxy {
	private TestManager manager = new TestManagerImpl();
	public String sayHello(TransferObject baseto) {
		StandardTransferObject to = (StandardTransferObject)baseto;
		int Id = to.getInt("Id");
		String name = to.getString("name");
		String result = manager.sayHello(Id, name);
		return result;
	}
}
```
在服务器端建立接收类和方法。从transfer object中得到参数值，再调用真正的业务逻辑。

最后建立客户端，向Client Proxy发出调用并得到返回结果。
```java
public class TestClient {
	public static void main(String[] args) throws Exception {
		TestClientProxy manager = new TestClientProxy();
		int Id = 18;
		String name = "JimT";
		String result = manager.sayHello(Id, name);
	}
}
```
### 序列化类型
可以使用序列化的对象作为参数。
```java
to.putSerializable("account", account);
```
### 自定义类型参数Wrapper Class
出于性能考虑，可以用wrapper类代替序列化对象。Wrapper类是用户自定义类，手动转化各种属性类型。
```java
TestAccountWrapper accountWrapper = new TestAccountWrapper(account);
to.putWrapper("account", accountWrapper);
```
TestAccountWrapper 类包含了 TestAccount
```java
public class TestAccountWrapper implements TransferObjectWrapper {
	private TestAccount account;
	public TestAccountWrapper(TestAccount account) {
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
有三个实现方法：
getLength - get customization object byte array length
getByteArray - convert customization object into byte array
getObjectWrapper - convert byte array back to customization object

### 异步
在客户端Proxy，Tatala支持异步调用。
```java
to.setAsynchronous(true);
Future<TestAccountWrapper> future = (Future<TestAccountWrapper>) ServerExecutor.execute(to);
accountWrapper = future.get();
```
### 压缩传输
Tatala支持压缩传输数据。不管向服务器传输大数据还是要从服务器得到大数据，都可以在client proxy设置压缩标志。
```java
to.setCompress(true);
```
### 非反射调用Default Server Proxy
在服务器端执行被调用类是通过反射来完成的，如果不希望用反射，可以让server Proxy继承DefaultProxy 并且注册到socket server中。而在client Proxy 不需要设置任何被调用类名。

把default proxy注册到socket server中。
```java
DefaultProxy defaultProxy = new TestDefaultProxy();
server.registerProxy(defaultProxy);
server.start();
```
建立自己的Default Proxy - TestDefaultProxy.java
TestDefaultProxy.java
```java
public class TestDefaultProxy extends DefaultProxy{
	private TestManager manager = new TestManagerImpl();
		public Object execute(TransferObject abstractto){
		StandardTransferObject to = (StandardTransferObject)abstractto;
		String calleeMethod = to.getCalleeMethod();
		if(calleeMethod.equals("sayHello")){
			int Id = to.getInt("Id");
			String name = to.getString("name");
			String result = manager.sayHello(Id, name);
			return result;
		}
		return null;
	}
}
```
### 无参数名 NewTransferObject
创建 NewTransferObject 来代替 StandardTransferObject，可以让我们设置参数时忽略参数名。在服务器端必须要按照设置的顺序得到参数。这样做不但可以减少网络传输的大小，还减少写错参数名的概率，强力推荐！
```java
//StandardTransferObject to = transferObjectFactory.createTransferObject();
NewTransferObject newto = transferObjectFactory.createNewTransferObject();
newto.setCalleeMethod("sayHello");
newto.registerReturnType(NewTransferObject.DATATYPE_STRING);
newto.putInt(Id);
newto.putString(name);
Object resultObj = ServerExecutor.execute(newto);
String result = (String) resultObj;
```
### 无Proxy调用
如果你觉得写Proxy很烦，那你可以试试创建无Proxy的调用方式。这种方式让你不需要编写任何client 和 server proxy代码。因为它是基于Java动态代理技术的，所以性能会有一点点影响，并且不支持wrapper类和C#的版本。

往上看，在“快速开始”里第一个例子EasyClient就是无Proxy调用。

### 服务端推送
对于长连接，有时需要服务端主动推送消息给客户端，例如在聊天室中广播聊天内容给所有用户。只要我们在建立长连接后，保持client session，就可以在业务逻辑中，通过session直接发送消息或方法调用到客户端。有了这个功能可以用Tatala建立简单易用的网络游戏服务器。

详细的例子看聊天室的演示代码。（tatala-java-example里的chatroom）

### 传输截获与注入Session Filter
Tatala支持在服务器端截获每次数据传输，并且注入业务逻辑。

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
## 传输协议
在客户端把调用的方法信息设置到transfer object里, Tatala把transfer object转换成字节数组并且发送给服务器。在服务器端把接收到的字节数组再还原成包含调用信息的transfer object。包括被调用类名，目标方法名，参数信息和返回类型等。Tatala 执行器获得调用信息执行目标方法。

下面是协议的简单描述。

Client -> Server

Normal:

TatalaFlag+Flag+BLength+CLASS+METHOD+ReturnType+CompressFlag+([type+name+value]+[type+name+value]+[...] )

Compress:

TatalaFlag+Flag+UnCompressLength+CompressLength+BLength+CLASS+METHOD+ReturnType+CompressFlag+([type+name+value]+[type+name+value]+[...] )

Wrapper: (if value is wrapper class)

BLength+WCLASS+[value]+[value]+[...]


Server -> Client (server return)

Normal:

Flag+BLength+ReturnType+ReturnValue

Compress:

Flag+UnCompressLength+CompressLength+BLength+ReturnType+ReturnValue


NewTransferObject (remove parameter name)

Client -> Server

Normal:

TatalaFlag+Flag+BLength+CLASS+METHOD+ReturnType+CompressFlag+([type+value]+[type+value]+[...] )

Compress:

TatalaFlag+Flag+UnCompressLength+CompressLength+BLength+CLASS+METHOD+ReturnType+CompressFlag+([type+value]+[type+value]+[...] )


**Notes:**

TatalaFlag: just claim this request is tatala request

Flag: compress = 1; servercall = 1 << 1; longconnection = 1 << 2; NewTOVersion = 1 << 3; (if it is NewTransferObject)

blength: whole byte array length

class: callee class full name (package and classname)

method: callee method name

returntype: return data type

returnvalue: return data

compressflag: compress flag tell server need compress return data

type: this input parameter type

name: this input parameter name

value: this input parameter value

uncompresslength: byte array length before compress

compresslength: byte array length after compress

compressdata: compressed data using zlib

wclass: wrapper class full name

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
<tr><td>WrapperClass</td><td>Y</td><td>Y</td></tr>
</tbody>
</table>

## 其它描述
需要JDK1.7，因为使用了Java AIO。

第三方类库包括XSteam，Log4j。
## License
Apache License Version 2.0
## 联系
jimtang@hotmail.ca

QQ：37287685