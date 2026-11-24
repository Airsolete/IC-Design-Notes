## Deepprobe

在 IC6.1.7 ISR8 中，analogLib 新增了一个组件 deepprobe，使您能够从顶层测试台连接到层次结构中子电路块内部的网络节点。
添加这些连接非常简单。只需在原理图上放置一个 deepprobe 组件，打开属性编辑器，在框中输入层次节点即可。例如：b 是 I1/I0 下原理图中的内部节点。这必须以仿真器语法指定。请注意，仅支持 Spectre 仿真器。

[![deepProbe](https://community.cadence.com/resized-image/__size/600x0/__key/communityserver-blogs-components-weblogfiles/00-00-00-00-15/deepProbe.png)](https://community.cadence.com/cfs-file/__key/communityserver-blogs-components-weblogfiles/00-00-00-00-15/deepProbe.png) [![5658.deepProbe](https://community.cadence.com/resized-image/__size/600x0/__key/communityserver-blogs-components-weblogfiles/00-00-00-00-15/5658.deepProbe.png)](https://community.cadence.com/cfs-file/__key/communityserver-blogs-components-weblogfiles/00-00-00-00-15/5658.deepProbe.png)


波形将绘制在 deepprobe 组件的输出节点上。您可以看到 I1.I0.b 的电压被绘制在网 C 上。

**[![deepprobe_5F00_out](https://community.cadence.com/resized-image/__size/600x0/__key/communityserver-blogs-components-weblogfiles/00-00-00-00-15/deepprobe_5F00_out.png)](https://community.cadence.com/cfs-file/__key/communityserver-blogs-components-weblogfiles/00-00-00-00-15/deepprobe_5F00_out.png)**


由于你现在可以使用 deepprobe 将内部网络提升到原理图的顶层，你还可以做一些很酷的事情，比如：

- Short two internal nets
  短接两个内部网络

- Connect a voltage/current source to the internal node
  将电压/电流源连接到内部节点

  让我们看看如何做到这些……

## Short two internal nets 短接两个内部网络


要短接两个内部网络，请在原理图上放置两个深度探针元件，并将输出节点连接到 0V 直流源。这样，实例 I1.I0 的节点“a”和“b”就被短接了。

[![deepProbe2](https://community.cadence.com/resized-image/__size/600x0/__key/communityserver-blogs-components-weblogfiles/00-00-00-00-15/deepProbe2.png)](https://community.cadence.com/cfs-file/__key/communityserver-blogs-components-weblogfiles/00-00-00-00-15/deepProbe2.png)

## spectreX / APS 适配

根据网友分享：
https://bbs.eetop.cn/forum.php?mod=viewthread&tid=889106&page=3#pid11313305
**spectreX或APS中需要设置**最底下的instance preservation。不然，log里面会显示把deepprobe相关的移除掉了，因为是个悬空器件。
spectre默认不删除这些dangling器件。

<img src="D:\IC-Design-Notes\assets\images\image-20260824150816378.png" alt="image-20260824150816378" style="zoom: 80%;" />

## 常见报错

DeepProbe 对带有 `< >` 的总线位信号处理确实比较麻烦，但不是完全不能用

加转义，如：

```
I1.I0.D32\<0\>
```