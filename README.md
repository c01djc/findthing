# findthing

Windows 上的轻量文件搜索：文件名即时检索、文件夹内定位、另存/打开对话框里挂搜索条，以及常用命令引导。

<p align="center">
  <img src="docs/ui/search-paper.png" alt="findthing 素纸外观" width="560" />
</p>

## 下载

Windows x64 可执行文件：[Releases](https://github.com/c01djc/findthing/releases/latest) 里下载 `findthing.exe`，直接运行即可。

## 更新说明

完整说明见 [Releases](https://github.com/c01djc/findthing/releases)。最近一版：

**0.1.6**
- 设置呼出快捷键时，搜索框实时显示按键胶囊（如 `Ctrl` + `K`）
- 设置成功、取消、与其他软件冲突时给出明确提示（尽量猜测占用方，不会误判成自己）
- 支持更多主键：字母、数字、F 键、方向键、符号键等

**0.1.5**
- 输入已存在的绝对路径（如 `D:\JDK`）回车直接打开该路径，并置顶显示
- 点列表里其他结果时不会被路径逻辑抢走

**0.1.4**
- 呼出时不再强制切成中文输入法，保持当前中/英文状态
- 界面显示小版本号水印，方便确认当前版本
- 再次呼出时清掉上次的错误提示；应用存活检测更稳

**0.1.3**
- 输入 `hosts` 可提权打开系统 hosts，方便改本机域名解析

**0.1.2**
- 应用、文件夹排在普通文件前面，图片/媒体靠后
- 以前打开过的结果优先显示
- 已删除的文件/文件夹/应用不再出现在结果里
- 右键菜单可完整显示，菜单项可正常点击

**0.1.1**
- 搜索结果滑到底会继续往后搜，并接到现有列表下面
- 鼠标移到某行时，选中底色跟着走
- 结果列表右侧加了浅色细滚动条

## 要求

- Windows 10 / 11（x64）
- [Rust](https://rustup.rs/)（开发时）

## 运行

```bat
cargo run --release --bin findthing
```

托盘里选 Quit 干净退出。启动后会有两个 `findthing.exe`（守护进程 + `--app` 子进程）。

## 使用

- 默认热键：双击 Ctrl（可在程序里改）
- 输入文件名即时出结果
- 在「另存为 / 打开」对话框底部会出现搜索条，用来跳转目录
- 托盘可切换外观主题

## 外观

托盘菜单「窗口外观」里切换，马上生效。

| 素纸 | 轻条 |
| :---: | :---: |
| <img src="docs/ui/search-paper.png" alt="素纸" width="360" /> | <img src="docs/ui/search-field.png" alt="轻条" width="360" /> |

| 夜墨 | 双笺 |
| :---: | :---: |
| <img src="docs/ui/search-ink.png" alt="夜墨" width="360" /> | <img src="docs/ui/search-split.png" alt="双笺" width="360" /> |

| 细目 |
| :---: |
| <img src="docs/ui/search-ledger.png" alt="细目" width="360" /> |

- **素纸**：暖白窗口，上方有 findthing 标题
- **轻条**：去掉标题，图标放在搜索框里
- **夜墨**：深色窗口
- **双笺**：搜索框和结果分成两张纸
- **细目**：文件名和路径排在同一行

## 开源协议

MIT。详见 [LICENSE](LICENSE)。
