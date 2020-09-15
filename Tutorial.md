This tutorial will guide you through the usage of the pipeline on the example of the FOX AmpC beta-lactamase loci in different genomes.
The pipeline is designed to run on unix based servers.

Requirements: python 3.7 

1. Clone the repository to your machine using

`git clone git clone https://github.com/EbmeyerSt/ARG_loci_comparative_pipeline.git`

2. Create a directory to save genome files, e.g.

`mkdir genomes`

3. Download genomes positive for FOX and additional database files. All scripts that are part of this pipeline require ## FULL PATHS as arguments if required

`python /path/to/ARG_loci_comparative_pipeline/download_FOX_genomes.py -o /full/path/to/ARG_loci_comparative_pipeline/genomes`

4. Create sqlite3 database containing ARG information

`python /path/to/ARG_loci_comparative_pipeline/create_assembly_db_v8.9.1.py -env /full/path/to/ARG_loci_comparative_pipeline/genomes/uniprotKBjan2019.dmnd -p 10 -id 80 -scov 80 -db /full/path/to/ARG_loci_comparative_pipeline/hybrid_card.dmnd -split 10 --is_db /full/path/to/ARG_loci_comparative_pipeline/genomes/is_db.dmnd -d /full/path/to/ARG_loci_comparative_pipeline/genomes
`

5. Extract genetic environments of FOX genes and save to file

`python extract_genes_sqlite_v7.4.py -arg 'FOX' -db /full/path/to/ARG_loci_comparative_pipeline/genomes/context_db_flank.db -id 80 -flank /full/path/to/ARG_loci_comparative_pipeline/genomes/all_flanks.csv_tmp -o /full/path/to/ARG_loci_comparative_pipeline/genomes/gene_analysis/`

6. Create visualization

`python visualize_v7.8.py -db /full/path/to/ARG_loci_comparative_pipeline/genomes/context_db_flank.db -o /full/path/to//clone_test/ARG_loci_comparative_pipeline/test/gene_analysis/fox_80_analysis/ --compressed
`
7. View the visualization in any pdf viewer (the example code here uses gimp). The file annotation_meta.txt contains sequences, start and stop position and names of all predicted genes in every sequences for manual curation. 

`gimp /full/path/to//clone_test/ARG_loci_comparative_pipeline/test/gene_analysis/fox_80_analysis/FOX_contexts.fna_tree_compressed.pdf`