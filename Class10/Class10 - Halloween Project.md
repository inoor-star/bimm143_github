# Class 10 - Halloween Mini Project
Istarlin Noor (TSS: 200099335)

## Background: Explore the FiveThirtyEight’s “Halloween Candy dataset”, an American website that focuses on opinion poll analysis to determine which candy reader’s like best.

## Importing Candy Data

``` r
candy_file <- "candy-data.csv"
  
candy <- read.csv(candy_file, row.names = 1)

head(candy)
```

                 chocolate fruity caramel peanutyalmondy nougat crispedricewafer
    100 Grand            1      0       1              0      0                1
    3 Musketeers         1      0       0              0      1                0
    One dime             0      0       0              0      0                0
    One quarter          0      0       0              0      0                0
    Air Heads            0      1       0              0      0                0
    Almond Joy           1      0       0              1      0                0
                 hard bar pluribus sugarpercent pricepercent winpercent
    100 Grand       0   1        0        0.732        0.860   66.97173
    3 Musketeers    0   1        0        0.604        0.511   67.60294
    One dime        0   0        0        0.011        0.116   32.26109
    One quarter     0   0        0        0.011        0.511   46.11650
    Air Heads       0   0        0        0.906        0.511   52.34146
    Almond Joy      0   1        0        0.465        0.767   50.34755

> Q1. How many different candy types are in this dataset?

``` r
nrow(candy)
```

    [1] 85

> Q2. How many fruity candy types are in the dataset?

``` r
sum(candy$fruity)
```

    [1] 38

``` r
candy["Twix", ]$winpercent
```

    [1] 81.64291

``` r
library(dplyr)
```

    Attaching package: 'dplyr'

    The following objects are masked from 'package:stats':

        filter, lag

    The following objects are masked from 'package:base':

        intersect, setdiff, setequal, union

``` r
candy |> 
  filter(row.names(candy)=="Twix") |>
  select(winpercent)
```

         winpercent
    Twix   81.64291

> Q3. What is your favorite candy (other than Twix) in the dataset and
> what is it’s winpercent value?

``` r
## Favorite candy other than twix is almond joy

candy["Almond Joy",]$winpercent
```

    [1] 50.34755

> Q4. What is the winpercent value for “Kit Kat”?

``` r
candy["Kit Kat",]$winpercent
```

    [1] 76.7686

> Q5. What is the winpercent value for “Tootsie Roll Snack Bars”?

``` r
candy["Tootsie Roll Snack Bars",]$winpercent
```

    [1] 49.6535

# Side-Note: Use the `skim()` function and the “skimr” package to help give a quick overview of a given dataset.

``` r
library("skimr")
skim(candy)
```

|                                                  |       |
|:-------------------------------------------------|:------|
| Name                                             | candy |
| Number of rows                                   | 85    |
| Number of columns                                | 12    |
| \_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_   |       |
| Column type frequency:                           |       |
| numeric                                          | 12    |
| \_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_ |       |
| Group variables                                  | None  |

Data summary

**Variable type: numeric**

| skim_variable | n_missing | complete_rate | mean | sd | p0 | p25 | p50 | p75 | p100 | hist |
|:---|---:|---:|---:|---:|---:|---:|---:|---:|---:|:---|
| chocolate | 0 | 1 | 0.44 | 0.50 | 0.00 | 0.00 | 0.00 | 1.00 | 1.00 | ▇▁▁▁▆ |
| fruity | 0 | 1 | 0.45 | 0.50 | 0.00 | 0.00 | 0.00 | 1.00 | 1.00 | ▇▁▁▁▆ |
| caramel | 0 | 1 | 0.16 | 0.37 | 0.00 | 0.00 | 0.00 | 0.00 | 1.00 | ▇▁▁▁▂ |
| peanutyalmondy | 0 | 1 | 0.16 | 0.37 | 0.00 | 0.00 | 0.00 | 0.00 | 1.00 | ▇▁▁▁▂ |
| nougat | 0 | 1 | 0.08 | 0.28 | 0.00 | 0.00 | 0.00 | 0.00 | 1.00 | ▇▁▁▁▁ |
| crispedricewafer | 0 | 1 | 0.08 | 0.28 | 0.00 | 0.00 | 0.00 | 0.00 | 1.00 | ▇▁▁▁▁ |
| hard | 0 | 1 | 0.18 | 0.38 | 0.00 | 0.00 | 0.00 | 0.00 | 1.00 | ▇▁▁▁▂ |
| bar | 0 | 1 | 0.25 | 0.43 | 0.00 | 0.00 | 0.00 | 0.00 | 1.00 | ▇▁▁▁▂ |
| pluribus | 0 | 1 | 0.52 | 0.50 | 0.00 | 0.00 | 1.00 | 1.00 | 1.00 | ▇▁▁▁▇ |
| sugarpercent | 0 | 1 | 0.48 | 0.28 | 0.01 | 0.22 | 0.47 | 0.73 | 0.99 | ▇▇▇▇▆ |
| pricepercent | 0 | 1 | 0.47 | 0.29 | 0.01 | 0.26 | 0.47 | 0.65 | 0.98 | ▇▇▇▇▆ |
| winpercent | 0 | 1 | 50.32 | 14.71 | 22.45 | 39.14 | 47.83 | 59.86 | 84.18 | ▃▇▆▅▂ |

> Q6.Is there any variable/column that looks to be on a different scale
> to the majority of the other columns in the dataset?

The `winpercent()` column uses a scale from 0-100 where as the other
values are on a scale from 0-1.

> Q7. What do you think a zero and one represent for the
> candy\$chocolate column?

The 0 represents if the candy contains no chocolate and the 1 represents
if the candy does contain chocolate.

## Exploratory Analysis

> Q8.Plot a histogram of winpercent values using both base R and
> ggplot2.

``` r
library(ggplot2)

ggplot(candy) + 
  aes(winpercent) + 
  geom_histogram(binwidth = 10, color = "black", fill = "skyblue")
```

![](Class10---Halloween-Project_files/figure-commonmark/unnamed-chunk-10-1.png)

> Q9.Is the distribution of winpercent values symmetrical?

The distribution of the winpercent values are not symmetrical.

> Q10.Is the center of the distribution above or below 50%?

It is below 50%.

``` r
median(candy$winpercent)
```

    [1] 47.82975

``` r
summary(candy$winpercent)
```

       Min. 1st Qu.  Median    Mean 3rd Qu.    Max. 
      22.45   39.14   47.83   50.32   59.86   84.18 

> Q11.On average is chocolate candy higher or lower ranked than fruit
> candy?

On average chocolate candy is ranked higher than fruit candy.

``` r
choc.inds <- candy$chocolate == 1
choc.win <- candy[choc.inds,]$winpercent

summary(choc.win)
```

       Min. 1st Qu.  Median    Mean 3rd Qu.    Max. 
      34.72   50.35   60.80   60.92   70.74   84.18 

``` r
fruit.inds <- candy$fruity == 1
fruit.win <- candy[fruit.inds,]$winpercent

summary(fruit.win)
```

       Min. 1st Qu.  Median    Mean 3rd Qu.    Max. 
      22.45   39.04   42.97   44.12   52.11   67.04 

> Q12. Is this difference statistically significant?

Yes, the difference is statistically significant.

``` r
t.test(choc.win, fruit.win)
```

        Welch Two Sample t-test

    data:  choc.win and fruit.win
    t = 6.2582, df = 68.882, p-value = 2.871e-08
    alternative hypothesis: true difference in means is not equal to 0
    95 percent confidence interval:
     11.44563 22.15795
    sample estimates:
    mean of x mean of y 
     60.92153  44.11974 

## Overall Candy Ranking

> Q13. What are the five least liked candy types in this set?

``` r
head(candy[order(candy$sugarpercent),], n=5) 
```

                       chocolate fruity caramel peanutyalmondy nougat
    One dime                   0      0       0              0      0
    One quarter                0      0       0              0      0
    Reese's Miniatures         1      0       0              1      0
    Chiclets                   0      1       0              0      0
    Lemonhead                  0      1       0              0      0
                       crispedricewafer hard bar pluribus sugarpercent pricepercent
    One dime                          0    0   0        0        0.011        0.116
    One quarter                       0    0   0        0        0.011        0.511
    Reese's Miniatures                0    0   0        0        0.034        0.279
    Chiclets                          0    0   0        1        0.046        0.325
    Lemonhead                         0    1   0        0        0.046        0.104
                       winpercent
    One dime             32.26109
    One quarter          46.11650
    Reese's Miniatures   81.86626
    Chiclets             24.52499
    Lemonhead            39.14106

> Q14.What are the top 5 all time favorite candy types out of this set?

``` r
head(candy[order(candy$winpercent, decreasing = TRUE),], n=5)
```

                              chocolate fruity caramel peanutyalmondy nougat
    Reese's Peanut Butter cup         1      0       0              1      0
    Reese's Miniatures                1      0       0              1      0
    Twix                              1      0       1              0      0
    Kit Kat                           1      0       0              0      0
    Snickers                          1      0       1              1      1
                              crispedricewafer hard bar pluribus sugarpercent
    Reese's Peanut Butter cup                0    0   0        0        0.720
    Reese's Miniatures                       0    0   0        0        0.034
    Twix                                     1    0   1        0        0.546
    Kit Kat                                  1    0   1        0        0.313
    Snickers                                 0    0   1        0        0.546
                              pricepercent winpercent
    Reese's Peanut Butter cup        0.651   84.18029
    Reese's Miniatures               0.279   81.86626
    Twix                             0.906   81.64291
    Kit Kat                          0.511   76.76860
    Snickers                         0.651   76.67378

> Q15.Make a first barplot of candy ranking based on winpercent values.

``` r
library(ggplot2)

ggplot(candy) + 
  aes(winpercent, rownames(candy)) +
  geom_col()
```

![](Class10---Halloween-Project_files/figure-commonmark/unnamed-chunk-18-1.png)

> Q16.This is quite ugly, use the reorder() function to get the bars
> sorted by winpercent?

``` r
ggplot(candy) + 
  aes(winpercent, reorder(rownames(candy),winpercent)) +
  geom_col()
```

![](Class10---Halloween-Project_files/figure-commonmark/unnamed-chunk-19-1.png)

# Now Add Some Color

``` r
# First every candy will start off black

my_cols=rep("black", nrow(candy))

# This code chunk will assign the colors based on the candy type

my_cols[as.logical(candy$chocolate)] = "chocolate"
my_cols[as.logical(candy$bar)] = "brown"
my_cols[as.logical(candy$fruity)] = "pink"
```

``` r
ggplot(candy) + 
  aes(winpercent, reorder(rownames(candy),winpercent)) +
  geom_col(fill=my_cols) +
  ylab("")
```

![](Class10---Halloween-Project_files/figure-commonmark/unnamed-chunk-21-1.png)

> Q17.What is the worst ranked chocolate candy?

Sixlets

``` r
choc_candy <- candy[candy$chocolate == 1,]
head(choc_candy[order(choc_candy$winpercent), ], n = 1)
```

            chocolate fruity caramel peanutyalmondy nougat crispedricewafer hard
    Sixlets         1      0       0              0      0                0    0
            bar pluribus sugarpercent pricepercent winpercent
    Sixlets   0        1         0.22        0.081     34.722

> Q18.What is the best ranked fruity candy?

Starburst

``` r
fruit_candy <- candy[candy$fruity == 1,]

head(fruit_candy[order(fruit_candy$winpercent, decreasing = TRUE), ], n = 1)
```

              chocolate fruity caramel peanutyalmondy nougat crispedricewafer hard
    Starburst         0      1       0              0      0                0    0
              bar pluribus sugarpercent pricepercent winpercent
    Starburst   0        1        0.151         0.22   67.03763

## Taking a look at pricepercent

Creat a plot that showcases the price percent. Which is the best candy
for the least amount of money?

``` r
library(ggrepel)

ggplot(candy) + 
  aes(winpercent, pricepercent, label=rownames(candy)) +   geom_point(col = my_cols) + 
  geom_text_repel(col=my_cols)
```

![](Class10---Halloween-Project_files/figure-commonmark/unnamed-chunk-24-1.png)

> Q19.Which candy type is the highest ranked in terms of winpercent for
> the least money - i.e. offers the most bang for your buck?

The highest ranked candy type is Reese’s Miniatures.

> Q20.What are the top 5 most expensive candy types in the dataset and
> of these which is the least popular?

``` r
ord <- order(candy$pricepercent, decreasing = TRUE)
head( candy[ord,c(11,12)], n=5 )
```

                             pricepercent winpercent
    Nik L Nip                       0.976   22.44534
    Nestle Smarties                 0.976   37.88719
    Ring pop                        0.965   35.29076
    Hershey's Krackel               0.918   62.28448
    Hershey's Milk Chocolate        0.918   56.49050

## Exploring the correlation structure

``` r
library(corrplot)
```

    corrplot 0.95 loaded

``` r
cij <- cor(candy)
corrplot(cij)
```

![](Class10---Halloween-Project_files/figure-commonmark/unnamed-chunk-26-1.png)

> Q22.Examining this plot what two variables are anti-correlated
> (i.e. have minus values)?

The anti-correlated variables are the choclate and fruity values.

> Q23.Use your corrplot result to make a prediction: which variables do
> you expect will have the largest contributions (i.e. loadings) to PC1
> (i.e., drive the most separation between candies along the first
> principal component)?

The predicted variables to have the largest contribution to the PC1 is
the chocolate and fruity candies as they will pull in opposite
directions as they are strongly negative.

## Principle Component Analysis

``` r
pca <- prcomp(candy, scale=T)

summary(pca)
```

    Importance of components:
                              PC1    PC2    PC3     PC4    PC5     PC6     PC7
    Standard deviation     2.0788 1.1378 1.1092 1.07533 0.9518 0.81923 0.81530
    Proportion of Variance 0.3601 0.1079 0.1025 0.09636 0.0755 0.05593 0.05539
    Cumulative Proportion  0.3601 0.4680 0.5705 0.66688 0.7424 0.79830 0.85369
                               PC8     PC9    PC10    PC11    PC12
    Standard deviation     0.74530 0.67824 0.62349 0.43974 0.39760
    Proportion of Variance 0.04629 0.03833 0.03239 0.01611 0.01317
    Cumulative Proportion  0.89998 0.93832 0.97071 0.98683 1.00000

``` r
plot(pca$x[,1:2])
```

![](Class10---Halloween-Project_files/figure-commonmark/unnamed-chunk-28-1.png)

``` r
plot(pca$x[,1:2],col=my_cols, pch=16)
```

![](Class10---Halloween-Project_files/figure-commonmark/unnamed-chunk-29-1.png)

``` r
my_cols[as.logical(candy$fruity)] = "pink"

ggplot(pca$x)+
  aes(PC1, PC2, label=rownames(candy)) + 
  geom_point(col=my_cols) +
  geom_text_repel(col=my_cols)  
```

![](Class10---Halloween-Project_files/figure-commonmark/unnamed-chunk-30-1.png)

``` r
# Make a new data frame with our pca results and candy data

my_data <- cbind(candy, pca$x[, 1:3])
```

``` r
p <- ggplot(my_data) + 
  aes(x=PC1, y=PC2, 
            size=winpercent/100,  
            text=rownames(my_data),
            label=rownames(my_data)) +
        geom_point(col=my_cols)

p
```

![](Class10---Halloween-Project_files/figure-commonmark/unnamed-chunk-32-1.png)

``` r
# use the ggrepel package and the function `ggrepel::geom_text_repel()` to plot non overlapping candy names

library(ggrepel)

p + geom_text_repel(size=3.3, col=my_cols, max.overlaps = 7)  + 
  theme(legend.position = "none") +
  labs(title="Halloween Candy PCA Space",
       subtitle="Colored by type: chocolate bar (dark brown), chocolate other (light brown), fruity (red), other (black)",
       caption="Data from 538")
```

![](Class10---Halloween-Project_files/figure-commonmark/unnamed-chunk-33-1.png)

``` r
library(plotly)
```

    Attaching package: 'plotly'

    The following object is masked from 'package:ggplot2':

        last_plot

    The following object is masked from 'package:stats':

        filter

    The following object is masked from 'package:graphics':

        layout

``` r
#ggplotly(p)
```

``` r
ggplot(pca$rotation) +
  aes(PC1, rownames(pca$rotation)) +
  geom_col() 
```

![](Class10---Halloween-Project_files/figure-commonmark/unnamed-chunk-35-1.png)

> Q24.Complete the code to generate the loadings plot above. What
> original variables are picked up strongly by PC1 in the positive
> direction? Do these make sense to you? Where did you see this
> relationship highlighted previously?

The original variables picked up stronglt by PC1 in the positive
direction are fruity, pluribus, and hard candy.Yes it makes sense
because fruity candies are often hard and pluribus indicates if it comes
in multiple peices in a single package. This relationship was previously
highlighted in the corrplot.

> Q25. Based on your exploratory analysis, correlation findings, and PCA
> results, what combination of characteristics appears to make a
> “winning” candy? How do these different analyses (visualization,
> correlation, PCA) support or complement each other in reaching this
> conclusion?

The combinations of charachteristics that make a winning candy is
anything containing chocolate that is combined with peanuts, peanut
butter, and caramels. The visualization plots showcased which candies
where most popular, the correlation plot identified which of the candies
had features that correlated to a higher win percentage, for example
chocolate. The PCA enhances these findings by grouping the candies
together based off of similarities in their characteristics and
highlighting the gap between fruity candies and chocolate. Together,
these analysis methods help support the overall conclusion that
chocolate based candies are the most popular candy types.
