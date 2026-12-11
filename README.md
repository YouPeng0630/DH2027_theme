# DH2027 Theme Analysis

We compare themes assigned by human readers with theme labels in poetry website metadata. For this DH2027 study, we examine which themes are most common within each poet group and how these patterns differ between the two sources.

## Results

The four tables in [results/](results/) offer two ways to look at the comparison:

- **Theme frequency** ([human](results/human_theme_ranked.csv), [website](results/web_theme_ranked.csv)): which themes occur most often within each group, ranked by percentage.
- **Difference from General** ([human](results/human_theme_relative.csv), [website](results/web_theme_relative.csv)): which themes occur more or less often in each group than in the General comparison group.


## How themes are counted

Annotations and website metadata are matched by poem ID (`poem_uuid`). The analysis compares `AA`, `APA-AA`, `LXA`, `NA`, and General, which is labeled `OTHERS` in the input data.

Human counts average the available annotators' selections for each poem. If two of three annotators select *nature*, that poem contributes two-thirds to the human count for that theme. Website labels count once per theme per poem. Percentages use 70 poems per group; because poems can have several themes, percentages need not sum to 100%.

The relative tables are restricted to the 50 themes listed in `LABELCOLS` in the analysis script. The frequency rankings retain all observed labels.

