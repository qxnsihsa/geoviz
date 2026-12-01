# GeoViz：地质数据可视化与分析平台

GeoViz 是一个无需安装、无需联网的单文件地质数据可视化与分析工具。它面向地质、地球物理、测井及相关课程中的数据浏览和初步分析场景，支持从本地载入多种数据格式，在浏览器中完成二维绘图、三维展示、测井曲线显示、统计分析和常用数据处理，并可导出图片、数据与分析报告。

整个应用封装在一个 HTML 文件中，不依赖服务器、CDN 或第三方 JavaScript 库。用户载入的数据只在当前浏览器页面中处理，不会主动上传到网络。

## 项目亮点

- **单文件离线运行**：双击 `geoviz.html` 即可使用。
- **多格式数据导入**：支持 CSV、TXT、JSON、LAS、DAT 和 BIN。
- **二维可视化**：热力图、等值线、散点图、折线图、面积图、柱状图和直方图。
- **三维可视化**：网格曲面、点云和线框视图，支持旋转、缩放、透视与 Z 方向夸张。
- **测井曲线显示**：支持深度字段识别，并可同时展示多条测井曲线。
- **数据处理**：移动平均、高斯平滑、中值滤波、归一化、标准化、对数变换、差分、缺失值填充、阈值裁剪、筛选、降采样和排序。
- **统计与解释**：自动生成字段统计、相关矩阵、趋势、异常值和空间结构说明。
- **结果导出**：支持 PNG、CSV、JSON 和文本分析报告。
- **内置示例数据**：包含孔隙度平面、测井曲线、三维物性点云和生产动态示例。

## 快速开始

### 直接运行

下载项目后，使用现代浏览器打开 `geoviz.html`：

1. 双击 `geoviz.html`；
2. 在左侧选择内置示例，或拖入本地数据文件；
3. 设置字段映射和图表类型；
4. 在右侧查看统计结果、应用数据处理并导出结果。

推荐使用较新版本的 Chrome、Edge 或 Firefox。

### 使用本地静态服务器

如果浏览器对本地文件有额外限制，可以在项目目录启动静态服务器：

```powershell
Set-Location D:\cloudefile
python -m http.server 8000
```

然后访问：

```text
http://localhost:8000/geoviz.html
```

## 支持的数据格式

| 格式 | 说明 |
| --- | --- |
| CSV / TXT | 支持带表头的分隔文本、空白分隔数据及纯数值矩阵 |
| JSON | 支持对象数组，或包含 `rows` / `data` 数组的对象 |
| LAS | 支持包含曲线定义和 `~A` 数据段的常见 LAS 测井文件 |
| DAT / BIN | 支持由 Float32 或 Float64 组成的方阵二进制网格 |

对于散点、曲线和网格数据，可以通过左侧的 X、Y、Z 字段映射调整显示方式。

## 主要操作

- 二维视图：鼠标滚轮缩放，拖拽平移，双击恢复视图。
- 三维视图：拖拽旋转，滚轮缩放，双击恢复视角。
- 测井道：选择深度字段，并从数值字段中选择最多四条曲线。
- 数据处理：处理结果通常保留原字段并生成派生字段；筛选、降采样和排序会改变当前记录集合或顺序。
- 撤销与恢复：可以撤销最近的数据处理，或恢复到本次载入时的原始数据。

## 安全与隐私

### 静态安全审查结果

本项目于 2026-12-02 进行了源代码静态检查：

- 未发现外部脚本、字体、图片或 CDN 依赖；
- 未发现 `fetch`、XMLHttpRequest、WebSocket 等主动联网请求；
- 未发现硬编码的 API Key、访问令牌、密码或私钥；
- 未发现 `eval`、`new Function`、`document.write` 等动态代码执行方式；
- 用户导入的文件名和字段名在进入动态 HTML 前进行了转义，未发现明显的 DOM XSS 注入路径；
- 文件数据通过浏览器 FileReader 在本地读取，应用本身不会主动上传数据。

这是一项静态检查，不等同于完整的渗透测试或对所有浏览器实现的安全保证。

### 已知风险与使用建议

1. **资源占用**：超大文件可能造成浏览器卡顿或内存不足。建议先对大型数据降采样，尤其避免直接导入行数很大的 JSON 文件。
2. **CSV 公式注入**：来自不可信数据的文本若以 `=`, `+`, `-` 或 `@` 开头，导出 CSV 后可能被部分电子表格软件识别为公式。打开此类 CSV 时，建议使用“文本导入”并禁用公式自动执行。
3. **不可信文件**：虽然数据不会主动上传，但解析超大或结构异常的文件仍可能导致页面无响应。只载入来源可信的数据，并保留原始文件备份。
4. **公开仓库隐私**：上传 GitHub 前，请确认示例数据、截图和压缩包中不含真实井位、生产数据、个人信息、密钥或其他受限资料。

## 发布到 GitHub

当前项目目录中还存在与 GeoViz 无关的压缩包和检查文件。为避免意外上传，请只添加项目需要的文件，不要直接运行 `git add .`。

```powershell
Set-Location D:\cloudefile
git add geoviz.html README.md
git commit -m "Add GeoViz application and documentation"
git branch -M main
git remote add origin https://github.com/你的用户名/geoviz.git
git push -u origin main
```

如果已经配置过远程仓库，可先使用 `git remote -v` 查看，不要重复添加 `origin`。

## GitHub Pages 部署

如果希望项目通过网页地址直接访问，可以将 `geoviz.html` 复制或重命名为 `index.html`，提交后在仓库中打开：

1. `Settings` → `Pages`；
2. Source 选择 `Deploy from a branch`；
3. Branch 选择 `main`，目录选择 `/ (root)`；
4. 保存并等待 GitHub Pages 完成部署。

访问地址通常为：

```text
https://你的用户名.github.io/geoviz/
```

如果保留原文件名而不创建 `index.html`，则页面地址通常需要加上 `/geoviz.html`。

## 推荐的仓库结构

```text
geoviz/
├── geoviz.html
├── README.md
└── index.html       # 可选，用于 GitHub Pages 根地址访问
```

## 项目简介（可用于 GitHub About）

> 单文件、纯前端、可离线运行的地质数据可视化与分析平台，支持 CSV、JSON、LAS 和二进制网格，提供二维图表、三维曲面与点云、测井曲线、统计分析、数据处理及多格式导出。

英文简述：

> A dependency-free, single-file geological data visualization and analysis tool with 2D charts, 3D surfaces and point clouds, well-log tracks, local data processing, and offline export.

## 使用范围说明

GeoViz 适合教学演示、课程作业、数据预览和探索性分析。自动解释与统计结果不应替代专业地质解释、储层评价、工程决策或经过验证的科研流程。

## License

本项目暂未声明开源许可证。在添加许可证之前，默认版权仍归项目作者所有。若计划公开供他人复用，可根据需要选择 MIT、Apache-2.0 或其他合适的许可证。
