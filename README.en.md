[中文](README.md) | **English**

# DS4CI Portfolio · Three Data-Science Studies of Cinema

Three projects that study film with data science: **how aspect ratios widened, whether sound alone can tell trailer genres apart, and how to find film stills with a single sentence.**

By Yifan Zhang · [Portfolio](https://yifanzhang.dev/en/) · Coursework for Data Science for Creative Industries; notebooks are in English

| Project | Data | Main result |
|---|---|---|
| [1. Aspect ratios](Project1/DS4CI_P1_AspectRatioTrendsInFilmHistory.ipynb) | 4,374 films, 1927–2023 | Most of the widening happened between about 1950 and 1960 |
| [2. Trailer sound](Project2/DS4CI_P2_UnsupervisedAcousticClusteringOfFilmTrailers.ipynb) | 177 trailers, 4 genres | Sound suggests two loose groups, but cannot tell the four genres apart |
| [3. Film still retrieval](Project3/DS4CI_P3_LightAndShadowInTheSubspace.ipynb) | 6,565 stills, 659 film titles | Stills can be searched by text, by image or by both together |

## 1. Aspect ratios

![Three-segment regression of aspect ratio over time](docs/aspect-ratio-breakpoints.png)

- **A concentrated change.** Piecewise regression splits the history into three periods. From 1949.5 (a model-estimated breakpoint) to 1960, the ratio grew by 0.041 a year, more than 11 times the rate before or after. This matches the widescreen competition of the 1950s.
- **Colour films are wider.** After controlling for year and popularity, the aspect ratio of colour films is on average 0.15 higher than that of black-and-white films.
- **Method.** IMDb technical specifications merged with Wikidata; piecewise regression, OLS and isolation forest.

## 2. Trailer sound

![YAMNet clusters compared with labelled genres](Project2/Pic/phase4_heatmap_failure.png)

- **Two loose groups.** With four clusters, about 60% of action and horror trailers share one cluster, and about 50–60% of musicals and romances share another. The rest are mixed.
- **The four genres cannot be told apart reliably.** A random forest reaches 55.4% ± 6.5% accuracy in 5-fold cross-validation. That beats the 25% expected by chance, but sound alone is not enough to identify genre.
- **Method.** Audio features went through four iterations, ending with 1024-dimensional YAMNet embeddings, reduced with UMAP and clustered with K-Means.

## 3. Film still retrieval

- **Search by text.** Enter a description such as "high contrast chiaroscuro, deep shadows" to get matching stills.
- **Combine image and text.** Add words such as "bright pastel" to a reference image.
- **Method.** OpenCLIP ViT-H-14 features, extracted at the original aspect ratio so the composition is not cropped; the interface is built with Gradio.
- **See the map.** Download [`aesthetic_galaxy_map.html`](Project3/cinematography_database/aesthetic_galaxy_map.html) and open it in a browser to see how all the stills are distributed, with film details.

## Getting started

Each project has its own dependencies, so use a separate environment for each. For Project 1:

```bash
cd Project1
pip install -r requirements.txt jupyterlab
jupyter lab
```

- **Project 1.** Processed data is included, so it runs as is.
- **Project 2.** Features from the first three iterations and the trailer links are included. To re-run the last iteration, download the trailer audio first. Rebuilding the film list needs your own TMDB API key.
- **Project 3.** Extracted features are included, but the original stills are not, so the search interface and the map show no images. An NVIDIA GPU is recommended.

## Data sources and licence

The code is released under the [MIT License](LICENSE). Data comes from IMDb, Wikidata, Wikipedia, TMDB and FilmGrab. Film material remains the copyright of its owners and is used for coursework research only.
