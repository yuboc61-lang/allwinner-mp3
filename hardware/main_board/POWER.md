# 主板充电与电量检测

参考 tactic_game_controller_v2.0_MAIN 的 PMIC 和 USB 相关电路。参考板实际使用 SGM41511。本板使用 [SGM41519A](https://sg-micro.com/product/SGM41519A)，依据项目 doc/SGM41519A.PDF 第 4、5、15、46 页重画。电量计按参考板 [CW2015CHBD](https://doc.chipmall.com/datasheet/rev_2503072158_cellwise-cw2015chbd_c12943918.pdf) 的采样支路实现。

| 信号 | 连接 | 说明 |
|---|---|---|
| TWI0 | PD4、PD5 | WUSB3801 0x60、SGM41519A 0x1A、CW2015 0x62，7 位地址。共用 USB 页 4.7 kΩ 上拉。调试时核对 SDA 上升时间与 C39 容值 |
| CHG_EN | PA0 | 高电平通过 Q1 拉低 U6 的 nCE。默认禁止充电 |
| CHG_INT_N | PA2 | U6 低有效中断，R49 上拉到 1.8 V |
| SOC_ALERT_N | PA3 | U7 低电量告警，R50 上拉到 1.8 V |
| J7 | 1 VBAT、2 BAT_NTC、3 GND | 参考板同序，暂不装配。TP16、TP29、TP17 分别与三脚相连 |
| 测试点 | TP24、TP25、TP26、TP27、TP28 | PMID_GD、STAT、SCL、SDA、nQON。PMID_GD 上拉至 REGN，不可直连 PA |

## 上电前核对

- 按单节带保护锂电池及 103AT-2 10 kΩ NTC 预留。核实电芯充电截止电压、允许电流、热敏曲线、连接器极性和载流能力。NTC 未接时保持禁止充电。
- PSEL 上拉按 USB 主机 500 mA 输入限流档设计。该档位不代表电池充电电流。固件应先核实 USB 可用电流、充电电压与电流、看门狗和温度状态，再使能 PA0。核实电量计电池模型及告警阈值。
- VSYS 连接音频 FPC 及 U8 输入。内核和 PSRAM 稳压仍未实现。WUSB3801 保留原 VBAT 供电，无电池插入和 OTG 路径需另行验证。
- U6 散热焊盘 25 接地，核对过孔工艺。缩短 PMID、SW、BTST 回路。CELL 从电池座正极单独取样。核对电感饱和电流、贴片电容直流偏压及 USB 插入瞬态。

## 3.3 V 升降压

U6 的 SYS（15、16 脚）通过 VSYS 给 U8 [TPS63001](https://www.ti.com/lit/ds/symlink/tps63001.pdf) 供电。固定 3.3 V 输出接 TP12、主板负载和 J5 的 33、34 脚。与 VBUS、PMID 分开，电池供电无需先运行主控开启 OTG。EN 跟随滤波后的 VINA，PS/SYNC 接地启用轻载省电模式。只要 VSYS 有效，该路就处于使能状态。

- 依据 TI 手册表 1，L2 取 2.2 µH，C42 为 10 µF，C44 和 C45 各 10 µF。R52 与 C43 对 VINA 滤波。FB 从输出电容正端取样，控制地与功率地在芯片附近单点汇合。
- 按 TI 给出的工作条件，VIN 高于 2.4 V 时升压输出最高 800 mA，VIN 在 3.6–5.5 V 时降压输出最高 1.2 A。主板及音频板共用这一路，需要按最低电压核算总电流并保留瞬态裕量。未验证峰值负载、温升、欠压关机或 USB 插拔。
- VSYS 和滤波后的 VINA 标注了供电来源，供 KiCad 识别经过无源器件的电源路径。主板 USB 输入电流预算仍需覆盖系统用电及充电。
