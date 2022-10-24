最新のコードはこちら　https://github.com/ichimomo/frasyr_tool/tree/YR2022/SRcheck　になります

-   [事前準備](#事前準備)
-   [通常の再生産関係（レジームなし）](#通常の再生産関係レジームなし)
    -   [再生産関係の推定](#再生産関係の推定)
    -   [結果の出力と図示](#結果の出力と図示)
    -   [推定値の収束の有無や最適解に達しているかをチェック](#推定値の収束の有無や最適解に達しているかをチェック)
    -   [残差の分布のチェック](#残差の分布のチェック)
    -   [残差の自己相関のチェック](#残差の自己相関のチェック)
    -   [スティープネス](#スティープネス)
    -   [ブートストラップ](#ブートストラップ)
    -   [ジャックナイフ](#ジャックナイフ)
    -   [プロファイル尤度](#プロファイル尤度)
    -   [パラメータ間相関](#パラメータ間相関)
-   [レジームありの再生産関係](#レジームありの再生産関係)
    -   [再生産関係の推定](#再生産関係の推定-1)
    -   [結果の出力と図示](#結果の出力と図示-1)
    -   [推定値の収束の有無や最適解に達しているかをチェック](#推定値の収束の有無や最適解に達しているかをチェック-1)
    -   [残差の分布のチェック](#残差の分布のチェック-1)
    -   [残差の自己相関のチェック](#残差の自己相関のチェック-1)
    -   [スティープネス](#スティープネス-1)
    -   [ブートストラップ](#ブートストラップ-1)
    -   [ジャックナイフ](#ジャックナイフ-1)
    -   [プロファイル尤度](#プロファイル尤度-1)
    -   [パラメータ間相関](#パラメータ間相関-1)
-   [複数の再生産関係についてまとめてモデル診断](#複数の再生産関係についてまとめてモデル診断)

再生産関係の診断の手順を紹介します  
診断の手法としては  
- 収束しているかや大域解かのチェック - 残差の確率分布のチェック -
残差の自己相関のチェック - スティープネス - ブートストラップ - ジャックナイフ -
プロファイル尤度 - パラメータ間相関 
の8種類を実装しています  
通常の再生産関係にも、レジーム分けをした再生産関係にも適用できます

事前準備
--------

frasyrのインストール・読み込み

``` r
# devtools::install_github('ichimomo/frasyr@dev')
library(frasyr)
```

vpaデータの読み込み

``` r
library(stringr)
data(res_vpa)
```

SRデータ(year,SSB,R,weight)の作成

``` r
SRdata <- get.SRdata(res_vpa,weight.year=0)
```
- weight.yearでres_vpaオブジェクトから再生産関係を推定するのに使う期間を指定します
- これを0とすると、res_vpaオブジェクトにある全ての期間を利用して再生産関係を推定します


通常の再生産関係（レジームなし）
--------------------------------

まず、レジームを考慮しない通常の再生産関係についての診断について説明します

### 生物パラメータオブジェクトの作成
- 再生産関係の推定をするfit.SR関数にある引数bio_parに生物パラメータをいれるため、まずderive_biopar関数でbio_parオブジェクトを作成します
- これは後述のスティープネスを算出するために必須です
- ここではres_vpaに収められている入力の最終年をつかいます

``` r
h_year <- max(res_vpa$input$rec.year)
bio_par <- derive_biopar(res_vpa,derive_year=h_year)
```

### 再生産関係の推定

ここではHS再生産関係の①L2で自己相関ナシ、②L1で自己相関あり、③L1で自己相関を外側推定、④L2で自己相関を内側推定の4つのモデルを検討します

``` r
resL2 = fit.SR(SRdata, SR = "HS", method = "L2", out.AR = FALSE, AR = 0, bio_par=bio_par)
resL1 = fit.SR(SRdata, SR = "HS", method = "L1", out.AR = FALSE, AR = 0, bio_par=bio_par)
resL1outer = fit.SR(SRdata, SR = "HS", method = "L1", out.AR = TRUE, AR = 1, bio_par=bio_par)
resL2inner = fit.SR(SRdata, SR = "HS", method = "L2", out.AR = FALSE, AR = 1, bio_par=bio_par)
```

### 結果の出力と図示

-   `out.SR`で結果をtxtファイルに出力できます
-   例として④を使用します

``` r
out.SR(resL2inner, filename = "L2inner")
```

-   プロットには`SRplot_gg`が使えます

``` r
(g1 = SRplot_gg(resL2inner))
```

![](Diagnostics-for-Stock-Recruitment-Relationships_files/figure-markdown_github/estSR-no_regime-plot-1.png)

``` r
ggsave_SH(g1, file = "SRcurve.png")
```

### 推定値の収束の有無や最適解に達しているかをチェック

-   `check.SRfit`という関数を使って、適切な推定値が得られているかを診断できます  
-   ①収束しているか (convergence)  
-   ②ヘッセ行列 (Hessian) の対角成分が正定値 (positive definite)
    になっているか  
-   ③境界条件（HSの場合SSBの両端、それ以外の場合直線関係や極端に強い密度依存関係）に達しているか  
-   ④対数尤度が大域解 (global optimum) に 達しているか  
-   ⑤大域的最適解をもつパラメータがひとつに決まるかどうか（④で大域解が出られている場合のみ）  
-   **赤字でメッセージが表示された場合、問題がある可能性があります**
-   この例のように、**HSでL1を使う場合、大域解にたどり着いていなかったり、尤度が全く同じ解が複数得られることがあります**  
-   output = TRUEで結果を出力
-   SR=BH,RIにおいて推定で収束してもパラメータbが非常に小さい値をとる場合、得られているデータの範囲で直線的な関係となっていて再生産関係として不適切であることがあります

``` r
check_L2 = check.SRfit(resL2, output = TRUE, filename = "check_L2")
```

    Successful convergence 
    Hessian successfully having positive definite 
    Parameters not reaching boundaries (successful) 
    Successfully achieving the global optimum 
    Parameters successfully achieving the single solution 

``` r
check_L1 = check.SRfit(resL1, output = TRUE, filename = "check_L1")
```

    Successful convergence 
    Hessian successfully having positive definite 
    Parameters not reaching boundaries (successful) 
    Successfully achieving the global optimum 

    Different parameter values achieving the global optimum

### 残差の分布のチェック

-   `check.SRdist`という関数を使って、残差の分布が仮定にあっているかをチェックできます  
-   図が3つ出力され、左が標準化された（標準偏差で割られた）残差のヒストグラムで赤い線が標準正規分布を表します。右上のSWはShapiro-Wilk検定により、残差が正規分布に従っているかを検定したときのP値です。右上のKSはKolmogorov-Smirnov検定により、残差が正規分布に従っているかを検定したときのP値です。どちらも、帰無仮説は「正規分布に従っている」です  
-   真ん中は残差の累積確率密度のヒストグラムを示しており、理論的には0\~1の一様分布に従うので、このヒストグラムが大きく凸凹しているようだと仮定した確率分布と合致していないことになります  
-   右も累積確率密度を0\~1の一様分布と仮定したときのQQプロットで、線は理論値を表しており、この線から外れていないほうがよいということになります。注意すべき点は、このQQプロットは一様分布を仮定しているので、**端は線の載りやすく、中心付近が外れやすい**ことです。つまり、`qqnorm`等で出力される正規分布を仮定したQQプロットとは単純な比較はできません。これも、L1と比較するためにこういう処理をしています

``` r
check.SRdist(resL2)
```

![](Diagnostics-for-Stock-Recruitment-Relationships_files/figure-markdown_github/resid_dist0-1.png)

`output=TRUE`とすれば、pngファイルが出力され、保存されます

``` r
check.SRdist(resL2, output = TRUE, filename = "ResidDistCheck_L2")
```

-   L1を使う場合も同様の図が描かれますが、左の図に青い点線がプロットされます。これはラプラス分布を表しており、L1の場合の尤度はラプラス分布を使って計算されるため示してあります。右上のKS
    (Kolmogorov-Smirnov検定)
    のP値もラプラス分布との一致性を検定しています。SWの方は正規分布にのみ適用できる検定なので、正規分布との一致性を検定しています。L1推定の場合は正規分布を仮定しているわけではないので、この値は参考程度でいいと思います  
-   真ん中と右の図は、ラプラス分布を仮定したときの累積確率密度のヒストグラムとQQプロットになります

``` r
check.SRdist(resL1)
```

![](Diagnostics-for-Stock-Recruitment-Relationships_files/figure-markdown_github/resid_dist2-1.png)

自己相関を外側推定した場合にはファイルが2つ出力され、1つ目が再生産関係の推定、2つ目が自己相関の推定における残差です。しがたって、1枚目の出力は上と同じになります。自己相関の推定は`method`がL1/L2によらず正規分布を仮定しています

``` r
check.SRdist(resL1outer)
```

![](Diagnostics-for-Stock-Recruitment-Relationships_files/figure-markdown_github/resid_dist3-1.png)![](Diagnostics-for-Stock-Recruitment-Relationships_files/figure-markdown_github/resid_dist3-2.png)

自己相関を内側で推定した場合には再生産関係と自己相関係数を同時に推定するので、自己相関を除いた残差に対する図が出力されます

``` r
check.SRdist(resL2inner)
```

![](Diagnostics-for-Stock-Recruitment-Relationships_files/figure-markdown_github/resid_dist4-1.png)

### 残差の自己相関のチェック

-   残差の自己相関を事後的に推定するための関数`calc.residAR`を作りました。`fit.SR`の`out.AR`オプションとやっていることは同じですが、AICの差だけではなく尤度の値やAICc等の値も取り出せます  
-   後述しますが、`fit.SRregime`でも外側で自己相関を推定できます  
-   `output=TRUE`で結果をテキストファイルに出力します
    **※このチェックは必須ではないです**

``` r
outer1 = calc.residAR(resL1, output = TRUE, filename = "residARouter")
rbind(outer1$pars, resL1outer$pars)
```

               a        b       sd        rho
    1 0.02786598 53372.54 0.259883 0.02080394
    2 0.02786598 53372.54 0.259883 0.02080394

``` r
c(diff(outer1$AIC), diff(resL1outer$AIC.ar))
```

       AR(1)        1 
    1.986945 1.986945 

``` r
outer1$AICc
```

       AR(0)    AR(1) 
    6.441233 8.729765 

-   `autocor.plot`は残差の自己相関に関するプロットを3つ出力します。左は再生産関係との残差の時系列を表しており、赤い線は平滑化された曲線です。この線が0から外れていると残差がホワイトノイズではなく、トレンドがあると言えます  
-   真ん中はラグを1,2,3,…年と増やした場合の自己相関係数を表しています。青い線は95％信頼区間を示しています。1年のラグで有意なときは自己相関の推定を検討したほうがよいと考えられます  
-   右側はLjung-Box検定におけるP値です。Ljung-Box検定の帰無仮説は「ラグが1\~mまでの全ての自己相関が0である」であり、対立仮説は「ラグ1から
    mまでの自己相関のうち、少なくとも一つが0でない」となります (参考:
    <a href="https://to-kei.net/time-series-analysis/hypothesis-testing/" class="uri">https://to-kei.net/time-series-analysis/hypothesis-testing/</a>
    )。赤点で表示される箇所が有意となります

``` r
autocor.plot(resL1outer)
```

![](Diagnostics-for-Stock-Recruitment-Relationships_files/figure-markdown_github/resid_AR1-1.png)

上は**再生産関係との残差**についてチェックをしましたが、**自己相関を推定した後での残差**についても、`use.resid=2`とすれば同様の図を描くことができます
(デフォルトは`use.resid=1`)。

``` r
autocor.plot(resL1outer, use.resid = 2)
```

![](Diagnostics-for-Stock-Recruitment-Relationships_files/figure-markdown_github/resid_AR2-1.png)

`output=TRUE`とすればpngファイルが出力されます

``` r
autocor.plot(resL1outer, output = TRUE, filename = "devianceAR")
autocor.plot(resL1outer, use.resid = 2, output = TRUE, filename = "residAR")
```

### スティープネス

-   SR=BH,RIにおいて、F=0の時の初期資源量から理論上求められる加入量R0に対する、0.2B0の時の加入量Rの比であるスティープネスhが計算されます
-   SR=BHでは　h = (a 0.2 SB0 / (1 + b 0.2 SB0) ) / R0 = a 0.2SPR0/( (1 + b 0.2B0))　となります
-   SR=RIでは　h = a 0.2 SB0 exp (-b 0.2 SB0) / R0 = a 0.2SPR0 exp (-b 0.2B0)　となります
-   スティープネスは再生産モデルの密度補償効果の程度を示します。0.2から1の間の値を取り、0.2の時は密度補償効果がないことを、1の時は親魚量に関わらず一定の加入量が得られることを意味します
-   また、SR=HSのときはPunt et al. (2014)[https://doi.org/10.1093/icesjms/fst162]に従い、　h= 1 - b/SB0　と定義します
-   derive_biopar関数で作成したbio_parオブジェクトをfit.SR関数の引数に入れてあれば、fit.SR関数の戻り値オブジェクトに格納されています
-   スティープネスhのみならず、SPR0、SB0、R0、B0も出力できます

```{r,warning=FALSE}
resL2$steepness$h
[1] 0.8951634
resL2$steepness
      SPR0      SB0       R0       B0         h
1 330.4307 491083.1 1486.191 595601.7 0.8951634
```

-   スティープネスの値から十分な密度補償効果があると考えられる

### ブートストラップ

-   `boot.SR`には3種類のブートストラップ方法を実装しており、うち2つが残差のブートストラップで、残り一つがデータのブートストラップです。残差ブートストラップには、パラメトリックとノンパラメトリックの2つあります
-   残差のパラメトリックブートストラップは、`fit.SR`の`pars$sd`を標準偏差とする正規分布からランダムに乱数を発生させ、予測値からのずれを加えて加入量のブートストラップデータを生成し、再推定しています  
-   残差のパラメトリックブートストラップは`method="p"`で実行可能で、図のプロットには`bootSR.plot`を使用する  
-   ここでは100回でやっていますが、最終的に使用する予定の再生産関係には数を増やしたほうがよいと思われます（500回とか1000回）
-   自己相関を推定していない場合は最後のrhoの図は表示されません
-   fit.SRの引数にbio_parを入れてスティープネスを計算した場合、SB0、R0、B0、hの図も出力されます
-   図の出力bootSR.plotのオプションoutput=Tとすると、各パラメータのヒストグラムが出力されます
-   図の出力bootSR.plotのオプションggplt=Tとすると、ヒストグラムはggplotで描画されます(output=Tの時のみ有効)

``` r
boot.res1 = boot.SR(resL1outer, n = 100, method = "p")
bootSR.plot(boot.res1)
bootSR.plot(boot.res1,output=T,ggplt=T)
```

![](Diagnostics-for-Stock-Recruitment-Relationships_files/figure-markdown_github/boot1-1.png)![](Diagnostics-for-Stock-Recruitment-Relationships_files/figure-markdown_github/boot1-2.png)

-   残差のノンパラメトリックブートストラップは残差の確率分布を仮定せず、残差を重複ありでリサンプリングして、加入量のブートストラップデータを生成します  
-   確率分布を仮定しないので、L1とL2を比較する場合にはパラメトリックよりもこちらの方がよいかもしれません  
-   ノンパラメトリックブートストラップは`method="n"`で行います

``` r
boot.res2 = boot.SR(resL1outer, n = 100, method = "n")
bootSR.plot(boot.res2)
```

![](Diagnostics-for-Stock-Recruitment-Relationships_files/figure-markdown_github/boot2-1.png)![](Diagnostics-for-Stock-Recruitment-Relationships_files/figure-markdown_github/boot2-2.png)

-   データのブートストラップはデータを重複ありでリサンプリングしたデータを使用して、再生産関係の再推定を行います  
-   親魚量データもリサンプリングにより変化するため、親魚量の不確実性も考慮されることになります  
-   親魚量データに偏りがあったり、データ数が少なかったり、あるデータ点に推定値が大きく依存している場合はバイアスや不確実性が大きくなりやすいと思われます
-   データブートストラップは`method="d"`で行います  
-   自己相関を内部推定している場合には、厳密にはこの手法でいいのか、改善できるかすべきかは検討中です  
-   **残差ブートストラップを基本として、データのブートストラップはオプションで参考程度でよいと思います**

``` r
boot.res3 = boot.SR(resL1outer, n = 100, method = "d")
bootSR.plot(boot.res3)
```

![](Diagnostics-for-Stock-Recruitment-Relationships_files/figure-markdown_github/boot3-1.png)![](Diagnostics-for-Stock-Recruitment-Relationships_files/figure-markdown_github/boot3-2.png)

図を画像ファイルとして保存する場合は`output=TRUE`とします

``` r
bootSR.plot(boot.res1, filename = "para_boot", output = TRUE)
bootSR.plot(boot.res2, filename = "nonpara_boot", output = TRUE)
bootSR.plot(boot.res3, filename = "data_boot", output = TRUE)
```

### ジャックナイフ

-  データを一点ずつ除いて再推定し、各データが与える影響を評価します
-  自己相関ありのジャックナイフが有効なのは同時推定の場合のみ（1年分をmissingにした場合の尤度を計算して最適化しています）になっています

``` r
jack1 = jackknife.SR(resL1outer, is.plot = TRUE)
```

![](Diagnostics-for-Stock-Recruitment-Relationships_files/figure-markdown_github/jack1-1.png)![](Diagnostics-for-Stock-Recruitment-Relationships_files/figure-markdown_github/jack1-2.png)

図を画像ファイルとして保存する場合：

``` r
jack1 = jackknife.SR(resL1outer, output = TRUE, is.plot = TRUE)
```

### プロファイル尤度

-   再生産関係のパラメータa,bを変化させたときの尤度を計算し、点推定値以外に、尤度が高くなっている山が無いかをチェックします
-   自己相関を内部推定している場合はa,bを固定して尤度が最も高くなる自己相関係数rhoを推定しています
    　
-   HSで自己相関を内部推定すると複数の山が現れることが知られていますので、HSや自己相関の内部推定を検討する場合は重要な診断となります

``` r
prof1 = prof.likSR(resL1outer)
```

![](Diagnostics-for-Stock-Recruitment-Relationships_files/figure-markdown_github/proflik1-1.png)

図を保存する場合:

``` r
prof1 = prof.likSR(resL2inner, output = TRUE)
```

### パラメータ間相関

-   パラメータa, bの値がどれだけ相関を持つか、相関係数を算出します
-   パラメータa, b間の相関が強いと推定が不安定になっている可能性があります
-   check.SRfitで収束が安定しなかったり、尤度プロファイルを出力した時に推定値が山の頂点になっていない場合に相関をチェックしてください
-   SR関係をプロットして、原点からmax(SSB)まで直線的な関係があると不安定な傾向があります

```{r,warning=FALSE}
res_corSR <- corSR(resSR=resL1)
res_corSR$cor[1,2]
[1] 7.911588e-06
```

-   相関係数の値は小さく、パラメータa,bは関連は小さい

### 

レジームありの再生産関係
------------------------

次に、レジームで再生産関係を分けて推定した場合について説明します

### 生物パラメータオブジェクトの作成
- 再生産関係の推定をするfit.SR関数にある引数bio_parに生物パラメータをいれるため、まずderive_biopar関数でbio_parオブジェクトを作成します
- レジームごとに生物パラメータを設定することは未実装です
- ここではres_vpaに収められている入力の最終年をつかいます

``` r
h_year <- max(res_vpa$input$rec.year)
bio_par<-derive_biopar(res_vpa,derive_year=h_year)
```

### 再生産関係の推定

-   推定には`fit.SRregime`を使います。ここではHS,
    L1で、2005年にレジームシフトが生じた場合を候補とします  
-   仮に1995年と2005年に2回レジームシフトが起こったとして、レジームがA-&gt;B-&gt;Aと変化する場合は`regime.key = c(0,1,0)`、A-&gt;B-&gt;Cと変化する場合は`regime.key = 0:2`と指定します
-   `regime.year = c(1995,2005)`と指定してください
-   `regime.par`はレジームごとに異なるパラメータを設定します。今はすべてのパラメータが異なる場合
    (`resR1`) とaは共通でbとsdが異なる場合 (`resR2`) を使います
-   AICc等の結果は`fit.SR`と比較できます  
-   詳しくは`?fit.SRregime`をご覧ください

``` r
resR1 <- fit.SRregime(SRdata, SR = "HS", method = "L1", regime.year = c(2005), regime.par = c("a", 
    "b", "sd")[1:3], use.fit.SR = TRUE, regime.key = c(0, 1), bio_par=bio_par)
resR2 <- fit.SRregime(SRdata, SR = "HS", method = "L1", regime.year = c(2005), regime.par = c("a", 
    "b", "sd")[2:3], use.fit.SR = TRUE, regime.key = c(0, 1), bio_par=bio_par)
c(resL2$AICc, resL1$AICc, resL2inner$AICc, resR1$AICc, resR2$AICc)
```

    [1] 10.79385 14.07974 13.40053 11.29241 19.24803

### 結果の出力と図示

-   `fit.SR`のときと同様に`out.SR`で結果をtxtファイルに出力できます

``` r
out.SR(resR1, filename = "Regime1")
```

-   プロットには`SRregime_plot`が使えます

``` r
(g2 = SRregime_plot(resR1, regime.name = c("Usual", "High")))
```

    Joining, by = c("Regime", "SSB", "R", "Category")

![](Diagnostics-for-Stock-Recruitment-Relationships_files/figure-markdown_github/estSR-regime-plot-1.png)

``` r
ggplot2::ggsave(g2, file = "SRregime_curve.png", unit = "mm", width = 240, height = 120, 
    dpi = 600)
```

### 推定値の収束の有無や最適解に達しているかをチェック

-   `fit.SRregime`の場合でも`check.SRfit`という関数を使って、適切な推定値が得られているかを診断できます
-   `resR1`では、「異なるパラメータ値で同じ最大対数尤度が得られる」という結果になっています

``` r
check_R1 = check.SRfit(resR1, output = TRUE, filename = "check_R1")
```

    Successful convergence 
    Hessian successfully having positive definite 
    Parameters not reaching boundaries (successful) 
    Successfully achieving the global optimum 

    Different parameter values achieving the global optimum

``` r
check_R2 = check.SRfit(resR2, output = TRUE, filename = "check_R2")
```

    Successful convergence 
    Hessian successfully having positive definite 
    Parameters not reaching boundaries (successful) 

    NOT achieving the global optimum

-   `resR2`では「最適解に達していない」というメッセージが出ます
-   このメッセージが出た場合、optimumに最適解の結果オブジェクトが格納されていますので、対数尤度やAICcやパラメータ値を比較できます

``` r
c(resR2$loglik, check_R2$optimum$loglik)
```

    [1] -3.3740151  0.3233337

``` r
c(resR2$AICc, check_R2$optimum$AICc)
```

    [1] 19.24803 11.85333

``` r
resR2$regime_pars
```

    # A tibble: 2 x 4
      regime      a      b    sd
       <dbl>  <dbl>  <dbl> <dbl>
    1      0 0.0279 56201. 0.322
    2      1 0.0279 52051. 0.256

``` r
check_R2$optimum$regime_pars
```

    # A tibble: 2 x 4
      regime      a      b    sd
       <dbl>  <dbl>  <dbl> <dbl>
    1      0 0.0319 52383. 0.290
    2      1 0.0319 34230. 0.220

-   最適解を更新して再チェックできます  
-   結果を更新すれば問題ないという結果に…
-   HS &
    L1でも解が一意的に求まる場合と求まらない場合の差は分からないが、レジームを完全に分けるなどパラメータ数に対してデータが少ない場合に生じやすいように思われる

``` r
resR2 = check_R2$optimum
check_R2 = check.SRfit(resR2, output = TRUE, filename = "check_R2")
```

    Successful convergence 
    Hessian successfully having positive definite 
    Parameters not reaching boundaries (successful) 
    Successfully achieving the global optimum 
    Parameters successfully achieving the single solution 

### 残差の分布のチェック

残差の確率分布のプロットは`fit.SR`と同様に出力できます

``` r
check.SRdist(resR1)
```

![](Diagnostics-for-Stock-Recruitment-Relationships_files/figure-markdown_github/resid_dist_regime1-1.png)

### 残差の自己相関のチェック

-   レジームを推定してから自己相関を事後的に推定することができます
-   `calc.residAR`を使い、`per_regime = TRUE`でレジームごとに自己相関を推定、`per_regime = FALSE`でレジーム間で共通の自己相関係数を推定できます
-   ここで自己相関係数が大きかったりAICcが大きく下がったからと言って将来予測および管理基準値計算に自己相関を考慮すべきかはわかりません。個人的には、自己相関はレジームの代替手段として考慮するものですし、自己相関とレジームを両方考慮した再生産関係を見たことがないので、自己相関は考慮しないでいいのではないかと思います

``` r
outer_R1 = calc.residAR(resR1, per_regime = TRUE)
```

    Joining, by = "regime"

``` r
outer_R1$regime_pars
```

    # A tibble: 2 x 5
      regime      a      b    sd     rho
       <dbl>  <dbl>  <dbl> <dbl>   <dbl>
    1      0 0.0330 50504. 0.266 -0.141 
    2      1 0.0255 43166. 0.192 -0.0686

``` r
outer_R1$AICc
```

       AR(0)    AR(1) 
    2.071602 6.841064 

``` r
outer_R0 = calc.residAR(resR1, per_regime = FALSE)
```

    Joining, by = "regime"

``` r
outer_R0$regime_pars
```

    # A tibble: 2 x 5
      regime      a      b    sd    rho
       <dbl>  <dbl>  <dbl> <dbl>  <dbl>
    1      0 0.0330 50504. 0.267 -0.112
    2      1 0.0255 43166. 0.192 -0.112

``` r
outer_R0$AICc
```

       AR(0)    AR(1) 
    2.071602 4.199656 

もしどうしてもレジームありで自己相関を内部推定したい場合には、`fit.SR`の引数にいれる`SRdata`の`wight`を変更することで、レジームを完全に分けての推定はできます

``` r
regime.year = c(2005)
#regime0を取り出したい場合
SRdata_regime0 <- SRdata
SRdata_regime0$weight[which(SRdata$year<regime.year)] <-0
SRdata_regime0$weight <- as.numeric(!SRdata_regime0$weight)
resR3 <- fit.SR(SRdata_regime0, SR = "HS", method = "L2", AR = 1, out.AR = FALSE,bio_par = bio_par)
resR3$pars
```
           a        b        sd          rho
1 0.03319003 45739.53 0.2633107 1.787965e-07
``` r
#regime1を取り出したい場合
SRdata_regime1 <- SRdata
SRdata_regime1$weight[which(SRdata$year<regime.year)] <-0
resR3_1 <- fit.SR(SRdata_regime1, SR = "HS", method = "L2", AR = 1, out.AR = FALSE,bio_par = bio_par)
resR3_1$pars
```
          a        b       sd         rho
1 0.0253031 53370.62 0.176863 1.18056e-08

自己相関に関するプロットは`autocor.plot`で出力されますが、標準偏差が年代によって変わっているので標準化残差を使っています

``` r
autocor.plot(resR1)
```

    Standardized residuals are used for 'fit.SRregime'

![](Diagnostics-for-Stock-Recruitment-Relationships_files/figure-markdown_github/resid_AR2_regime-1.png)

### スティープネス

-   レジームがある場合、レジームごとに計算します
-   fit.SRregime関数の引数にbio_parオブジェクトを代入してあればレジームごとに結果が返されます

```{r,warning=FALSE}
resR1$steepness
      SPR0      SB0       R0       B0         h regime
1 330.4307 551534.5 1669.138 668919.2 0.9084309      0
2 330.4307 363708.0 1100.709 441117.0 0.8813181      1
```

### ブートストラップ

-   `fit.SRregime`でも`boot.SR`を使って`fit.SR`と同様に、①残差のパラメトリックブートストラップ、②残差のノンパラメトリックブートストラップ、③データのブートストラップを行うことができます  
-   残差の標準偏差がレジームによって変わるので、標準化残差に直したうえで残差ブートストラップをやり、元の標準偏差の大きさに戻しています
-   ここでは例として残差のノンパラメトリックブートストラップを示します。レジーム毎に各パラメータのヒストグラムが表示されます

``` r
boot.res4 = boot.SR(resR1, n = 100, method = "n")
bootSR.plot(boot.res4)
```

![](Diagnostics-for-Stock-Recruitment-Relationships_files/figure-markdown_github/boot-regime1-1.png)![](Diagnostics-for-Stock-Recruitment-Relationships_files/figure-markdown_github/boot-regime1-2.png)

レジーム間で共通のパラメータは各レジームで同じ図となります

``` r
boot.res5 = boot.SR(resR2, n = 100, method = "n")
bootSR.plot(boot.res5)
```

![](Diagnostics-for-Stock-Recruitment-Relationships_files/figure-markdown_github/boot-regime2-1.png)![](Diagnostics-for-Stock-Recruitment-Relationships_files/figure-markdown_github/boot-regime2-2.png)

### ジャックナイフ

-   ジャックナイフも同様にレジームごとに結果が表示されます
-   レジームシフトの位置を青点線で示しています  
-   レジーム間で共通のパラメータがある場合はレジーム間で同じ図が表示されます

``` r
jack2 = jackknife.SR(resR1, is.plot = TRUE)
```

![](Diagnostics-for-Stock-Recruitment-Relationships_files/figure-markdown_github/jack-regime1-1.png)![](Diagnostics-for-Stock-Recruitment-Relationships_files/figure-markdown_github/jack-regime1-2.png)

``` r
jack3 = jackknife.SR(resR2, is.plot = TRUE)
```

![](Diagnostics-for-Stock-Recruitment-Relationships_files/figure-markdown_github/jack-regime1-3.png)![](Diagnostics-for-Stock-Recruitment-Relationships_files/figure-markdown_github/jack-regime1-4.png)

### プロファイル尤度

-   プロファイル尤度も`fit.SR`のときと同様の関数`prof.likSR`で計算・プロットできます  
-   レジームごとにa,bのパラメータを動かし、別のレジームで推定が必要なパラメータは尤度が最大になるように推定しています（そのため計算に時間がかかります）  
-   図はレジームごとに出力されます

``` r
prof2 = prof.likSR(resR1)
```

![](Diagnostics-for-Stock-Recruitment-Relationships_files/figure-markdown_github/proflik-regime1-1.png)

### パラメータ間相関

-   レジームがある場合でもパラメータ間の相関係数が計算できます
-   パラメータはa,bのセットが２つ生成されますので、それぞれのセットの相関係数が出力されます

```{r,warning=FALSE}
res_corSR_R1 <- corSR(resSR=resR1)
res_corSR_R1$cor[1,3]
[1] -0.444067
res_corSR_R1$cor[2,4]
[1] -0.5632788
```
-   どちらのレジームにおいてもパラメータ間の相関関係は大きくはない


複数の再生産関係についてまとめてモデル診断
------------------------------------------

-   複数の再生産関係の候補モデルについてまとめてモデル診断を行うための例コードを示します
-   再生産関係モデルごとにフォルダを生成してそこに結果を出力します

``` r
# 再生産関係の候補を決め、名前を決めます
# この名前のフォルダが生成され結果が格納される
SRname_list = c("HSL2outer", "HSL2inner", "HSL2regime", "HSL1regime")
for (i in 1:length(SRname_list)) {
    SRname = SRname_list[i]
    dir.create(SRname)
    # 各モデルの設定をここで変えます (SRname_listの1番目から順番に)
    resSR = switch(i, fit.SR(SRdata, SR = "HS", AR = 1, out.AR = TRUE, length = 50), 
                      fit.SR(SRdata, SR = "HS", AR = 1, out.AR = FALSE, length = 50), 
                      fit.SRregime(SRdata, SR = "HS", method = "L2", regime.year = c(2005), 
                          regime.par = c("a", "b", "sd")[1:3], regime.key = c(0, 1), length = 10, use.fit.SR = FALSE), 
                      fit.SRregime(SRdata, SR = "HS", method = "L1", regime.year = c(2005), 
                          regime.par = c("a","b", "sd")[1:3], regime.key = c(0, 1), length = 10, use.fit.SR = FALSE))
    # 収束＆大域解かどうかを診断
    check = check.SRfit(resSR, output = TRUE, filename = paste0(SRname, "/checkSRfit_", 
        SRname))
    if (!is.null(check$optimum)) {
        # 大域解に達していない場合、結果を更新して再チェック
        resSR = check$optimum
        check = check.SRfit(resSR, output = TRUE, filename = paste0(SRname, "/checkSRfit_", 
            SRname))
    }
    # 結果をtxtファイルに出力
    out.SR(resSR, filename = paste0(SRname, "/resSR_", SRname))
    # 再生産関係の図を出力
    if (class(resSR) == "fit.SR") {
        g1 = SRplot_gg(resSR)
        ggsave_SH(g1, file = paste0(SRname, "/SRcurve_", SRname, ".png"))
    } else {
        g1 = SRregime_plot(resSR, labeling.year = c(min(SRdata$year), SRdata$year[SRdata$year %in% 
            seq(1900, 2100, by = 10)], max(SRdata$year)))
        ggplot2::ggsave(g1, file = paste0(SRname, "/SRcurve_", SRname, ".png"), unit = "mm", 
            width = 240, height = 120, dpi = 600)
    }
    # プロファイル尤度を計算
    proflik = prof.likSR(resSR, output = TRUE, filename = paste0(SRname, "/ProfLik_", 
        SRname))
    # 残差の分布チェック
    check.SRdist(resSR, output = TRUE, filename = paste0(SRname, "/ResidDist_", SRname))
    # 残差の自己相関をチェック
    autocor.plot(resSR, output = TRUE, filename = paste0(SRname, "/devianceSR_", 
        SRname))
    # 自己相関を推定した場合、自己相関の推定後の残差に対してもチェックを行う
    if (class(resSR) == "fit.SR" && resSR$input$AR) {
        autocor.plot(resSR, use.resid = 2, output = TRUE, filename = paste0(SRname, 
            "/residualSR_", SRname))
    }
    # ジャックナイフ解析
    jack1 = jackknife.SR(resSR, output = TRUE, is.plot = TRUE, filename = paste0(SRname, 
        "/jackknife_", SRname))
    
    # ブートストラップ解析 ブートストラップの回数
    nboot = 100
    # パラメトリック
    boot.res1 = boot.SR(resSR, n = nboot, method = "p")
    bootSR.plot(boot.res1, filename = paste0(SRname, "/para_boot_", SRname), output = TRUE)
    # ノンパラメトリック
    boot.res2 = boot.SR(resSR, n = nboot, method = "n")
    bootSR.plot(boot.res2, filename = paste0(SRname, "/nonpara_boot_", SRname), output = TRUE)
    # 結果の保存
    SRdiagnosis = list(resSR = resSR, ProfLik = proflik, ParaBoot = boot.res1, NonParaBoot = boot.res2, 
        Jackknife = jack1)
    save(SRdiagnosis, file = paste0(SRname, "/SRdiagnosis.rda"))
}
```
