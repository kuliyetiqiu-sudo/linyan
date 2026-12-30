# 临研小助手 · 网页版 v3.0

CRA / CRC / 医学人员临研速查工具（静态单页，离线数据已打包进页面）。

- CTCAE 分级查询 · 禁用药反查 · 病理报告解读 · 法规（GCP / 核查要点 / 机构检查 127 项 / ICH E6(R3) / 必备文件 53 项）
- TNM 分期 + 诊断标准 · CSCO 方案 · RECIST · 医学公式 / 单位换算 · 临床日历 / 日期差
- SAE 台账 · 常用网站导航（跳系统浏览器）

## 使用

直接用浏览器打开 `index.html` 即可；电脑端建议 Chrome / Edge。

## 部署（GitHub Pages）

仓库 Settings → Pages → Source 选 `Deploy from a branch`，Branch 选 `main` / `/ (root)`，保存后访问：

`https://<你的用户名>.github.io/<仓库名>/`

## 与 App 版差异

| 功能 | 网页版 | App 版 |
|---|---|---|
| 查询 / 计算 / 法规 / 日历 / 台账 | 完整 | 完整 |
| 导出 Excel | 浏览器下载 | 保存到手机 |
| 化验单 / 病程拍照识别 | 不支持（可粘贴文本分级） | PaddleOCR |
| SAE 本地通知 | 仅页面打开时提醒 | 系统通知 |

数据截止：CTCAE v6.0 中文翻译版；E6(R3) 为要点译本，正式引用请以原文为准。
