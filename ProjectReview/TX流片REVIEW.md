# TX流片REVIEW

> 时间：2026.7 - 2026.12

##  保护环GuardRing

​	在一起的模块需要添加GuardRing以达到以下目的：

* 避免LU（Latch-Up）闩锁效应，DRC中也会检测LUP报错
* 噪声隔离
* 固定衬底/阱电位

​	方法如下：

1. 从CIW窗口打开GuardRing界面

<img src="../assets/images/image-20261204132815920.png" alt="image-20261204132815920" style="zoom:10%;" />

2. 在版图中对模块打上标尺，并选中

<img src="../assets/images/image-20261204133415266.png" alt="image-20261204133415266" style="zoom: 67%;" />

3. 先打Nwell，设置如下

<img src="../assets/images/image-20261204133636145.png" alt="image-20261204133636145" style="zoom:67%;" />

4. Nwell生成后，在**版图中选中生成的Nwell**，再生成Psub，设置如下

<img src="../assets/images/image-20261204133832607.png" alt="image-20261204133832607" style="zoom:67%;" />

* 图中的距离设置是为了避免后续的DRC报错

## 库管理

* 除了Public库之外，自己的模块最后要整理在一个库里面，方便管理
* 可以通过` chmod -R 775 路径  `将自己模块的编辑权限交给他人，这样方便协同编辑
* 对于同一个layout，如果要协同编辑，建议将View单独复制一份用于他人编辑，最后只需要将View整合到一起就行
* 对于协同完成的项目，在cds.lib中`softinclude ./xxx/xxx/cds.lib`来包含别人的库，避免因为寻找和添加库而耽误时间

## 顶层分版

​	当到了顶层，建议使用不同的layout来实现不同的需求。可以使用的顶层拼装方案如下:

* CORE layout 核心电路的版图，要求实现核心电路的内部连线正确（可单独过LVS）
* PAD layout
* WIRE layout 实现核心电路CORE与PAD之间连线的版图，不仅需要包含信号线，也需要电源走线
* DECAP layout 专门用来布置DECAP的layout
* DUMMY(Auto)  layout 脚本生成的DUMMY层
* DUMMY(Manual) layout 手动填充的DUMMY层

​	**注意**所有的Layout应相对于零点去设计，这样最后拼整版的时候，只需要将所有的Layout的Position设置为(x=0,y=0)即可

## 全局DRC检查

<img src="../assets/images/image-20261203180925852.png" alt="image-20261203180925852" style="zoom:50%;" />

​	由于全局的DRC校验时间过长，在修改版图时，往往需要反复验证，这时候可以通过 **Recipe Editor** 的功能，只勾选部分规则去检查，可以大大提高DRC校验的速度。

* 已知填充Poly Dummy需要开启的规则——\*OD\*和\*PO\* ，这里的 \* 表示前后字段符合就会被筛选

##  全局短路排查——Mark

​	通过给MarkNet/UnmarkAllNet设置快捷键方便查看Net的连接情况，对于短路的排查非常有效

<img src="../assets/images/image-20261204104115799.png" alt="image-20261204104115799" style="zoom:50%;" />

​	一般情况需要在 **Mark** 选项中取消勾选PO/OD两项，不然有可能出现搜索时间过长/异常短路的情况。

* 如果Mark到了全局地，可以通过**快速连按**  **Ctrl+C** 取消Mark的搜索过程，避免因Net过大，导致搜索时间过长
* 如果LVS提示短路，但是Mark无法排查，考虑PO/OD层是否短路
