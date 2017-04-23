We'd like to look at the loci that Miotto [identified](http://www.nature.com/ng/journal/v47/n3/fig_tab/ng.3189_T3.html) to comprise a genetic backbone on which artR alleles in Kelch arise. Here are the loci:

| Locus | Chr | Site | Change | Gene |
|:-:|:-:|:-:|:-:|:-:|
| _mdr2_ | Pf3D7_14_v3 | 1956225 | G -> A | Pf3D7_14_v3:1954601-1957675 |
| _arps10_ | Pf3D7_14_v3 | 2481070 | G -> A | Pf3D7_14_v3:2480440-2481916 |
| _crt_ | Pf3D7_07_v3 | 405362 | A -> G | Pf3D7_07_v3:403222-406317 |
| _crt_ | Pf3D7_07_v3 | 405600 |  T -> C | Pf3D7_07_v3:403222-406317 |
| _fd_ | Pf3D7_13_v3 | 748395 | G -> A | Pf3D7_13_v3:748387-748971 |
| _pph_ | Pf3D7_10_v3 | 490720 | G -> C | Pf3D7_10_v3:487252-491828 |

Genotype these genes using `HaplotypeCaller`, and search for SNPs at these sites:

    for indiv in `cat our_goods_5x@60%.list`
    do
    
    echo ${indiv:51:5} | tr '\n' '\t' # remove newline
    grep "1956225\|2481070\|405362\|405600\|748395\|490720" variants/${indiv:51:5}.vcf | cut -d$'\t' -f2 | tr '\n' '\t'
    echo # add a newline
    
    done > backbone.txt

Then intersect this genotype data with the groupings data, using `R`:

    groups <- read.table("four_groups_v2.txt", header=TRUE)
    backbone <- read.table("backbone.txt", sep='\t', na.strings='')
    
    # Want to sort "backbone" by second column of "groups"
    backbone <- backbone[order(match(backbone[,1], groups[,2])),]
    
    cbind(groups, backbone)

We were also asked whether our genomes contained the mutations identified in Menard et al. (PMID: 26695060). To make doubly sure that these were not in our samples, I made the folder `menard_crt_snps`, subsetted bams to just CRT on Kure, then downloaded locally to examine the files visually in IGV on my own desktop. These were residues 97, 343 and 353. Here's some more info on them (residue #, nucleotide #, chromosome position, encompassing sequence):

| Residue | Nucleotide | Chr Pos | Encompassing Sequence |
|:-:|:-:|:-:|:-:|
| 97 | 291 | 403513 | CACAACTTT |
| 343 | 1029 | 404251 | CCATGACA |
| 353 | 1059 | 404281 | AAGGTCCA |
