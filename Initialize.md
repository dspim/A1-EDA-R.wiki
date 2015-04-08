## 環境設定

### 作業系統

- Mac OS X
- Ubuntu

### R

- R 3.1.2

### 安裝需要套件

```r
# 可略過，設定預設CRAN
# options(repos = c("http://cran.csie.ntu.edu.tw/"))
install.packages(c(
  "devtools",
  "knitr",
  "wordcloud",
  "RColorBrewer",
  "ggplot2",
  "xtable",
  "magrittr",
  "data.table",
  "broom",
  "dplyr",
  "pander"))
library(devtools)
install_github("ramnathv/slidify")
install_github("dspim/slidifyLibraries")
install_github("wush978/ckanr")
install_github("dpsim/DSPCkan")
```

## 下載資料

```r
library(DSPCkan)
download_course_materials("a1course")
```

請參考[DSPCkan的README](https://github.com/dspim/DSPCkan/blob/master/README.md)來下載資料

## 編譯

```sh
make
```