# データの入出力
## read.vpa
- csv形式のVPAの結果のデータを将来予測や管理基準値計算に使うvpaデータに加工する
- csvファイルのフォーマットは [こちら](vpa.csv)

# パラメータ推定
## fit.SRregime
- 再生産関係を複数のレジームに分ける．使い方はhelp(fit.SRregime)参照


# グラフの作成
## plot_vpa 
複数のVPA結果の比較

```
data(res_vpa)
res_vpa2 <- res_vpa
res_vpa2$naa <- res_vpa2$naa*1.2
plot_vpa(list(res_vpa, res_vpa2))
```
<img src="https://github.com/ichimomo/frasyr/wiki/img/plot_vpa_example.png" width="600pt">

## compare_eq_stat
平衡状態における各種統計量のx軸,y軸上へのプロット

```
data(res_MSY_HSL1)
data(res_MSY_HSL2)
MSY_list <- tibble::lst(res_MSY_HSL1, res_MSY_HSL2)
# 縦軸を漁獲量、横軸をFの大きさ
g1 <- compare_eq_stat(MSY_list,x_axis_name="fmulti",y_axis_name="catch.mean")
# 縦軸を漁獲量、横軸をFの大きさ(縦軸の最大を1にそろえる)
g1 <- compare_eq_stat(MSY_list,x_axis_name="fmulti",y_axis_name="catch.mean",is.scale=TRUE)
# 縦軸を親魚量にする
g2 <- compare_eq_stat(MSY_list,x_axis_name="fmulti",y_axis_name="ssb.mean")
# 縦軸を加入量
g3 <- compare_eq_stat(MSY_list,x_axis_name="fmulti",y_axis_name="rec.mean")
gridExtra::grid.arrange(g1,g2,g3,ncol=1)
```

<img src="https://github.com/ichimomo/frasyr/wiki/img/compare_MSY_example1.png" width="600pt">

## compare_MSY
MSY管理基準値のプロット（x軸は親魚量、y軸は漁獲の強さ）

```
data(res_MSY_HSL1)
data(res_MSY_HSL2)
MSY_list <- tibble::lst(res_MSY_HSL1, res_MSY_HSL2)
compare_MSY(list(res_MSY, res_MSY))

```

<img src="https://github.com/ichimomo/frasyr/wiki/img/compare_MSY_example2.png" width="600pt">

## compare_future_performance
短期的将来予測の結果におけるパフォーマンスを比較するグラフを出力する

```
data(res_futures) # res_future_0.8HCR and res_future_curernt がロードされる
data(res_MSY)
data(res_vpa)
graph_all <- compare_future_performance(lst(res_future_0.8HCR,res_future_current),
          res_vpa,res_MSY)
graph_all[[1]] # 平均親魚量、目標を上回る確率、平均漁獲量、限界を上回る確率のグラフ

## res_futureがMSEからの返り値の場合
# graph_all <- compare_future_performance(lst(res_future_0.8HCR,res_future_current),
#          res_vpa,res_MSY, is_MSE=TRUE)  
# graph_all[[1]] # 平均親魚量、目標を上回る確率、平均漁獲量、限界を上回る確率のグラフ
# graph_all[[2]] # ABCなどのbias

```

## compare_SRfit

```
data(res_sr_HSL1)
data(res_sr_HSL2)

(g1 <- compare_SRfit(list(HSL1=res_sr_HSL1, HSL2=res_sr_HSL2),
                     biomass.unit=1000, number.unit=1000))
```

<img src="https://github.com/ichimomo/frasyr/wiki/img/SRplot.png" width="300pt">

### そのほか、従来からある作図関数のリスト
- plot.future(将来予測の結果) ; 単一の将来予測の結果をとりあえずプロットするための関数
- plot.futures(将来予測の結果のリスト)；複数の将来予測の結果を比較するための関数
- plot_futures(VPA結果, 将来予測の結果のリスト)；VPAの結果を示しつつ、複数の将来予測の結果を比較するための関数

--- 

frasyr_tool群の全体説明は[こちら](https://ichimomo.github.io/main/)
