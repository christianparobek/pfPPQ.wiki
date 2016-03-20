#####19 March 2016

Need to redo many analyses because we're now regrouping those three outliers with CP1 instead of with CP2. Want to do 2-population inference using dadi software. For 2-population inference, I'll need to make a single file with the dadi formatted data for each two populations in it. Use `vcf2dadi.py` to do this. 

```
python /proj/julianog/users/ChristianP/cambodiaWGS/dadi/vcf2dadi.py --ref /proj/julianog/refs/Pf3D7_v13.0/PlasmoDB-13.0_Pfalciparum3D7_Genome.fasta --vcf1 vcf/our.pf.syn.cp1.recode.vcf --vcf2 vcf/our.pf.syn.cp2.recode.vcf --pop1name CP1 --pop2name CP2 --out dadi/cp1_cp2.dadi
```