# 交接文档

## 我们在做什么

当前项目是在复刻一个 UE5 动作战斗项目，参考方向是《鸣潮》这类动作游戏的角色移动、战斗和 AI 行为。

总体推进顺序是：

1. ALS 移动与锁定
2. GAS 技能、伤害、受击
3. AI 行为树与技能调用

当前处在 **ALS 阶段**。

目前已经决定：**暂时不做锁定状态**，因为敌人、CombatTarget、锁定系统还没有加入。现在只做普通移动动画，也就是 `VelocityDirection` 模式下的走、跑、冲刺动画表现。

当前具体任务已经从 **ALS-02** 进入 **ALS-03：动画蓝图基础 / 动画混合空间**。

ALS-03 的目标是：

```text
BP_Character 的移动逻辑
-> AnimBP 读取 Speed / Stride / WalkRun / Gait 等变量
-> Blend Space 平滑混合 Walk / Run / Sprint 动画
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
6. 已经实现 `IA_WalkToggle`，按一次 Ctrl 在 `Walking` 和 `Running` 之间切换。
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

用户已经完成移动速度数据化初版：

1. 已创建基础 Struct：`ST_MovementSettings`

   字段包含：

   - `WalkSpeed`
   - `RunSpeed`
   - `SprintSpeed`
   - `MovementCurve`
   - `RotationRateCurve`

   注意：如果项目里字段实际命名成了 `RotationRotateCurve`，建议尽早改成 `RotationRateCurve`。

2. 已创建外层 Struct：`ST_MovementSettingState` 或类似名称。

   字段包含：

   - `VelocityDirection`
   - `Aiming`

   这两个字段的类型都是 `ST_MovementSettings`。

3. 已创建 DataTable：`DT_MovementModelTable`。

4. DataTable 中已创建一行：

   - `Normal`

5. `BP_Character` 中已创建变量：

   - `MovementModelName`
   - 类型：`Name`
   - 默认值：`Normal`

6. `ApplyGait` 已经接入 DataTable，并且测试生效。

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

7. 用户已经测试确认：

   - Walking 生效
   - Running 生效
   - Sprinting 生效

所以当前可以判定：

```text
ALS-02A：速度数据化，已完成。
```

### ALS-02B 暂时后移

`MovementCurve` 和 `RotationRateCurve` 还没有正式接。

当前讨论后决定：

- `MovementCurve` 用来调移动手感，例如加速度、减速度、地面摩擦。
- `RotationRateCurve` 用来调角色身体转向速度。
- 但这些参数最好等动画能播放后再调，否则会变成盲调。

所以目前先进入 ALS-03，等动画层跑通后，再提醒用户回头完成 `MovementCurve`。

必须记住：**后面一定要提醒用户补完 MovementCurve。**

## 当前 ALS-03 进度

用户正在做 `ABP_Locomotion`。

当前目标是按教程截图里的方式做更接近 ALS 的 Walk/Run 混合空间，而不是简单用 `Speed` 直接驱动。

教程截图里的 Blend Space 思路是：

```text
水平轴：Stride
范围：0.0 ~ 1.0

垂直轴：Walk / Run
范围：0.0 ~ 1.0
```

理解方式：

- `Stride` 是步幅比例，表示当前动画应该迈多大步。
- `WalkRun` 或 `WalkRunBlend` 是走跑混合权重。
- `Stride` 本身不是插值函数，而是喂给 Blend Space 的输入值。
- Blend Space 根据 `Stride` 和 `WalkRun` 自动在动画样本之间插值。
- AnimBP 里还可以用 `FInterp To` 平滑 `Stride` / `WalkRun` 的变化，避免参数跳变。

当前用户已经在 `ABP_Locomotion` 中创建变量：

- `Speed`，Float
- `Stride`，Float
- `WalkRun`，Float
- `CharacterRef`，`BP_Character` Object Reference

注意：之前一度建议过 `WalkRun` 不要用 Bool，应该用 Float。用户现在截图里已经是 Float。

当前用户已经完成或正在完成的蓝图结构：

1. `Event Blueprint Initialize Animation`

   ```text
   Try Get Pawn Owner
   -> Cast To BP_Character
   -> Set CharacterRef
   ```

2. `Event Blueprint Update Animation`

   当前逻辑大致是：

   ```text
   Event Blueprint Update Animation
   -> Is Valid CharacterRef
   ```

   - `Is Valid` 分支用于更新 `Speed`。
   - `Is Not Valid` 分支重新 `Try Get Pawn Owner -> Cast To BP_Character -> Set CharacterRef`。

3. `Speed` 更新逻辑已经做了初步版本：

   ```text
   CharacterRef
   -> Get Velocity
   -> Vector Length 或 Vector Length XY
   -> Set Speed
   ```

   建议使用 `Vector Length XY`，不要用完整 `Vector Length`。

4. 用户当前已经做到这一步：

   ```text
   Speed / 500.0
   -> Clamp Float 0.0 ~ 1.0
   -> FInterp To
   -> Set Stride
   ```

   这里 `500.0` 是临时用的 RunSpeed 近似值，先用于跑通动画链路。后面可以改为从 DataTable 或角色变量中读取当前 RunSpeed。

## 当前卡在哪

当前不再卡在 ALS-02，也不是卡在是否做锁定。

当前卡点是：

```text
在 ABP_Locomotion 中继续完成 Stride / WalkRun 的计算，
并把它们接入 BS_WalkRun_F 或类似 WalkRun Blend Space。
```

具体来说，用户已经到了：

```text
Speed / 500.0
-> Clamp Float 0.0 ~ 1.0
-> FInterp To
-> Set Stride
```

下一步应该继续做：

1. 用 `CurrentGait` 计算 `WalkRun`。
2. 在 AnimGraph 里放入 `BS_WalkRun_F`。
3. 把 `Stride` 接到 Blend Space 的横轴。
4. 把 `WalkRun` 接到 Blend Space 的纵轴。
5. 先让普通前向 Walk/Run 动画跑起来。

## 下一步计划

### 下一步 1：整理 Speed 和 Stride 更新

在 `Event Blueprint Update Animation` 中，建议结构保持清楚：

```text
Event Blueprint Update Animation
-> Is Valid CharacterRef

Is Valid:
  CharacterRef -> Get Velocity -> Vector Length XY -> Set Speed
  Speed / 500.0 -> Clamp 0~1 -> FInterp To -> Set Stride

Is Not Valid:
  Try Get Pawn Owner -> Cast To BP_Character -> Set CharacterRef
```

`FInterp To` 推荐参数：

```text
Current = Stride
Target = Clamp 后的值
Delta Time = Event Blueprint Update Animation 的 Delta Time X
Interp Speed = 8.0 ~ 10.0
```

### 下一步 2：计算 WalkRun

在 `Set Stride` 后面继续：

```text
CharacterRef -> Get CurrentGait
-> Switch on E_Gait
```

第一版映射：

```text
Walking   -> TargetWalkRun = 0.0
Running   -> TargetWalkRun = 1.0
Sprinting -> TargetWalkRun = 1.0
```

然后用 `FInterp To` 平滑：

```text
Current = WalkRun
Target = TargetWalkRun
Delta Time = Delta Time X
Interp Speed = 8.0
Return Value -> Set WalkRun
```

如果蓝图里不想建局部变量，可以三个分支各接一个 `FInterp To`，Walking 的 Target 是 0，Running 和 Sprinting 的 Target 是 1。

### 下一步 3：接 AnimGraph

进入 `AnimGraph`：

```text
放入 BS_WalkRun_F
Stride -> BS_WalkRun_F 的 Stride 输入
WalkRun -> BS_WalkRun_F 的 Walk / Run 输入
BS_WalkRun_F -> Output Pose
```

第一版可以不建状态机，直接输出 Blend Space，先验证动画能被变量驱动。

### 下一步 4：检查 Blend Space 点位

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

### 下一步 5：Sprint 先别急着完整接

当前 `BS_WalkRun_F` 名字和结构主要是 Walk/Run 混合。

Sprint 可以先暂时让：

```text
Sprinting -> WalkRun = 1.0
```

也就是先沿用 Run 风格。后续再单独做 Sprint 动画状态或 Sprint Blend Space。

## 关于教程里动画混合空间的理解

从 `鸣潮复刻.docx` 和用户给的教程截图来看，教程不是简单用 `Speed` 直接驱动 Blend Space，而是更接近 ALS 风格：

```text
实际速度 / 角色状态
-> 计算动画参数，如 Stride、WalkRun
-> Blend Space 根据 0~1 参数插值
```

`Stride` 可以理解为：

```text
当前动画应该迈多大步
```

`WalkRun` 可以理解为：

```text
当前动画应该更像 Walk 还是更像 Run
```

AnimBP 中的 `FInterp To` 负责让参数平滑变化，Blend Space 负责让动画样本平滑混合。

## 踩过的坑，绝对不要再踩

1. 不要继续把 `MovementCurve` 当作当前必须完成的内容。

   现在先做 ALS-03 动画混合空间。`MovementCurve` 等动画能看见后再调，会更有效。

2. 不要忘记后面回头补 `MovementCurve`。

   ALS-02B 只是暂时后移，不是取消。

3. 不要现在做锁定状态。

   当前还没有敌人、CombatTarget、锁定系统。锁定方向移动、前后左右权重混合、六向状态机都先不要做。

4. 不要把 `WalkRun` 做成 Bool。

   教程截图里的纵轴是 `0.0 ~ 1.0`，所以 `WalkRun` 应该是 Float。

5. 不要用完整 `Vector Length` 作为移动动画 Speed。

   应该用 `Vector Length XY`，避免 Z 轴跳跃/下落速度影响地面移动动画。

6. 不要急着从 DataTable 读取 RunSpeed 来算 Stride。

   第一版可以先用 `Speed / 500.0` 跑通。后续再把 500 替换成 DataTable 里的 RunSpeed。

7. 不要把 Sprint 硬塞进 `BS_WalkRun_F`。

   现在这个混合空间先处理 Walk/Run。Sprint 后续可以单独做，或者先临时当作 Run。

8. 不要把动画蓝图写成自己决定 Gait。

   `Gait` 应该来自 `BP_Character` 的移动逻辑，AnimBP 只读取并表现。

9. 不要让 `ApplyGait` 混入动画逻辑。

   `ApplyGait` 只负责移动参数和 `CharacterMovement`，动画变量在 AnimBP 里算。

10. 不要把教程里的完整锁定移动系统一次性照搬。

    当前只做普通移动 Blend Space，锁定移动后续再做。

## 给新会话的最短结论

当前项目已经完成 **ALS-01 基础速度/步态逻辑**，也完成 **ALS-02A 速度数据化**。`MovementCurve` / `RotationRateCurve` 暂时后移。

现在正在做 **ALS-03 动画蓝图基础**。用户已经在 `ABP_Locomotion` 中创建 `Speed`、`Stride`、`WalkRun`、`CharacterRef`，并已做到：

```text
Speed / 500.0
-> Clamp Float 0.0 ~ 1.0
-> FInterp To
-> Set Stride
```

下一步是根据 `CurrentGait` 计算 `WalkRun`，然后在 `AnimGraph` 中把 `Stride` 和 `WalkRun` 接入 `BS_WalkRun_F`，先跑通普通前向 Walk/Run 动画混合。锁定状态、MovementCurve 调参、RotationRateCurve 都先不要做。