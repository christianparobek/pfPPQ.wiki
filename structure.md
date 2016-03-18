We want to view PPQ and MQ IC50s on a PCA of the _P. falciparum_ WR1877 + WR1576 genetic structure. First, have to subset my VCF to exclude the recurrences:

    vcftools --remove-indv TB47R_201 --remove-indv TB55R_201 --vcf our_goods_UG.pass.vcf --out slimmed --recode

Now read into `adegenet` and make the PCAs.

#####11 November 2015
For a while I was using just the smaller dataset (~7K SNPs that were in all 78 samples). But there's no reason why we can't allow for a little bit of missing data. So now using the ~24K SNPs that were found in at least 80% of the 78 samples. Redrew PCA and it looks pretty much the same. The three subgroups in CP4 are a little more defined perhaps, but still all three are clearly closer to each other than to anything else.

#####18 March 2016
The Pf VCF for the Pf + Pv paper is slightly cleaned up (has the highest and lowest covered SNPs removed). Since that's the VCF I have right now, I'm taking that to remake our Pf PCA analysis. Within the `pca_vs_ic50/vcf` folder, ran this command: 

    vcftools --vcf our_goods_UG.pass.vcf --keep keep78.txt --out our_goods_78 --recode

to produce make `our_goods_78.recode.vcf`. Conveniently, within the two TB samples I removed (to take us from 80 samples to 78), neither of these samples had unique SNPs, so the total number of lines in the VCF file stayed the same.