<h1 align="center">Microduck-Stack</h1>

<p align="center">
  Microduck 双足机器人 · 硬件、仿真与遥控
</p>

<p align="center">
  <a href="https://github.com/charlse-cfxdy/Microduck_mjlab/blob/main/docs/microduck_amp.md"><img src="./assets/walk.webp" width="49%" alt="Microduck 平地步行，点击查看步行训练指南"></a>
  <a href="https://github.com/charlse-cfxdy/Microduck_mjlab/blob/main/docs/microduck_amp_roller.md"><img src="./assets/rollers.webp" width="49%" alt="Microduck 轮滑葫芦步，点击查看轮滑训练指南"></a>
  <br>
  <sub>MuJoCo 参考动作回放 · 左图为步行，右图为轮滑葫芦步。点击动图查看训练指南。</sub>
</p>

## 🧭 项目导航

| 项目模块 | 仓库与资料 |
| :---: | --- |
| 🛠️<br>**硬件设计** | [**Microduck_hardware**](https://github.com/charlse-cfxdy/Microduck_hardware)<br>查看整机装配图、29 个 STL 模型及两块电路板的嘉立创 EDA 工程<br>[3D 打印件](https://github.com/charlse-cfxdy/Microduck_hardware/tree/main/3D%20Print) · [PCB 工程](https://github.com/charlse-cfxdy/Microduck_hardware/tree/main/PCB_Project) · [原理图](https://github.com/charlse-cfxdy/Microduck_hardware/blob/main/PCB_Project/IMU%26PWR_v1_1_SCH.pdf) |
| 🧠<br>**仿真训练** | [**Microduck_mjlab**](https://github.com/charlse-cfxdy/Microduck_mjlab)<br>用 MuJoCo Warp 和 RSL-RL 训练步行、轮滑、起身与动作跟踪策略<br>[环境安装](https://github.com/charlse-cfxdy/Microduck_mjlab/blob/main/docs/source/installation.rst) · [训练命令](https://github.com/charlse-cfxdy/Microduck_mjlab/blob/main/docs/microduck_cli.md) · [轮滑策略验证](https://github.com/charlse-cfxdy/Microduck_mjlab/blob/main/sim2sim/microduck/README.md) |
| 🎮<br>**真机遥控** | [**Microduck_software**](https://github.com/charlse-cfxdy/Microduck_software)<br>用手机或电脑遥控小鸭，查看姿态与电量，调试舵机和标定 IMU<br>[安卓版](https://github.com/charlse-cfxdy/Microduck_software#安卓版) · [网页版](https://github.com/charlse-cfxdy/Microduck_software#网页版) · [常见问题](https://github.com/charlse-cfxdy/Microduck_software#常见问题) |

## 获取项目

三个项目可以独立使用，也可以通过 Git 子模块一次下载。递归克隆时，每个子项目都会检出总仓库指定的提交。

```bash
git clone --recurse-submodules https://github.com/charlse-cfxdy/Microduck-Stack.git
cd Microduck-Stack
```

如果已经克隆了总仓库，但子目录为空，在 `Microduck-Stack` 目录下运行以下命令。

```bash
git submodule update --init --recursive
```

<details>
<summary>只需要一个项目？展开后任选一条命令</summary>

```bash
git clone https://github.com/charlse-cfxdy/Microduck_hardware.git
git clone https://github.com/charlse-cfxdy/Microduck_mjlab.git
git clone https://github.com/charlse-cfxdy/Microduck_software.git
```

</details>

## 第一次使用

- **制作零件**　先对照[整机结构](https://github.com/charlse-cfxdy/Microduck_hardware#整机结构)辨认左右方向，再按[打印排版](https://github.com/charlse-cfxdy/Microduck_hardware#打印排版)核对用量。走路版用左右脚掌和脚底垫，轮滑版用滚轮支架。
- **训练步态**　没有实体机器人也可以先[跑两次迭代](https://github.com/charlse-cfxdy/Microduck_mjlab#第一次训练)，检查训练环境和模型保存流程。仓库附带 [50 Hz 参考动作](https://github.com/charlse-cfxdy/Microduck_mjlab/tree/main/motions/tracking/microduck/npz)，验证轮滑策略需要自行训练并导出 ONNX。
- **连接真机**　手机可按[配网教程](https://github.com/charlse-cfxdy/Microduck_software#手机图文上手)连接。使用电脑时，让电脑与小鸭接入同一局域网，在总仓库根目录运行下方命令，再用 Chrome 打开 [http://127.0.0.1:8080](http://127.0.0.1:8080)，填入小鸭的 IP 地址。

```bash
python3 -m http.server 8080 --bind 127.0.0.1 --directory Microduck_software
```

## 同步版本

在总仓库根目录运行以下命令，获取最新的总仓库及其指定的三个项目版本。

```bash
git pull --ff-only
git submodule update --init --recursive
```

<details>
<summary>维护者如何更新总仓库记录的版本？</summary>

先将改动推送到对应子仓库的 `main` 分支。以更新硬件为例，在总仓库根目录执行以下命令，确认提交范围后再提交。

```bash
git submodule update --remote -- Microduck_hardware
git diff --submodule=log -- Microduck_hardware
git add Microduck_hardware
git commit -m "更新 Microduck_hardware 版本"
git push
```

更新其他项目时，把命令中的 `Microduck_hardware` 换成对应目录名即可。

</details>
