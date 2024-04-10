This module is intended to provide functions to read different formats of genotype information

### read_hapmap
This function expects a uncompressed text file with the standart hapmap fields:
> rsallele, reference/alter, chromposition, strand, assembly, center, protLSID, assayLSID, panelQccode, Sample1, Sample2, ... SampleN
``` r
# Usage of read_hapmap function
first_snp = 12
last_snp = 791
ploidity = 2
sep = ""
path <- 'tests/hmp_fmt/geno_pruned_hmp.txt'
geno <- read_hapmap(path = path,
                  first_snp = first_snp,
                  last_snp = last_snp)  
geno <- read_hapmap(path = path,
+ first_snp = first_snp,
+ last_snp = last_snp)  

# Geneind object type
geno$geno
/// GENIND OBJECT /////////  
// 780 individuals; 3,553 loci; 7,106 alleles; size: 23.1 Mb  
// Basic content
  @tab:  780 x 7106 matrix of allele counts
  @loc.n.all: number of alleles per locus (range: 2-2)
  @loc.fac: locus factor for the 7106 columns of @tab
  @all.names: list of allele names for each locus
  @ploidy: ploidy of each individual  (range: 2-2)
  @type:  codom
  @call: adegenet::df2genind(X = mt, sep = sep, ploidy = ploidity)  
// Optional content
  - empty -  

#
> head(geno$meta)
        ID CHROM     POS
1  S1_120931     1  120931
2 S1_1050061     1 1050061
3 S1_1465208     1 1465208
4 S1_2158521     1 2158521
5 S1_2554038     1 2554038
6 S1_2625429     1 2625429
```

### read_vcf
This function expects a vcf file (could be compressed with bgzip)

```r
vcf_path <- 'tests/vcf_fmt/geno_pruned.vcf.gz'
geno <- read_vcf(vcf_path, ploidity = 2)'

Scanning file to determine attributes.
File attributes:
  meta lines: 25
  header_line: 26
  variant count: 3671
  column count: 789
Meta line 25 read in.
All meta lines processed.
gt matrix initialized.
Character matrix gt created.
  Character matrix gt rows: 3671
  Character matrix gt cols: 789
  skip: 0
  nrows: 3671
  row_num: 0
Processed variant: 3671
All variants processed

> geno$geno
/// GENIND OBJECT /////////

 // 780 individuals; 3,671 loci; 7,397 alleles; size: 24 Mb

 // Basic content
   @tab:  780 x 7397 matrix of allele counts
   @loc.n.all: number of alleles per locus (range: 2-4)
   @loc.fac: locus factor for the 7397 columns of @tab
   @all.names: list of allele names for each locus
   @ploidy: ploidy of each individual  (range: 2-2)
   @type:  codom
   @call: adegenet::df2genind(X = mt, sep = "/", ploidy = ploidity)

 // Optional content
   - empty -

head(geno$meta)
          ID CHROM     POS
1  S1_120931     1  120931
2 S1_1050061     1 1050061
3 S1_1465208     1 1465208
4 S1_2158521     1 2158521
5 S1_2554038     1 2554038
6 S1_2625429     1 2625429
```
### read_DArTSeq_SNP
```r
> dart_path <- 'tests/DartSeq_fmt/DartSeq/Report_DCob23-8528_SNP_mapping_2.csv'
> geno <- read_DArTSeq_SNP(dart_path,
+   snp_id = "AlleleID",
+   chr_name = "Chrom_Common_bean_Phaseolus_acutifolius_v10",
+   pos_name = "ChromPosSnp_Common_bean_Phaseolus_acutifolius_v10")

> geno$geno
/// GENIND OBJECT /////////

 // 94 individuals; 5,753 loci; 11,506 alleles; size: 13.4 Mb

 // Basic content
   @tab:  94 x 11506 matrix of allele counts
   @loc.n.all: number of alleles per locus (range: 2-2)
   @loc.fac: locus factor for the 11506 columns of @tab
   @all.names: list of allele names for each locus
   @ploidy: ploidy of each individual  (range: 2-2)
   @type:  codom
   @call: df2genind(X = xx[, ], sep = "/", ncode = 1, ind.names = x@ind.names, 
    pop = x@pop, NA.char = "-", ploidy = 2)

 // Optional content
   @other: a list containing: loc.metrics  ind.metrics  loc.metrics.flags  verbose  history 

> head(geno$meta)
                          ID CHROM      POS
1 24699607|F|0-10:G>T-10:G>T Chr02 32065595
2  8195939|F|0-33:G>A-33:G>A Chr06 21635158
3  3369353|F|0-14:C>T-14:C>T Chr02 44307619
4  3366767|F|0-47:C>A-47:C>A Chr03 27882629
5   33063722|F|0-5:G>C-5:G>C Chr06  9830612
6 33061009|F|0-29:G>A-29:G>A Chr11 52023083
```
### read_DArTSeq_PA

```r
> dart_PA_path <- 'tests/DartSeq_fmt/DartSeq/Report_DCob23-8528_SilicoDArT_1.csv'
> geno <- read_DArTSeq_PA(dart_PA_path,
                         marker_id = "CloneID",
                         chr_name = "Chrom_Common_bean_Phaseolus_acutifolius_v10",
                        pos_name = "ChromPosTag_Common_bean_Phaseolus_acutifolius_v10")
> geno$geno
/// GENIND OBJECT /////////

 // 94 individuals; 18,543 loci; 37,086 alleles; size: 31.8 Mb

 // Basic content
   @tab:  94 x 37086 matrix of allele counts
   @loc.n.all: number of alleles per locus (range: 2-2)
   @loc.fac: locus factor for the 37086 columns of @tab
   @all.names: list of allele names for each locus
   @ploidy: ploidy of each individual  (range: 2-2)
   @type:  codom
   @call: df2genind(X = xx[, ], sep = "/", ncode = 1, ind.names = x@ind.names, 
    pop = x@pop, NA.char = "-", ploidy = 2)

 // Optional content
   @other: a list containing: loc.metrics  history  loc.metrics.flags  verbose 

> head(geno$meta)
        ID CHROM      POS
1 16651782 Chr11 34133586
2 22335652 Chr06  8984453
3  3370899              0
4  8212877 Chr06 25882680
5  3370453 Chr02 22130661
6 22335105 Chr06 28419127
```
### read_DArT_Tag
```r

> counts.file = 'tests/DartSeq_fmt/DArT_TAG_sweet_potato/DP23-8340_Allele_match_counts_collapsed.csv'
> dosage.file = 'tests/DartSeq_fmt/DArT_TAG_sweet_potato/DP23-8340_Allele_Dose_Report.csv'
> ploidity <- 4
> geno <- read_DArT_Tag(counts.file=counts.file,
                      dosage.file=dosage.file,
                      ploidy = ploidity)

> geno$geno
/// GENIND OBJECT /////////

 // 367 individuals; 2,498 loci; 4,941 alleles; size: 8.4 Mb

 // Basic content
   @tab:  367 x 4941 matrix of allele counts
   @loc.n.all: number of alleles per locus (range: 1-2)
   @loc.fac: locus factor for the 4941 columns of @tab
   @all.names: list of allele names for each locus
   @ploidy: ploidy of each individual  (range: 4-4)
   @type:  codom
   @call: adegenet::df2genind(X = mt, sep = "/", ploidy = ploidity)

 // Optional content
   - empty -

> head(geno$meta)
                   ID CHROM     POS
1 solcap_snp_c2_36615 chr01  510745
2       PotVar0120130 chr01  602954
3 solcap_snp_c2_36639 chr01  717629
4 solcap_snp_c1_10926 chr01  828025
5  solcap_snp_c1_2426 chr01 1177430
6       PotVar0071738 chr01 1254782
```