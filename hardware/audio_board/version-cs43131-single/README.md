# CS43131 单芯片立体声音频板

打开 cs43131_single.kicad_pro。J6 与主板 J5 按针号直通。原理图基于项目 doc/cs43131-datasheet.pdf（Cirrus Logic DS1155F2）。未做 PCB 布局和实物验证。

## 接口与固件

- J6 的 2、4、6、8 脚经 U6 进入 ASP1 的 XTI/MCLK、SCLK1、LRCK1、SDIN1。主板输出解码后的 PCM，DAC 作时钟从机。固件要配置 MCLK、采样率、位宽和音量，不能沿用 VS1053B 压缩码流。
- J6 的 21、22 脚经 U7 双向转换。3.3 V 侧使用主板 R36、R37，1.8 V 侧使用 R41、R42。ADR 接地，地址低两位为 00。23 脚低有效复位，24 脚接开漏中断，25 脚及 SPI 等留在 reserve 页。
- 27 脚使能三路 1.8 V 稳压器。VP 取自 J6 的 3.3 V，保持 HV_EN=0、EXT_VCPFILT=0。先稳定 VP，复位保持低，开启 1.8 V 并等其稳定后释放复位。关机时先复位，再关闭 1.8 V，最后断 VP。主板需验证时序、3.3 V 供电裕量和带载压降。参考 §5.2、§5.7。
- 28 脚低表示耳机插入，同时经 R45 送到 HP_DETECT。30 脚控制 TPA2005D1。未提供 AMP_5V 时保持 SPK_EN 为低。VSYS 与 AMP_5V 仅留独立测试点，尚无升压转换。
- ERC 尚有三处未驱动电源。GND 和 VCC_3V3 由外部 FPC 输入，AMP_5V 等待电源设计。没有通过忽略规则隐藏检查。

## 封装与布板

- CS43131-CNZ 采用 QFN-40，5 × 5 mm，间距 0.4 mm。符号见 DAC.kicad_sym。依据图 1-1、表 10-1 复用 KiCad TQFN-40-1EP 的焊盘布局，项目封装位于 MP4_Audio.pretty。41 是接地散热焊盘，3.5 × 3.5 mm，9 个导热过孔与底面铜皮同号。投板前与工厂确认过孔处理、钢网、阻焊和贴装能力。
- 按图 2-1 与 §8 放置电容，检查直流偏压下的有效容量。FILT+ 对 VA，FILT- 对 -VA。VCP 滤波电容就近回 GNDCP。底部共地，时钟避开模拟参考。
- NT1 与 NT2 紧靠 J2 套筒焊盘，HPREFA、HPREFB 各自走线到此，J2 套筒就近过孔接地。保留 3.5 mm 检测和扬声器隔直混音，打样前按最大输出电平复核功放增益与削顶裕量。

器件参考包括 [TXU0104](https://www.ti.com/lit/ds/symlink/txu0104.pdf)、[PCA9306](https://www.ti.com/lit/ds/symlink/pca9306.pdf) 和 [TLV755P](https://www.ti.com/lit/ds/symlink/tlv755p.pdf)。

## 三路 1.8 V 降压

U8、U9、U10 均采用 [TLV62569DBV](https://www.ti.com/lit/ds/symlink/tlv62569.pdf)，分别给 DVDD_1V8、VA_1V8、VCP_1V8 供电。输入取 J6 的 3.3 V，EN 由 J6 第 27 脚共控，R46 在主控复位期间下拉。每路用 2.2 µH、4.7 µF 输入、22 µF 输出、200 kΩ 与 100 kΩ 反馈分压和 6.8 pF 前馈。电感后标注供电来源，三个输出保持独立。

三路同时启动需检查 FPC 压降、启动浪涌和主板总功率。开关节点远离时钟和模拟参考，反馈在输出电容处取样。检查电容直流偏压和电感饱和电流，实测轻载纹波、底噪及拍频杂散。AMP_5V 仍为预留。
