# 电影数据科学三部曲 · DS4CI Portfolio

用数据科学方法研究电影的三个项目：**画幅怎样变宽、预告片的声音能否区分类型、怎样用一句话检索电影画面**。

*Three data-science studies of cinema: the evolution of aspect ratios, acoustic clustering of film trailers, and text-to-image retrieval of film stills with OpenCLIP. Notebooks are written in English.*

作者：张一蕃（ZHANG Yifan） · [作品集](https://yifanzhang.dev) · 课程项目（Data Science for Creative Industries）

| 项目 | 数据 | 方法 | 主要结果 |
|---|---|---|---|
| [1. 画幅演变](Project1/DS4CI_P1_AspectRatioTrendsInFilmHistory.ipynb) | 4,374 部电影，1927–2023 | 分段回归、OLS、孤立森林、KDE | 画幅在 1949.5–1960 年间集中变宽 |
| [2. 预告片声音聚类](Project2/DS4CI_P2_UnsupervisedAcousticClusteringOfFilmTrailers.ipynb) | 177 条预告片，4 种类型 | librosa、YAMNet、GMM、随机森林 | 声音能分出两大类，分不清四种类型 |
| [3. 电影画面语义检索](Project3/DS4CI_P3_LightAndShadowInTheSubspace.ipynb) | 677 部电影，6,565 张剧照 | OpenCLIP ViT-H-14、UMAP、Gradio | 可用文字、图片或两者混合检索画面 |

## 1. 画幅演变

![画幅演变的三段回归](docs/aspect-ratio-breakpoints.png)

- 分段回归把历史分成三段。1949.5–1960 年每年变宽 0.041，超过前后两段的 11 倍，与 1950 年代的宽银幕竞争吻合。
- 控制年份和热度后，彩色片的画幅平均比黑白片宽 0.15。
- 数据由 IMDb 技术规格和 Wikidata 合并而成，采集程序支持断点续传。

## 2. 预告片声音聚类

![YAMNet 语义聚类与人工类型的对照](Project2/Pic/phase4_heatmap_failure.png)

- 特征迭代了四轮：全局均值 → 高潮片段 → 动态变化 → YAMNet 1024 维语义向量。
- 用语义向量聚类后，动作片与恐怖片主要落在同一类，歌舞片与爱情片主要落在另一类。
- 随机森林区分四种类型，5 折交叉验证准确率为 55.4% ± 6.5%（随机猜测为 25%）。只靠声音不足以判断类型。

## 3. 电影画面语义检索

- 输入“高反差明暗对照、深重阴影”这类描述，直接返回匹配的电影画面。
- 支持“图片 + 文字”混合检索，例如在一张参考图上叠加“明亮粉彩”。
- 预处理保留原始画幅，不裁切构图；BF16 与 FP32 特征的余弦相似度为 0.9998，显存占用约减半。
- 下载后用浏览器打开 [`aesthetic_galaxy_map.html`](Project3/cinematography_database/aesthetic_galaxy_map.html)，可以浏览全部画面的分布图。

## 运行

每个项目有独立的依赖文件，建议分别建环境：

```bash
cd Project1
pip install -r requirements.txt
jupyter lab
```

- 仓库已附处理好的数据，不必重新采集。
- 项目 2 重新采集时，需要自备 TMDB API key。
- 项目 3 建议使用 NVIDIA 显卡；仓库附有提取好的特征，不含剧照原图。

## 数据来源与许可

代码采用 [MIT 许可证](LICENSE)。数据来自 IMDb、Wikidata、Wikipedia、TMDB 和 FilmGrab，影片素材的版权归原权利人所有，仅用于课程研究。
