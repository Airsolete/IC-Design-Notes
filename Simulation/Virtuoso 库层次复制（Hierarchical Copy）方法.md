# Virtuoso 库层次复制（Hierarchical Copy）方法

> 适用场景：
> 在 Cadence Virtuoso 中，用户 A 需要基于用户 B 的 Testbench（TB）进行修改。虽然 TB 已复制到用户 A 自己的 Library，但 TB 内部仍引用用户 B Library 中的子模块，导致这些模块处于 `uneditable / read-only` 状态。
> 本文记录如何通过 **Hierarchical Copy（层次复制）** 一次性复制整个设计层次，并自动更新实例引用，避免手工逐个复制和替换模块。

## 1. 典型问题

假设原设计层次如下：

```
B_lib/TB
   ├── B_lib/module_A
   ├── B_lib/module_B
   │      ├── B_lib/sub_C
   │      └── B_lib/sub_D
   └── B_lib/module_E
```

如果只单独复制顶层 TB：

```
B_lib/TB
   ↓
A_lib/TB
```

那么新的 TB 内部实际上仍可能是：

```
A_lib/TB
   ├── B_lib/module_A      ← uneditable
   ├── B_lib/module_B      ← uneditable
   └── B_lib/module_E      ← uneditable
```

因此，**仅复制顶层 TB 并不能自动获得所有子模块的可编辑副本**。

## 2. 正确方法：Hierarchical Copy

应使用 Virtuoso 的：

```
Hierarchical Copy
```

或者部分版本中叫：

```
Exact Hierarchy
Copy Hierarchy
Copy Wizard
```

其目的为：

1. 从顶层 TB 开始遍历设计层次；
2. 把需要的子模块一起复制到目标 Library；
3. 自动修改复制后 schematic 中的实例引用；
4. 保留 PDK、analogLib 等公共 Library 的原始引用。

最终希望得到：

```
A_lib/TB
   ├── A_lib/module_A
   ├── A_lib/module_B
   │      ├── A_lib/sub_C
   │      └── A_lib/sub_D
   └── A_lib/module_E
```

## 3. 核心设置

### 3.1 Destination Library

设置：

```
Destination Library = 自己新建的 Library
```

例如：

```
TB_TX_RECG_wxj
```

建议该 Library：

- 由自己创建；
- 自己具有写权限；
- 关联正确的 Technology Library / PDK；
- 最好与原设计使用相同工艺库。

### 3.2 Hierarchical / Exact Hierarchy

必须启用层次复制功能。

目的：

```
TB
 ↓
module_A
 ↓
sub_A1
 ↓
...
```

让 Virtuoso 自动沿着实例层次继续寻找下级模块，而不是只复制 TB。

### 3.3 Update Instances

这是最关键的选项之一。

推荐：

```
✓ Update Instances
  ○ All
  ● Of new copies only
```

通常选择：

```
Of new copies only
```

作用是：

复制前：

```
Library = B_lib
Cell    = module_A
View    = symbol
```

复制后自动变为：

```
Library = A_lib
Cell    = module_A
View    = symbol
```

也就是说，Virtuoso 更新的是：

```
libName / cellName / viewName
```

对应的 **instance master reference（实例主引用）**。

它并不是简单地修改 Linux 文件路径：

```
/home/B/...
```

到：

```
/home/A/...
```

## 4. Skip Libraries 设置

层次复制时，不应该把整个设计环境中的所有 Library 都复制过来。

通常需要加入 `Skip Libraries` 的包括：

```
analogLib
basic
PDK Library
工艺器件库
标准单元库
其他公共 Library
```

例如：

```
Skip Libraries:
    analogLib
    basic
    tsmc28...
    gpdk...
```

这些库中的器件应该继续保持原来的引用。

### 正确结果示例

原来：

```
B_lib/TB
   ├── B_lib/module_A
   └── analogLib/vdc
```

复制后：

```
A_lib/TB
   ├── A_lib/module_A
   └── analogLib/vdc
```

其中：

```
module_A       → 复制
analogLib/vdc  → 不复制
```

## 5. 不要把需要修改的用户设计库加入 Skip Libraries

例如：

```
TB_TX_REG_A
TX_REG_M
```

如果这些 Library 内部包含：

```
module_A
module_B
module_C
```

而这些模块以后需要修改，则不要把这些 Library 整体加入：

```
Skip Libraries
```

否则最终会出现：

```
A_lib/TB
   ↓
B_lib/module_A
```

模块仍然来自原用户 Library，依旧可能是只读状态。

## 6. Views 如何选择

一个 Cell 可能包含：

```
schematic
symbol
layout
config
maestro
veriloga
spectre
calibre
...
```

如果只需要原理图仿真，通常至少要考虑：

```
schematic
symbol
```

如果还有 ADE / Maestro 环境，则还应考虑：

```
maestro
config
```

如果后续涉及版图，则还应复制：

```
layout
```

如果版本支持，可以根据需要选择：

```
Copy All Views
```

但注意不要无脑复制大量无关 view。

## 7. Maestro / ADE 特别注意

如果 Testbench 使用：

```
maestro
config
```

建议：

```
TB schematic
+
maestro view
+
config view
```

一起复制。

否则可能出现：

```
A_lib/TB/schematic
```

已经是自己的设计，但：

```
A_lib/TB/maestro
```

内部仍指向：

```
B_lib/TB/schematic
```

这会导致 ADE 设置、仿真变量、输出表达式等引用异常。

# 常见错误：Copy Problems → Would Overwrite

层次复制时可能出现如下错误：

```
Copy Problems
```

其中表格显示：

```
From Cell   From View   To Cell   To View   Error
/           data.dm     /         data.dm    Would Overwrite
```

例如多个源 Library：

```
TB_TX_RECG/data.dm
TB_TX_REG_A/data.dm
TX_REG_M/data.dm
```

都试图复制到：

```
TB_TX_RECG_wxj/data.dm
```

于是发生：

```
Would Overwrite
```

## data.dm 冲突的原因

这里的：

```
/
```

表示 Library 根目录，而不是普通 Cell。

`data.dm` 属于 Virtuoso / OpenAccess 的 Library 元数据文件。

当多个源 Library 被合并到一个 Destination Library 时：

```
Source_Lib_1/data.dm
Source_Lib_2/data.dm
Source_Lib_3/data.dm
```

都会尝试写入：

```
Destination_Lib/data.dm
```

因此产生冲突。

这并不意味着：

```
module_A/schematic
```

复制失败。

本质上只是：

```
多个源 Library 的根级 metadata
```

不能同时覆盖：

```
同一个目标 Library 的 data.dm
```

##  data.dm 冲突如何处理

遇到：

```
Would Overwrite
```

不要直接点：

```
OK
```

因为 `OK` 往往只是关闭错误提示，并没有真正解决问题。

优先点击：

```
Fix Errors
```

然后针对：

```
/  data.dm
```

选择类似：

```
Don't Copy
Skip
Ignore
```

不同 Virtuoso 版本名称可能略有差异。

目标是：

```
源 Library 的 data.dm      → 不复制
用户自己的 schematic/cell → 正常复制
```

## 不建议直接 Overwrite All

对于根级：

```
data.dm
```

一般不建议直接：

```
Overwrite All
```

原因是 Destination Library 通常已经有自己的：

```
data.dm
```

特别是新 Library 已经：

```
Attach to an existing Technology Library
```

那么直接覆盖根级 metadata 可能导致：

- Technology Library 关联异常；
- Library 属性被替换；
- CDF / constraint / metadata 出现混乱；
- 后续 schematic/layout 打开异常。

因此，对于此类冲突更推荐：

```
Skip source library-level data.dm
```

而不是强制覆盖。

# 推荐完整操作流程

## Step 1：创建自己的目标 Library

例如：

```
TB_TX_RECG_wxj
```

确认：

- 有写权限；
- PDK 关联正确；
- Technology Library 与原设计匹配。

## Step 2：从用户 B 的顶层 TB 发起 Copy

选择：

```
Source Library = 用户B的Library
Source Cell    = 顶层TB
Destination    = 自己的Library
```

## Step 3：启用 Hierarchical Copy

开启：

```
Hierarchical Copy
```

或：

```
Exact Hierarchy
```

让 Virtuoso 自动向下遍历。

## Step 4：设置需要复制的 Views

根据需要选择：

```
schematic
symbol
maestro
config
layout
...
```

## Step 5：配置 Skip Libraries

加入：

```
analogLib
basic
PDK
standard cell library
其他公共 Library
```

不要跳过自己需要修改的用户设计模块所在 Library。

## Step 6：打开 Update Instances

推荐：

```
✓ Update Instances
  ● Of new copies only
```

## Step 7：生成 Copy List

检查列表中是否包含：

```
TB
module_A
module_B
module_C
...
```

尤其要确认所有需要修改的子模块已经被识别。

## Step 8：处理 data.dm 冲突

如果出现：

```
Would Overwrite
```

且对象是：

```
/  data.dm
```

则：

```
Fix Errors
    ↓
Don't Copy / Skip data.dm
```

不要仅点击 `OK`。

## Step 9：执行 Copy

完成复制后，在自己的 Library 中应看到：

```
A_lib
├── TB
├── module_A
├── module_B
├── module_C
└── ...
```

# 备注

如果后续遇到以下情况，可继续在此文档补充：

```
1. Config View 中 Library 映射没有更新
2. Maestro 中 Design 指向旧 Library
3. CDF 参数复制异常
4. Layout / Pcell 引用问题
5. cell 名称冲突
6. 多个 Library 中存在同名 Cell
7. Library Technology Attachment 异常
8. data.dm / constraint / property bag 冲突
```

建议每次大规模层次复制前，先保留一份原始 Library 或 TB 备份。