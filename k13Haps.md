So I created a new folder, `k13Haps` for this work.
Symlinked my `slimmed.recode.84fix.vcf` in, then used `snpEffer.sh` to annotate and figure out where the kelch gene and C580Y is:

```
bash /proj/julianog/users/ChristianP/utils/snpEffer.sh slimmed.recode.84fix.vcf slimmed.recode.84fix.anno.vcf
```

```
vcftools --vcf  --keep slimmed.recode.84fix.anno.vcf --non-ref-af 0.01 --recode --out cp3.vcf
```

OK, so C580Y is at 1725259 on chr13; R539T is at 1725382 on chr13.


