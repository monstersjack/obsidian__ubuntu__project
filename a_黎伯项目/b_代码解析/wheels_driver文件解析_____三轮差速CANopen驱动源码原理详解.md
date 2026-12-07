### 文档范围

本文按当前读取到的四个 Python 文件解释三轮参考项目中的双轮差速驱动实现。讲解对应源码及随包 YAML 配置，重点说明调用顺序、速度换算、CANopen SDO 帧、微雪 USB-CAN-A 的串口封装、状态发布和实车联调时应检查的实现细节。

| 文件 | 在控制链中的位置 | 主要职责 |
|---|---|---|
| `run_motor.py` | ROS 2 应用层 | 收 `cmd_vel`、做两轮差速解算、发送左右轮目标、读速度反馈、发布里程计和关节状态 |
| `iwmc_servo_control.py` | 单轮驱动接口 | 用伺服对象封装使能、模式、目标速度、反馈读取和 DEC/RPM 换算 |
| `slcan_comm.py` | CANopen 事务层 | 生成 CANopen SDO 读写请求，按节点号选择 CAN ID，并解析适配器回传帧 |
| `waveshare_can.py` | 适配器串口层 | 以 USB 串口配置微雪适配器、把 CAN 帧包成 USB-CAN-A 二进制格式并解析收到的 CAN 帧 |

#### 文件名拆解速记

`.py` 表示 Python 源文件。文件名把模块用途或技术接口写在一起，按下面的表格记忆即可。

| 文件名 | 名称拆解 | 可以理解为 |
|---|---|---|
| `run_motor.py` | `run`（运行、控制）+ `motor`（电机） | 整车电机控制入口。接收 ROS 速度指令，计算左右轮速度并发布状态 |
| `iwmc_servo_control.py` | `iwmc`（电机或驱动产品系列名）+ `servo control`（伺服控制） | iWMC 伺服轮控制接口。此处的 `servo` 指驱动车轮的伺服电机 |
| `slcan_comm.py` | `slcan`（Serial Line CAN，串行线 CAN）+ `comm`（通信） | CANopen SDO 请求、应答和数据解析。该模块把适配器帧交给微雪串口驱动发送 |
| `waveshare_can.py` | `Waveshare`（微雪）+ `CAN` | 微雪 USB-CAN 适配器串口驱动，负责配置 CAN 波特率及 CAN 帧收发 |

Linux 内核 SLCAN 驱动的模块说明将其称为 “serial line CAN interface”。本项目中 `SLCANComm` 把 CANopen SDO 交给 `WaveshareCANAdapter`，由后者按微雪 USB-CAN-A 的二进制串口格式传输。

按文件调用关系记忆如下。

```text
run_motor.py
    → iwmc_servo_control.py
        → slcan_comm.py
            → waveshare_can.py
                → USB-CAN 适配器
```

这里的 `servo` 是轮毂伺服电机接口。阿克曼前轮转向舵机由另一套转向程序控制。

源码位置在 `E:\\aaa_program\\xline\\X-LINE-Source_code\\ros_pack\\wheels_driver\\wheels_driver\\`。

### 一、整条控制链

```mermaid
flowchart LR
    A[ROS 2 /cmd_vel] --> B[run_motor.py]
    B --> C[限幅并计算左右轮线速度]
    C --> D[按轮半径换算轮侧 RPM]
    D --> E[应用左右电机方向符号]
    E --> F[iwmc_servo_control.py]
    F --> G[轮侧 RPM 转 DEC]
    G --> H[slcan_comm.py 组装 SDO]
    H --> I[CAN ID 0x600 + 节点号]
    I --> J[waveshare_can.py USB 串口封装]
    J --> K[微雪 USB-CAN-A]
    K --> L[CANopen 伺服驱动器]
    L --> M[实际速度对象 0x606C]
    M --> J
    J --> H
    H --> F
    F --> B
    B --> N[/odom 和 /joint_states]
```

一次速度控制大致经过以下步骤。

| 顺序 | 发生的事 |
|---:|---|
| 1 | 上游向 ROS 2 主题 `cmd_vel` 发布 `geometry_msgs/Twist` |
| 2 | `cmd_vel_callback()` 保存 `linear.x` 与 `angular.z`，并更新最后收到命令的时间 |
| 3 | `control_loop()` 检查命令超时，分别限制线速度和角速度 |
| 4 | 逆差速公式算出左右轮的地面线速度 |
| 5 | 用轮半径将 m/s 换算为轮侧 RPM，左轮目标额外乘以 −1 |
| 6 | 驱动接口再用减速比、编码器分辨率把轮侧 RPM 换算成驱动器 `0x60FF` 使用的 DEC |
| 7 | SDO 层通过 CANopen 请求 ID 发送目标速度，并等待相应的 SDO 应答 |
| 8 | 同一个控制周期读取 `0x606C` 实际速度，换算回轮侧 m/s |
| 9 | 状态发布定时器用反馈速度更新里程计，并发布 `odom`、`joint_states`，配置启用时发布 TF |

### 二、`run_motor.py` 整车节点

#### ROS 入口和初始化

节点类名是 `DifferentialWheelsDriver`。节点名称为 `differential_wheels_driver`，订阅 `cmd_vel`，发布 `odom` 与 `joint_states`。

| 初始化动作 | 源码行为 |
|---|---|
| 读取配置 | 配置源为已安装包 share 目录下的 `config/differential_wheels_params.yaml` |
| 创建左轮对象 | 站号 1，使用配置中的串口路径、编码器分辨率、减速比和调试标志 |
| 创建右轮对象 | 站号 2，串口路径与左轮相同 |
| 控制定时器 | 间隔为 `1 / control_frequency`。示例 YAML 配置 50 Hz |
| 状态定时器 | 固定每 0.05 秒运行一次，约 20 Hz |
| 连接顺序 | 先分别连接两个对象，再分别使能，最后分别写入速度模式 3 |

构造函数调用 `initialize_motors()` 后没有消费其布尔返回值。初始化失败时节点仍会完成构造并进入 ROS spin，启动日志与两台伺服的初始化结果需要分别核对。

#### `cmd_vel` 到轮速

回调只取 `msg.linear.x` 与 `msg.angular.z`。其他 Twist 分量不会参与运算。设车体线速度为 \(v\)，角速度为 \(\omega\)，左右轮中心距为 \(L\)，则

| 量 | 公式 | 单位 |
|---|---|---|
| 左轮地面线速度 | \(v_L = v - \frac{L}{2}\omega\) | m/s |
| 右轮地面线速度 | \(v_R = v + \frac{L}{2}\omega\) | m/s |
| 轮侧转速 | \(RPM = \frac{v_{wheel}}{r}\frac{60}{2\pi}\) | RPM |

示例 YAML 使用轮半径 0.075 m、轮间距 0.31 m。若 `linear.x=0.5 m/s`、`angular.z=0.4 rad/s`，逆解为左轮 0.438 m/s、右轮 0.562 m/s，再各自换算成 RPM。

`clamp()` 单独限制车体线速度和角速度。它没有在差速逆解之后再次限制左右轮速度，所以线速度与角速度同时较大时，某一侧轮速可能超出仅从单项上限推断出的范围。

#### 方向符号和反馈

`control_loop()` 写目标时传入左侧 `-left_motor_rpm`，右侧传入正号。读取反馈时，对左侧再次取负号。这样软件试图把左右电机编码器符号映射到统一的车轮前进方向。轮子实际正方向仍取决于接线、驱动器方向设置和机械安装，需要在架空状态逐轮确认。

执行器接口的轮侧 RPM 换算为 DEC 的关系为

```text
电机侧 RPM = 轮侧 RPM × gear_ratio
DEC = 电机侧 RPM × 512 × encoder_resolution ÷ 1875
```

示例配置中的减速比为 6.0，编码器分辨率为 65536。因此轮侧 +10 RPM 得到 DEC +1073742。由于左侧应用了方向反号，给左轮前进目标时最终发出的 DEC 为 −1073742。

#### 超时与状态发布

节点记录最后一条 `cmd_vel` 的时间。命令年龄超过 `cmd_vel_timeout` 后，把车体线速度和角速度置零。示例值为 0.5 秒，设置为非正数时关闭这段超时判断。超时后控制定时器仍周期性给两个驱动器写零速目标，代码没有因此调用伺服禁用或快停。

`publish_state()` 使用刚读出的轮速计算车体线速度和角速度，再积分更新 `x,y,theta`。转弯时按圆弧解析积分更新位姿。轮子关节位置由轮角速度按时间积分得到，消息中的关节位置并非来自电机位置寄存器。

| ROS 输出 | 数据来源 |
|---|---|
| `odom` | 两轮实际速度反解出的车体线速度、角速度，以及节点积分的平面位姿 |
| `joint_states` | 轮速除以半径得到角速度，轮角位置由该角速度持续积分 |
| `odom → base_link` TF | 仅当 YAML 的 `publish_tf` 为 true 时广播，时间戳沿用 odometry 消息 |

#### 关闭与运行异常

正常关闭时，源码依次给左右轮写零速、等待 0.1 秒、禁用两台伺服、断开通信。控制循环异常时尝试向两个轮子写零。

这两处清理逻辑都把多步动作包在一个 `try` 中。若前一个轮子的动作抛出异常，后一个轮子的动作和后续断开步骤可能被跳过。遇到通信异常应观察两台驱动器的实际状态，并使用硬件急停保证机械安全。

### 三、`iwmc_servo_control.py` 单轮伺服接口

#### CANopen 对象字典

该类把 CANopen 对象索引集中列在 `CANOpenObjects` 中。索引是对象字典地址，SDO 报文中索引低字节先发。

| 对象 | 索引 | 源码用途 | 数据解释 |
|---|---:|---|---|
| 控制字 | `0x6040` | 伺服状态机转换、故障复位、禁用、快停 | 无符号 16 位，低字节先发 |
| 状态字 | `0x6041` | 读取伺服状态 | 无符号 16 位，低字节先发 |
| 运行模式 | `0x6060` | 1 字节设置位置、速度或转矩模式 | 有符号 8 位 |
| 目标速度 | `0x60FF` | 写 DEC 目标速度 | 有符号 32 位 |
| 实际速度 | `0x606C` | 读 DEC 实际速度 | 有符号 32 位 |
| 目标位置、实际位置 | `0x607A`、`0x6064` | 位置模式相关接口 | 有符号 32 位 |
| 目标转矩、实际转矩 | `0x6071`、`0x6077` | 转矩模式相关接口 | 代码目标写有符号 16 位，反馈按有符号 16 位读 |

`run_motor.py` 的循环实际使用速度目标和实际速度对象。位置、转矩函数存在于通用接口中，不由这个两轮节点调用。

#### 使能顺序

`enable_servo()` 先读取状态字。若状态位中检测到故障位，则写控制字 `0x0080` 试图复位。之后依次写入

| 步骤 | 控制字对象 0x6040 | 十六进制值 | 源码等待 |
|---:|---|---:|---:|
| 故障复位，检测到故障时 | 故障复位 | `0x0080` | 0.1 秒 |
| 1 | Shutdown | `0x0006` | 0.1 秒 |
| 2 | Switch On | `0x0007` | 0.1 秒 |
| 3 | Enable Operation | `0x000F` | 进入状态检查 |

随后最多进行五轮检查，每轮先等待 0.2 秒再读状态字。状态掩码等于 `0x27` 时报告使能成功。若状态为 `0x23`，源码会再发一次 `0x000F`。它在每步转换之后使用固定延时，在最终阶段读取状态确认结果。

#### 速度和单位换算

`set_target_velocity_rpm()` 调用 `rpm_to_dec()`，再把 32 位有符号整数小端序写入 `0x60FF`。启用可选验证时还会读回目标速度并尝试读模式显示。ROS 控制循环传入 `verify=False`，所以每个目标速度写后不会额外读回目标对象，SDO 层仍会等待写应答。

| API | 输入或输出 | 行为 |
|---|---|---|
| `set_target_velocity_raw(value)` | DEC | 直接写 0x60FF |
| `set_target_velocity_rpm(rpm, verify)` | 轮侧 RPM | 换算 DEC 后写 0x60FF，可选择再读回 |
| `read_actual_velocity()` | DEC | 从 0x606C 读 4 字节小端有符号整数 |
| `dec_to_rpm(dec)` | DEC | 按分辨率和减速比反算轮侧 RPM |
| `move_velocity(rpm)` | 轮侧 RPM | 设置速度模式，再写该目标。整车节点采用分开的初始化和循环接口 |
| `quick_stop()` | 无 | 写 `0x0002` 到 0x6040 |

单轮文件的 `connect()` 将 CAN 总线速率设置为 500 kbps，然后调用 `open_can()`。后者当前仅返回成功，未单独发送打开帧。适配器使能发生在 20 字节 CAN 参数配置命令中的使能字节。

### 四、`slcan_comm.py` CANopen SDO 层

#### 节点号与 CAN ID

CANopen 预定义连接集让 SDO 请求和应答 ID 按节点号计算。

| 通信方向 | 计算方式 | 节点 1 示例 | 节点 2 示例 |
|---|---:|---:|---:|
| 主站发给伺服的 SDO 请求 | `0x600 + node_id` | `0x601` | `0x602` |
| 伺服返回主站的 SDO 应答 | `0x580 + node_id` | `0x581` | `0x582` |
| PDO ID 属性 | 构造函数计算 0x180/0x200 加节点号 | 0x181/0x201 | 0x182/0x202 |

PDO ID 被保存为属性，本文件没有用于周期运动控制。速度命令、状态与反馈均通过请求一次、等待一次应答的 SDO 事务完成。

#### SDO 读取

读取请求的数据区固定为八字节。命令字为 `0x40`，随后是索引低字节、索引高字节、子索引和四个填充字节。读成功后，代码接受 `0x43`、`0x47`、`0x4B`、`0x4F` 四种 expedited upload 应答命令字，并返回应答字节 4 到末尾的值。

以节点 1 读取 16 位状态字 `0x6041` 为例

| 层次 | 帧或字节 |
|---|---|
| CAN ID | `0x601` |
| CANopen SDO 数据 | `40 41 60 00 00 00 00 00` |
| Waveshare 串口数据帧 | `AA C8 01 06 40 41 60 00 00 00 00 00 55` |
| 应答 CAN ID | `0x581` |
| 16 位 expedited 应答示例 | `4B 41 60 00 27 00 00 00` |
| 返回给单轮类的有效值 | `27 00`，按小端读取为 `0x0027` |

#### SDO 写入

写入时源码按数据长度选择下载命令字。写 1 字节为 `0x2F`，写 2 字节为 `0x2B`，写 4 字节为 `0x23`。索引仍按低字节、高字节顺序，数据按对象类型使用的小端序传输。成功应答命令字为 `0x60`。

节点 1 设置速度模式为 3 的例子

| 层次 | 帧或字节 |
|---|---|
| CAN ID | `0x601` |
| SDO 数据 | `2F 60 60 00 03 00 00 00` |
| Waveshare 串口数据帧 | `AA C8 01 06 2F 60 60 00 03 00 00 00 55` |
| 成功应答 ID 与数据示例 | `0x581`，`60 60 60 00 00 00 00 00` |

#### 读写错误如何处理

每次请求之后代码只接收一帧，并检查 CAN ID、最短数据长度和 SDO 命令字。超时、错误 ID、数据过短或 SDO abort 时返回 `None` 或 `False`。SDO abort 的诊断目前打印响应数据片段，没有将厂家 abort code 解码为人类可读原因。读应答未再比对其中回显的索引和子索引，写成功应答也只判断 `0x60` 命令字。

### 五、`waveshare_can.py` USB-CAN-A 串口层

#### 两种速率

这里有两个各自独立的链路速率。

| 链路 | 当前生产路径取值 | 配置位置 |
|---|---:|---|
| 香橙派到 USB-CAN-A 的 USB 虚拟串口 UART | 默认 2,000,000 bit/s、8 数据位、无校验、2 停止位 | `iWMCServoControl` 构造时未传 baudrate，所以使用类默认值 |
| USB-CAN-A 到伺服的 CAN 总线 | 500,000 bit/s | `iWMCServoControl.connect()` 调用 `setup_can_bitrate("500K")` |
| `slcan_comm.py` 单文件测试入口 | 明确传入 115,200 bit/s | `slcan_comm.py` 底部的 `main()` 与整车节点创建对象时使用的串口波特率不同 |

YAML 的 `can_baudrate: 500000` 被 `run_motor.py` 读入属性，但创建单轮对象时没有传给它。当前生产连接方法直接设置 `500K`。修改 YAML 该项本身不会改变当前 CAN 波特率。

#### CAN 速率配置命令

`send_settings_command()` 生成固定 20 字节 USB 配置帧。500 kbps 对应枚举值 `0x03`，标准帧为 `0x01`，普通模式为 `0x00`，使能字节为 `0x01`。校验和是字节 2 至 18 之和模 256。

| 字段 | 500 kbps 示例 | 说明 |
|---|---:|---|
| 包头 | `AA 55` | USB-CAN-A 配置帧头 |
| 命令 | `12` | CAN 参数配置 |
| CAN 波特率代码 | `03` | 500 kbps |
| 帧格式 | `01` | 标准帧 |
| 滤波器和掩码 | 八个零字节 | 当前未使用 |
| CAN 模式 | `00` | Normal |
| 使能 | `01` | 使能适配器 |
| 保留字段 | 四个零字节 | 固定填充 |
| 校验和 | `17` | 前述命令字段求和取低 8 位 |
| 完整串口帧 | `AA 55 12 03 01 00 00 00 00 00 00 00 00 00 01 00 00 00 00 17` | 源码未读取并解析该配置命令的适配器确认帧 |

`send_settings_command()` 写入串口后等待 0.1 秒并返回成功。返回值表示本地串口写成功，源码未验证适配器回传的配置状态。

#### CAN 帧的串口包裹

标准 8 字节 CAN 数据帧在 USB 串口上的包格式是 `AA C8 ID低 ID高 数据0…数据7 55`。信息字节 `C8` 中 `C` 表示当前解析器认可的数据帧类型，低四位 `8` 是 DLC。CAN ID 低字节先发。适配器解析函数检查包头、信息字节和结束字节，再返回 CAN ID 和数据。

例如节点 1 的 `0x60FF` 速度写入帧在 CAN 总线上为

```text
CAN ID 0x601
CAN 数据 23 FF 60 00 4E 62 10 00
USB 串口 AA C8 01 06 23 FF 60 00 4E 62 10 00 55
```

该例使用 YAML 的减速比 6.0、编码器分辨率 65536，目标为轮侧 +10 RPM。若由 `run_motor.py` 左轮路径发出同样幅值的车轮目标，左轮符号处理会令 DEC 为负，CAN 数据的末四字节会变为 `B2 9D EF FF`。

### 六、完整启动、控制、反馈时序

```mermaid
sequenceDiagram
    participant ROS as ROS上游
    participant Node as run_motor.py
    participant Servo as iWMC伺服接口
    participant SDO as slcan_comm.py
    participant USB as Waveshare适配器
    participant Motor as 节点1或2伺服
    ROS->>Node: 发布 cmd_vel
    Node->>Node: 限幅并做差速逆解，转换轮侧RPM
    Node->>Servo: 写目标RPM（左轮附加反号）
    Servo->>SDO: RPM换算DEC并写对象0x60FF
    SDO->>USB: CAN ID 0x600+节点号和SDO数据
    USB->>Motor: USB串口封装并转换为500kbps CAN
    Motor-->>USB: 返回SDO写成功应答
    USB-->>SDO: 解析并返回CAN ID及8字节数据
    SDO-->>Servo: 校验应答命令字
    Servo-->>Node: 写入结果
    Node->>Servo: 读取对象0x606C实际速度
    Servo->>SDO: 发送上传请求
    SDO->>USB: 发送SDO读帧
    USB->>Motor: 转换为CAN帧
    Motor-->>Node: 实际速度SDO响应
    Node->>ROS: 定时发布odom与joint_states
```

同一控制循环中左右轮各写一次速度、各读一次实际速度。四个请求共用串行适配器的物理通道，属于顺序请求与应答。状态发布由另一个 ROS 定时器完成。

### 七、配置项如何影响当前运行

| YAML 项 | 示例值 | 当前源码中的实际作用 |
|---|---:|---|
| `wheel_radius` | 0.075 m | m/s 和轮侧 RPM 相互换算 |
| `wheel_base` | 0.31 m | 差速逆解和正解 |
| `encoder_resolution` | 65536 | RPM 与 DEC 换算 |
| `gear_ratio` | 6.0 | 轮侧与电机侧 RPM 换算 |
| `serial_port` | `/dev/serial/custom/servo` | 两个单轮对象都使用该路径 |
| `can_baudrate` | 500000 | 被读取到节点属性，生产连接时固定调用 500K |
| `control_frequency` | 50 Hz | 目标发送和反馈读取定时器周期 |
| `cmd_vel_timeout` | 0.5 s | 超时后目标线速度和角速度置零 |
| `max_linear_velocity` | 2.0 m/s | 限制车体线速度 |
| `max_angular_velocity` | 3.14 rad/s | 限制车体角速度 |
| `publish_tf` | true | 是否发布 odom 到 base_link 的 TF |
| `simulation_mode` | false | 节点加载此字段，但当前初始化没有传入单轮对象，也没有调用 `set_simulation_mode()` |
| `debug_mode` | false | 传入单轮对象，控制部分调试日志 |
| `log_level` | INFO | 被读取并存为节点属性 |

### 八、源码中对调试和移植有影响的行为

| 观察到的实现 | 为什么需要留意 |
|---|---|
| 左右伺服对象都用同一个串口路径，各自创建自己的 `WaveshareCANAdapter` 和串口连接 | 同一 USB-CAN 设备可能被两个串口句柄同时打开。串口并发读写和两实例各自解析响应会造成资源竞争风险。单一适配器实例再按节点号发 SDO 更容易保证事务顺序 |
| ROS 配置的 `can_baudrate` 没有传入驱动对象，CAN 速率在 `connect()` 中固定为 500K | 调整 YAML 字段不会改变设备实际 CAN 速率，需要让连接代码读取同一配置值 |
| `simulation_mode` | 节点读取并保存该配置，左右伺服对象仍保持各自默认的非仿真状态 |
| `read_operation_mode_display()` 查找 `CANOpenObjects.OPERATION_MODE_DISPLAY`，枚举中没有该成员 | 捕获 `AttributeError` 后返回 `None`，因此目标速度验证路径不会真正读取 0x6061 模式显示 |
| SDO 接收后只处理一帧 | 总线上其他节点帧先到时本次事务会报告 ID 不匹配，没有持续读取到超时并筛选目标节点响应 |
| 控制频率配置为 50 Hz，每周期串行执行四次 SDO 事务 | SDO 单次接收超时为 2 秒，四次都等待超时的情况下，一个控制周期内通信等待可累计至约 8 秒。实机需记录周期分布与响应超时 |
| 目标速度写入结果 | `control_loop()` 调用目标速度函数后没有检查其布尔返回值，之后继续读取两轮实际速度 |
| 实际速度读取失败时，轮速状态设为 0 | 里程计会把通信失败表现为静止，日志或诊断需要同时反映反馈无效，避免将零值误认为真实零速 |
| 异常时置零调用使用一个共同的 `try` | 第一台写零异常会中止同一代码块，第二台可能没有收到停止请求 |
| 退出清理也使用一个共同的 `try` | 某一步失败可能跳过后续伺服禁用和串口断开，需将左右轮清理独立处理并逐项记录结果 |
| 使能状态转换中的控制字有固定延时，最后检查状态字 | 使能结果以状态字掩码为准。调试时同时保留发送失败、最终状态字和伺服报警诊断 |
| 目标速度写入后通常依赖 CANopen SDO 写应答，控制循环设置 `verify=False` | 这关闭的是额外读回 0x60FF 的二次核验。SDO 层仍读取写入确认帧 |
| 适配器速率配置函数的反馈处理 | 函数写配置帧、等待 0.1 秒后返回。运行日志与 CAN 总线应答需结合检查 |
| 驱动器报警读取 | ROS 周期主要读状态字 0x6041 和速度 0x606C。当前整车循环没有调用错误寄存器或 CANopen EMCY 的诊断处理 |

### 九、逐层调试建议

| 次序 | 观测点 | 成功表现 |
|---:|---|---|
| 1 | ROS 节点启动日志和 YAML 路径 | 配置文件被实际安装到 ament share 目录，必需键都读取成功 |
| 2 | USB 串口设备与参数 | 串口路径对应 USB-CAN-A，串口波特率与适配器接口设置一致 |
| 3 | 适配器 CAN 配置帧 | 500K 代码、标准帧、普通模式及校验和字段符合配置格式 |
| 4 | CANopen 状态字读取 | 节点 1 请求用 0x601，节点 2 请求用 0x602，对应分别收到 0x581、0x582 |
| 5 | 伺服使能 | 控制字按 06、07、0F 转换，随后状态掩码为 0x27 |
| 6 | 单轮低速目标 | 查看 0x60FF 的 DEC 值、CAN 节点 ID、正负方向和写应答 |
| 7 | 实际速度反馈 | 读取 0x606C，并用相同分辨率与减速比还原到轮侧 RPM |
| 8 | 里程计和关节状态 | 与编码器反馈同一方向，检查时间戳、单位、轮半径和轮距配置 |
| 9 | 超时和退出 | 停止发布 cmd_vel，确认目标被置零，再检查控制循环、伺服状态和硬件急停响应 |

### 十、主要函数索引

| 函数 | 文件 | 读源码时的重点 |
|---|---|---|
| `update_parameters()` | `run_motor.py` | YAML 参数路径与必需字段 |
| `initialize_motors()` | `run_motor.py` | 左右站连接、使能、速度模式顺序 |
| `cmd_vel_callback()` | `run_motor.py` | 保存线速度、角速度和命令时间 |
| `differential_kinematics_inverse()` | `run_motor.py` | 车体速度转换左右地面轮速 |
| `control_loop()` | `run_motor.py` | 超时置零、方向符号、目标写入和实际速度读取 |
| `publish_state()`、`update_odometry()` | `run_motor.py` | 反馈速度积分和 ROS 状态发布 |
| `enable_servo()` | `iwmc_servo_control.py` | 读取状态、故障复位和 CiA402 控制字转换 |
| `rpm_to_dec()`、`dec_to_rpm()` | `iwmc_servo_control.py` | 轮侧 RPM 和 CANopen 速度单位之间的换算 |
| `sdo_read()`、`sdo_write()` | `slcan_comm.py` | SDO 数据区、字节序、应答与 abort 处理 |
| `send_settings_command()` | `waveshare_can.py` | 适配器 CAN 波特率设置帧 |
| `send_can_frame()`、`receive_can_frame()` | `waveshare_can.py` | CAN 帧与 USB 串口二进制封装 |

### 源码路径

| 文件 | 源码路径 |
|---|---|
| `run_motor.py` | `E:\\aaa_program\\xline\\X-LINE-Source_code\\ros_pack\\wheels_driver\\wheels_driver\\run_motor.py` |
| `iwmc_servo_control.py` | `E:\\aaa_program\\xline\\X-LINE-Source_code\\ros_pack\\wheels_driver\\wheels_driver\\iwmc_servo_control.py` |
| `slcan_comm.py` | `E:\\aaa_program\\xline\\X-LINE-Source_code\\ros_pack\\wheels_driver\\wheels_driver\\slcan_comm.py` |
| `waveshare_can.py` | `E:\\aaa_program\\xline\\X-LINE-Source_code\\ros_pack\\wheels_driver\\wheels_driver\\waveshare_can.py` |

### 十一、迁移到四轮阿克曼底盘时的结构对应

| 双轮参考项目的模块 | 四轮阿克曼底盘中的对应职责 |
|---|---|
| `cmd_vel_callback()` 与命令超时 | 遥控、导航输入接收，持续刷新输入时间，并在遥控失联时触发停机 |
| 两轮差速逆解 | 四轮阿克曼运动学，根据车速与等效转向角算四只轮子的目标速度 |
| 两个 `iWMCServoControl` 对象 | 两台 ZLAC8015D 双路驱动器对象，分别使用前桥站 1 和后桥站 2 |
| `SLCANComm` SDO 服务 | 项目已有的 Modbus RTU RS485 收发层，按 0x2088/0x2089 写左右轮目标 |
| `WaveshareCANAdapter` | USB 转 RS485 串口层，接收前桥、后桥驱动器总线帧 |
| 电机轮速到车体里程计 | 读取四路实际转速，结合四轮运动学生成底盘状态 |
| iWMC 伺服电机接口 | STM32 舵机串口负责前轮转向，在控制周期中发送转向脉宽目标 |

可沿用的程序组织方式是“接收有时效的车体目标 → 运动学解算 → 各执行器目标 → 读取反馈 → 发布状态 → 故障或输入超时后停机”。轮子驱动与转向舵机属于两条独立物理串口，ROS 节点应统一仲裁驾驶命令，并确保串口各自只由一个控制进程占用。
