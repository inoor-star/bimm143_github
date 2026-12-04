# Class16
Istarlin Noor (TSS:200099335)

## background

In this class we will learn how to analyze sequencing data in the cloud
using AWS (Amazon Web Services).

To start a bew instance we visit: https://awsed.ucsd.edu/ and followed
the instructions from Class15 lab (our last lab).

> Q1. Can I build and connect to a AWS instance

The connection instructions from the AWS webpage:

    chmod 400 "bimm143_inoor.pem"
    ssh -i "bimm143_inoor.pem" ubuntu@ec2-35-160-36-68.us-west-2.compute.amazonaws.com

``` bash
KEY=~/Downloads/bimm143_inoor.pem
SERVER=ubuntu@ec2-35-160-36-68.us-west-2.compute.amazonaws.com

echo $KEY $SERVER
```

    /Users/istarlinnoor/Downloads/bimm143_inoor.pem ubuntu@ec2-35-160-36-68.us-west-2.compute.amazonaws.com

First move or `cd` to where my keyfile is `cd~/Downloads`

Check this cd worked `pwd`

Then run this `ssh` command

ssh -i “bimm143_inoor.pem”
ubuntu@ec2-35-160-36-68.us-west-2.compute.amazonaws.com

> Q2. Can we transfer a file from our new AWS computer back to my
> laptop?

In a new terminal on my laptop, I will: First move or `cd` to where my
keyfile is `cd~/Downloads`

Check this cd worked `pwd`

Then run this `scp` command

`scp -i $KEY $SERVER:remote_file local_file`

`scp -i "bimm143_inoor.pem" ubuntu@ec2-35-160-36-68.us-west-2.compute.amazonaws.com:test.md .`

> Q3. Can I copy or transfer a local file to my remote AWS instance?

Go to where the file is `cd ~/Downloads` Then check the file is there
with `ls` Now I can `scp` to the remote machine:

scp -i \$KEY local.md \$SERVER:.

`scp -i "bimm143_inoor.pem" local.md ubuntu@ec2-35-160-36-68.us-west-2.compute.amazonaws.com:.`

> Q4. Can I transfer a local file to my remote AWS instance and name it
> `torture.md`?

`scp -i "bimm143_inoor.pem" local.md ubuntu@ec2-35-160-36-68.us-west-2.compute.amazonaws.com:torture.md.`

------------------------------------------------------------------------

## !! Remember to Stop your AWS instance !!

This will “suspend” so we stopped being charged for resources.

------------------------------------------------------------------------

# GitHub Copilot Play

``` r
# Make a vector x with 1:5

x <- 1:5

# Add 10 to x

x + 10
```

    [1] 11 12 13 14 15

Plot X

``` r
plot(x)
```

![](Class16_files/figure-commonmark/unnamed-chunk-3-1.png)

``` r
# q: What is the definition of variance?
#
```

q: What is the definition of variance?

variance is a statistical measure that represents the degree of spread
or dispersion of a set of values.

# Using Copilot

``` r
library(dplyr)
```

    Attaching package: 'dplyr'

    The following objects are masked from 'package:stats':

        filter, lag

    The following objects are masked from 'package:base':

        intersect, setdiff, setequal, union

``` r
mtcars |>
  group_by(cyl) |> 
  summarize(mean = mean(mpg))
```

    # A tibble: 3 × 2
        cyl  mean
      <dbl> <dbl>
    1     4  26.7
    2     6  19.7
    3     8  15.1

# Practice: Calculate GC Content with Copilot

> Q. Write an R function called `gc_content()` with the help of GitHub
> Copilot.

First make a test nucleotide sequence where I know what the answer
should be?

``` r
library(tidyverse)
```

    ── Attaching core tidyverse packages ──────────────────────── tidyverse 2.0.0 ──
    ✔ forcats   1.0.1     ✔ readr     2.2.0
    ✔ ggplot2   4.0.3     ✔ stringr   1.6.0
    ✔ lubridate 1.9.5     ✔ tibble    3.3.1
    ✔ purrr     1.2.2     ✔ tidyr     1.3.2
    ── Conflicts ────────────────────────────────────────── tidyverse_conflicts() ──
    ✖ dplyr::filter() masks stats::filter()
    ✖ dplyr::lag()    masks stats::lag()
    ℹ Use the conflicted package (<http://conflicted.r-lib.org/>) to force all conflicts to become errors

``` r
s1 <- "ATGC"
```

write a function called `gc_content()` that takes a nucleotide sequence
as input and returns the GC content as a percentage.

``` r
gc_content <- function(sequence) {
  # Convert the sequence to uppercase to ensure consistency
  sequence <- toupper(sequence)
  
  # Count the number of G and C nucleotides
  gc_count <- sum(str_count(sequence, "G")) + sum(str_count(sequence, "C"))
  
  # Calculate the total length of the sequence
  total_length <- nchar(sequence)
  
  # Calculate GC content as a percentage
  gc_percentage <- (gc_count / total_length) * 100
  
  return(gc_percentage)
}
```

Test our test function with the test sequence `s1`:

``` r
gc_content(s1)
```

    [1] 50

Test a longer sequence `s2` that is 30 characters long and has a known
GC content of 50%:

``` r
s2 <- "ATGCATGCATGCATGCATGCATGCATGCAT"
nchar(s2)
```

    [1] 30

``` r
gc_content(s2)
```

    [1] 46.66667
