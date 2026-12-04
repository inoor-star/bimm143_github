# Class 7 - Intro to Machine Learning
Istarlin Noor (TSS:200099335)

## Background

This lab will explore a core machine learning method that is very
popular in bioinformatics. This includes features like **clustering**
and **dimensionality reduction**

## K-means

The main function in “base R” in k-means is known as `clustering()`.
First make sure that the data we want to use is clustered and make sure
that we are getting a good `rnorm`()\` function:

``` r
# this will tell us how many things we want back: our outputs

rnorm(10)
```

     [1]  0.65546422 -0.89234504  0.02262633 -0.56558896 -0.96611099  1.95372624
     [7] -1.90703383 -0.09545068 -1.35513483 -0.24600164

``` r
hist(rnorm(100000))
```

![](Class7_files/figure-commonmark/unnamed-chunk-2-1.png)

Provide 30 points that are centered at +3 and another set with a mean of
+3

``` r
tmp <- c(rnorm(30, mean = -3), rnorm(30, mean = +3))
x <- cbind(tmp, rev(tmp))
x
```

                 tmp           
     [1,] -3.0145843  4.4962699
     [2,] -2.6455422  2.8323268
     [3,] -4.0884175  4.1222383
     [4,] -3.3860985  3.1691309
     [5,] -3.1649557  2.4627301
     [6,] -5.2086670  2.7565757
     [7,] -3.2699482  3.8625511
     [8,] -2.4353662  2.5130413
     [9,] -3.5221699  3.4697874
    [10,] -2.5593780  3.2637959
    [11,] -1.7180060  0.1899591
    [12,] -4.8932536  3.2688764
    [13,] -3.8285028  4.4681223
    [14,] -3.7907282  2.3812405
    [15,] -3.1246251  4.0245232
    [16,] -4.2247697  2.2869909
    [17,] -3.7726493  3.5822516
    [18,] -1.3461192  2.1334031
    [19,] -5.0697432  2.4142959
    [20,] -2.2122457  3.3096988
    [21,] -2.2571033  3.0765351
    [22,] -1.1584680  2.9239043
    [23,] -2.9190225  4.1050003
    [24,] -4.0810869  3.2542490
    [25,] -1.4390363  4.2455937
    [26,] -1.9162836  4.7657805
    [27,] -1.8672505  4.0852575
    [28,] -4.2328150  2.7800261
    [29,] -3.5901707  2.5507640
    [30,] -2.7738458  3.1818630
    [31,]  3.1818630 -2.7738458
    [32,]  2.5507640 -3.5901707
    [33,]  2.7800261 -4.2328150
    [34,]  4.0852575 -1.8672505
    [35,]  4.7657805 -1.9162836
    [36,]  4.2455937 -1.4390363
    [37,]  3.2542490 -4.0810869
    [38,]  4.1050003 -2.9190225
    [39,]  2.9239043 -1.1584680
    [40,]  3.0765351 -2.2571033
    [41,]  3.3096988 -2.2122457
    [42,]  2.4142959 -5.0697432
    [43,]  2.1334031 -1.3461192
    [44,]  3.5822516 -3.7726493
    [45,]  2.2869909 -4.2247697
    [46,]  4.0245232 -3.1246251
    [47,]  2.3812405 -3.7907282
    [48,]  4.4681223 -3.8285028
    [49,]  3.2688764 -4.8932536
    [50,]  0.1899591 -1.7180060
    [51,]  3.2637959 -2.5593780
    [52,]  3.4697874 -3.5221699
    [53,]  2.5130413 -2.4353662
    [54,]  3.8625511 -3.2699482
    [55,]  2.7565757 -5.2086670
    [56,]  2.4627301 -3.1649557
    [57,]  3.1691309 -3.3860985
    [58,]  4.1222383 -4.0884175
    [59,]  2.8323268 -2.6455422
    [60,]  4.4962699 -3.0145843

``` r
plot(x)
```

![](Class7_files/figure-commonmark/unnamed-chunk-4-1.png)

Try the function `kmeans()` on the input data `x`

``` r
# Components showcase how to get the results of the cluster

k <- kmeans(x, centers = 2)
2
```

    [1] 2

In order to get the results we can use the function `k$size` to access
the results of each component.

> Q1. How many points are in each cluster?

``` r
k$size
```

    [1] 30 30

> Q2. What “component” of the results object details cluser membership?

``` r
k$cluster
```

     [1] 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 1 1 1 1 1 1 1 1
    [39] 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1

> Q3. What “component” of the resultsobject details the cluster center?

``` r
k$centers
```

            tmp          
    1  3.199226 -3.117028
    2 -3.117028  3.199226

> Q4. Are you able to create a figure of the results using the data with
> the points colored by cluster alongside the cluster centers?

``` r
plot(x, col = c(1,2))
```

![](Class7_files/figure-commonmark/unnamed-chunk-9-1.png)

``` r
plot(x, col = k$cluster)
points(k$centers, col = "blue", pch = 15)
```

![](Class7_files/figure-commonmark/unnamed-chunk-10-1.png)

> Q5. Run kmeans again and cluster it into 4 cluster that produces a
> results figure with boths points colored by cluster and showcases the
> cluster centers.

``` r
k4 <-kmeans(x, centers = 4)
k4
```

    K-means clustering with 4 clusters of sizes 8, 30, 12, 10

    Cluster means:
            tmp          
    1  2.711627 -4.386404
    2 -3.117028  3.199226
    3  2.851509 -2.131443
    4  4.006566 -3.284230

    Clustering vector:
     [1] 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 3 1 1 3 4 3 1 4
    [39] 3 3 3 1 3 4 1 4 1 4 1 3 3 4 3 4 1 3 4 4 3 4

    Within cluster sum of squares by cluster:
    [1]  3.547134 60.041681 16.202652  5.594391
     (between_SS / total_SS =  93.5 %)

    Available components:

    [1] "cluster"      "centers"      "totss"        "withinss"     "tot.withinss"
    [6] "betweenss"    "size"         "iter"         "ifault"      

``` r
k4$cluster
```

     [1] 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 3 1 1 3 4 3 1 4
    [39] 3 3 3 1 3 4 1 4 1 4 1 3 3 4 3 4 1 3 4 4 3 4

``` r
k4$centers
```

            tmp          
    1  2.711627 -4.386404
    2 -3.117028  3.199226
    3  2.851509 -2.131443
    4  4.006566 -3.284230

``` r
plot(x, col = k4$cluster)
points(k4$centers, col = "blue", pch = 15)
```

![](Class7_files/figure-commonmark/unnamed-chunk-11-1.png)

## hierarchical CLustering

``` r
# First the distances between the points in `x` must be calculated, and those distances will help preform the clustering.

# calculate distance
d <- dist(x)

# preform the hierarchical clustering
hc <- hclust(d)

# plot the tree
plot(hc)
```

![](Class7_files/figure-commonmark/unnamed-chunk-12-1.png)

``` r
# plot the tree and this time draw boxes around the two clusters

plot(hc)
rect.hclust(hc, k = 2, border = "red")
```

![](Class7_files/figure-commonmark/unnamed-chunk-13-1.png)

``` r
# assign each point to one of the clusters and plot the points using the cluster assignments

groups <- cutree(hc, k = 2)
plot(x, col = groups)
```

![](Class7_files/figure-commonmark/unnamed-chunk-13-2.png)

## Principle Component Analysis

PCA works as a dimensionality reduction method known for revealing
patterns in complex data sets.

### Analysis of UK Food Data

First look at the data on eating habits of folks in the UK, and see if
there is any patterns or trends.

### Data Import

The data is available in the CSV format so us the `read.csv()` function:

``` r
url <- "https://tinyurl.com/UK-foods" 
x <- read.csv(url, row.names=1)
x
```

                        England Wales Scotland N.Ireland
    Cheese                  105   103      103        66
    Carcass_meat            245   227      242       267
    Other_meat              685   803      750       586
    Fish                    147   160      122        93
    Fats_and_oils           193   235      184       209
    Sugars                  156   175      147       139
    Fresh_potatoes          720   874      566      1033
    Fresh_Veg               253   265      171       143
    Other_Veg               488   570      418       355
    Processed_potatoes      198   203      220       187
    Processed_Veg           360   365      337       334
    Fresh_fruit            1102  1137      957       674
    Cereals                1472  1582     1462      1494
    Beverages                57    73       53        47
    Soft_drinks            1374  1256     1572      1506
    Alcoholic_drinks        375   475      458       135
    Confectionery            54    64       62        41

> Q1. How many rows and columns are in the new data frame? What R
> functions could be used to answer this question?

``` r
nrow(x)
```

    [1] 17

``` r
ncol(x)
```

    [1] 4

> Q2. Which approach to solving the row names problem mentioned is more
> preffered? Is one approach more robust than another under certain
> circumstances?

``` r
barplot(as.matrix(x), beside=T, col=rainbow(nrow(x)))
```

![](Class7_files/figure-commonmark/unnamed-chunk-16-1.png)

> Q3. Changing which optional argument in the `barplot()` function
> results in the following plot?

``` r
# by changing the T to an F
barplot(as.matrix(x), bedside=F, col=rainbow(nrow(x)))
```

    Warning in plot.window(xlim, ylim, log = log, ...): "bedside" is not a
    graphical parameter

    Warning in axis(if (horiz) 2 else 1, at = at.l, labels = names.arg, lty =
    axis.lty, : "bedside" is not a graphical parameter

    Warning in title(main = main, sub = sub, xlab = xlab, ylab = ylab, ...):
    "bedside" is not a graphical parameter

    Warning in axis(if (horiz) 1 else 2, cex.axis = cex.axis, ...): "bedside" is
    not a graphical parameter

![](Class7_files/figure-commonmark/unnamed-chunk-17-1.png)

### Pairs plots and heatmaps

One plot that is relatively useful for small datasets is a `pairs()`
plot

> Q1. The pairs() function can be used to generate all pairwise plots
> for the countries. What does it mean if the given point lies
> diagnolfor a plot?

``` r
pairs(x, col=rainbow(nrow(x)), pch=16)
```

![](Class7_files/figure-commonmark/unnamed-chunk-18-1.png)

## PCA to the Rescue

The main function of `base()` R for PCA is known as `prcomp` which will
require us to transpose of the dataset.

``` r
pca <- prcomp(t(x))
```

``` r
# pca results are doing well compared with term *variance captured*, which stems from the original

summary (pca)
```

    Importance of components:
                                PC1      PC2      PC3       PC4
    Standard deviation     324.1502 212.7478 73.87622 2.921e-14
    Proportion of Variance   0.6744   0.2905  0.03503 0.000e+00
    Cumulative Proportion    0.6744   0.9650  1.00000 1.000e+00

``` r
# check pca results

attributes(pca)
```

    $names
    [1] "sdev"     "rotation" "center"   "scale"    "x"       

    $class
    [1] "prcomp"

``` r
# the main results is the `pca$x`, which can be used to ake a results figure known as a PCA plot

pca$x
```

                     PC1         PC2        PC3           PC4
    England   -144.99315   -2.532999 105.768945 -9.152022e-15
    Wales     -240.52915 -224.646925 -56.475555  5.560040e-13
    Scotland   -91.86934  286.081786 -44.415495 -6.638419e-13
    N.Ireland  477.39164  -58.901862  -4.877895  1.329771e-13

``` r
# create a ggplot

library(ggplot2)

ggplot(pca$x) + 
  aes(PC1, PC2) +
  geom_point(col = c("orange", "red", "blue", "darkgreen"))
```

![](Class7_files/figure-commonmark/unnamed-chunk-21-1.png)

Creating a “loadings” plot can showcase how the original dimensions
contribute to the new PCA axis which is detailed in the `pca$rotation()`
component in the results object.

``` r
pca$rotation
```

                                 PC1          PC2         PC3          PC4
    Cheese              -0.056955380  0.016012850  0.02394295 -0.409382587
    Carcass_meat         0.047927628  0.013915823  0.06367111  0.729481922
    Other_meat          -0.258916658 -0.015331138 -0.55384854  0.331001134
    Fish                -0.084414983 -0.050754947  0.03906481  0.022375878
    Fats_and_oils       -0.005193623 -0.095388656 -0.12522257  0.034512161
    Sugars              -0.037620983 -0.043021699 -0.03605745  0.024943337
    Fresh_potatoes       0.401402060 -0.715017078 -0.20668248  0.021396007
    Fresh_Veg           -0.151849942 -0.144900268  0.21382237  0.001606882
    Other_Veg           -0.243593729 -0.225450923 -0.05332841  0.031153231
    Processed_potatoes  -0.026886233  0.042850761 -0.07364902 -0.017379680
    Processed_Veg       -0.036488269 -0.045451802  0.05289191  0.021250980
    Fresh_fruit         -0.632640898 -0.177740743  0.40012865  0.227657348
    Cereals             -0.047702858 -0.212599678 -0.35884921  0.100043319
    Beverages           -0.026187756 -0.030560542 -0.04135860 -0.018382072
    Soft_drinks          0.232244140  0.555124311 -0.16942648  0.222319484
    Alcoholic_drinks    -0.463968168  0.113536523 -0.49858320 -0.273126013
    Confectionery       -0.029650201  0.005949921 -0.05232164  0.001890737

``` r
ggplot(pca$rotation) + 
  aes(PC1, row.names(pca$rotation)) + 
  geom_col()
```

![](Class7_files/figure-commonmark/unnamed-chunk-23-1.png)
