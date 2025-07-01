下边用法实例中用到的wt方法为输出控制台方法如下

```csharp
/// <summary>
/// 输出控制台
/// </summary>
/// <param name="msg">消息</param>
/// <param name="isTime">是否显示时间</param>
static void w(object msg, bool isTime = false)
{
    var message = "";
    var valType = msg.GetType().GetValueType();
    if (valType == ValueTypes.Value || valType == ValueTypes.String || valType == ValueTypes.Enum) message = msg.ToString();
    else message = msg.ToJson();
    Console.Write($"{message}");
    if (isTime)
        Console.Write($" - {DateTime.Now:yyyy-MM-dd HH:mm:ss.fffffff}");
    Console.WriteLine();
}
/// <summary>
/// 输出控制台
/// </summary>
/// <param name="msg">消息</param>
static void wt(object msg)
{
    w(msg, true);
}
```

### 实例化客户端

```csharp
//实例化一个客户端
var uaClient = new XiaoFeng.Opc.UaClient();
```

下边属性可以不设置

```csharp
//设置应用名称
uaClient.ApplicationName = "ELFOpcUaClient";
//设置会话名称 不设置默认用 应用名称
uaClient.SessionName = "ELFUaClient";
//设置会超时时间 单位为毫秒 不设置默认为 60秒
uaClient.SessionTimeout = 60000;
//设置断开后重连时长 单位为毫秒 不设置默认为 10秒
uaClient.ReconnectionPeriod = 10000;
//连接事件
uaClient.ConnectEvent += e =>
{
    wt("连接成功了." + e.Message);
};
```

### 设置日志输出文件

```csharp
//设置日志输出文件
uaClient.SetLogPathName("opctrace.log", true);
```

### 连接OPC服务器

```csharp
await uaClient.ConnectAsync("opc.tcp://localhost:53530/OPCUA/EELFServer").ConfigureAwait(false);
```

### 读取服务器所有树节点

```csharp
//读取服务器所有树节点
var AllNodes = await uaClient.GetNodeTreeAsync(Opc.Ua.ObjectIds.RootFolder, true).ConfigureAwait(false);
```

### 先定义一个节点

下边所有实例都基于 nodeId 节点来操作;

```csharp
var nodeId = new NodeValueId("ns=2;s=MyLevel;");
//NodeValueId 转换为 NodeId
var _nodeId = (NodeId)nodeId;
//NodeId 转换为 NodeValueId
var _nodeValueId = (NodeValueId)_nodeId;
```

### 读取节点

```csharp
//返回的是一个DataValue对象
var dataValue = await uaClient.ReadDataValueAsync(nodeId).ConfigureAwait(false);
//读取节点
var node = await uaClient.ReadNodeAsync(nodeId);
//读取节点 返回一个DataValue对象
var dataValue1 = await uaClient.ReadAsync("ns=2;s=MyLevel").ConfigureAwait(false);
//读取节点 返回一个DataValue对象
var dataValue2 = await uaClient.ReadAsync("Mylevel", 2).ConfigureAwait(false);
//读取节点 返回一个DataValue对象
var dataValue3 = await uaClient.ReadAsync(nodeId).ConfigureAwait(false);
//读取节点 返回一个List<DataValue> 集合
var dataValues = await uaClient.ReadAsync(new List<NodeValueId> { nodeId }).ConfigureAwait(false);

```

### 写入节点值

```csharp
//写入节点值
var writeValue = await uaClient.WriteAsync("ns=2;s=MyLevel", 30).ConfigureAwait(false);
//写入节点值
var writeValue1 = await uaClient.WriteAsync(new WriteNode(nodeId, 30)).ConfigureAwait(false);
```

### 读取历史数据

```csharp
var historyValues = await uaClient.HistoryReadAsync(nodeId).ConfigureAwait(false);
var historyValues1 = await uaClient.HistoryReadAsync(nodeId,DateTime.Now.AddDays(-1),DateTime.Now,10).ConfigureAwait(false);
```

### 删除存在的节点

```csharp
var deleteNode = await uaClient.DeleteExsistNodeAsync(nodeId).ConfigureAwait(false);
var deleteNode1 = await uaClient.DeleteExsistNodeAsync("ns=2;s=MyLevel").ConfigureAwait(false);
var deleteNode2 = await uaClient.DeleteExsistNodeAsync(new List<string> { "myLevel" }).ConfigureAwait(false);
var deleteNode3 = await uaClient.DeleteExsistNodeAsync(new List<string> { "ns=2;s=MyLevel" }).ConfigureAwait(false);
var deleteNode4 = await uaClient.DeleteExsistNodeAsync(new List<NodeValueId> { "ns=2;s=MyLevel" }).ConfigureAwait(false);
var deleteNode5 = await uaClient.DeleteExsistNodeAsync(new List<NodeValueId> { nodeId }).ConfigureAwait(false);
```

### 添加新节点

```csharp
var addNode = await uaClient.AddNewNodeAsync(new AddNodesItem
{
    ParentNodeId = new ExpandedNodeId(new NodeId("ns=2;s=MyTag")),
    BrowseName = "测试节点",
    RequestedNewNodeId = new ExpandedNodeId((NodeId)nodeId),
    NodeClass = NodeClass.Variable
}).ConfigureAwait(false);
```
### 调用服务器方法

```csharp
var mehtodValue = await uaClient.CallMethodAsync("ns=2;s=MyMethodParent", "ns=2;s=MyMethod", new VariantCollection() { "a", "b" }).ConfigureAwait(false);
```

### 添加订阅

```csharp
await uaClient.AddSubscriptionAsync("subscription1", new List<NodeValueId>
{
    nodeId,
    "ns=6;s=DataItem;",
}, (a, b) =>
{
    if (b.NotificationValue is MonitoredItemNotification notification)
    {
        var value = notification.Value;
        wt($"{a.DisplayName}:{value.GetValue()}");
    }
    else
        wt($"{a.DisplayName}:");
}).ConfigureAwait(false);
```

### 移除订阅

```csharp
//移除指定名称的订阅
var status1 = await uaClient.RemoveSubscriptionAsync("subscription1").ConfigureAwait(false);
//移除所有订阅
await uaClient.RemoveAllSubscriptionAsync().ConfigureAwait(false);
```

### 设置订阅状态

```csharp
//停止订阅
await uaClient.SetSubscriptionStatusAsync("subscription1", false).ConfigureAwait(false);
```

### 添加订阅项

```csharp
//添加订阅项
uaClient.AddSubscriptionItem("subscription1", new NodeValueId("ns=6;s=DataItem_0001"));
//添加订阅项
uaClient.AddSubscriptionItem("subscription1", "ns=6;s=DataItem_0002");

```

### 移除订阅项

```csharp
uaClient.RemoveSubscriptionItem("subscription1", "ns=6;s=DataItem_0001");
```

### 设置订阅项状态

```csharp
await uaClient.SetSubscriptionItemStatusAsync("subscription1", nodeId, MonitoringMode.Reporting).ConfigureAwait(false);
```

### 设置用户凭证

```csharp
//设置匿名用户
uaClient.SetAnonymousUser();
//设置账号密码凭证
uaClient.SetUser("eelf","123456");
//设置用户证书凭证
uaClient.SetUser(X509Certificate2.CreateFromCertFile("user.pfx").GetBasePath());
```

### 获取服务器连接节点

```csharp
var endpoints = await uaClient.GetEndpointsAsnyc("opc.tcp://localhost:4840/OPCUA/EELFServer").ConfigureAwait(false);
```

### 发现本地服务

```csharp
//发现本地服务
var servers = await uaClient.DiscoverServersAsync("opc.tcp://localhost:4840").ConfigureAwait(false);
//发现网络服务
var servers = await uaClient.DiscoverNetworkServersAsync("opc.tcp://localhost:4840").ConfigureAwait(false)
```

### 获取指定节点的所有引用

```csharp
var references = await uaClient.FetchReferencesAsync(nodeId).ConfigureAwait(false);
```

### 获取节点可用编码

```csharp
var references = await uaClient.ReadAvailableEncodingsAsync(nodeId).ConfigureAwait(false);
```



# 作者介绍

* 网址 : https://www.eelf.cn
* QQ : 7092734
* Email : jacky@eelf.cn

---
