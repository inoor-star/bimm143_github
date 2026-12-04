# Class 6: R Functions
Istarlin (TSS: 200099335)

- [Background](#background)
- [A first function](#a-first-function)
- [Generate DNA Function](#generate-dna-function)
- [A new generate protein function](#a-new-generate-protein-function)
- [Generate random protein sequence](#generate-random-protein-sequence)
- [BLASTp search against nr - are your peptides “unique in
  nature”?](#blastp-search-against-nr---are-your-peptides-unique-in-nature)

## Background

All functions in R have at least 3 things:

- a *name* (we pick that and use it to call the function)
- input *arguments* (one or more comma seperated inputs that go inside
  the brackets when we call the function)
- the *body* (the lines of R code that do the work of the function)

## A first function

Here we will create a function `add()` to add numbers together

> **Q1a.** Your first version of the function should add two input
> numbers together. For example, add(4, 7) should return 11. \[1 pt\]

``` r
add <- function(x, y=0) {
  x + y
}
```

Lets test our new function

``` r
add(4, 7)
```

    [1] 11

How about: (Input arguments can have defaults)

``` r
add(10)
```

    [1] 10

``` r
add <- function(x, y=0, z=0) {
  x + y + z
}
```

``` r
add(10, 10, 100)
```

    [1] 120

> **Q1b.** For you second version, adapt your first function so it can
> take a single input vector or two inputs as before. For example,
> add(4, 7) and add( c(4,7,10) ). \[1 pt\]

``` r
add <- function(x, y=0) {
  sum(x,y)
}
```

``` r
add( c(4, 7, 10) )
```

    [1] 21

> **Q1c.** Finally, on your own (outside of class) create a third
> version of your function that can add any number of inputs that the
> user provides. For example, add(1, 2, 3, -4) should return 2. Hint:
> explore the… (dots) argument or the base R function sum(). \[2 pts\]

FOR HOMEWORK

``` r
add( c(1, 2, 3, -4) )
```

    [1] 2

``` r
add <- function(...) {
  sum(...)
}

add(1, 2, 3, -4)
```

    [1] 2

## Generate DNA Function

> **Q2a.** Your first version should return a multi-element vector of
> single character nucleotides. For example `generate_dna(6)` might
> return “A”, “T”, “T”, “G”, “A”, “C”. \[1 pt\]

Useful base R functions that you may (or may not) find useful for this
lab include: `sample()`, `paste()`, `paste0()`, `if()`, `for(),`
`sapply()`, `nchar()`, and `cat()`.

The `sample()` function looks useful. There are two **required
arguments** (i.e. inputs I must give that don’t have a default value)

``` r
sample(x=1:10, size=4)
```

    [1] 2 3 8 9

We can use this with “A” “G” “C” and “T” aas inputs x to random
nucleotide sequence:

``` r
sample(x=c("A","G","T","C"), size=15, replace = TRUE)
```

     [1] "T" "G" "T" "A" "G" "C" "T" "C" "T" "C" "T" "G" "A" "G" "A"

Cool! We have a working snippet of code that does something useful! This
we can serve as the “body” of our first `generate_dna()` function.

``` r
generate_dna <- function(len) {
  sample(x=c("A","G","T","C"), size=len, replace = TRUE)
}
```

``` r
generate_dna(6)
```

    [1] "A" "C" "C" "T" "A" "T"

> **Q2b.** Your second version should optionally be able to return
> either a multi-element vector of single character nucleotides (as
> before) or a single character string (not a vector of single letters
> but a singe vector of multiple letters). For example “AAGGCTG”. \[1
> pt\]

``` r
paste( c("A","G","T","C"), collapse="")
```

    [1] "AGTC"

``` r
flag <- FALSE
if(flag) {
  cat("look at me! We are in here")
} else {
  cat("NOOOOOOO!")
}
```

    NOOOOOOO!

Let’s combine these two new things into our new improved function:

``` r
generate_dna <- function(len, collapse=FALSE) {
  
  #Multi-element nucleotide vector
  s <- sample(x=c("A","G","T","C"), size=len, replace = TRUE)
  
  if(collapse) {
  #Make a single element vector
  s <- paste( s, collapse = "") 
  #cat("You picked TRUEEEE!!!") 
  }  
  return(s)
}
```

``` r
generate_dna(6, collapse = F)
```

    [1] "A" "G" "T" "G" "A" "T"

``` r
generate_dna(6, collapse = T)
```

    [1] "AGGGCT"

``` r
generate_dna(6)
```

    [1] "T" "A" "C" "A" "T" "A"

> **Q2c.** Finally, create a final version of your function that prints
> out a FASTA format sequence with an id line indicating the sequence
> length. For example:

``` r
len <- 9
paste(">len", len, sep="")
```

    [1] ">len9"

``` r
generate_dna <- function(len, fasta=FALSE) {
  
  #Multi-element nucleotide vector
  s <- sample(x=c("A","G","T","C"), size=len, replace = TRUE)
  
  if(fasta) {
  #Make a single element vector
  s <- paste( s, collapse = "") 
  
  ##Add fasta id line
  id <- paste(">length", len, sep="")
  s <- paste(id, s, sep="\n")
  cat(s)
  }  
  return(s)
}
```

``` r
x <- generate_dna(10, fasta=T)
```

    >length10
    TTAGCTCCAG

## A new generate protein function

> **Q3** Write a function generate_protein() that returns a random
> peptide/protein sequence of a length specified by the user. For
> example generate_protein(6) might return “WQRTAG”.

``` r
#Use these letters from page 1 to create the amino acids 
aa <- c("A", "R", "N", "D", "C", "E", "Q", "G", "H", "I", "L", "K", "M", "F", "P", "S","T", "W", "Y", "V")

generate_protein <- function(len, fasta=FALSE) {
  
  #Multi-element amino acid vector
  s <- sample(x=aa , size=len, replace = TRUE)
  
  if(fasta) {
  #Make a single element vector
  s <- paste(s, collapse = "") 
  
  ##Add fasta id line
  id <- paste(">length", len, sep="")
  s <- paste(id, s, "\n", sep="\n")
  cat(s)
  }  
  return(s)
}
```

``` r
x <- generate_protein(6, fasta=T)
```

    >length6
    PTIPSN

## Generate random protein sequence

``` r
x <- generate_protein(6, fasta=T)
```

    >length6
    SLARIC

``` r
x <- generate_protein(7, fasta=T)
```

    >length7
    FSWEQAK

``` r
x <- generate_protein(8, fasta=T)
```

    >length8
    MGPGMAVD

``` r
x <- generate_protein(9, fasta=T)
```

    >length9
    EDNLSISHE

``` r
x <- generate_protein(10, fasta=T)
```

    >length10
    VATEDKALMW

``` r
x <- generate_protein(11, fasta=T)
```

    >length11
    DMCGMKKPPKM

``` r
x <- generate_protein(12, fasta=T)
```

    >length12
    LGQNFCWPHHWY

``` r
x <- generate_protein(13, fasta=T)
```

    >length13
    YGRDKRDPNGQSQ

We can do this with a `for()` loop. A for loop iterates over each
element.

``` r
for(i in 1:10) {
  cat(i, "\n")
}
```

    1 
    2 
    3 
    4 
    5 
    6 
    7 
    8 
    9 
    10 

``` r
for(len in 6:13) {
  cat("length =", len, "\n")
  x <- generate_protein(len, fasta=T)
}
```

    length = 6 
    >length6
    FAFYVY

    length = 7 
    >length7
    CIQHLAG

    length = 8 
    >length8
    SSQMQTAK

    length = 9 
    >length9
    RRDGICYVT

    length = 10 
    >length10
    VDIMHWDHAN

    length = 11 
    >length11
    KHLRYMNNCHH

    length = 12 
    >length12
    FVWEKGVIHDSL

    length = 13 
    >length13
    IMGATSCSHKPAI

``` r
sapply(3:13, generate_protein, fasta=T)
```

    >length3
    QWH

    >length4
    TDWR

    >length5
    RVGKI

    >length6
    PVKHRT

    >length7
    SGVSHNL

    >length8
    YADSQQVP

    >length9
    KHASVGKEL

    >length10
    KVAKLLIMCD

    >length11
    TSLISDPFGSI

    >length12
    YGDALVQPNMEL

    >length13
    EFCWRDTSGPQHH

     [1] ">length3\nQWH\n\n"            ">length4\nTDWR\n\n"          
     [3] ">length5\nRVGKI\n\n"          ">length6\nPVKHRT\n\n"        
     [5] ">length7\nSGVSHNL\n\n"        ">length8\nYADSQQVP\n\n"      
     [7] ">length9\nKHASVGKEL\n\n"      ">length10\nKVAKLLIMCD\n\n"   
     [9] ">length11\nTSLISDPFGSI\n\n"   ">length12\nYGDALVQPNMEL\n\n" 
    [11] ">length13\nEFCWRDTSGPQHH\n\n"

## BLASTp search against nr - are your peptides “unique in nature”?

> **Q5.** Take your FASTA-formatted peptides from Q4 and run them as a
> single BLASTp search against the Non-redundant protein sequences (nr)
> database at https://blast.ncbi.nlm.nih.gov/. For this question do not
> restrict the organism (leave the Organism field blank so that the full
> nr database is searched) cover not 100 = unique

| Length | %cov | %ide  | Unique(Y/N) |
|--------|------|-------|-------------|
| 6      | 83   | 90    | Y           |
| 7      | 100  | 69.23 | Y           |
| 8      | 71   | 100   | Y           |
| 9      | 67   | 90    | Y           |
| 10     | 75   | 84.62 | Y           |
| 11     | 82   | 81.25 | Y           |
| 12     | 100  | 53.85 | Y           |
| 13     | 77   | 90.91 | Y           |

> **Q5a.** At which sequence length do your randomly generated peptides
> start to look “unique in nature”(i.e. no 100% coverage + 100% identity
> hit)? \[1 pt\]

The randomly generated peptides start to look “unique in nature” at the
first sequence length 6.

> **Q5b.** Speculate why very short random peptides are almost always
> found in nr, while longer ones typically are not. Your answer should
> refer both to the size of the sequence space (20𝐿 for a peptide of
> length 𝐿) and to the size of the known protein universe. \[1 pt\]

It all comes down to sequence size and protein universe. Very short
random peptides are always found because nature typically explores
shorter and functional peptides if we use 20^L where L is a shorter
sequence number like 5, 6, or 7, the sequence is more likely to occur
multiple times throught the nr database because it is samller than the
number of windows. Whereas if the length was 20 for a larger peptide and
it was 20^20 it puts it into a much larger protein pool which makes it
less probable to occur bc it is greater than the numbers of windows that
can be sampled in the protein universe.

> **Q6.** In 3–6 sentences total and using your Q5 data and the
> reasoning from Q5b, what do you think this minimum length is and why
> might it be a bad design choice for the immune system to present very
> short peptides? \[3 pt\]

Based on the data in Q5, the minimum length is 6 amino acids. This is
the shortest peptide tested without a match of both 100% identiny and
100% coverage. As the length of the peptide increase, the number of
possible sequences grows rapidly, while the known protein universe
includes a limited window of sequences. Due to this, shorter peptides
are more likely to take place in our own proteins and pathogens. With
the possibilities of shared peptide sequences, it makes it harder for
the immune systems to differentiate between pathogens and the body’s own
cells.
