# OpenBridge Hardware

**English** | [简体中文](./README.zh-CN.md)

This is the hardware repository for **Zeroth Bridge** (小桥), a humanoid robot from Zeroth Robotics. Here you can download the full assembly model and review the robot's mechanical structure, specifications, and joint degrees of freedom.

**Document version** V1.0  
**Model** Zeroth Bridge (小桥)

## Repositories

<table>
  <thead>
    <tr>
      <th width="125">Category</th>
      <th width="280">Repository</th>
      <th width="510">What you'll find</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>Hardware<br/>(this repo)</td>
      <td><a href="https://github.com/ZerothRobot/OpenBridge-Hardware-Hub">OpenBridge-Hardware-Hub</a></td>
      <td>Full assembly model in STEP format, mechanical structure, robot specifications, joint degrees of freedom, and peak torque values.</td>
    </tr>
    <tr>
      <td>Product</td>
      <td><a href="https://github.com/ZerothRobot/openbridge">openbridge</a></td>
      <td>Overview of Zeroth Bridge, its intended uses, the movements and tasks it can perform, and links to the OpenBridge repositories.</td>
    </tr>
    <tr>
      <td>Software</td>
      <td><a href="https://github.com/ZerothRobot/OpenBridge-Software-Hub">OpenBridge-Software-Hub</a></td>
      <td>Software versions and release notes, images for upgrades and flashing, tools, the SDK, over-the-air (OTA) updates, and the Pico APK.</td>
    </tr>
    <tr>
      <td>Training</td>
      <td><a href="https://github.com/ZerothRobot/OpenBridge-Training-Hub">OpenBridge-Training-Hub</a></td>
      <td>Training project for the Zeroth Bridge walking demo and simulation-to-simulation (sim-to-sim) validation.</td>
    </tr>
  </tbody>
</table>

---

## Assembly

**[Download the full assembly model (STEP)](https://github.com/ZerothRobot/OpenBridge-Hardware-Hub/releases/download/v1.0.0/ZerothBridge.zip)**　　[Releases](https://github.com/ZerothRobot/OpenBridge-Hardware-Hub/releases)

---

## Mechanical Structure

Zeroth Bridge is a compact humanoid with a slender frame. It stands 88 cm tall and weighs 13 kg. The specifications table below lists the robot's key dimensions and mass.

<p align="center">
  <img src="https://raw.githubusercontent.com/ZerothRobot/openbridge/main/images/4.1-structure.png" alt="Mechanical structure of Zeroth Bridge" width="640" />
</p>

---

## Specifications

| Measurement | Value | Notes |
| --- | --- | --- |
| Overall height | 88 cm | Suited to demonstrations, education, teleoperation, and handling small objects. |
| Shoulder height | 72 cm | Suited to low tables, children's desks, and tasks near the floor. Standard kitchen counters are too high for precise manipulation. |
| Hip height | 46 cm | Affects the center of mass during walking, fall height, and safety test limits. The low stance helps the robot feel approachable. |
| Leg length | Approx. 46 cm | Segment lengths affect cable routing, enclosure design, and component placement. Their vertical projection affects standing height and gait. |
| Arm length | 31.5 cm (including the fist) | The short arms suit motion demonstrations and teleoperation tests. Their compact profile fits naturally into a home setting. |
| Shoulder width | 22 cm | The shoulder spacing gives the arms room to move while maintaining clearance to prevent self-collisions. |
| Total mass | 13 kg | The lightweight design supports dynamic movements. |

---

## Degrees of Freedom

<table width="90%">
  <thead>
    <tr>
      <th width="175" align="center">Body region</th>
      <th width="240" align="center">Joint or movement</th>
      <th width="150" align="right">DoF</th>
      <th width="215" align="right">Peak torque</th>
    </tr>
  </thead>
  <tbody>
    <tr><td rowspan="4" align="center" valign="middle">Arm</td><td>Shoulder (up/down)</td><td align="right">1</td><td align="right">10 N·m</td></tr>
    <tr><td>Shoulder (forward/backward)</td><td align="right">1</td><td align="right">10 N·m</td></tr>
    <tr><td>Shoulder (inward/outward)</td><td align="right">1</td><td align="right">10 N·m</td></tr>
    <tr><td>Elbow (up/down)</td><td align="right">1</td><td align="right">10 N·m</td></tr>
    <tr><td align="center" valign="middle">Waist</td><td>Waist rotation</td><td align="right">1</td><td align="right">25 N·m</td></tr>
    <tr><td rowspan="4" align="center" valign="middle">Leg</td><td>Hip</td><td align="right">1</td><td align="right">55 N·m</td></tr>
    <tr><td>Thigh</td><td align="right">2</td><td align="right">25 N·m</td></tr>
    <tr><td>Knee</td><td align="right">1</td><td align="right">55 N·m</td></tr>
    <tr><td>Ankle</td><td align="right">2</td><td align="right">25 N·m</td></tr>
  </tbody>
</table>

**License**　Apache-2.0. See [LICENSE](LICENSE) for details.

> **Safety**　If you build or modify the robot, assess the risks of operating it near people and of performing fast, dynamic movements.
