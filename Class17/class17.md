# Class17
Istarlin Noor (TSS:200099335)

## Section 4: Population Scale Analysis

> Q13. Read this file into R and determine the sample size for each
> genotype and their corresponding median expression levels for each of
> these genotypes.

``` r
## First find the sample size and the median expression by genotype.

expression_url <- "https://bioboot.github.io/bggn213_W19/class-material/rs8067378_ENSG00000172057.6.txt"
expr <- read.table(expression_url, header = TRUE, row.names = 1)

table(expr$geno)
```

    A/A A/G G/G 
    108 233 121 

``` r
tapply(expr$exp, expr$geno, median)
```

         A/A      A/G      G/G 
    31.24847 25.06486 20.07363 

> Q14. Generate a boxplot with a box per genotype, what could you infer
> from the relative expression value between A/A and G/G displayed in
> this plot? Does the SNP effect the expression of ORMDL3?

``` r
boxplot(exp ~ geno, data = expr,
        xlab = "rs8067378 genotype",
        ylab = "ORMDL3 expression",
        main = "ORMDL3 expression by genotype",
        col = c("lightblue", "lightgreen", "lavender"))
```

![](class17_files/figure-commonmark/unnamed-chunk-2-1.png)

The A/A group contains the highest median ORMDL3 expression, while the
G/G group contains the lowest median expression. This suggests that the
SNP rs8067378 may have an effect on the expression of ORMDL3, with the A
allele potentially being associated with higher expression levels
compared to the G allele.
