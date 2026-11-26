# 视频元数据批处理工具

批量重写 MP4 / MOV 文件容器头里的元数据字段，把一段素材快速生成多份**文件级标识不同**的拷贝，用于自有素材的多版本归档与分发。

> 仅用于处理你自己拥有版权的素材。把一个文件复制 N 份并改写元数据，不等于创作，用在平台上属于你自己的判断和责任。

## 它做什么

选中一个视频 → 填份数 → 点开始，输出到源文件同目录，命名规则 `原文件名_8位随机hex.mp4`。

具体改的是容器里的这几类字段：

- `ftyp` / `udta` / `meta` 里的 brand、handler 标记
- 随机 8 字节 uuid 盒子
- 文件生成时间与条目标识

体积、分辨率、编码参数、音轨**完全不动**，所以处理是秒级的，不是重新编码。

## 界面

```
┌──────────────────────────────────────────┐
│  视频元数据批处理                          │
│                                          │
│  [+ 拖入视频]  或  [选择文件]              │
│                                          │
│  生成份数：[ 5 ]                           │
│  剩余额度：18 / 20                         │
│                                          │
│  [ 开始生成 ]                             │
│                                          │
│  ✅ 已生成 5 个文件                        │
└──────────────────────────────────────────┘
```

## 安装与运行

只支持 Windows（用到 `winreg`、全局互斥锁、`ctypes.windll`）。

```bash
pip install -r requirements.txt
python src/video_fingerprint_gui.py
```

依赖：`cryptography`（授权校验用 Ed25519 验签）、`tkinterdnd2`（拖放）。

## 授权机制（可选）

如果只是自己用，可以忽略这一节。仓库里带了一套离线授权校验：

- `src/ed25519_license.py` —— 用 Ed25519 **公钥**验证激活码签名，公钥在代码里，私钥只在作者本机
- `src/license_core.py` —— 额度持久化（注册表 + AppData + ProgramData 三层），换机器不易丢失
- `src/pricing.py` —— 套餐额度表

`config/`（私钥、授权文件）和 `tools/`（激活码生成器）**不随仓库分发**，已在 `.gitignore` 中排除。

## 打包

本地用 PyInstaller 打包成单目录 + Inno Setup 做安装包，脚本在作者本地 `build/` 目录，不随仓库发布。

## 项目结构

```
video-fingerprint/
├── src/
│   ├── video_fingerprint_gui.py   # GUI 主程序
│   ├── ed25519_license.py         # 激活码验签
│   ├── license_core.py            # 额度持久化
│   └── pricing.py                 # 套餐额度配置
├── tests/                         # 签名 / 持久化 / 功能测试脚本
├── README.md
└── .gitignore
```

## 测试

```bash
python tests/test_ed25519.py      # 签名系统
python tests/test_core.py         # 核心改写逻辑
python tests/check_persist.py     # 三层持久化
```

## 已知限制

- 只处理 MP4 / MOV 容器，MKV、AVI 不支持
- Windows only
- 改写后部分播放器的「媒体信息」面板可能显示为空，属于正常现象

## License

MIT（商用授权另议）
