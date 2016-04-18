I'm adding all this work to the bottom of the `pca_vs_ic50/adegenet.r` file. Would be nice to have two supplemental lists:

1. **List of all loadings/variants that explain variation along the PC2 axis, which nearly accounts for the overwhelming majority of the difference between CP3 and CP4.** First, get the list of loadings that explain variation along the PC2 axis. Using `adegenet` and `vcfR`. Plotting the loadings along PC2 show a subset of variants that are clearly more explanatory, these are all roughly above 0.025. So filter for these. Ends up being 1007 variants. These are at `pca_vs_ic50/pc2_snps.txt` and annotated variants are at `pca_vs_ic50/pc2_snps.anno`.
 
2. **List of all loadings/variants that are non-synonymous in CP4. These have the best chance of explaining the treatment failure phenotype in CP4.** To do this, I need to get the list of the CP4 isolates and subset the VCF based on this: `vcftools --vcf vcf/slimmed.recode.vcf --keep $cp/cp4.txt --recode --out vcf/our.pf.cp4`



