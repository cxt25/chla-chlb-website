# 全国叶绿素a/b含量反演数据产品

> 基于改进RROSAIL模型的全国叶绿素a与叶绿素b含量反演 — 论文支撑材料

## 网站结构

```
chla-chlb-website/
├── index.html                          ← 首页（标题+简介+两个入口）
├── .nojekyll                          ← 必须保留，跳过Jekyll构建
├── _config.yml
├── README.md
├── css/
│   └── style.css
├── pages/
│   └── code.html                      ← 代码下载页（3个模块）
└── data/
    ├── chla_chlb_national.csv         ← 全国反演结果（3000行示例）
    ├── code_satellite_correction.zip  ← ① 卫星数据校正代码
    ├── code_improved_prosail.zip      ← ② 改进PROSAIL模型代码
    └── code_lut_inversion.zip         ← ③ LUT查找表反演代码
```

## 部署（GitHub Pages）

```bash
# 推送所有文件到 main 分支根目录
git add .
git commit -m "init website"
git push

# Settings → Pages → Source: main → Save
```

⚠️ 确保 `.nojekyll` 文件已上传（空文件，告诉GitHub不要Jekyll构建）

## 替换为你的真实数据

| 文件 | 替换方式 |
|---|---|
| `data/chla_chlb_national.csv` | 用你的真实反演结果覆盖，保持列名一致：`pixel_id,longitude,latitude,province,date,chl_a,chl_b,chl_a_b_ratio,lai,rmse,quality_flag` |
| `data/code_satellite_correction.zip` | 把你真实的卫星预处理代码打包替换 |
| `data/code_improved_prosail.zip` | 把你真实的改进PROSAIL模型代码打包替换 |
| `data/code_lut_inversion.zip` | 把你真实的LUT反演代码打包替换 |

CSV 字段说明：
- `pixel_id` — 像元编号
- `longitude/latitude` — WGS84经纬度(°)
- `chl_a/chl_b` — 叶绿素a/b含量(μg/cm²)
- `chl_a_b_ratio` — Chl-a/b比值
- `lai` — 叶面积指数
- `rmse` — 像元级反演不确定性
- `quality_flag` — 0=优,1=良,2=可疑

## License

数据：CC BY-NC-SA 4.0 · 代码：MIT