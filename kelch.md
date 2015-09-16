####15 September, 2015
For SNP calling, we're going to go with the original UG calls for whole-genome level, and HC calls for calling specific loci. There are two ways of running HC:

1. Running HC on each sample individually
2. Generating gVCFs for each sample individually, then combining them
3. Running HC on all samples collectively

Option #3 is the most appealing because it's the easiest. But we don't have enough memory for it. Option #2 is also appealing - though more work. I have tried this, but there is a catch. When combining all samples together we have to set the `--max_alternate_alleles` argument. By default it's 6, but the program runs out of memory. Lowering the value (to 3, maybe 4) allows it to run, but also miss out on true indel variability (for example in a microindel). So, we're going to go with option #1.

For genotyping Kelch, Sujata and Jess already looked at 539 and 580 but did not look at 493. I would like to look at all of them. Going to use snpEff. Downloaded it to ~/ on Kure, and running on all individual-called VCFs from HC. See `targetCaller.sh` for the actual commandline.