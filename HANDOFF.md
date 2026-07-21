# 交接文档：给 ALS-03 对话

## 我们在做什么

当前项目是在 UE5 中复刻《鸣潮》风格的动作战斗角色系统。

总推进顺序是：

1. ALS 移动与锁定
2. GAS 技能、伤害、受击
3. AI 行为树与技能调用

这个新会话要专攻 **ALS-03：动画蓝图基础 / 动画混合空间**。

当前决定：

- 暂时不做锁定状态。
- 暂时不做敌人、CombatTarget、锁定方向移动。
- 暂时不深调 `MovementCurve` 和 `RotationRateCurve`。
- ALS-03 只先做普通移动动画，也就是 `VelocityDirection` 模式下的 Walk / Run / Sprint 动画表现。

ALS-03 当前目标是：

```text
BP_Character 的移动逻辑
-> ABP_Locomotion 每帧读取 Speed / CurrentGait 等数据
-> 计算 Stride / WalkRun
-> 驱动 BS_WalkRun_F 或类似 Blend Space
-> 先跑通普通前向 Walk / Run 动画混合
```

## 已经完成了什么

### ALS-01 已完成

1. 已经读过并拆解了用户提供的 `鸣潮复刻.docx`。
2. 已经确认项目大方向是 `ALS -> GAS -> AI`。
3. 已经在 `BP_Character` 里做出基础移动输入和视角输入。
4. 已经创建自定义枚举 `E_Gait`，包含：
   - `Walking`
   - `Running`
   - `Sprinting`
5. 已经实现基础速度控制函数 `ApplyGait`。
6. 已经实现 `IA_WalkToggle`，按一次左 Ctrl 在 `Walking` 和 `Running` 之间切换。
7. 已经实现 `IA_Dash` 的冲刺逻辑，包括：
   - `SprintInputHeld`
   - `SprintLocked`
   - `SprintHoldThreshold`
   - `Set Timer by Event`
   - 自定义事件 `CheckSprintHold`
8. 已经解决“冲刺后速度卡在 SprintSpeed，不回到 RunSpeed”的问题。
   正确处理方式是在 **移动输入结束** 时清掉 `SprintLocked` 并恢复 `Running`。
9. 当前这套基础速度/步态逻辑可以视作 **ALS-01 完成版**。

### ALS-02A 已完成

用户已经完成移动速度数据化初版。

已创建基础 Struct：`ST_MovementSettings`

字段包含：

- `WalkSpeed`
- `RunSpeed`
- `SprintSpeed`
- `MovementCurve`
- `RotationRateCurve`

注意：如果项目里字段实际命名成了 `RotationRotateCurve`，建议尽早改成 `RotationRateCurve`。ALS 语义是 Rotation Rate，不是 Rotation Rotate。

已创建外层 Struct：`ST_MovementSettingState` 或类似名称。

字段包含：

- `VelocityDirection`
- `Aiming`

这两个字段的类型都是 `ST_MovementSettings`。

已创建 DataTable：`DT_MovementModelTable`。

DataTable 中已有一行：

- `Normal`

`Normal -> VelocityDirection` 里当前速度配置是：

```text
WalkSpeed = 100
RunSpeed = 400
SprintSpeed = 750
```

`BP_Character` 中已创建变量：

- `MovementModelName`
- 类型：`Name`
- 默认值：`Normal`

`ApplyGait` 已经接入 DataTable，并且测试生效。

当前蓝图逻辑大致是：

```text
ApplyGait
  -> Get Data Table Row
       Data Table = DT_MovementModelTable
       Row Name = MovementModelName
  -> Break 外层 Struct
  -> 取 VelocityDirection
  -> Break ST_MovementSettings
  -> Set WalkSpeed / RunSpeed / SprintSpeed
  -> Switch on E_Gait
  -> Set CharacterMovement.MaxWalkSpeed
```

用户已经测试确认：

- Walking 生效
- Running 生效
- Sprinting 生效

所以当前可以判定：

```text
ALS-02A：速度数据化，已完成。
```

### ALS-02B 暂时留在原会话继续

`MovementCurve` 和 `RotationRateCurve` 还没有正式接。

用户明确表示：这个对话后面会回来继续完成 `MovementCurve` 和 `RotationRateCurve`。

因此 ALS-03 新会话不要主动把它们做掉。

当前对它们的理解是：

- `MovementCurve`：后续用于调移动手感，例如加速度、减速度、地面摩擦。
- `RotationRateCurve`：后续用于调角色身体转向速度。

这些最好等动画能播放后再调，否则会变成盲调。

## 当前 ALS-03 进度

用户已经开始做 `ABP_Locomotion`。

当前目标是按教程截图中更接近 ALS 的方式做 Walk/Run 混合空间，而不是只用 `Speed` 直接驱动。

教程截图里的 Blend Space 思路是：

```text
水平轴：Stride
范围：0.0 ~ 1.0

垂直轴：Walk / Run
范围：0.0 ~ 1.0
```

理解方式：

- `Stride` 是步幅比例，表示当前动画应该迈多大步。
- `WalkRun` 是走跑混合权重。
- `Stride` 本身不是插值函数，而是喂给 Blend Space 的输入值。
- Blend Space 根据 `Stride` 和 `WalkRun` 自动在动画样本之间插值。
- AnimBP 里使用 `FInterp To` 平滑 `Stride` / `WalkRun` 的变化，避免参数跳变。

当前用户已经在 `ABP_Locomotion` 中创建变量：

- `Speed`，Float
- `Stride`，Float
- `WalkRun`，Float
- `CurrentGait`，`E_Gait`
- `CharacterRef`，`BP_Character` Object Reference

注意：`WalkRun` 已经从 Bool 改成 Float，这是正确的。教程截图里的纵轴是 `0.0 ~ 1.0`，不能用 Bool。

当前 AnimBP 结构大致如下：

### Event Blueprint Initialize Animation

```text
Try Get Pawn Owner
-> Cast To BP_Character
-> Set CharacterRef
```

### Event Blueprint Update Animation

使用 `Is Valid CharacterRef`。

`Is Not Valid` 分支：

```text
Try Get Pawn Owner
-> Cast To BP_Character
-> Set CharacterRef
```

`Is Valid` 分支每帧读取角色数据：

```text
CharacterRef -> Get CurrentGait
-> Set AnimBP.CurrentGait

CharacterRef -> Get Velocity
-> Vector Length XY
-> Set Speed
```

重要：`CurrentGait` 放在 `BP_Character` 管理，但 `ABP_Locomotion` 仍然必须每帧读取最新值。不能只在初始化时读取。

目前相较于最初版本，又新增确认了这些进展：

1. `Stride` 的归一化逻辑已经做完。
2. 原本临时用来跑通链路的 `Speed / 500.0` 占位写法，已经替换成真实的“当前 `Gait` 对应参考速度”。
3. 也就是说，ALS-03 现在已经不再卡在 “`Stride` 怎么算” 这一层，而是进入 “动画资产本身能不能顺利循环播放” 这一层。

## 当前卡在哪

当前已解决的事情：

- `WalkRun` 一直打印 0 的问题已经解决。
- 根因是 `FInterp To` 的 `Delta Time` 接错。
- 正确接 `Event Blueprint Update Animation` 自带的 `Delta Time X` 后，`WalkRun` 已确认可以从 0 插值到 1。
- `Stride` 也已经不再使用 `500.0` 临时值，而是改成真实参考速度计算。

现在真正卡住的点，已经变成：

```text
Run_F 动画资产首尾没有闭环，循环时会在最后一帧跳回第 0 帧时卡一下。
```

用户当前观察到的是：

- `Run_F` 当前按用户说法是一个 `22` 帧的跑步动画资源。
- 当动画从最后一帧回到第 `0` 帧时，会明显跳一下。
- 已经对比过第 `0` 帧和最后一帧截图，判断不是单纯头发或裙摆这种次级骨骼小抖动，而是主身体步态相位都没有对齐。
- 也就是说，问题更像是“动画片段本身没有切成闭环”，而不是 Blend Space 参数算错。

当前对这个问题的判断是：

```text
第 0 帧和结尾帧不是同一个循环节点。
从最后一帧回到第 0 帧时，腿部、骨盆、身体重心没有回到同一相位，所以会卡顿。
```

需要优先判断两种可能：

1. **截取范围切错了**
   - 也许真正应该作为结尾的是第 `20` 或 `21` 帧，而不是当前的最后一帧。
   - 如果某一帧比第 `0` 帧更接近，那么直接重新裁切动画区间，就可能解决。

2. **源动画本身就不是闭环**
   - 如果 `20 / 21 / 22` 都不像第 `0` 帧，那说明源动作片段就没收回到起点。
   - 这时单靠 UE 内部播放循环，通常不能彻底修干净，需要回源动画里修首尾。

补充一个很重要的结论：

```text
当前 ALS-03 的风险点已经从“蓝图逻辑”切换成“动画资产质量 / 片段裁切是否正确”。
```

## 下一步计划

### 1. 先验证 `Run_F` 是不是裁切区间错了

先不要急着重做整段动画，优先做最省事的排查：

- 拖时间轴观察第 `20`、`21`、`22` 帧。
- 找一帧是否比第 `0` 帧更像真正的循环终点。
- 重点看：
  - 支撑脚位置
  - 摆动脚相位
  - 骨盆高度
  - 身体前倾和重心

如果例如第 `21` 帧比第 `22` 帧更接近第 `0` 帧，那么：

```text
优先重新裁切动画片段结尾
而不是立刻怀疑 Blend Space 或 AnimBP 逻辑
```

### 2. 如果不是裁切问题，就回源动画修闭环

如果末尾附近几帧都不像第 `0` 帧，则按“源动画不闭环”处理。

推荐修法：

- 最好在 Blender / Maya 这类源动画工具里修。
- 不要只把最后一帧强行复制成第 `0` 帧，那样容易把跳变挪到倒数几帧。
- 正确思路是让最后 `3 ~ 5` 帧逐渐回收到第 `0` 帧姿势。
- 修复优先级：
  - `Root`
  - `Pelvis`
  - 大腿 / 小腿 / 脚
  - 最后再看头发、裙摆、饰品这些次级骨骼

### 3. 闭环确认后，再继续接 AnimGraph / Blend Space

在 `Run_F` 还没闭环前，可以继续搭图，但不要过早下结论说 Blend Space 有问题。

闭环确认后继续：

```text
放入 BS_WalkRun_F
Stride -> BS_WalkRun_F 的 Stride 输入
WalkRun -> BS_WalkRun_F 的 Walk / Run 输入
BS_WalkRun_F -> Output Pose
```

第一版可以不建状态机，直接输出 Blend Space，先验证动画能被变量驱动。

### 4. 检查 Blend Space 点位

`BS_WalkRun_F` 建议是 2D：

```text
X Axis = Stride，0.0 ~ 1.0
Y Axis = Walk / Run，0.0 ~ 1.0
```

第一版点位可以是：

```text
(0, 0) = Idle 或 Walk_Pose_F
(1, 0) = Walk_F

(0, 1) = Idle 或 Run_Pose_F
(1, 1) = Run_F
```

如果有 `Walk_Pose_F`、`Run_Pose_F` 这种 Pose 资源，优先用它们；没有就先用 Idle 顶住 0 点。

### 5. Sprint 先不要深入做

当前 `BS_WalkRun_F` 名字和结构主要是 Walk/Run 混合。

Sprint 可以暂时：

```text
Sprinting -> WalkRun = 1.0
```

也就是先沿用 Run 风格。后续可以单独做 Sprint 动画状态或 Sprint Blend Space。

## 用户对手感的观察

用户已经观察到：

1. 现在起步有点拖沓，不够跟手。
2. 鼠标拖动不像《鸣潮》那样有阻力，UE 默认感觉太轻。
3. 希望角色脚步、身体位移、镜头和场景运动更同步，不要像角色滑着走。
4. 当前 `Run_F` 资源循环时会在末尾回到开头时跳一下。

这些问题不要急着在 ALS-03 第一版全部修完。

初步判断：

- 起步拖沓：可能来自 `CharacterMovement.MaxAcceleration`、`BrakingDecelerationWalking`、`GroundFriction`、`Stride FInterp Speed`、Blend Space 轴平滑时间。
- 鼠标阻力感：更多属于镜头系统 / 角色旋转系统 / SpringArm Lag / Camera Rotation Lag，不是当前 WalkRun Blend Space 的核心。
- 脚步与场景同步：和动画资源、Stride、动画播放速度、Feet_Position 曲线、停止动画有关，属于 ALS-03 后半和后续动画细节。
- `Run_F` 回环跳帧：目前优先判断动画片段裁切是否错误，其次才是源动画本身不闭环。

当前仍然建议：

```text
先把 WalkRun Blend Space 跑通
再调 Stride 和动画响应
最后回头补 MovementCurve / RotationRateCurve
```

## 踩过的坑，绝对不要再踩

1. 不要把 `MovementCurve` 当作 ALS-03 新会话当前必须完成的内容。

   它属于 ALS-02B，用户会回到原对话继续补。

2. 不要忘记后面回头补 `MovementCurve`。

   它只是暂时后移，不是取消。

3. 不要现在做锁定状态。

   当前还没有敌人、CombatTarget、锁定系统。锁定方向移动、前后左右权重混合、六向状态机都先不要做。

4. 不要把 `WalkRun` 做成 Bool。

   教程截图里的纵轴是 `0.0 ~ 1.0`，所以 `WalkRun` 应该是 Float。

5. 不要用完整 `Vector Length` 作为移动动画 Speed。

   应该用 `Vector Length XY`，避免 Z 轴跳跃/下落速度影响地面移动动画。

6. 不要继续用 `Speed / 500.0` 当最终 Stride 逻辑。

   这个坑已经踩过，且已经修正。后续如果有人看旧图，不要再改回去。现在应保持为当前 Gait 对应的参考速度。

7. 不要把 Sprint 硬塞进 `BS_WalkRun_F`。

   当前这个混合空间先处理 Walk/Run。Sprint 后续可以单独做，或者暂时当作 Run。

8. 不要把动画蓝图写成自己决定 Gait。

   `Gait` 应该来自 `BP_Character` 的移动逻辑，AnimBP 只读取并表现。

9. 不要让 `ApplyGait` 混入动画逻辑。

   `ApplyGait` 只负责移动参数和 `CharacterMovement`，动画变量在 AnimBP 里算。

10. 不要把教程里的完整锁定移动系统一次性照搬。

    当前只做普通移动 Blend Space，锁定移动后续再做。

11. 不要在 `FInterp To` 的 Delta Time 上接错节点。

    必须接 `Event Blueprint Update Animation` 自带的 `Delta Time X` 输出引脚。

12. 不要以为 `CurrentGait` 只要初始化读取一次就够。

    `CurrentGait` 在 `BP_Character` 中管理，但 `ABP_Locomotion` 必须每帧读取最新值。

13. 不要把 Stride 和 WalkRun 理解成前后依赖关系。

    它们概念上是并列的 Blend Space 两个输入：

    ```text
    Speed -> Stride
    CurrentGait -> WalkRun
    ```

    只是蓝图执行线必须有先后顺序。

14. 不要看到循环卡顿就第一时间怪 `AnimBP` 或 `Blend Space`。

    先检查动画资产本身是不是闭环，特别是第 0 帧和末尾帧是不是同一相位。

15. 不要以为“把最后一帧复制成第 0 帧”就等于修好了循环。

    如果主身体相位没收回来，这样通常只会把跳变提前到倒数几帧。

16. 不要先盯着头发、裙摆、饰品这些次级骨骼修。

    真正决定循环是否顺的是 `Root / Pelvis / 腿 / 脚` 的相位和重心，不是飘带是否完全一致。

## 给新会话的最短结论

当前项目已经完成 **ALS-01 基础速度/步态逻辑**，也完成 **ALS-02A 速度数据化**。`MovementCurve` / `RotationRateCurve` 留在原对话后续继续，不要在 ALS-03 新会话里主动完成。

现在 ALS-03 已经开始。用户在 `ABP_Locomotion` 中已经创建 `Speed`、`Stride`、`WalkRun`、`CurrentGait`、`CharacterRef`，并且已经确认 `WalkRun` 可以正确通过 `CurrentGait` 从 0 插值到 1。

另外，`Stride` 的归一化已经完成，不再使用临时的：

```text
Speed / 500.0
```

而是已经改成：

```text
Speed / 当前 Gait 对应的速度
```

当前新的卡点不是 `Stride`，而是 `Run_F` 动画资产循环时从末尾跳回第 `0` 帧会卡顿。根据已对比的首尾帧，这更像是动画片段裁切或源动画闭环有问题，而不是 Blend Space 参数出错。下一步优先检查第 `20 / 21 / 22` 帧哪一帧最接近第 `0` 帧；如果不是裁切问题，就回源动画里修首尾闭环，然后再继续验证 `BS_WalkRun_F` 的普通前向 Walk/Run 混合。
