I'm adding all this work to the bottom of the `pca_vs_ic50/adegenet.r` file. Would be nice to have two supplemental lists:

1. **List of all loadings/variants that explain variation along the PC2 axis, which nearly accounts for the overwhelming majority of the difference between CP3 and CP4.** First, get the list of loadings that explain variation along the PC2 axis. Using `adegenet` and `vcfR`. Plotting the loadings along PC2 show a subset of variants that are clearly more explanatory, these are all roughly above 0.025. So filter for these. Ends up being 1007 variants. These are at `pca_vs_ic50/pc2_snps.txt` and annotated variants are at `pca_vs_ic50/pc2_snps.anno`.
 
2. **List of all loadings/variants that are non-synonymous in CP4. These have the best chance of explaining the treatment failure phenotype in CP4.** To do this, I need to get the list of the CP4 isolates and subset the VCF based on this: 

```
## First, subset down to just the CP4 individuals
vcftools --vcf ../variants/slimmed.recode.84fix.vcf --keep ../dadi/data/cp_groups/cp4.txt --recode --out cp4.snps

## Then, grab just the SNPs that have data in here
grep "^#" cp4.snps.recode.vcf > cp4.snps.vcf
grep -P "\t1:" cp4.snps.recode.vcf >> cp4.snps.vcf

## I ran the PC2 variants through SnpEff
## Then, I selected just the non-synonymous and introduced stop variants
grep "NON_SYN\|STOP_GAINED" pc2_snps.anno > pc2_snps.dS.stop

## Then, compare my PC2 SNPs to my CP4 SNPs (sorry the naming is so similar)
bedtools intersect -a pc2_snps.dS.stop -b ../variants/cp4.snps.vcf > pc2_snps_mut_in_cp4.txt
```

So, this takes us from 7228 total SNPs, down to ~3200 CP4 SNPs, and from ~1000 PrinComp2 SNPs to ~600 non-synonymous SNPs to ~300 non-synonymous SNPs that are "mutant" (i.e. non-3D7) in CP4.

