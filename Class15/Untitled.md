# Class15
Istarlin Noor(200099335)

Nano is a simple text editor. Some key UNIX commands include

- pwd: Print Working Directory (where we are)
- cd: Change Directory (move around)
- ls: List Files in Current Directory
- mikdir: Make a New Directory (new folder)
- less: Pager to display/read txt files (q to exit)
- rm: Remove, i.e delete: BE CAREFULLL !!!!!!!!!

> Q. Can you list out all PDF files in your downloads?

ls ~/Downloads/\*.pdf

> Q. Can I create a new dir in my ~/Downloads dir called pdfs

mkdir ~/Downloads/pdfs

> Q. Can I move all of my downloads pdf files to my new pdfs dir
> (i.e. tidy up all of my PDF files…)

mv ~/Downloads/\*.pdf ~/Downloads/pdfs/.

Change the permissions on our AWS keyfile:

chmod 400 “~/Downloads/bimm143_inoor.pem”

KEY=“/Users/istarlinnoor/Downloads/bimm143_inoor.pem”

# Save the KEY file to a shell variable \$KEY

KEY=“/Users/istarlinnoor/Downloads/bimm143_inoor.pem”
SERVER=“ubuntu@ec2-16-145-223-206.us-west-2.compute.amazonaws.com”

# Connect to remote machine

ssh -i \$KEY \$SERVER scp -i \$KEY
\$SERVER:/home/ubuntu/work/mm-second.x.zebrafish.tsv .

> Q1.What does the star character accomplish in gunzip \*.faa.gz command
> here?

The star character matches any of the characters that have the faa.gz in
them in order to produce an output of all 3.

> Q2.How many sequences are in this mouse.1.protein.faa file? Hint: Try
> using grep to figure this out…

57055

> Q3. What happens if you run the above head command without the \>
> mm-first.fa part?

Without it the head function will print the first 11 lines.

> Q4. What happens if you were to use two ‘\>’ symbols (i.e. \>\>
> mm-first.fa)?

If two ‘\>’ are used then it causes the output to appear twice.

> Q5.How would you determine how many sequences are in the mm-second.fa
> file?

By running “grep -c ‘^\>’ mm-second.fa” it counts the fasta headers.

> Q6.From reading your results into R how many alignments did we
> generate statistics for in total?

``` r
library(ggplot2)

res <- read.delim("mm-second.x.zebrafish.tsv", header = FALSE)
colnames(res) <- c(
  "qseqid", "sseqid", "pident", "length", "mismatch", "gapopen",
  "qstart", "qend", "sstart", "send", "evalue", "bitscore"
)
```

> Q7.Using the ggplot2 package make a histogram of the bitscore values.
> What do you notice here? Recall that larger bitscores are better. What
> are the 6 number summary statistics of these bitscore values?

``` r
ggplot(res, aes(x = bitscore)) +
  geom_histogram(bins = 30, fill = "steelblue", color = "white") +
  labs(x = "Bitscore", y = "Number of alignments")
```

![](Untitled_files/figure-commonmark/unnamed-chunk-2-1.png)

``` r
summary(res$bitscore)
```

       Min. 1st Qu.  Median    Mean 3rd Qu.    Max. 
       26.2   184.0   225.0   223.3   266.0   897.0 

> Q8. From a new plot determine if there is a straightforward
> relationship between percent identity (pident) and bitscore (bitscore)
> for the alignments we generated (i.e. a plot of pident vs bitscore)?

Percent identity alone is not able to accurately predict bitscore. Some
alignments can have similair percent identities and extremely different
bitscores.

``` r
ggplot(res, aes(x = pident, y = bitscore)) +
  geom_point(alpha = 0.25) +
  labs(x = "Percent identity (%)", y = "Bitscore")
```

![](Untitled_files/figure-commonmark/unnamed-chunk-3-1.png)

> Q9. Finally, generate the following plot with associated trend line.

``` r
ggplot(res, aes(x = pident * length, y = bitscore)) +
  geom_point(alpha = 0.25) +
  geom_smooth(method = "lm", formula = y ~ x, se = FALSE, color = "red") +
  labs(x = "Percent identity × alignment length", y = "Bitscore")
```

![](Untitled_files/figure-commonmark/unnamed-chunk-4-1.png)

> Q10. Can you generate a similar plot with -log(evalue) on the y-axis?
> Why do we typically work with -log values in this case? Note that an
> E-value of exactly 0 gives Inf here, so those points will be dropped
> from your plot.

``` r
ggplot(subset(res, evalue > 0),
       aes(x = pident * length, y = -log(evalue))) +
  geom_point(alpha = 0.25) +
  geom_smooth(method = "lm", formula = y ~ x, se = FALSE, color = "red") +
  labs(x = "Percent identity × alignment length", y = "−log(E-value)")
```

![](Untitled_files/figure-commonmark/unnamed-chunk-5-1.png)
