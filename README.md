**中文** | [English](README.en.md)

# DS4CI Portfolio · 电影数据科学三项研究

用数据科学研究电影的三个项目：**画幅怎样变宽、预告片的声音能否区分类型、怎样用一句话检索电影画面。**

作者：张一蕃 · [作品集](https://yifanzhang.dev) · 课程项目（Data Science for Creative Industries），笔记本正文为英文

| 项目 | 数据 | 主要结果 |
|---|---|---|
| [1. 画幅演变](Project1/DS4CI_P1_AspectRatioTrendsInFilmHistory.ipynb) | 4,374 部电影，1927–2023 | 画幅在约 1950–1960 年间集中变宽 |
| [2. 预告片声音聚类](Project2/DS4CI_P2_UnsupervisedAcousticClusteringOfFilmTrailers.ipynb) | 177 条预告片，4 种类型 | 声音大致偏向两组，分不清四种类型 |
| [3. 电影画面语义检索](Project3/DS4CI_P3_LightAndShadowInTheSubspace.ipynb) | 6,565 张剧照，659 个片名 | 可用文字、图片或两者混合检索画面 |

## 1. 画幅演变

![画幅演变的三段回归](docs/aspect-ratio-breakpoints.png)

- **集中变宽**：分段回归把历史分成三段。1949.5–1960 年间（起点为模型估计值），宽高比平均每年增加 0.041，增速是前、后两段各自的 11 倍以上，与 1950 年代的宽银幕竞争吻合。
- **彩色片更宽**：控制年份和热度后，彩色片的宽高比平均比黑白片大 0.15。
- **方法**：合并 IMDb 技术规格和 Wikidata 数据，使用分段回归、OLS 和孤立森林。

## 2. 预告片声音聚类

![YAMNet 语义聚类与人工类型的对照](Project2/Pic/phase4_heatmap_failure.png)

- **大致偏向两组**：设定为 4 个簇时，约六成的动作片和恐怖片集中在同一簇，约五到六成的歌舞片和爱情片集中在另一簇，其余混在一起。
- **分不清四类**：随机森林的 5 折交叉验证准确率为 55.4% ± 6.5%，高于随机猜测的 25%，但只靠声音不足以判断类型。
- **方法**：声音特征迭代四轮。最后一轮采用 YAMNet 的 1024 维语义向量，经 UMAP 降维后用 K-Means 聚类。

## 3. 电影画面语义检索

- **文字检索**：输入英文描述，例如 “high contrast chiaroscuro, deep shadows”（高反差明暗、深重阴影），返回匹配的电影画面。
- **混合检索**：可以用参考图加一段英文描述一起检索，例如 “bright pastel”（明亮粉彩）。
- **方法**：用 OpenCLIP ViT-H-14 提取特征，保留原始画幅，不裁切构图；界面用 Gradio 搭建。
- **查看分布图**：下载 [`aesthetic_galaxy_map.html`](Project3/cinematography_database/aesthetic_galaxy_map.html)，用浏览器打开，可查看全部画面的分布和影片信息。

## 运行

三个项目的依赖各自独立，建议分别建环境。以项目 1 为例：

```bash
cd Project1
pip install -r requirements.txt jupyterlab
jupyter lab
```

- **项目 1**：已附处理好的数据，可直接运行。
- **项目 2**：已附前三轮特征和预告片链接。重跑最后一轮需先下载预告片音频；重建片单需自备 TMDB API key。
- **项目 3**：已附提取好的特征，不含剧照原图，因此检索界面和分布图不显示图片。建议使用 NVIDIA 显卡。

## 数据来源与许可

代码采用 [MIT 许可证](LICENSE)。数据来自 IMDb、Wikidata、Wikipedia、TMDB 和 FilmGrab；影片素材的版权归原权利人所有，仅用于课程研究。
