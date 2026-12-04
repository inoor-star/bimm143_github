# Class11
Istarlin Noor(TSS:200099335)

## Background

We ran 3 Alphafold2 predictions

-HIV-PR_monomer -HIV-PR_dimer -My find-a-gene protein sequence

Here we analyze the resulting models and make some diagnostic plots
inform on model reliability

## 1. HIV_monomer

``` r
results_dir <- "monomer_94b5b"
```

``` r
pdb_files <- list.files(path = results_dir, pattern = ".pdb", full.names = TRUE, ) 

basename(pdb_files)
```

    [1] "monomer_94b5b_unrelaxed_rank_001_alphafold2_ptm_model_4_seed_000.pdb"
    [2] "monomer_94b5b_unrelaxed_rank_002_alphafold2_ptm_model_5_seed_000.pdb"
    [3] "monomer_94b5b_unrelaxed_rank_003_alphafold2_ptm_model_3_seed_000.pdb"
    [4] "monomer_94b5b_unrelaxed_rank_004_alphafold2_ptm_model_2_seed_000.pdb"
    [5] "monomer_94b5b_unrelaxed_rank_005_alphafold2_ptm_model_1_seed_000.pdb"

``` r
library(bio3d)

pdbs <- pdbaln(pdb_files, fit=TRUE, exefile="msa")
```

    Reading PDB files:
    monomer_94b5b/monomer_94b5b_unrelaxed_rank_001_alphafold2_ptm_model_4_seed_000.pdb
    monomer_94b5b/monomer_94b5b_unrelaxed_rank_002_alphafold2_ptm_model_5_seed_000.pdb
    monomer_94b5b/monomer_94b5b_unrelaxed_rank_003_alphafold2_ptm_model_3_seed_000.pdb
    monomer_94b5b/monomer_94b5b_unrelaxed_rank_004_alphafold2_ptm_model_2_seed_000.pdb
    monomer_94b5b/monomer_94b5b_unrelaxed_rank_005_alphafold2_ptm_model_1_seed_000.pdb
    .....

    Extracting sequences

    pdb/seq: 1   name: monomer_94b5b/monomer_94b5b_unrelaxed_rank_001_alphafold2_ptm_model_4_seed_000.pdb 
    pdb/seq: 2   name: monomer_94b5b/monomer_94b5b_unrelaxed_rank_002_alphafold2_ptm_model_5_seed_000.pdb 
    pdb/seq: 3   name: monomer_94b5b/monomer_94b5b_unrelaxed_rank_003_alphafold2_ptm_model_3_seed_000.pdb 
    pdb/seq: 4   name: monomer_94b5b/monomer_94b5b_unrelaxed_rank_004_alphafold2_ptm_model_2_seed_000.pdb 
    pdb/seq: 5   name: monomer_94b5b/monomer_94b5b_unrelaxed_rank_005_alphafold2_ptm_model_1_seed_000.pdb 

``` r
pdbs
```

                                   1        .         .         .         .         50 
    [Truncated_Name:1]monomer_94   PQITLWQRPLVTIKIGGQLKEALLDTGADDTVLEEMSLPGRWKPKMIGGI
    [Truncated_Name:2]monomer_94   PQITLWQRPLVTIKIGGQLKEALLDTGADDTVLEEMSLPGRWKPKMIGGI
    [Truncated_Name:3]monomer_94   PQITLWQRPLVTIKIGGQLKEALLDTGADDTVLEEMSLPGRWKPKMIGGI
    [Truncated_Name:4]monomer_94   PQITLWQRPLVTIKIGGQLKEALLDTGADDTVLEEMSLPGRWKPKMIGGI
    [Truncated_Name:5]monomer_94   PQITLWQRPLVTIKIGGQLKEALLDTGADDTVLEEMSLPGRWKPKMIGGI
                                   ************************************************** 
                                   1        .         .         .         .         50 

                                  51        .         .         .         .        99 
    [Truncated_Name:1]monomer_94   GGFIKVRQYDQILIEICGHKAIGTVLVGPTPVNIIGRNLLTQIGCTLNF
    [Truncated_Name:2]monomer_94   GGFIKVRQYDQILIEICGHKAIGTVLVGPTPVNIIGRNLLTQIGCTLNF
    [Truncated_Name:3]monomer_94   GGFIKVRQYDQILIEICGHKAIGTVLVGPTPVNIIGRNLLTQIGCTLNF
    [Truncated_Name:4]monomer_94   GGFIKVRQYDQILIEICGHKAIGTVLVGPTPVNIIGRNLLTQIGCTLNF
    [Truncated_Name:5]monomer_94   GGFIKVRQYDQILIEICGHKAIGTVLVGPTPVNIIGRNLLTQIGCTLNF
                                   ************************************************* 
                                  51        .         .         .         .        99 

    Call:
      pdbaln(files = pdb_files, fit = TRUE, exefile = "msa")

    Class:
      pdbs, fasta

    Alignment dimensions:
      5 sequence rows; 99 position columns (99 non-gap, 0 gap) 

    + attr: xyz, resno, b, chain, id, ali, resid, sse, call

### RMSD of all models to each other (i.e pairwise RMSD)

``` r
rd <- rmsd(pdbs, fit=T)
```

    Warning in rmsd(pdbs, fit = T): No indices provided, using the 99 non NA positions

``` r
range(rd)
```

    [1] 0.000 1.233

``` r
library(pheatmap)

colnames(rd) <- paste0("m",1:5)
rownames(rd) <- paste0("m",1:5)
pheatmap(rd)
```

![](Class11_pt2_files/figure-commonmark/unnamed-chunk-5-1.png)

``` r
# Read a reference PDB structure
pdb <- read.pdb("1hsg")
```

      Note: Accessing on-line PDB file

``` r
plotb3(pdbs$b[1,], typ="l", lwd=2, sse=pdb)
```

    Warning in plotb3(pdbs$b[1, ], typ = "l", lwd = 2, sse = pdb): Length of input
    'sse' does not equal the length of input 'x'; Ignoring 'sse'

``` r
points(pdbs$b[2,], typ="l", col="red")
points(pdbs$b[3,], typ="l", col="blue")
points(pdbs$b[4,], typ="l", col="darkgreen")
points(pdbs$b[5,], typ="l", col="orange")
abline(v=100, col="gray")
```

![](Class11_pt2_files/figure-commonmark/unnamed-chunk-7-1.png)

``` r
core <- core.find(pdbs)
```

     core size 98 of 99  vol = 2.234 
     core size 97 of 99  vol = 1.942 
     core size 96 of 99  vol = 1.718 
     core size 95 of 99  vol = 1.475 
     core size 94 of 99  vol = 1.195 
     core size 93 of 99  vol = 0.956 
     core size 92 of 99  vol = 0.736 
     core size 91 of 99  vol = 0.494 
     FINISHED: Min vol ( 0.5 ) reached

``` r
core.inds <- print(core, vol=0.5)
```

    # 92 positions (cumulative volume <= 0.5 Angstrom^3) 
      start end length
    1     3   3      1
    2     6  96     91

``` r
xyz <- pdbfit(pdbs, core.inds, outpath="corefit_structures")
```

### RMSF - how far apart each amino acid is across all 5 ALphaFold models

``` r
rf <- rmsf(xyz)

plotb3(rf, sse=pdb)
```

    Warning in plotb3(rf, sse = pdb): Length of input 'sse' does not equal the
    length of input 'x'; Ignoring 'sse'

``` r
abline(v=100, col="gray", ylab="RMSF")
```

![](Class11_pt2_files/figure-commonmark/unnamed-chunk-11-1.png)

### Predicted Alignment Error for Domains

``` r
# AlphaFold produces an output called PAE. The files below are files that produce a useful inter domain.

library(jsonlite)

# Listing of all PAE JSON files
pae_files <- list.files(path=results_dir,
                        pattern=".*model.*\\.json",
                        full.names = TRUE)
```

``` r
pae1 <- read_json(pae_files[1],simplifyVector = TRUE)
pae5 <- read_json(pae_files[5],simplifyVector = TRUE)

attributes(pae1)
```

    $names
    [1] "plddt"   "max_pae" "pae"     "ptm"    

``` r
# Per-residue pLDDT scores 
# same as B-factor of PDB..
head(pae1$plddt) 
```

    [1] 90.31 92.69 90.75 91.56 92.62 92.69

``` r
# Maximum PAE values are useful. The lower the PAE score the better

pae1$max_pae
```

    [1] 16.1875

``` r
pae5$max_pae
```

    [1] 19.57812

``` r
# Plot the number of residues for the PAE scores 

plot.dmat(pae1$pae, 
          xlab="Residue Position (i)",
          ylab="Residue Position (j)")
```

![](Class11_pt2_files/figure-commonmark/unnamed-chunk-16-1.png)

``` r
plot.dmat(pae5$pae, 
          xlab="Residue Position (i)",
          ylab="Residue Position (j)",
          grid.col = "black",
          zlim=c(0,30))
```

![](Class11_pt2_files/figure-commonmark/unnamed-chunk-17-1.png)

``` r
plot.dmat(pae1$pae, 
          xlab="Residue Position (i)",
          ylab="Residue Position (j)",
          grid.col = "black",
          zlim=c(0,30))
```

![](Class11_pt2_files/figure-commonmark/unnamed-chunk-18-1.png)

### Read the AF msa

``` r
aln_file <- list.files(path=results_dir,
                       pattern=".a3m$",
                        full.names = TRUE)
aln_file
```

    [1] "monomer_94b5b/monomer_94b5b.a3m"

``` r
aln <- read.fasta(aln_file[1], to.upper = TRUE)
```

    [1] " ** Duplicated sequence id's: 101 **"

``` r
dim(aln$ali)
```

    [1] 5397  132

### Residue Conservation

``` r
sim <- conserv(aln)
```

``` r
plotb3(sim[1:99], sse=trim.pdb(pdb, chain="A"),
       ylab="Conservation Score")
```

![](Class11_pt2_files/figure-commonmark/unnamed-chunk-23-1.png)

``` r
con <- consensus(aln, cutoff = 0.9)
con$seq
```

      [1] "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-"
     [19] "-" "-" "-" "-" "-" "-" "D" "T" "G" "A" "-" "-" "-" "-" "-" "-" "-" "-"
     [37] "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-"
     [55] "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-"
     [73] "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-"
     [91] "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-"
    [109] "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-"
    [127] "-" "-" "-" "-" "-" "-"

``` r
m1.pdb <- read.pdb(pdb_files[1])
occ <- vec2resno(sim[1:99], m1.pdb$atom$resno)
write.pdb(m1.pdb, o=occ, file="m1_conserv.pdb")
```

## 2. HIV-PR Dimer

``` r
# load the models

library(bio3d)

results_dir <- "HIV_PR_Dimer_FULL_23119"

pdb_files <- list.files(path = results_dir, pattern = ".pdb$", full.names = TRUE)

basename(pdb_files)
```

    [1] "HIV_PR_Dimer_FULL_23119_unrelaxed_rank_001_alphafold2_multimer_v3_model_4_seed_000.pdb"
    [2] "HIV_PR_Dimer_FULL_23119_unrelaxed_rank_002_alphafold2_multimer_v3_model_1_seed_000.pdb"
    [3] "HIV_PR_Dimer_FULL_23119_unrelaxed_rank_003_alphafold2_multimer_v3_model_5_seed_000.pdb"
    [4] "HIV_PR_Dimer_FULL_23119_unrelaxed_rank_004_alphafold2_multimer_v3_model_2_seed_000.pdb"
    [5] "HIV_PR_Dimer_FULL_23119_unrelaxed_rank_005_alphafold2_multimer_v3_model_3_seed_000.pdb"

``` r
# Align the files from the dimer results

pdbs <- pdbaln(pdb_files, fit = TRUE, exefile = "MSA")
```

    Reading PDB files:
    HIV_PR_Dimer_FULL_23119/HIV_PR_Dimer_FULL_23119_unrelaxed_rank_001_alphafold2_multimer_v3_model_4_seed_000.pdb
    HIV_PR_Dimer_FULL_23119/HIV_PR_Dimer_FULL_23119_unrelaxed_rank_002_alphafold2_multimer_v3_model_1_seed_000.pdb
    HIV_PR_Dimer_FULL_23119/HIV_PR_Dimer_FULL_23119_unrelaxed_rank_003_alphafold2_multimer_v3_model_5_seed_000.pdb
    HIV_PR_Dimer_FULL_23119/HIV_PR_Dimer_FULL_23119_unrelaxed_rank_004_alphafold2_multimer_v3_model_2_seed_000.pdb
    HIV_PR_Dimer_FULL_23119/HIV_PR_Dimer_FULL_23119_unrelaxed_rank_005_alphafold2_multimer_v3_model_3_seed_000.pdb
    .....

    Extracting sequences

    pdb/seq: 1   name: HIV_PR_Dimer_FULL_23119/HIV_PR_Dimer_FULL_23119_unrelaxed_rank_001_alphafold2_multimer_v3_model_4_seed_000.pdb 
    pdb/seq: 2   name: HIV_PR_Dimer_FULL_23119/HIV_PR_Dimer_FULL_23119_unrelaxed_rank_002_alphafold2_multimer_v3_model_1_seed_000.pdb 
    pdb/seq: 3   name: HIV_PR_Dimer_FULL_23119/HIV_PR_Dimer_FULL_23119_unrelaxed_rank_003_alphafold2_multimer_v3_model_5_seed_000.pdb 
    pdb/seq: 4   name: HIV_PR_Dimer_FULL_23119/HIV_PR_Dimer_FULL_23119_unrelaxed_rank_004_alphafold2_multimer_v3_model_2_seed_000.pdb 
    pdb/seq: 5   name: HIV_PR_Dimer_FULL_23119/HIV_PR_Dimer_FULL_23119_unrelaxed_rank_005_alphafold2_multimer_v3_model_3_seed_000.pdb 

### RMSD

``` r
dim(pdbs$ali)
```

    [1]   5 198

``` r
rd <- rmsd(pdbs, fit=TRUE)
```

    Warning in rmsd(pdbs, fit = TRUE): No indices provided, using the 198 non NA positions

``` r
range(rd)
```

    [1]  0.000 14.629

### RMSD Heatmap

``` r
library(pheatmap)

colnames(rd) <- paste0("m",1:5)
rownames(rd) <- paste0("m",1:5)
pheatmap(rd)
```

![](Class11_pt2_files/figure-commonmark/unnamed-chunk-29-1.png)

### RMSF

``` r
core <- core.find(pdbs)
```

     core size 197 of 198  vol = 1872.881 
     core size 196 of 198  vol = 1605.641 
     core size 195 of 198  vol = 1547.914 
     core size 194 of 198  vol = 1496.429 
     core size 193 of 198  vol = 1449.806 
     core size 192 of 198  vol = 1404.336 
     core size 191 of 198  vol = 1356.877 
     core size 190 of 198  vol = 1309.147 
     core size 189 of 198  vol = 1268.643 
     core size 188 of 198  vol = 1227.382 
     core size 187 of 198  vol = 1191.974 
     core size 186 of 198  vol = 1155.041 
     core size 185 of 198  vol = 1119.491 
     core size 184 of 198  vol = 1083.066 
     core size 183 of 198  vol = 1040.142 
     core size 182 of 198  vol = 1000.162 
     core size 181 of 198  vol = 970.862 
     core size 180 of 198  vol = 935.079 
     core size 179 of 198  vol = 910.973 
     core size 178 of 198  vol = 887.586 
     core size 177 of 198  vol = 863.741 
     core size 176 of 198  vol = 835.328 
     core size 175 of 198  vol = 808.29 
     core size 174 of 198  vol = 786.278 
     core size 173 of 198  vol = 763.657 
     core size 172 of 198  vol = 740.108 
     core size 171 of 198  vol = 720.227 
     core size 170 of 198  vol = 700.416 
     core size 169 of 198  vol = 680.01 
     core size 168 of 198  vol = 659.197 
     core size 167 of 198  vol = 634.61 
     core size 166 of 198  vol = 617.071 
     core size 165 of 198  vol = 598.979 
     core size 164 of 198  vol = 578.716 
     core size 163 of 198  vol = 563.211 
     core size 162 of 198  vol = 542.657 
     core size 161 of 198  vol = 522.028 
     core size 160 of 198  vol = 507.122 
     core size 159 of 198  vol = 493.981 
     core size 158 of 198  vol = 476.388 
     core size 157 of 198  vol = 463.632 
     core size 156 of 198  vol = 451.059 
     core size 155 of 198  vol = 440.423 
     core size 154 of 198  vol = 432.641 
     core size 153 of 198  vol = 422.721 
     core size 152 of 198  vol = 414.493 
     core size 151 of 198  vol = 404.579 
     core size 150 of 198  vol = 393.872 
     core size 149 of 198  vol = 383.239 
     core size 148 of 198  vol = 370.168 
     core size 147 of 198  vol = 357.845 
     core size 146 of 198  vol = 347.624 
     core size 145 of 198  vol = 336.72 
     core size 144 of 198  vol = 326.76 
     core size 143 of 198  vol = 316.244 
     core size 142 of 198  vol = 305.189 
     core size 141 of 198  vol = 294.233 
     core size 140 of 198  vol = 287.746 
     core size 139 of 198  vol = 278.784 
     core size 138 of 198  vol = 268.268 
     core size 137 of 198  vol = 259.973 
     core size 136 of 198  vol = 249.194 
     core size 135 of 198  vol = 239.401 
     core size 134 of 198  vol = 229.948 
     core size 133 of 198  vol = 223.335 
     core size 132 of 198  vol = 215.665 
     core size 131 of 198  vol = 209.228 
     core size 130 of 198  vol = 199.345 
     core size 129 of 198  vol = 188.637 
     core size 128 of 198  vol = 179.23 
     core size 127 of 198  vol = 170.511 
     core size 126 of 198  vol = 165.627 
     core size 125 of 198  vol = 161.021 
     core size 124 of 198  vol = 153.491 
     core size 123 of 198  vol = 146.626 
     core size 122 of 198  vol = 138.378 
     core size 121 of 198  vol = 133.134 
     core size 120 of 198  vol = 130.695 
     core size 119 of 198  vol = 123.462 
     core size 118 of 198  vol = 115.646 
     core size 117 of 198  vol = 108.722 
     core size 116 of 198  vol = 99.982 
     core size 115 of 198  vol = 94.261 
     core size 114 of 198  vol = 89.613 
     core size 113 of 198  vol = 81.445 
     core size 112 of 198  vol = 73.763 
     core size 111 of 198  vol = 66.635 
     core size 110 of 198  vol = 58.806 
     core size 109 of 198  vol = 53.897 
     core size 108 of 198  vol = 50.397 
     core size 107 of 198  vol = 46.787 
     core size 106 of 198  vol = 43.178 
     core size 105 of 198  vol = 39.378 
     core size 104 of 198  vol = 34.546 
     core size 103 of 198  vol = 31.862 
     core size 102 of 198  vol = 27.586 
     core size 101 of 198  vol = 24.376 
     core size 100 of 198  vol = 22.178 
     core size 99 of 198  vol = 19.307 
     core size 98 of 198  vol = 16.769 
     core size 97 of 198  vol = 13.558 
     core size 96 of 198  vol = 11.254 
     core size 95 of 198  vol = 9.062 
     core size 94 of 198  vol = 6.967 
     core size 93 of 198  vol = 5.877 
     core size 92 of 198  vol = 4.804 
     core size 91 of 198  vol = 3.891 
     core size 90 of 198  vol = 3.028 
     core size 89 of 198  vol = 1.922 
     core size 88 of 198  vol = 1.471 
     core size 87 of 198  vol = 1.118 
     core size 86 of 198  vol = 0.861 
     core size 85 of 198  vol = 0.776 
     core size 84 of 198  vol = 0.706 
     core size 83 of 198  vol = 0.648 
     core size 82 of 198  vol = 0.585 
     core size 81 of 198  vol = 0.529 
     core size 80 of 198  vol = 0.478 
     FINISHED: Min vol ( 0.5 ) reached

``` r
core.inds <- print(core, vol=0.5)
```

    # 81 positions (cumulative volume <= 0.5 Angstrom^3) 
      start end length
    1    10  15      6
    2    17  49     33
    3    52  66     15
    4    68  94     27

``` r
xyz <- pdbfit(pdbs, core.inds, outpath="dimer_corefit_structures")
```

``` r
rf <- rmsf(xyz)

plotb3(rf, sse=pdb, ylab="RMSF")
abline(v=100, col="gray")
```

![](Class11_pt2_files/figure-commonmark/unnamed-chunk-33-1.png)

### Read the AF msa

``` r
# AlphaFold Alignment
aln_file <- list.files(path=results_dir,
                       pattern=".a3m$",
                        full.names = TRUE)
aln_file
```

    [1] "HIV_PR_Dimer_FULL_23119/HIV_PR_Dimer_FULL_23119.a3m"

``` r
aln <- read.fasta(aln_file[1], to.upper = TRUE)
```

    [1] " ** Duplicated sequence id's: 101 **"
    [2] " ** Duplicated sequence id's: 101 **"

``` r
dim(aln$ali)
```

    [1] 5397  132

### Residue Conservation

``` r
sim <- conserv(aln)
```

``` r
pdb <- read.pdb("1hsg")
```

      Note: Accessing on-line PDB file

    Warning in get.pdb(file, path = tempdir(), verbose = FALSE):
    /var/folders/cm/f22533tn2ml7p6f6ngjtg7lc0000gn/T//RtmpivAD43/1hsg.pdb exists.
    Skipping download

``` r
plotb3(sim[1:99], sse=trim.pdb(pdb, chain="A"),
       ylab="Conservation Score")
```

![](Class11_pt2_files/figure-commonmark/unnamed-chunk-38-1.png)

``` r
con <- consensus(aln, cutoff = 0.9)
con$seq
```

      [1] "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-"
     [19] "-" "-" "-" "-" "-" "-" "D" "T" "G" "A" "-" "-" "-" "-" "-" "-" "-" "-"
     [37] "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-"
     [55] "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-"
     [73] "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-"
     [91] "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-"
    [109] "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-"
    [127] "-" "-" "-" "-" "-" "-"

``` r
m1.pdb <- read.pdb(pdb_files[1])
occ <- vec2resno(c(sim[1:99], sim[1:99]), m1.pdb$atom$resno)
write.pdb(m1.pdb, o=occ, file="dimer_conserv.pdb")
```

### pLDDT and PAE score plots

``` r
library(jsonlite)

# Listing of all PAE JSON files
pae_files <- list.files(path=results_dir,
                        pattern=".*model.*\\.json",
                        full.names = TRUE)
```

``` r
pae1 <- read_json(pae_files[1],simplifyVector = TRUE)
pae5 <- read_json(pae_files[5],simplifyVector = TRUE)

attributes(pae1)
```

    $names
    [1] "plddt"   "max_pae" "pae"     "ptm"     "iptm"    "ipsae"   "pdockq" 
    [8] "pdockq2"

``` r
# Per-residue pLDDT scores 
#  same as B-factor of PDB..
head(pae1$plddt) 
```

    [1] 90.88 93.25 93.75 92.94 95.25 89.50

``` r
pae1$max_pae
```

    [1] 12.60156

``` r
pae5$max_pae
```

    [1] 29.25

``` r
plot.dmat(pae5$pae, 
          xlab="Residue Position (i)",
          ylab="Residue Position (j)",
          grid.col = "black",
          zlim=c(0,30))
```

![](Class11_pt2_files/figure-commonmark/unnamed-chunk-46-1.png)

``` r
plot.dmat(pae1$pae, 
          xlab="Residue Position (i)",
          ylab="Residue Position (j)",
          grid.col = "black",
          zlim=c(0,30))
```

![](Class11_pt2_files/figure-commonmark/unnamed-chunk-47-1.png)

``` r
plot(pae1$plddt, type = "l", ylim = c(0,100), xlab = "Residue Position", ylab = "pLDDT", col = "blue")

lines(pae5$plddt, col = "orange")

abline(v = 99.5, col = "grey", lty = 2)
```

![](Class11_pt2_files/figure-commonmark/unnamed-chunk-48-1.png)

## 3. My Find-A-Gene Sequence

``` r
# load the models

library(bio3d)

results_dir <- "Find_a_gene_50323"

pdb_files <- list.files(path = results_dir, pattern = ".pdb$", full.names = TRUE)

basename(pdb_files)
```

    [1] "Find_a_gene_50323_unrelaxed_rank_001_alphafold2_ptm_model_4_seed_000.pdb"
    [2] "Find_a_gene_50323_unrelaxed_rank_002_alphafold2_ptm_model_5_seed_000.pdb"
    [3] "Find_a_gene_50323_unrelaxed_rank_003_alphafold2_ptm_model_3_seed_000.pdb"
    [4] "Find_a_gene_50323_unrelaxed_rank_004_alphafold2_ptm_model_1_seed_000.pdb"
    [5] "Find_a_gene_50323_unrelaxed_rank_005_alphafold2_ptm_model_2_seed_000.pdb"

``` r
# Align the files from the dimer results

pdbs <- pdbaln(pdb_files, fit = TRUE, exefile = "msa")
```

    Reading PDB files:
    Find_a_gene_50323/Find_a_gene_50323_unrelaxed_rank_001_alphafold2_ptm_model_4_seed_000.pdb
    Find_a_gene_50323/Find_a_gene_50323_unrelaxed_rank_002_alphafold2_ptm_model_5_seed_000.pdb
    Find_a_gene_50323/Find_a_gene_50323_unrelaxed_rank_003_alphafold2_ptm_model_3_seed_000.pdb
    Find_a_gene_50323/Find_a_gene_50323_unrelaxed_rank_004_alphafold2_ptm_model_1_seed_000.pdb
    Find_a_gene_50323/Find_a_gene_50323_unrelaxed_rank_005_alphafold2_ptm_model_2_seed_000.pdb
    .....

    Extracting sequences

    pdb/seq: 1   name: Find_a_gene_50323/Find_a_gene_50323_unrelaxed_rank_001_alphafold2_ptm_model_4_seed_000.pdb 
    pdb/seq: 2   name: Find_a_gene_50323/Find_a_gene_50323_unrelaxed_rank_002_alphafold2_ptm_model_5_seed_000.pdb 
    pdb/seq: 3   name: Find_a_gene_50323/Find_a_gene_50323_unrelaxed_rank_003_alphafold2_ptm_model_3_seed_000.pdb 
    pdb/seq: 4   name: Find_a_gene_50323/Find_a_gene_50323_unrelaxed_rank_004_alphafold2_ptm_model_1_seed_000.pdb 
    pdb/seq: 5   name: Find_a_gene_50323/Find_a_gene_50323_unrelaxed_rank_005_alphafold2_ptm_model_2_seed_000.pdb 

### RMSD

``` r
dim(pdbs$ali)
```

    [1]   5 142

``` r
rd <- rmsd(pdbs, fit=TRUE)
```

    Warning in rmsd(pdbs, fit = TRUE): No indices provided, using the 142 non NA positions

``` r
range(rd)
```

    [1] 0.00 0.26

### RMSD Heatmap

``` r
library(pheatmap)

colnames(rd) <- paste0("m",1:5)
rownames(rd) <- paste0("m",1:5)
pheatmap(rd)
```

![](Class11_pt2_files/figure-commonmark/unnamed-chunk-52-1.png)

``` r
plotb3(pdbs$b[1,], typ="l", lwd=2, ylab="pLDDT", ylim=c(0,100))
points(pdbs$b[2,], typ="l", col="red")
points(pdbs$b[3,], typ="l", col="blue")
points(pdbs$b[4,], typ="l", col="darkgreen")
points(pdbs$b[5,], typ="l", col="orange")
abline(v=100, col="gray")
```

![](Class11_pt2_files/figure-commonmark/unnamed-chunk-53-1.png)

### RMSF

``` r
core <- core.find(pdbs)
```

     core size 141 of 142  vol = 0.122 
     FINISHED: Min vol ( 0.5 ) reached

``` r
core.inds <- print(core, vol=0.5)
```

    # 142 positions (cumulative volume <= 0.5 Angstrom^3) 
      start end length
    1     1 142    142

``` r
xyz <- pdbfit(pdbs, core.inds, outpath="gene_corefit_structures")
```

``` r
rf <- rmsf(xyz)

plotb3(rf, xlab= "Residue Position", ylab="RMSF")
```

![](Class11_pt2_files/figure-commonmark/unnamed-chunk-57-1.png)

### Read the AF msa

``` r
# AlphaFold Alignment
aln_file <- list.files(path=results_dir,
                       pattern=".a3m$",
                        full.names = TRUE)
aln_file
```

    [1] "Find_a_gene_50323/Find_a_gene_50323.a3m"

``` r
aln <- read.fasta(aln_file[1], to.upper = TRUE)
```

    [1] " ** Duplicated sequence id's: 101 **"

``` r
dim(aln$ali)
```

    [1] 4097  225

### Residue Conservation

``` r
sim <- conserv(aln)
```

``` r
query <- aln$ali[1,]
gene_sim <- sim[query !="-"]

length(gene_sim)
```

    [1] 142

``` r
plotb3(gene_sim, xlab="Residue Position", ylab="Conservation Score")
```

![](Class11_pt2_files/figure-commonmark/unnamed-chunk-62-1.png)

``` r
con <- consensus(aln, cutoff = 0.5)
con$seq
```

      [1] "-" "-" "-" "E" "K" "-" "-" "-" "-" "-" "-" "W" "-" "K" "-" "-" "-" "-"
     [19] "-" "-" "-" "-" "-" "A" "-" "-" "-" "-" "R" "-" "-" "-" "-" "-" "P" "Q"
     [37] "-" "-" "-" "-" "F" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-"
     [55] "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-"
     [73] "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-"
     [91] "-" "-" "-" "-" "-" "-" "-" "D" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-"
    [109] "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-"
    [127] "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "A" "-" "-" "-" "-" "-" "-"
    [145] "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-"
    [163] "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-"
    [181] "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-"
    [199] "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-"
    [217] "-" "-" "-" "-" "-" "-" "-" "-" "-"

``` r
m1.pdb <- read.pdb(pdb_files[1])
occ <- vec2resno(gene_sim, m1.pdb$atom$resno)
write.pdb(m1.pdb, o=occ, file="gene_conserv.pdb")
```

### pLDDT and PAE score plots

``` r
library(jsonlite)

results_dir <- "Find_a_gene_50323"

# Listing of all PAE JSON files
pae_files <- list.files(path=results_dir,
                        pattern="scores_rank_.*\\.json",
                        full.names = TRUE)

basename(pae_files)
```

    [1] "Find_a_gene_50323_scores_rank_001_alphafold2_ptm_model_4_seed_000.json"
    [2] "Find_a_gene_50323_scores_rank_002_alphafold2_ptm_model_5_seed_000.json"
    [3] "Find_a_gene_50323_scores_rank_003_alphafold2_ptm_model_3_seed_000.json"
    [4] "Find_a_gene_50323_scores_rank_004_alphafold2_ptm_model_1_seed_000.json"
    [5] "Find_a_gene_50323_scores_rank_005_alphafold2_ptm_model_2_seed_000.json"

``` r
pae1 <- read_json(pae_files[1],simplifyVector = TRUE)
pae5 <- read_json(pae_files[5],simplifyVector = TRUE)
```

``` r
plot(pae1$plddt,
     type = "l", col = "blue",
     ylim = c(0, 100),
     xlab = "Residue Position",
     ylab = "pLDDT")

lines(pae5$plddt, col = "orange")
```

![](Class11_pt2_files/figure-commonmark/unnamed-chunk-66-1.png)

``` r
plot.dmat(pae1$pae,
          xlab = "Residue Position (i)",
          ylab = "Residue Position (j)",
          zlim = c(0, 30))
```

![](Class11_pt2_files/figure-commonmark/unnamed-chunk-67-1.png)

``` r
plot.dmat(pae5$pae,
          xlab = "Residue Position (i)",
          ylab = "Residue Position (j)",
          zlim = c(0, 30))
```

![](Class11_pt2_files/figure-commonmark/unnamed-chunk-68-1.png)
