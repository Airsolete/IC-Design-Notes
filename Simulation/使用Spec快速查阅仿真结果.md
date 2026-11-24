# Cadence Virtuoso ADE Spec 功能使用指南

> 适用环境：Virtuoso ADE Explorer / ADE Assembler
> 参考版本：Virtuoso IC23.1
> 主要用途：自动 Pass/Fail 判定、PVT 验证及 Monte Carlo 统计分析。
>
> 该文档由GPT生成，经过人工审查和修改

## 1. Spec 的基本原理

Spec（Specification）是 Virtuoso ADE 中用于定义电路性能指标的功能。

其基本工作流程为：

1. 定义需要测量的电路性能指标。
2. 使用 Calculator / Expression Builder 建立测量表达式。
3. 为测量结果设置 Spec 限值。
4. 运行仿真，ADE 自动计算测量结果。
5. 将实际测量值与 Spec 限值进行比较，给出 Pass / Near / Fail 状态。

例如：

| Measurement  | Spec        | 实际测量值 | 判定 |
| ------------ | ----------- | ---------- | ---- |
| Rise Time    | < 15ps      | 12ps       | PASS |
| Fall Time    | < 15ps      | 17ps       | FAIL |
| Output Swing | > 0.8V      | 0.85V      | PASS |
| Duty Cycle   | range 45 55 | 48%        | PASS |
| Power        | < 2.5mW     | 2.1mW      | PASS |

以上数值仅用于演示。

**注意：Spec 不是直接对波形设置上下限，而是对测量结果（Measurement）设置性能要求。**

例如：

- 如果想判断输出上升时间是否小于 15ps，需要先建立 Rise Time 测量表达式。
- 如果想判断输出功耗是否小于 2.5mW，需要先建立功耗测量表达式。
- 如果只是添加一个输出节点并保存波形，还没有完成上述标量性能指标的定义。

## 2. Spec 的类型

![image-20261124133429642](../assets/images/image-20261124133429642.png)

在 Outputs Setup 中，双击 Spec 列，可以选择不同的 Spec 类型。

| Spec 类型  | 参数格式                        | 功能                                   |
| ---------- | ------------------------------- | -------------------------------------- |
| `<`        | targetValue                     | 测量结果必须小于目标值                 |
| `>`        | targetValue                     | 测量结果必须大于目标值                 |
| `range`    | lowerBound upperBound           | 测量结果必须位于上下限之间             |
| `tol`      | targetValue percentageDeviation | 测量结果必须在目标值允许的百分比偏差内 |
| `info`     | 无                              | 仅显示测量结果，不设置性能目标         |
| `minimize` | targetValue                     | 优化过程中尽可能减小测量结果           |
| `maximize` | targetValue                     | 优化过程中尽可能增大测量结果           |

其中：

### 2.1 `<` 和 `>`

最常见的两种 Spec 类型。

例如：

- Rise Time：`< 15p`
- Power：`< 2.5m`
- Output Swing：`> 0.8`

当实际测量结果满足条件时，判定为 Pass。

### 2.2 range

用于设置上下限。

例如，时钟占空比要求在 45%～55%：

- Spec Type：`range`
- Target：`45 55`

当测量值处于 45～55 之间时，判定为 Pass。

### 2.3 tol

用于设置目标值和允许偏差。

例如：

- 目标值：0.9V
- 允许偏差：5%

实际测量值需要处于目标值的允许偏差范围内。

### 2.4 info

如果某项指标只需要观察，不需要进行 Pass/Fail 判断，可以选择 info。

例如：

- 某节点的平均电压。
- 某级电路的静态电流。
- 某个中间节点的电压摆幅。

### 2.5 minimize / maximize

主要用于电路优化。

例如，希望在满足其他性能指标的情况下，尽可能降低电路功耗，可以将功耗设置为 minimize。

它们与 `<`、`>` 的区别在于：

- `<`：只要求达到指定限值。
- `minimize`：达到目标后仍然希望进一步降低结果。

因此，如果只是进行常规性能验收，优先使用 `<`、`>`、`range` 和 `tol`。

## 3. 如何创建 Spec

下面以 ADE Assembler 为例介绍具体操作。

![image-20261124133737282](../assets/images/image-20261124133737282.png)

### Step 1：打开 Outputs Setup

打开 ADE Explorer，在右侧找到 Outputs Setup 区域。

如果当前没有显示 Outputs Setup，可以通过 Outputs 相关菜单或工具栏打开。

Outputs Setup 中包含若干列：

| 列名    | 作用                 |
| ------- | -------------------- |
| Name    | 输出测量名称         |
| Type    | 输出类型             |
| Details | 测量表达式或信号路径 |
| Value   | 仿真测量结果         |
| Plot    | 是否绘制波形         |
| Save    | 是否保存仿真数据     |
| Spec    | 性能指标约束         |

### Step 2：创建 Measurement

点击 Outputs 工具栏中的添加按钮，选择：

```
Outputs → Add → Expression
```

不同版本的添加按钮布局可能不同。

此时会新增一行 Type 为 expr 的输出。

需要填写：

- Name：测量名称。
- Details：测量表达式。

例如：

| Name      | Type | Details                |
| --------- | ---- | ---------------------- |
| Tr_out    | expr | 输出上升时间测量表达式 |
| Tf_out    | expr | 输出下降时间测量表达式 |
| P_avg     | expr | 平均功耗测量表达式     |
| Duty_CK16 | expr | 时钟占空比测量表达式   |

Details 可以直接输入表达式，也可以双击 Details 打开 Expression Builder，利用 Calculator 函数建立表达式。

建议优先使用 Expression Builder，因为它能够提供函数提示、参数说明以及信号选择功能。

**注意：** 对于需要设置数值上下限的指标，确保表达式最终返回的是标量测量结果，而不是一条波形。

### Step 3：设置 Spec

完成 Measurement 创建后：

1. 找到对应 Measurement 所在行。
2. 双击 Spec 列。
3. 在左侧下拉框选择 Spec 类型。
4. 在右侧输入目标值或上下限。
5. 确认设置。

例如：

| Name      | Spec        |
| --------- | ----------- |
| Tr_out    | < 15p       |
| Tf_out    | < 15p       |
| P_avg     | < 2.5m      |
| Duty_CK16 | range 45 55 |

至此，Spec 就已经建立完成。

### Step 4：运行仿真

点击 ADE Explorer 的 Run 按钮，运行对应分析。

仿真完成后，ADE 会自动计算 Measurement，并根据 Spec 进行判定。

## 4. 如何查看 Spec 结果

ADE Explorer 和 ADE Assembler 的结果展示方式略有区别。

### 4.1 ADE Explorer

对于单点仿真，结果通常直接显示在 Outputs Setup 的 Value 列中。

颜色含义：

| 颜色 | 含义 |
| ---- | ---- |
| 绿色 | PASS |
| 黄色 | NEAR |
| 红色 | FAIL |

### 4.2 PASS / NEAR / FAIL 的区别

ADE 会将结果分为三种状态：

**PASS**

所有测量结果都满足 Spec 限制。

**NEAR**

有测量结果超出 Spec，但超出程度不超过目标值的 10% 判定范围。

**FAIL**

有测量结果超出 Spec，且超出程度超过 10% 判定范围。

因此，NEAR 并不代表真正满足设计指标，只是表示结果接近目标。

另外，如果表达式无法正常计算，可能出现 ERROR 状态，需要检查表达式和仿真数据。

## 5. Spec 在 PVT 仿真中的使用

Spec 最有价值的应用之一，就是自动判断不同工艺角下的性能是否满足设计要求。

例如，设置以下工艺角：

- TT
- FF
- SS
- FS
- SF

假设设置了：

```
Tr_out < 15p
```

ADE 会在每一个 Corner 下计算 Tr_out，并与 15ps 进行比较。

结果可能如下：

| Corner | Tr_out | 判定 |
| ------ | ------ | ---- |
| TT     | 11ps   | PASS |
| FF     | 9ps    | PASS |
| SS     | 14ps   | PASS |
| FS     | 12ps   | PASS |
| SF     | 16ps   | FAIL |

这样就不需要人工逐个查看每个工艺角的测量值。

### Corner-specific Spec

在 ADE Assembler 中，还可以针对不同 Corner 设置不同的 Spec。

操作方法：

1. 在 Outputs Setup 中找到对应 Measurement。
2. 右键该 Measurement。
3. 选择 Override Specifications。
4. 在弹出的窗口中选择需要修改的 Corner。
5. 在 Spec 列中设置该 Corner 的独立约束。
6. 点击 OK。

默认情况下，一个 Measurement 的 Spec 会应用到所有启用的 Corner。

如果某个 Corner 设置了独立 Spec，则该 Corner 使用自己的约束，不再继承全局 Spec。

建议：如果所有 PVT 条件都必须满足相同的设计指标，尽量使用统一 Spec，不要随意设置不同 Corner 的验收标准。