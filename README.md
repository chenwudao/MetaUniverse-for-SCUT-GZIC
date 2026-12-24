# SCUT 元宇宙交互系统

华南理工大学广州国际校区的虚拟校园小组项目。团队用 Luma AI 构建校园场景，在 Unreal Engine 5 中用 C++ 和蓝图实现角色移动、视角切换、校园传送与 NPC 交互。场景包括教学楼、教室、图书馆、食堂和宿舍。

## 项目导览

| 主题 | 入口 | 可以查看的内容 |
| --- | --- | --- |
| 菜单与地图 | [默认地图配置](Config/DefaultEngine.ini) · [校园资源](Content/Scenes/) | 编辑器和游戏都以 `/Game/Menu` 为默认起点 |
| 角色操作 | [玩家控制](Source/scut/Character/Player/SCUTPlayerCharacter.cpp) · [输入资源](Content/_Game/Input/) | Enhanced Input 如何绑定移动、奔跑、跳跃和交互 |
| 校园互动 | [NPC](Source/scut/Character/NPC/) · [交互界面](Source/scut/Private/UI/) | 课堂点名、师生对话、宿管和售货机等交互 |
| 场景切换 | [Portal.cpp](Source/scut/Game/Portal.cpp) · [BusTrigger.cpp](Source/scut/Game/BusTrigger.cpp) | 传送与公交触发逻辑 |
| 角色动画 | [动画代码](Source/scut/Animation/) · [角色蓝图资源](Content/_Game/Character/) | 角色状态与动画衔接 |

## 在 Windows 上打开项目

1. 安装 **Unreal Engine 5.2**，与 [scut.uproject](scut.uproject) 中的引擎版本一致。项目启用了 `LumaAIPlugin`，请确认本机有兼容的插件。仓库的 `Plugins/` 目录未包含该插件的安装包。
2. 安装 Visual Studio 2022，参照 [.vsconfig](.vsconfig) 选装 C++ 游戏开发工具和 Windows SDK。
3. 安装 Git 和 Git LFS。地图、蓝图、贴图和视频按 [.gitattributes](.gitattributes) 交由 LFS 管理。

```bash
git lfs install
git clone https://github.com/chenwudao/MetaUniverse-for-SCUT-GZIC.git
cd MetaUniverse-for-SCUT-GZIC
git lfs pull
git lfs ls-files
```

4. 右键根目录的 `scut.uproject`，选择 **Generate Visual Studio project files**。打开生成的解决方案，选择 **Development Editor / Win64**，编译 `scutEditor`。
5. 双击 `scut.uproject` 打开编辑器。正常情况下会进入 `Menu` 地图。可在内容浏览器中打开 `Mainroad`、`classroom`、`dininghall` 或 `library` 等地图查看场景。

## 常见问题

- **地图或角色资源缺失**　检查 `git lfs pull` 的结果。如果 `.umap` 或 `.uasset` 仍是以 `version https://git-lfs.github.com/spec/v1` 开头的短文本，说明尚未取回对应资源。若服务端缺少对象，请联系组员补齐。资源就位后无需手工导入。
- **编译或加载插件失败**　先核对 UE 版本、插件和 VS 组件，再重新生成工程文件。C++ 依赖见 [scut.Build.cs](Source/scut/scut.Build.cs)。
- **移动或动画无响应**　核对玩家蓝图中的输入映射、动作引用和动画蓝图。默认按键以项目的输入资源为准。

## 小组协作

提交前先同步分支，确认相应的源码、配置和 `Content/` 资源完整。无需提交本机生成的 `Binaries/`、`Intermediate/` 或 `Saved/`。需要资源或插件支持时，请联系组长或在小组内讨论。
