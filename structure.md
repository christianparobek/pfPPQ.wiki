We want to view PPQ and MQ IC50s on a PCA of the _P. falciparum_ WR1877 + WR1576 genetic structure. First, have to subset my VCF to exclude the recurrences:

    vcftools --remove-indv TB47R_201 --remove-indv TB55R_201 --vcf our_goods_UG.pass.vcf --out slimmed --recode

Now read into `adegenet` and make the PCAs.