# director-mvp-browser

纯静态版 `AI-Director MVP` 浏览器。

目标：
- 可公网静态部署
- 不依赖任何后端 API
- 不依赖 IAP viewer
- 通过浏览器本地加载：
  - 原始视频文件
  - 结果 zip 包

## 输入

页面需要两个输入：

1. 原始视频文件
2. 结果 zip 包

zip 包建议至少包含：

- `editor_index.json` 或 `index.json`
- `template_outputs/template_match_analysis.json`
- `template_outputs/mvp-01/mvp-01.mp4`
- `template_outputs/mvp-02/mvp-02.mp4`
- `template_outputs/mvp-03/mvp-03.mp4`

推荐额外包含：

- `template_outputs/*/edl.json`
- `frames/`
- `highlight_clips/`

## 当前能力

- Step 1：分段理解与高光展示
- Step 2：Embedding 封存展示
- Step 3：骨架分析与决策
- Step 4：剪辑合成与 EDL

## 限制

- 公网静态版不提供在线 embedding 检索
- Step 2 仅做封存说明和归档元数据展示
- 使用 `JSZip` CDN 解析 zip 包

## 本地启动

```bash
cd /mnt/aigc_image/chengwei/Projects/director-mvp-browser
python3 -m http.server 8080
```

打开：

```text
http://127.0.0.1:8080
```
