# OpenBridge Hardware
# OpenBridge Hardware

这里是元点机器人 **小桥（Zeroth Bridge）** 的硬件仓库，提供整机装配模型、机械结构说明、整机规格和关节自由度配置。

**文档版本** V1.0  
**适用机型** 小桥 / Zeroth Bridge

## Assembly

**[下载整机装配模型（STEP）](https://github.com/ZerothRobot/OpenBridge-Hardware-Hub/releases/download/v1.0.0/ZerothBridge.zip)**　v1.0.0 · `ZerothBridge.zip` · 64 MB

解压后，使用支持 STEP 格式的 CAD 软件打开 `ZerothBridge.stp`（约 349 MiB），即可查看小桥的整机装配结构。

如需从 [v1.0.0 发布页](https://github.com/ZerothRobot/OpenBridge-Hardware-Hub/releases/tag/v1.0.0) 下载，请在 **Assets** 下选择 `ZerothBridge.zip`。其他版本见 [Releases](https://github.com/ZerothRobot/OpenBridge-Hardware-Hub/releases)。

---

## 机械本体整体结构设计

小桥采用小型人形设计，机身苗条，整机高度为 88 cm，质量为 13 kg。关键尺寸与质量以[整机规格表](#整机规格)为准。

<p align="center">
  <img src="https://raw.githubusercontent.com/ZerothRobot/openbridge/main/images/4.1-structure.png" alt="Zeroth Bridge 机身结构" width="640" />
</p>

---

## 整机规格

| 项目 | 规格 | 说明 |
| --- | --- | --- |
| 整机高度 | 88 cm | 适合展示、教育、遥操和小物体交互 |
| 肩膀高度 | 72 cm | 适合在低台面、儿童桌和地面附近展示动作，不适合在成人厨房台面进行精细操作 |
| 髋部高度 | 46 cm | 决定步态质心、摔倒高度和安全测试边界，也更容易给人平等、可靠的助手感 |
| 腿部长度 | 约 46 cm | 结构段长度影响布线、外壳与机械堆叠，Z 向投影长度影响站立高度和步态 |
| 手臂长度 | 31.5 cm（含拳头） | 当前更接近短臂动作展示与遥操验证平台，视觉上融入家居，无压迫感 |
| 肩宽 | 22 cm | 在保留自碰撞避让空间的同时，减少对手臂工作空间的占用 |
| 整机质量 | 13 kg | 轻量化、高动态 |

---

## 自由度配置

<table width="90%">
  <thead>
    <tr>
      <th width="175" align="center">身体部位</th>
      <th width="240" align="center">名称</th>
      <th width="150" align="right">自由度</th>
      <th width="215" align="right">峰值力矩</th>
    </tr>
  </thead>
  <tbody>
    <tr><td rowspan="4" align="center" valign="middle">手臂</td><td>肩部上下</td><td align="right">1</td><td align="right">10 N·m</td></tr>
    <tr><td>肩部前后</td><td align="right">1</td><td align="right">10 N·m</td></tr>
    <tr><td>肩部内外</td><td align="right">1</td><td align="right">10 N·m</td></tr>
    <tr><td>肘部上下</td><td align="right">1</td><td align="right">10 N·m</td></tr>
    <tr><td align="center" valign="middle">腰部</td><td>腰部旋转</td><td align="right">1</td><td align="right">25 N·m</td></tr>
    <tr><td rowspan="4" align="center" valign="middle">腿部</td><td>髋关节</td><td align="right">1</td><td align="right">55 N·m</td></tr>
    <tr><td>大腿</td><td align="right">2</td><td align="right">25 N·m</td></tr>
    <tr><td>膝盖</td><td align="right">1</td><td align="right">55 N·m</td></tr>
    <tr><td>踝关节</td><td align="right">2</td><td align="right">25 N·m</td></tr>
  </tbody>
</table>

---

## 仓库介绍

<table>
  <thead>
    <tr>
      <th width="125">类别</th>
      <th width="280">仓库</th>
      <th width="510">主要内容</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>产品介绍</td>
      <td><a href="https://github.com/ZerothRobot/openbridge">openbridge</a></td>
      <td>小桥的产品定位、运动与作业能力，以及 OpenBridge 各仓库的使用入口。</td>
    </tr>
    <tr>
      <td>硬件仓库<br/>（本仓库）</td>
      <td><a href="https://github.com/ZerothRobot/OpenBridge-Hardware-Hub">OpenBridge-Hardware-Hub</a></td>
      <td>整机 STEP 装配模型、机械结构、整机规格、关节自由度与峰值力矩。</td>
    </tr>
    <tr>
      <td>软件仓库</td>
      <td><a href="https://github.com/ZerothRobot/OpenBridge-Software-Hub">OpenBridge-Software-Hub</a></td>
      <td>软件版本与发布说明（Release Notes）、升级镜像、刷机镜像、工具包、SDK、OTA 和 Pico APK。</td>
    </tr>
    <tr>
      <td>训练工程</td>
      <td><a href="https://github.com/ZerothRobot/OpenBridge-Training-Hub">OpenBridge-Training-Hub</a></td>
      <td>小桥行走 Demo 的训练工程与 Sim to Sim 仿真验证。</td>
    </tr>
  </tbody>
</table>

> **安全提示**　自制或改装整机时，请自行评估近人使用与高动态动作的风险。
