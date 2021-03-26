Welcome to the `HLA-TAPAS` wiki. This is the main repository for HLA-TAPAS documentation. If you are just starting to use HLA-TAPAS pipeline, the tutorials on each `tapa` (HLA naming: [`NomenCleaner`](https://github.com/immunogenomics/HLA-TAPAS/tree/master/NomenCleaner); building your own HLA reference: [`MakeReference`](https://github.com/immunogenomics/HLA-TAPAS/tree/master/MakeReference); performing HLA imputation: [`SNP2HLA`](https://github.com/immunogenomics/HLA-TAPAS/tree/master/SNP2HLA); and conducting HLA association: [`HLAassoc`](https://github.com/immunogenomics/HLA-TAPAS/tree/master/HLAassoc)) should help you getting started. The FAQ below should answer several common questions about the `HLA-TAPAS` pipeline.

## About the code

**Q.** What's the difference between HLA-TAPAS and SNP2HLA?

**A.** HLA-TAPAS is an updated version of the [SNP2HLA](http://software.broadinstitute.org/mpg/snp2hla/) (also developed by our group) to build an imputation reference panel, perform HLA classical allele, amino acid and SNP imputation within the extended MHC region. Briefly, major updates include (1) using PLINK1.9 instead of v1.07; (2) using BEAGLE v4.1 instead of v3 for phasing and imputation; and (3) including custom R scripts for performing association and fine-mapping analysis at amino acid level in multiple ancestries. 

## HLA imputation
**Q.** What has been imputed?

**A.** HLA-TAPAS imputes classical HLA alleles, amino acids, and SNPs in the MHC region from GWAS genotyping array data. There are five types of HLA markers: (1) binary marker for classical HLA alleles; (2) binary marker for the presence/absence of a specific amino acid residue; (3) HLA intragenic SNPs, and (4) binary markers for insertion/deletions, as described in the typical output below. The goal is to minimize prior assumption on which types of variations will be causal and test all types of variations simultaneously in an unbiased fashion. However, the users are always free to restrict analyses to specific marker subsets.

**For binary encodings, T = Present, A = Absent.**
|**Type**|**Format**|	**Example**|
|----------------|---------------|---------------|
|Classical HLA alleles|	HLA_[GENE]*[ALLELE]	|HLA_A\*01:02 (two-field allele)<br>HLA_A\*02 (one-field allele)|
|HLA amino acids|	AA_[GENE]\_[AMINO ACID POSITION]\_[GENOMIC POSITION]\_[EXON#]\_[RESIDUE]|	AA_B_97_31324201_exon3_V (amino acid position 97 in HLA-B, genomic position 31324201 (GrCh37) in exon 3, residue = V (Val) )|
|HLA intragenic SNPs|	SNPS_[GENE]\_[GENE POSITION]\_[GENOMIC POSITION]\_[EXON/INTRON]	|SNPS_C_2666_31237183_intron6 (SNP at position 2666 of the gene body, genomic position 31237183 in intron 6)|
|Insertions/deletions	|INDEL\_[TYPE]\_[GENE]\_[POSITION]|	INDEL_AA_C_300x301_31237792 Indel between amino acids 300 and 301 in HLA-C, at genomic position 31237792)


**Q.** What is the genomic build of the released reference panel?

**A.** The current HLA imputation panel described in our [work](https://www.medrxiv.org/content/10.1101/2020.07.16.20155606v1) is build on GRCh37/hg19. We are working on have a Grch38 release soon. But the current MakeReference pipeline can handle Grch38 coding, so please feel free to build your own GRCh38 HLA reference panel!



