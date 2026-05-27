# CoreDeck 固件说明

CoreDeck 是一个基于 ESP32-S3 的嵌入式显示项目，用于在 2.1 英寸 480x480 触摸屏上实时显示板载硬件数据。项目使用 PlatformIO + Arduino Framework，UI 使用 LVGL v8，外设包括 ST7701 RGB 屏、CST820 触摸、QMI8658 IMU、PCF85063 RTC、SD_MMC、TCA9554PWR IO 扩展、电池 ADC、WiFi/BLE 扫描。

## 硬件概况

- MCU: ESP32-S3R8
- PSRAM: 8MB
- Flash: 16MB
- Screen: 480 x 480 RGB LCD, ST7701
- Touch: CST820, I2C
- IMU: QMI8658, I2C
- RTC: PCF85063, I2C
- IO 扩展: TCA9554PWR, I2C
- SD 卡: SD_MMC 1-bit 模式

## 项目结构

```text
CoreDeck/
├── platformio.ini          PlatformIO 编译、烧录、依赖配置
├── GEMINI.md               项目开发约束和行为准则
├── README.md               当前说明文档
├── include/README          PlatformIO 默认 include 说明
├── lib/README              PlatformIO 默认 lib 说明
├── test/README             PlatformIO 默认 test 说明
└── src/
    ├── main.cpp            程序入口，负责初始化顺序和主循环
    ├── Display_ST7701.*    LCD/ST7701/RGB panel/背光驱动
    ├── LVGL_Driver.*       LVGL 底层适配，显示 flush 和触摸输入
    ├── LVGL_Example.*      当前主 UI 页面和定时刷新逻辑
    ├── I2C_Driver.*        通用 I2C 读写封装
    ├── TCA9554PWR.*        IO 扩展芯片驱动
    ├── Touch_CST820.*      触摸芯片驱动
    ├── Gyro_QMI8658.*      IMU 加速度/陀螺仪驱动
    ├── RTC_PCF85063.*      RTC 时钟驱动
    ├── SD_Card.*           SD 卡和 Flash 信息读取
    ├── BAT_Driver.*        电池电压采样
    ├── Wireless.*          WiFi/BLE 扫描
    └── lv_conf.h           LVGL 配置文件
```

## 启动流程

程序入口在 `src/main.cpp`。

1. `setup()` 先调用 `Wireless_Test2()`，创建后台 WiFi/BLE 扫描任务。
2. 调用 `Driver_Init()` 初始化基础外设。
3. `Driver_Init()` 内部依次执行：
   - `Flash_test()` 读取 Flash 容量。
   - `BAT_Init()` 设置 ADC 分辨率。
   - `I2C_Init()` 启动全局 I2C 总线。
   - `TCA9554PWR_Init(0x00)` 初始化 IO 扩展为输出模式。
   - `Set_EXIO(EXIO_PIN8, Low)` 默认关闭蜂鸣器/外设控制脚。
   - `PCF85063_Init()` 初始化 RTC。
   - `QMI8658_Init()` 初始化 IMU。
   - 创建 `Driver_Loop` 后台任务，每 100ms 更新 IMU、RTC、电池电压。
4. `LCD_Init()` 初始化 ST7701 屏、触摸和背光。
5. `SD_Init()` 初始化 SD 卡。代码注释中强调：如果后续重新初始化 LCD，需要重新初始化 SD。
6. `Lvgl_Init()` 初始化 LVGL、显示驱动、触摸输入和 LVGL tick。
7. `Lvgl_Example1()` 创建当前 UI。
8. `loop()` 每 5ms 调用 `Lvgl_Loop()`，驱动 LVGL 事件和绘制。

## 编译和烧录

常用命令：

```powershell
pio run
pio run -t upload
pio device monitor
```

如果本机 `pio` 不在 PATH，可使用已安装的 PlatformIO 路径：

```powershell
$env:PLATFORMIO_CORE_DIR='D:\CoreDeck\.pio-core'
C:\Users\Administrator\.platformio\penv\Scripts\pio.exe run
```

当前 `platformio.ini` 关键配置：

- `platform = espressif32`
- `board = esp32-s3-devkitm-1`
- `framework = arduino`
- `upload_speed = 921600`
- `board_build.flash_size = 16MB`
- `board_build.psram = enabled`
- `lib_deps = lvgl/lvgl@8.3.11`
- `-DLV_CONF_INCLUDE_SIMPLE` 让 LVGL 使用 `src/lv_conf.h`

## 文件说明

### `src/main.cpp`

主程序入口，负责安排初始化顺序和后台任务。

关键方法：

- `Driver_Init()`: 初始化 Flash、电池、I2C、IO 扩展、RTC、IMU，并创建 `Driver_Loop`。
- `Driver_Loop(void *parameter)`: 后台循环，每 100ms 更新 `QMI8658_Loop()`、`RTC_Loop()`、`BAT_Get_Volts()`。
- `setup()`: Arduino 启动入口。创建无线扫描任务，初始化硬件、LCD、SD、LVGL 和 UI。
- `loop()`: Arduino 主循环。调用 `Lvgl_Loop()`，再延时 5ms。

开发注意：

- 初始化顺序很重要，I2C 必须早于 RTC、IMU、触摸、TCA9554PWR。
- LCD 和 SD 共用部分引脚/时序资源，当前代码要求 `LCD_Init()` 后再 `SD_Init()`。

### `src/Display_ST7701.h / .cpp`

LCD、ST7701 初始化、RGB panel 配置、背光 PWM 驱动都在这里。

关键配置：

- `ESP_PANEL_LCD_WIDTH / HEIGHT`: 屏幕分辨率，当前 480x480。
- `ESP_PANEL_LCD_RGB_TIMING_FREQ_HZ`: RGB 像素时钟，当前为 12MHz。屏幕漂移、晃动时优先检查这里。
- `ESP_PANEL_LCD_RGB_TIMING_HPW/HBP/HFP/VPW/VBP/VFP`: RGB 时序参数。
- `ESP_PANEL_LCD_PIN_NUM_RGB_*`: RGB 并口相关 GPIO。
- `LCD_Backlight_PIN`: 背光 PWM 引脚。
- `Frequency / Resolution`: 背光 PWM 频率和分辨率。

关键方法：

- `ST7701_Reset()`: 通过 TCA9554PWR 的 `EXIO_PIN1` 复位屏幕。
- `ST7701_Init()`: 通过 SPI 写 ST7701 初始化命令，然后创建 ESP LCD RGB panel。
- `ST7701_WriteCommand(uint8_t cmd)`: 向 ST7701 写命令。
- `ST7701_WriteData(uint8_t data)`: 向 ST7701 写数据。
- `LCD_Init()`: LCD 总初始化入口，内部调用屏幕复位、ST7701 初始化、触摸初始化、背光初始化。
- `LCD_addWindow(...)`: LVGL flush 时调用，把指定区域像素写入 LCD。
- `Backlight_Init()`: 初始化 LEDC PWM。
- `Set_Backlight(uint8_t Light)`: 设置背光亮度，范围 0-100。

开发注意：

- 这块屏使用 RGB panel，ST7701 的 SPI 只负责初始化寄存器，不负责持续刷像素。
- 当前 `pclk_active_neg = true`，用于改善 RGB 时序稳定性。
- 如果烧录后屏幕横向抖动、漂移或晃动，优先尝试降低 `ESP_PANEL_LCD_RGB_TIMING_FREQ_HZ`，例如 12MHz -> 10MHz -> 8MHz。
- `ESP_PANEL_LCD_RGB_BOUNCE_BUF_SIZE` 当前只定义在头文件里，当前 Arduino/ESP-IDF 版本的 `esp_lcd_rgb_panel_config_t` 没有对应字段，因此没有实际启用 bounce buffer。

### `src/LVGL_Driver.h / .cpp`

LVGL 与硬件显示/触摸之间的适配层。

关键配置：

- `LCD_WIDTH / LCD_HEIGHT`: 从 LCD 配置继承分辨率。
- `LVGL_BUF_LEN`: LVGL 绘图缓冲大小，当前为全屏 1/5。
- `EXAMPLE_LVGL_TICK_PERIOD_MS`: LVGL tick 周期，当前 2ms。

关键方法：

- `Lvgl_Init()`: 初始化 LVGL、分配双缓冲、注册 display driver、注册 touch input driver、启动 LVGL tick timer。
- `Lvgl_Display_LCD(...)`: LVGL 显示 flush 回调，调用 `LCD_addWindow()` 把 LVGL 像素写到 LCD。
- `Lvgl_Touchpad_Read(...)`: LVGL 触摸读取回调，从 `touch_data` 转换成 LVGL pointer 状态。
- `example_increase_lvgl_tick(...)`: ESP timer 回调，调用 `lv_tick_inc()`。
- `Lvgl_Loop()`: 调用 `lv_timer_handler()`，需要在主循环中持续运行。

开发注意：

- `disp_drv.full_refresh = 1` 表示每次全屏刷新，简单但更吃带宽。
- 绘图缓冲优先分配在 PSRAM，失败后尝试内部 RAM。
- 如果后续 UI 复杂、刷新频率高，需要关注 PSRAM 带宽和 RGB 屏稳定性。

### `src/LVGL_Example.h / .cpp`

当前实际显示的 UI 页面。虽然文件名叫 Example，但它已经是当前 MVP 的主界面。

当前界面内容：

- SD 卡容量
- Flash 容量
- 电池电压
- IMU 加速度 XYZ
- RTC 时间
- WiFi/BLE 扫描数量
- 背光亮度滑块
- 蜂鸣器/外设开关测试

关键方法：

- `Lvgl_Example1()`: 创建 tabview、样式、字体和 Onboard 页面。
- `Onboard_create(lv_obj_t *parent)`: 创建主面板、标签、文本框、背光滑块和蜂鸣器开关。
- `example1_increase_lvgl_tick(lv_timer_t *t)`: 每 100ms 刷新 UI 显示数据。
- `Backlight_adjustment_event_cb(lv_event_t *e)`: 背光滑块事件，更新 `LCD_Backlight` 并调用 `Set_Backlight()`。
- `LVGL_Backlight_adjustment(uint8_t Backlight)`: 背光调节封装。
- `led_event_cb(...)`: 蜂鸣器/外设测试开关事件，通过 `EXIO_PIN8` 控制输出。
- `Lvgl_Example1_close()`: 清理动画、timer、当前屏幕对象和样式。

主要全局 UI 对象：

- `SD_Size`
- `FlashSize`
- `BAT_Volts`
- `Board_angle`
- `RTC_Time`
- `Wireless_Scan`
- `Backlight_slider`

开发注意：

- 当前数据更新使用 `lv_textarea_set_placeholder_text()`，不是 `lv_textarea_set_text()`；如果后续文本框允许用户输入，要重新考虑这个策略。
- `auto_step_timer = lv_timer_create(..., 100, NULL)` 每 100ms 刷 UI，数据来自其他驱动模块的全局变量。
- `Music_create()`、颜色切换、日历相关代码大多是 LVGL demo 残留，未接入主界面。

### `src/I2C_Driver.h / .cpp`

通用 I2C 总线封装。

关键配置：

- `I2C_SCL_PIN = 7`
- `I2C_SDA_PIN = 15`

关键方法：

- `I2C_Init()`: 调用 `Wire.begin(SDA, SCL)`。
- `I2C_Read(uint8_t Driver_addr, uint8_t Reg_addr, uint8_t *Reg_data, uint32_t Length)`: 从 8 位寄存器地址读取多个字节。
- `I2C_Write(uint8_t Driver_addr, uint8_t Reg_addr, const uint8_t *Reg_data, uint32_t Length)`: 向 8 位寄存器地址写多个字节。

开发注意：

- 当前返回类型是 `bool`，但实现里成功返回 `0`，失败返回 `-1`。在 C++ 中 `-1` 会转换成 `true`，所以调用方常用 `ret != ESP_OK` 判断。这个行为能跑，但命名和类型不够直观，后续重构时建议统一成 `esp_err_t` 或 `bool true=success`。

### `src/TCA9554PWR.h / .cpp`

TCA9554PWR IO 扩展芯片驱动。项目用它控制屏幕复位、触摸复位、ST7701 CS、SD D3、蜂鸣器/外设等扩展 IO。

关键配置：

- `TCA9554_ADDRESS = 0x20`
- `TCA9554_INPUT_REG / OUTPUT_REG / Polarity_REG / CONFIG_REG`
- `EXIO_PIN1` 到 `EXIO_PIN8`
- `Low = 0`, `High = 1`

关键方法：

- `TCA9554PWR_Init(uint8_t PinState)`: 初始化 IO 方向，`0` 表示输出，`1` 表示输入。
- `Mode_EXIO(Pin, State)`: 设置单个扩展 IO 的方向。
- `Mode_EXIOS(PinState)`: 一次设置全部扩展 IO 方向。
- `Read_EXIO(Pin)`: 读取单个扩展 IO 输入状态。
- `Read_EXIOS(REG)`: 读取指定寄存器状态。
- `Set_EXIO(Pin, State)`: 设置单个扩展 IO 输出。
- `Set_EXIOS(PinState)`: 一次设置全部扩展 IO 输出。
- `Set_Toggle(Pin)`: 翻转单个扩展 IO。

开发注意：

- `Set_EXIO()` 会先读取当前输出寄存器，再只修改目标 bit，适合不影响其他外设。
- 屏幕、触摸、SD、蜂鸣器等多个模块都依赖它，因此必须在这些模块之前初始化。

### `src/Touch_CST820.h / .cpp`

CST820 触摸芯片驱动。

关键配置：

- `CST820_ADDR = 0x15`
- `CST820_INT_PIN = 16`
- `CST820_LCD_TOUCH_MAX_POINTS = 1`
- `GESTURE`: 手势枚举，包括滑动、单击、双击、长按。

关键数据：

- `struct CST820_Touch touch_data`: 保存触摸点数量、手势、x/y 坐标。
- `Touch_interrupts`: 触摸中断标记。

关键方法：

- `Touch_Init()`: 配置触摸 INT 引脚，复位触摸芯片，关闭自动休眠，读取配置。
- `CST820_Touch_Reset()`: 通过 `EXIO_PIN2` 复位触摸芯片。
- `CST820_AutoSleep(bool Sleep_State)`: 控制触摸自动休眠。
- `CST820_Read_cfg()`: 读取版本、ChipID、ProjID、FwVersion。
- `Touch_Read_Data()`: 从 CST820 读取手势、触点数量和坐标。
- `Touch_GestureName()`: 把手势枚举转成字符串。
- `Touch_CST820_ISR()`: 中断服务函数，仅置位 `Touch_interrupts`。

开发注意：

- 当前 `attachInterrupt()` 被注释掉，LVGL 触摸读取是轮询式。
- `Lvgl_Touchpad_Read()` 每次读完会把 `touch_data` 清零。

### `src/Gyro_QMI8658.h / .cpp`

QMI8658 IMU 驱动，负责加速度和陀螺仪配置与读取。

关键配置：

- `QMI8658_L_SLAVE_ADDRESS = 0x6B`
- `QMI8658_H_SLAVE_ADDRESS = 0x6A`
- `acc_scale = ACC_RANGE_4G`
- `gyro_scale = GYR_RANGE_64DPS`
- `acc_odr = acc_odr_norm_8000`
- `gyro_odr = gyro_odr_norm_8000`

关键数据：

- `IMUdata Accel`: 当前加速度，单位按量程换算为 G。
- `IMUdata Gyro`: 当前陀螺仪数据，单位按量程换算为 DPS。

关键方法：

- `QMI8658_Init()`: 设置 I2C 地址、读取芯片 ID、启动传感器、配置量程/ODR/低通滤波，并计算换算比例。
- `QMI8658_Loop()`: 当前只调用 `getAccelerometer()`，也就是后台任务只更新加速度。
- `QMI8658_transmit(addr, data)`: 写单个寄存器。
- `QMI8658_receive(addr)`: 读单个寄存器。
- `QMI8658_CTRL9_Write(command)`: 写 CTRL9 命令并等待完成。
- `setAccODR() / setGyroODR()`: 设置输出数据率。
- `setAccScale() / setGyroScale()`: 设置量程。
- `setAccLPF() / setGyroLPF()`: 设置低通滤波。
- `setState(sensor_state_t state)`: 切换 running、power_down、locking 等状态。
- `getAccelerometer()`: 读取 AX/AY/AZ 原始值并按 `accelScales` 换算。
- `getGyroscope()`: 读取 GX/GY/GZ 原始值并按 `gyroScales` 换算。

开发注意：

- 头文件里声明了 `QMI8658_sensor_update()`、`QMI8658_update_if_needed()`、`getRawReadings()`、`getAccX()` 等方法，但当前 `.cpp` 没有实现。后续使用前需要补齐或删除声明。
- 当前 UI 显示的是 `Accel`，不是 `Gyro`。

### `src/RTC_PCF85063.h / .cpp`

PCF85063 RTC 驱动，负责日期时间读写和闹钟。

关键配置：

- `PCF85063_ADDRESS = 0x51`
- `YEAR_OFFSET = 1970`
- `datetime_t`: 年、月、日、星期、时、分、秒。

关键数据：

- `datetime_t datetime`: 当前全局时间，由 `RTC_Loop()` 刷新。

关键方法：

- `PCF85063_Init()`: 设置 RTC 控制寄存器，让 RTC 运行在 24 小时格式。
- `RTC_Loop()`: 调用 `PCF85063_Read_Time(&datetime)` 更新全局时间。
- `PCF85063_Reset()`: 软件复位 RTC。
- `PCF85063_Set_Time(datetime_t time)`: 设置时分秒。
- `PCF85063_Set_Date(datetime_t date)`: 设置年月日星期。
- `PCF85063_Set_All(datetime_t time)`: 一次设置完整日期时间。
- `PCF85063_Read_Time(datetime_t *time)`: 读取完整日期时间，并从 BCD 转为十进制。
- `PCF85063_Enable_Alarm()`: 开启闹钟并清除闹钟标志。
- `PCF85063_Get_Alarm_Flag()`: 读取闹钟状态。
- `PCF85063_Set_Alarm(datetime_t time)`: 设置闹钟，当前只启用时分秒，禁用 day/weekday。
- `PCF85063_Read_Alarm(datetime_t *time)`: 读取闹钟寄存器。
- `datetime_to_str(char *datetime_str, datetime_t time)`: 格式化时间字符串。

开发注意：

- 年份存储使用 `YEAR_OFFSET`，寄存器里保存的是 `year - 1970`。
- 设置初始时间的示例代码在 `PCF85063_Init()` 里被注释掉，需要设置 RTC 时可临时打开或做成单独入口。

### `src/SD_Card.h / .cpp`

SD 卡初始化、文件检索和 Flash 容量读取。

关键配置：

- `SD_CLK_PIN = 2`
- `SD_CMD_PIN = 1`
- `SD_D0_PIN = 42`

关键数据：

- `SDCard_Size`: SD 卡总容量，单位 MB。
- `Flash_Size`: Flash 容量，单位 MB。

关键方法：

- `SD_Init()`: 设置 SD_MMC 引脚，开启 SD D3，挂载 `/sdcard`，读取卡类型和容量。
- `SD_D3_EN() / SD_D3_Dis()`: 通过 `EXIO_PIN4` 控制 SD D3。
- `File_Search(directory, fileName)`: 在指定目录查找文件。
- `Folder_retrieval(directory, fileExtension, File_Name, maxFiles)`: 按扩展名检索目录文件，写入 `File_Name` 数组。
- `Flash_test()`: 读取 ESP Flash 容量并写入 `Flash_Size`。

开发注意：

- 当前 `SD_MMC.begin("/sdcard", true, true)` 使用 1-bit 模式。
- `Folder_retrieval()` 日志里固定写了 mp3 字样，但参数其实可以传任意扩展名。

### `src/BAT_Driver.h / .cpp`

电池 ADC 采样。

关键配置：

- `BAT_ADC_PIN = 4`
- `Measurement_offset = 0.992857`

关键数据：

- `BAT_analogVolts`: 当前电池电压。

关键方法：

- `BAT_Init()`: 设置 ADC 分辨率为 12 bit。
- `BAT_Get_Volts()`: 读取 `analogReadMilliVolts()`，按硬件分压和校准偏移换算电池电压。

开发注意：

- 当前换算公式是 `(mV * 3.0 / 1000.0) / Measurement_offset`，说明硬件侧大概率有 1/3 分压。
- 如果电压显示不准，优先校准 `Measurement_offset`。

### `src/Wireless.h / .cpp`

WiFi 和 BLE 扫描。

关键数据：

- `WIFI_NUM`: 扫描到的 WiFi 数量。
- `BLE_NUM`: 扫描到的 BLE 数量。
- `Scan_finish`: 后台扫描是否完成。
- `WIFI_Connection`: 当前未实际用于连接逻辑。

关键方法：

- `wifi_scan()`: 扫描 WiFi，并打印最多 3 个网络的详细信息。
- `ble_scan()`: 扫描 BLE，打印最多 2 个带名称的设备。
- `Wireless_Test1()`: 等待 BOOT 按键后执行阻塞式 WiFi/BLE 测试。
- `wifi_scan_number()`: 扫描 WiFi，只返回数量。
- `ble_scan_number()`: 扫描 BLE，只返回数量。
- `WirelessScanTask(void *parameter)`: 后台扫描任务，更新 `WIFI_NUM`、`BLE_NUM`、`Scan_finish`。
- `Wireless_Test2()`: 创建 `WirelessScanTask`，当前 `setup()` 使用的是这个非阻塞版本。

开发注意：

- BLE 扫描比较耗时，`ble_scan_number()` 内部 `start(5)` 后又 `vTaskDelay(5000)`，实际会明显拖慢启动阶段的后台扫描完成时间。
- 扫描结束后会关闭 WiFi 和释放 BLE，利于降低功耗。

### `src/lv_conf.h`

LVGL 的编译配置文件。PlatformIO 通过 `-DLV_CONF_INCLUDE_SIMPLE` 和 `-Isrc` 让 LVGL 找到这个文件。

常见会改的点：

- 颜色深度和字节序。
- 默认刷新周期。
- 内存分配策略。
- 字体开关。
- Widget 开关。
- demo 开关。

开发注意：

- `LVGL_Example.cpp` 根据 `LV_FONT_MONTSERRAT_*` 是否启用来选择字体；如果字体宏没开，会回退到 `LV_FONT_DEFAULT`。

## 全局数据流

```text
Driver_Loop
  ├── QMI8658_Loop()       -> Accel
  ├── RTC_Loop()           -> datetime
  └── BAT_Get_Volts()      -> BAT_analogVolts

WirelessScanTask
  ├── wifi_scan_number()   -> WIFI_NUM
  ├── ble_scan_number()    -> BLE_NUM
  └── Scan_finish = 1

LVGL timer: example1_increase_lvgl_tick()
  ├── 读取 SDCard_Size / Flash_Size
  ├── 读取 BAT_analogVolts
  ├── 读取 Accel
  ├── 读取 datetime
  ├── 读取 WIFI_NUM / BLE_NUM / Scan_finish
  └── 更新 LVGL 控件
```

## 新增功能建议路径

### 新增一个传感器

1. 新建 `xxx_Driver.h/.cpp`。
2. 如果是 I2C 设备，复用 `I2C_Read()` 和 `I2C_Write()`。
3. 在 `Driver_Init()` 中初始化。
4. 在 `Driver_Loop()` 中周期读取并写入全局数据。
5. 在 `LVGL_Example.cpp` 中增加显示控件，并在 `example1_increase_lvgl_tick()` 刷新。

### 新增一个 UI 字段

1. 在 `LVGL_Example.cpp` 添加全局 `lv_obj_t *` 控件指针。
2. 在 `Onboard_create()` 创建 label 和 textarea/slider/switch。
3. 在 grid 布局数组里增加对应行。
4. 在 `example1_increase_lvgl_tick()` 中刷新内容。

### 调整屏幕稳定性

优先检查：

1. `ESP_PANEL_LCD_RGB_TIMING_FREQ_HZ`
2. `.pclk_active_neg`
3. `disp_drv.full_refresh`
4. LVGL buffer 大小
5. PSRAM 是否启用

屏幕抖动时，建议先从 12MHz 降到 10MHz 或 8MHz 验证。

## 当前已知注意点

- `I2C_Read()` / `I2C_Write()` 返回类型建议后续统一，当前能用但可读性不高。
- `Gyro_QMI8658.h` 中有部分声明未实现。
- `LVGL_Example.cpp` 里仍保留不少 LVGL demo 残留代码，可以在 UI 稳定后清理。
- 当前 UI 刷新周期 100ms，显示实时性够用；如果后续有动画或高频数据，需要重新评估刷新策略。
- SD 初始化依赖 LCD 初始化后的状态，改动显示初始化时要复测 SD。

