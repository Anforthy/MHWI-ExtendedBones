# MHWI-ExtendedBones

《怪物猎人：世界 冰原》扩展骨骼运行库。为配套制作的 MOD 提供额外骨骼和物理链支持。这里提供玩家运行库二进制，不含游戏、角色、Blender 插件或着色器。

[下载 0.27.1 测试版](https://github.com/Anforthy/MHWI-ExtendedBones/releases/tag/v0.27.1) · [全部版本](https://github.com/Anforthy/MHWI-ExtendedBones/releases)

## 安装

适配目标为 Windows、冰原 15.23.00、DX12。需要现有环境能加载 nativePC/plugins 下的 DLL。其他游戏版本和 DX11 未验证。

1. 退出游戏，备份同名文件。停用旧版 WideRuntime.dll、FX026Body.dll、FX026Wide.dll、WideParts.dll，避免重复加载。
2. 从 Releases 下载 MHWI-ExtendedBones_0.27.1.zip，勿使用 GitHub 自动生成的 Source code。解压后把 nativePC 合并到 MonsterHunterWorld.exe 所在目录。
3. 确认下列文件同时存在。core.bin 是随包提供的 0.26.2 核心，版本号不同属正常。
   - nativePC/plugins/MHWI-ExtendedBones.dll
   - nativePC/plugins/MHWI-ExtendedBones/core.bin
4. 安装作者提供的配套 MOD。保留随模型生成的 JSON，直出工具根据需要生成 body.json 或 arm.json，位于 nativePC/plugins/MHWI-ExtendedBones/。同一部位只保留当前模型的配置。请勿混用不同版本的 MOD3、MRL3、CTC、CCL 和配置。

## 适用范围

运行库只需安装一次。普通 MOD3 不会自动增加骨骼。重导或更改配套文件后请由作者重新生成匹配配置。头盔不参与扩骨。扩展仍有容量限制，导出工具会检查并提示。测试版请先离线验证。

## 排查和卸载

无法启动时先退出游戏，停用依赖扩骨的 MOD 和入口 DLL，检查是否有旧版重复加载。反馈请附游戏版本、DX 模式、使用部位、操作步骤及脱敏后的错误信息。请勿提交游戏文件或角色素材。

卸载时先退出游戏，移除依赖本库的 MOD 和对应配置，再移除上述两个运行库文件，恢复备份。请保留其他 MOD 文件。

第三方许可文件见发行包 licenses 目录。
