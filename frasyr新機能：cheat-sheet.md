# fraysrで実装された新しい機能（特に可視化関数）を宣伝するためのwiki

## plot_vpa 
複数のVPA結果の比較

```
data(res_vpa)
res_vpa2 <- res_vpa
res_vpa2$naa <- res_vpa2$naa*1.2
plot_vpa(list(res_vpa, res_vpa2))
```
<img src="https://github.com/ichimomo/frasyr/wiki/img/plot_vpa_example.png" width="600pt">
