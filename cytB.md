Although [controversial](http://www.ncbi.nlm.nih.gov/pmc/articles/PMC425592/), studies have associated _cytochrome B_ variants with Malarone (MQ) resistance (for [example](http://www.ncbi.nlm.nih.gov/pubmed/17298921)). So, we want to genotype the CYTB gene on the _P. falciparum_ mitochondria (mal_mito_3), which is at `M76611:3492-4622`.

After genotyping this target with GATK's `HaplotypeCaller`, majority of samples are wildtype throughout the CYTB locus. However, two samples - KP073 and SN063 - called some SNPs. Pulling those up to look at them shows extreme mixed genotypes that vary by read - some reads are 100% 3D7 wildtype, while others are vastly different - 18+ SNPs per read relative to 3D7.

I blasted a read with no variants relative to 3D7:

    # returns a mito read with no variants
    samtools view /proj/julianog/users/ChristianP/cambodiaWGS/pf/aln/KP073.realn.bam | grep "HWI-ST218:464:C6730ANXX:5:1203:9337:61857"
    # returns a mito read with variants
    samtools view /proj/julianog/users/ChristianP/cambodiaWGS/pf/aln/KP073.realn.bam | grep "HWI-ST218:464:C6730ANXX:5:1103:20099:42811"

When BLASTed, the read with no variants returns 100% matched to numerous _P. falciparum_ isolates. However, when I BLAST one of the reads with numerous variants, it returns 100% matched to numerous _P. spp._, including _P. vivax_ and _P. cynomolgi_. This bears further investigation, but at the very least, from eyeballing the pileups in IGV, I can say that the _P. falciparum_ reads do not have systematic variants, meaning that they are wildtype.