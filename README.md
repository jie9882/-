# 计算机导论课程大作业

**GitHub 仓库：** [jie9882/-](https://github.com/jie9882/-)

**完整提交历史：** [查看 main 分支的 Git 提交记录](https://github.com/jie9882/-/commits/main/)

## 一、项目简介

本项目为进位制转换步骤演示器，使用原生 HTML、CSS 和 JavaScript 实现常见进位制之间的转换与过程展示，帮助学习者理解按权展开和除基取余等方法。

## 二、安装与运行指南

### 系统与开发环境要求

- **操作系统：** 支持运行现代浏览器的 Windows、macOS 或 Linux；项目不依赖特定操作系统。
- **浏览器：** 建议使用最新版 Google Chrome、Microsoft Edge、Firefox 或 Safari，以获得完整的交互和动画体验。
- **开发工具：** 使用 Git 克隆项目；如需查看或修改代码，可选用 Visual Studio Code 等文本编辑器。
- **运行环境：** 页面使用原生 HTML、CSS 和 JavaScript，可在浏览器中直接运行。无需安装 Node.js、npm、第三方库或外部框架，也无需构建项目或启动本地服务器。

### 克隆并运行

1. 安装 Git，并打开终端、PowerShell 或 Git Bash。
2. 克隆项目并进入项目目录：

   ```bash
   git clone https://github.com/jie9882/-.git base-conversion-demo
   cd base-conversion-demo
   ```

3. 使用浏览器打开项目中的 `index.html`。也可以先用 Visual Studio Code 打开项目目录，再从文件管理器中双击 `index.html`。
4. 按页面提示选择源进制和目标进制，输入数字，点击“载入重置”开始演示。

页面和依赖均为本地文件；克隆完成后，无需联网即可运行。

## 三、主要功能说明

- **四种进制互转：** 支持二进制、八进制、十进制和十六进制之间相互转换；十六进制字母可使用 `A`–`F`。
- **输入校验：** 根据所选源进制检查数字格式，并限制转换数值在 `0` 至 `99,999,999` 之间；输入错误时显示相应提示。
- **转换结果直出：** 载入数字后，展示原数、对应的十进制值、目标进制及最终转换结果。
- **按权展开：** 对非十进制源数展示各位数字乘以基数幂并求和的过程；也可展开最终结果，核对其是否等于对应的十进制值。
- **分步除基取余：** 点击“下一步”逐行显示商与余数；也可使用“自动播放”连续演示，并在播放时暂停。
- **余数逆序展示：** 计算完成后，将余数逆序排列并逐个呈现，拼接为最终结果。
- **进制交换：** 使用交换按钮互换源进制与目标进制，便于反向验证。
- **动画与适配：** 页面适配窄屏布局，并支持遵循系统的减少动态效果设置。

## 四、小组成员

| 姓名 | 学号 | 主要分工 |
| ---- | ---- | -------- |
| 廖洁 | 2610250804 | 项目经理 PM：统筹进度与规范、Git 仓库管理、代码合并与 README 编写维护 |
| 萧雨珊 | 2610251458 | UI/UX 交互设计师：系统 UI 布局、界面样式美化、组件交互设计、操作手册编写 |
| 李沐宸 | 2610250449 | 课堂展示负责人：展示 PPT 制作、答辩文稿准备、课堂演示彩排、现场答辩 |
| 孟戈琳 | 2610251212 | 算法工程师：核心进制转换算法、除基取余分步逻辑、计算流程规则设计 |
| 燕薏媛 | 2610251130 | 技术文档工程师：底层逻辑说明、需求文档撰写、member-list.md 维护、测试用例编写 |
| 赵雅馨 | 2610250651 | QA 测试与媒体制作：余数动画效果开发、系统功能测试、BUG 跟进、演示视频录制与素材整理 |

## 五、项目文件

- `index.html`：单文件应用，包含页面结构、样式与交互逻辑。
- `README.md`：项目介绍、安装运行指南与功能说明。
- `.vscode/launch.json`：Visual Studio Code 调试启动配置（可选）。

## 六、Git 协作记录

项目通过 Git 和 GitHub 保存版本与汇总成员修改。以下为关键提交记录，依据本地 Git 历史及已获取的 `origin/main` 记录整理；日期和作者名称沿用 Git 记录，点击提交编号可查看具体改动。表格为节选，全部记录见上方“完整提交历史”。

| 日期 | 提交作者 | 提交编号 | 协作内容 |
| ---- | -------- | -------- | -------- |
| 2026-12-03 | 廖洁 | [05a7291](https://github.com/jie9882/-/commit/05a7291) | 初始化仓库，创建 README。 |
| 2026-12-03 | 廖洁 | [81e2459](https://github.com/jie9882/-/commit/81e2459) | 补充项目介绍及团队分工。 |
| 2026-12-03 | 廖洁 | [3fb9fac](https://github.com/jie9882/-/commit/3fb9fac) | 更新 README 中的成员信息。 |
| 2026-12-03 | yyy4121 | [2bfd87e](https://github.com/jie9882/-/commit/2bfd87e) | 参与 README 内容维护。 |
| 2026-12-03 | abdldbs | [d5e78c0](https://github.com/jie9882/-/commit/d5e78c0) | 参与 README 内容维护。 |
| 2026-12-03 | xy33-elerberry | [f16acaa](https://github.com/jie9882/-/commit/f16acaa) | 参与 README 内容维护。 |
| 2026-12-03 | 廖洁 | [edae588](https://github.com/jie9882/-/commit/edae588) | 添加页面源文件 `index.html`。 |
| 2026-12-03 | abdldbs | [7087bc2](https://github.com/jie9882/-/commit/7087bc2) | 上传更新后的 README。 |
| 2026-12-03 | M-Cloud-L | [bbb9890](https://github.com/jie9882/-/commit/bbb9890) | 更新 README 中的成员信息。 |
| 2026-12-04 | 廖洁 | [0fb3512](https://github.com/jie9882/-/commit/0fb3512) | 合并 `master` 分支，汇总页面和文档修改。 |
| 2026-12-04 | M-Cloud-L | [53df6ea](https://github.com/jie9882/-/commit/53df6ea) | 上传更新后的 `index.html` 页面。 |
| 2026-12-04 | 廖洁 | [2e63fe6](https://github.com/jie9882/-/commit/2e63fe6) | 更新页面展示区、项目指南及 VS Code 配置。 |
| 2026-12-04 | Li-spce886 | [4ae8966](https://github.com/jie9882/-/commit/4ae8966) | 更新 README 中的成员信息。 |
| 2026-12-21 | 廖洁 | [39ba142](https://github.com/jie9882/-/commit/39ba142) | 上传项目相关文件。 |
| 2026-12-21 | 廖洁 | [e4ba4dd](https://github.com/jie9882/-/commit/e4ba4dd) | 上传项目需求与设计 PDF 文档。 |
| 2026-12-21 | 廖洁 | [42a3ea9](https://github.com/jie9882/-/commit/42a3ea9) | 补充 GitHub 仓库链接与关键协作记录，整理提交作者显示名称。 |
| 2026-12-21 | 廖洁 | [87031c2](https://github.com/jie9882/-/commit/87031c2) | 将 README 更新与 GitHub 最新 main 分支合并。 |

上述记录体现了多人提交、文档共同维护及分支合并过程；成员的职责分工详见“四、小组成员”。后续可在项目目录执行以下命令查看协作历史，并据此补充本表：

```bash
git log --all --graph --oneline --decorate
git log --all --date=short --format="%h | %ad | %an | %s"
```

## 七、运行截图

![image-20261221172924973](C:\Users\17644\AppData\Roaming\Typora\typora-user-images\image-20261221172924973.png)
