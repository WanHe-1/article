# DRAM Test 详细介绍

首先先讲解一下我接触比较多的测试项目。

---

## 1. HCI MemTest, RunMemtestPro

HCI MemTest 恐怕是世界上用户最多的内存测试软件。

它之所以如此出名，我认为有以下几点原因：

① 它是当年少数可以在 Windows 操作系统中运行的内存检测软件之一（传统的内存测试均是在 **<u>DOS 或 Linux</u>** 下实现的字符界面）。

② 该软件使用非常简单，并且在网上可以**随意搜索下载到汉化破解版本**。很多盗版系统光盘、PE 工具里面都集成了该工具。

它的免费版本需要手动多开（Free 版有 2GB 限制），于是有国人针对的做了 MEMTEST 多开器《RunMemtest PRO》。

HCI MemTest 适合作为<mark>内存稳定性、兼容性测试工具</mark>，特别适合用于<u><mark>验证内存超频稳定性</mark></u>。

HCI MemTest 是大多数电商 PC 售后客服的标配工具（因为客户操作起来简单，无需做启动盘）。根据经验，测试到 100％可诊断出明显的内存故障；检测间歇性暗病的测试率要达到 400％。此工具可以测试出百分之九十以上的故障条。注意：在云更新无盘环境下，因为部分内存作回写缓存，应用层不可访问，HCI MemTest 存在误报的现象。

---

## 2. MENTEST64

它是鼎鼎大名的 GPU-Z 团队开发，同样是免费的，可以下载到汉化版。支持随机数据测试、移动数据测试、位模式测试。

它的优点：

① 64 位访问内存，无须像 **HCI MemTest** 那样开多个窗口（故不支持 32 位系统）。***<u>支持 CPU 多线程，测试速度比同类软件快</u>***。

② 测试内存所占大小可选择（一般验证超频不需要做完整大小测试，至少 15% 区域即可）。

③ **<mark>可指定测试次数和测试时间</mark>**。<u>**可让错误时停止测试**，避免过多触发内存坏块而导致蓝屏</u>。

它的缺点：

① 在 WIN10 下，有较大几率会出现“**内存锁定失败**（可能由其它应用程序/内核保留）”，也就是分配内存失败，需要重启再点测试。

② 在 WIN10 下，*<u>有较大几率会出现分配占用内存过小的问题</u>*，这意味着***<u><mark>不能检查所有区域</mark></u>***，需要重启再点测试。

③ 在 WIN10 下，**测试内存**会伴随着**较大的硬盘写入**（可能与“将其他应用程序推送到硬盘虚拟内存中以释放物理内存有关”）。

威刚售后客服曾说 MEMTEST64 与 1809 系统不大兼容。笔者用此工具做内存兼容性、稳定性测试，也用来测试 HCI MemTest、MEMTEST86 检测不出的坏件，发现此工具对镁光（英睿达）铂胜马甲内存、七彩虹内存（4bit 颗粒）十分敏感，一分钟左右即可将故障显现。

---

<mark><u>***我所接触大多在测试内存颗粒上会用 mentest 如图***</u></mark>

此为<mark>颗粒测试项</mark>。

<div align="center">
  <img src="./mentest 86 64/mentest测试项.jpg" alt="mentest" width="620">
</div>

---

## 3.《MEMTEST86》与《MEMTEST86+》

MemTest86 最初由 Chris Brady（克里斯·布雷迪）开发，于 1994 年首次发布。但是，所使用的某些测试算法可以追溯到 1981 年，MemTest86 最初是作为免费开源（GPL）软件发布的。后来在 3.0 版停止更新了两年，为了支持新的硬件，Samuel Demeulemeester 在 Memtest86 的基础上开发了 Memtest86+，命名很不幸，因为它导致了现在用户认知的混乱。

不管怎样，随后双方都继续开发各自的 MEMTEST86。MemTest86 + V5.0 和 MemTest86 V4.3 的功能集在 2013 年大致相等。也是在 2013 年，有人提出将两个代码流重新合并到一个程序包中的提议，但 Samuel 希望不合并这些版本。后来 Chris Brady 将 Memtest86 的版权卖给了 PassMark（世界上著名的硬件测试软体开发商）。

Passmark 在原有的代码之上，增加了***<u><mark>64 位支持（无须 PAE）、UEFI 自启动、DDR4 支持</mark></u>***，并且注册 Memtest86 为商标，把 MEMTEST86 变为了<mark>闭源商业软件</mark>（对于普通用户是完全免费的）。

而 MemTest86+ 5.01 版本的开发似乎已经停止。在撰写本文时（2020 年 2 月），自 2013 年以来没有更新。2013 年时，还处在 DDR3 时代，所以 MEMTEST86+ 在测试某些 DDR4 平台的时候会遇到误报和漏报问题，所谓误报，就是内存无故障却报错；漏报，就是内存有故障，却不报错。这主要是由于缺乏硬件层面支持造成的。PassMark MEMTEST86 在旧版 V4 的基础上增加了第 13 项测试 [Hammer Test]，可以检测出更多有缺陷的颗粒。虽然不建议在 DDR4 上使用老旧的 MEMTEST86+，但因为 PassMark MEMTEST86 不再支持传统 BIOS 启动（<mark>仅支持 UEFI</mark>），所以在<mark>DDR1、DDR2、DDR3 机器上</mark>，MemTest86+ 5.01 仍然有一番用武之地。

MEMTEST86 扫描一根 8G DDR3 或 8G DDR4 仅需要不到 30 分钟，而同类产品往往需要一个小时。

PassMark MEMTEST86 内存测试算法经过二十余年的不断完善，可以有效地识别 99% 以上的内存故障。因此，系统制造商，电脑维修店，超频者和 PC 制造商经常使用它，MEMTEST86 几乎成了业界事实上的标准测试和验证工具，很多工厂级测试工具都是基于它开发的。大多数内存厂商在检测过程中也会用到它（特别是套条），如果你买的内存用 MEMTEST86 扫出有故障，那么内存厂商也是认可这个测试结果的。

此为<mark>测试页面</mark>。

<div align="center">
  <img src="./mentest 86 64/mentest.jpg" alt="mentest" width="620">
  <img src="./mentest 86 64/mentest86.png" alt="mentest" width="620">
</div>

---

## 4. AMT test

AMT64 全称 64-Bits Advanced Module Test program，

是专为工厂及内存条商家开发的**硬件测试卡**，**适合内存条加工厂**及内存条零售市场商家使用。AMT64MP 是在 AMT64 基础上的升级产品，**支持多核心处理器**，以加快检测速度。可以==<u>**将故障定位到具体颗粒**</u>==（需要特定主板的支持，比如 B75、B85、Z170），一般作为维修工具。从测试项目上看，它<u>借鉴了 MEMTEST86、MEMTEST86+、RST 的某些算法</u>，测试项目 16 个，应该具有**较高的精度和测试速度**。在 200 系、300 系主板上虽然不支持坏颗粒定位，但同样能够进行**错误扫描**。同样***不支持 UEFI 启动***，需要***<u>开启 CSM 方能启动</u>***。最新的产品名为 AMT128，可支持在 B360、Z370 主板下定位坏颗粒。

<div align="center">
  <img src="./amt/amt test.png" alt="amt test" width="720">
</div>

<div align="center">
  <img src="./amt/test illustrate.png" alt="test illustrate" width="920">
</div>

在接触软件中 amt 为开机便测试 但 mentest 为

## 5. AMT64 和 AMT128

AMT64 全称 64-Bits Advanced Module Test program

是专为**工厂及内存条商家开发**的硬件测试卡，适合内存条加工厂及内存条零售市场商家使用。AMT64MP 是在 AMT64 基础上的升级产品，**支持多核心处理器**，以加快检测速度。可以将**故障定位到具体颗粒**（需要特定主板的支持，比如 B75、B85、Z170），一般作为维修工具。从测试项目上看，它借鉴了 MEMTEST86、MEMTEST86+、RST 的某些算法，**<mark>测试项目 16 个</mark>**，应该具有**较高的精度和测试速度**。在 200 系、300 系主板上虽然不支持坏颗粒定位，但同样能够**进行错误扫描**。同样**不支持 UEFI 启动，需要开启 CSM 方能启动**。最新的产品名为 AMT128，可支持在 B360、Z370 主板下定位坏颗粒。

---

## 6. System Memory Test, SMTest

针对服务器内存条 RDIMM 测试的专业测试维修软件，可以给出报错地址对应的行列地址。

<div align="center">
  <img src="./smtest/okn test test.png" alt="okn test" width="850">
  <img src="./smtest/smt.png" alt="okn test" width="850">
</div>










