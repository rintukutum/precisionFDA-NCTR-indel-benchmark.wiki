Identification of somatic mutations with high precision is one of the major challenges in the prediction of high-risk liver cancer patients. In the past, a number of mutation calling techniques have been developed including MuTect2, MuSE, Varscan2, and SomaticSniper. 

In this study, an attempt has been made to benchmark the potential of these techniques in predicting the prognostic biomarkers for liver cancer. Initially, we extract somatic mutations in liver cancer patients using Variant Call Format (VCF) and Mutation Annotation Format (MAF) files from the cancer genome atlas. In terms of size, the MAF files are 42 times smaller than VCF files and contain only high-quality somatic mutations.

Furthermore, machine learning-based models have been developed for predicting high-risk cancer patients using mutations obtained from different techniques. The performance of different techniques and data files has been compared based on their potential to discriminate between high- and low-risk liver cancer patients. Based on correlation analysis, 80 genes were selected having a significant negative correlation with the overall survival of liver cancer patients. 

The univariate survival analysis revealed the prognostic role of highly mutated genes. Single gene-based analysis showed that MuTect2 technique-based MAF file has achieved a maximum hazard ratio (HRLAMC3) of 9.25 with a P-value of 1.78E-06. 

Further, various prediction models using risk-associated top-10 genes for each technique were developed. The results indicate that MuTect2 technique-based VCF files outperform all other methods with a maximum Area Under the Receiver-Operating Characteristic curve of 0.765 and HR = 4.50 (P-value = 3.83E-15). 

Eventually, the VCF file generated using the MuTect2 technique performs better among other mutation calling techniques for the prediction of high-risk liver cancer patients. The hope is that these findings will provide a useful and comprehensive comparison of various mutation-calling techniques for the prognostic analysis of cancer patients.

It is available on GitHub at https://github.com/raghavagps/mutation_bench.

[Prediction of risk-associated genes and high-risk liver cancer patients from their mutation profile: benchmarking of mutation calling techniques ](https://academic.oup.com/biomethods/article/7/1/bpac012/6594109)