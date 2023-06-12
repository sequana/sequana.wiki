
cellranger  mkfastq --run 230502_VH00537_110_AACKTYTM5/ --csv SampleSheet.csv  --id TEST 

curl -O https://cf.10xgenomics.com/supp/cell-exp/refdata-gex-GRCh38-and-mm10-2020-A.tar.gz

cellranger count --transcriptome refdata-gex-GRCh38-and-mm10-2020-A --fastqs TEST/outs/fastq_path/AACKTYTM5/ --localcores 4 --localmem 64 --id count_output --sample A,B,C,D
