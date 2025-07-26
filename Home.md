### General Information

* Main Directory: `/lustre/isaac24/proj/UTK0032/sniece/DisculaDestructiva_ENA_submission`
* I have separated each type of submission into its own directory because it can get messy if you have a lot of sample submissions. I've split my directories into one for each type of raw reads (hifi, hi-c, RNAseq) and the annotated genome assembly.
* ENA Documentation to follow steps: [https://ena-docs.readthedocs.io/en/latest/](https://ena-docs.readthedocs.io/en/latest/)
<img width="1142" height="670" alt="image" src="https://github.com/user-attachments/assets/cbb28135-e2ed-43ee-a11d-44b87d9112ba" />


***

### Registration & Submission Pipeline
<details><summary> 01. Register Study </summary>
<p>

* Must register study interactively (using their GUI-what I did) or programmatically
* Follow steps [here](https://ena-docs.readthedocs.io/en/latest/submit/study/interactive.html)

</p>
</details>

<details><summary> 02. Register Samples </summary>
<p>

* Must register study interactively (using their GUI-what I did) or programmatically
* Follow steps [here](https://ena-docs.readthedocs.io/en/latest/submit/samples/interactive.html)
* Note: You can't edit/remove a sample once submitted--you will have to reach out for [support](https://www.ebi.ac.uk/ena/browser/support)

</p>
</details>

<details><summary> 03. Submit Raw Reads (Experiments & Runs) </summary>
<p>

* Can submit raw reads interactively, programmatically, or with Webin-CLI (what I did)
* Follow steps [here](https://ena-docs.readthedocs.io/en/latest/submit/reads/webin-cli.html)
* Note: For more info on how to prep files before submission, see [here](https://ena-docs.readthedocs.io/en/latest/submit/fileprep.html)

1. Install latest version of Webin-CLI Java jar file.
```
## Go to latest version (https://github.com/enasequence/webin-cli/releases) and copy link for jar file. ##
```

2. Download Webin-CLI to desired directory on server.
```
cd /lustre/isaac24/proj/UTK0032/sniece/DisculaDestructiva_ENA_submission
wget https://github.com/enasequence/webin-cli/releases/download/8.2.0/webin-cli-8.2.0.jar
```

3. Create subdirectory for raw hifi reads.
```
mkdir hifi_read_submission
cd hifi_read_submission
```

4. Create manifest file.
```
nano raw_hifi_reads.manifest.txt
```
```
STUDY   PRJEB90672
SAMPLE  ERS25271958
NAME    PacBio HiFi genome sequencing of D. destructiva (AS111)
INSTRUMENT	Revio
LIBRARY_SOURCE  GENOMIC
LIBRARY_SELECTION	size fractionation
LIBRARY_STRATEGY        WGS
BAM     /lustre/isaac24/proj/UTK0032/sniece/DisculaDestructiva_GenomeAssembly/raw_data/dd_hifi_raw/HiFiRun_Improved_May2024/Discula_ps.SN.HFSS/r84046_20240503_231430_1_C01/hifi_reads/m84046_240504_032440_s3.hifi_reads.bc2024.bam
```
* make sure correct sample accession number is specified for this data

5. Validate & submit raw hifi reads.
```
nano 01_validate_pacbio_hifi.qsh
```
```
#!/bin/bash
#SBATCH --job-name=ena_validate
#SBATCH --nodes=1
#SBATCH --ntasks=10
#SBATCH --mem=10G
#SBATCH -A ACF-UTK0032
#SBATCH --partition=short
#SBATCH --qos=short
#SBATCH --time=3:00:00
#SBATCH --mail-type=BEGIN,END,FAIL
#SBATCH --mail-user=lwy647@vols.utk.edu

java -jar /lustre/isaac24/proj/UTK0032/sniece/DisculaDestructiva_ENA_submission/webin-cli-8.2.0.jar \
        -context=reads \
        -manifest=raw_hifi_reads.manifest.txt \
        -userName=Webin-70745 \
        -password=vixzec-6jiFga-bidzaj \
        -validate
```
* if the Webin jar file is not in the directory where this is being run, you need to specify the path
* replace `userName` and `password` with your Webin info
```
sbatch 01_validate_pacbio_hifi.qsh
```

```
nano 02_submit_pacbio_hifi.qsh
```
```
#!/bin/bash
#SBATCH --job-name=ena_submit
#SBATCH --nodes=1
#SBATCH --ntasks=10
#SBATCH --mem=20G
#SBATCH -A ACF-UTK0032
#SBATCH --partition=campus
#SBATCH --qos=campus
#SBATCH --time=24:00:00
#SBATCH --mail-type=BEGIN,END,FAIL
#SBATCH --mail-user=lwy647@vols.utk.edu

java -jar /lustre/isaac24/proj/UTK0032/sniece/DisculaDestructiva_ENA_submission/webin-cli-8.2.0.jar \
        -context=reads \
        -manifest=raw_hifi_reads.manifest.txt \
        -userName=Webin-70745 \
        -password=vixzec-6jiFga-bidzaj \
        -submit
```
* again, replace `userName` and `password` with your Webin info
```
sbatch 02_submit_pacbio_hifi.qsh
```
* one validated and submitted successfully, you can move to the next

6. Create subdirectory for raw hi-c reads.
```
mkdir  hic_read_submission
cd  hic_read_submission
```

7. Create manifest file.
```
nano raw_hic_reads.manifest.txt
```
```
STUDY   PRJEB90672
SAMPLE  ERS25271959
NAME    Proximo Hi-C genome sequencing of D. destructiva (AS111)
INSTRUMENT	Illumina NovaSeq 6000
INSERT_SIZE     150
LIBRARY_SOURCE  GENOMIC
LIBRARY_SELECTION	Restriction Digest
LIBRARY_STRATEGY        Hi-C
FASTQ   /lustre/isaac24/proj/UTK0032/sniece/DisculaDestructiva_GenomeAssembly/raw_data/dd_hic_raw/23ddas111_1327065_S3HiC_R1.fastq.gz
FASTQ   /lustre/isaac24/proj/UTK0032/sniece/DisculaDestructiva_GenomeAssembly/raw_data/dd_hic_raw/23ddas111_1327065_S3HiC_R2.fastq.gz
```

8. Validate & submit raw hi-c reads.
```
nano 01_validate_hic.qsh
```
```
#!/bin/bash
#SBATCH --job-name=ena_validate
#SBATCH --nodes=1
#SBATCH --ntasks=10
#SBATCH --mem=10G
#SBATCH -A ACF-UTK0032
#SBATCH --partition=short
#SBATCH --qos=short
#SBATCH --time=3:00:00
#SBATCH --mail-type=BEGIN,END,FAIL
#SBATCH --mail-user=lwy647@vols.utk.edu

java -jar /lustre/isaac24/proj/UTK0032/sniece/DisculaDestructiva_ENA_submission/webin-cli-8.2.0.jar \
        -context=reads \
        -manifest=raw_hic_reads.manifest.txt \
        -userName=Webin-70745 \
        -password=vixzec-6jiFga-bidzaj \
        -validate
```
```
sbatch 01_validate_hic.qsh
```

```
nano 02_submit_hic.qsh
```
```
#!/bin/bash
#SBATCH --job-name=ena_submit
#SBATCH --nodes=1
#SBATCH --ntasks=10
#SBATCH --mem=20G
#SBATCH -A ACF-UTK0032
#SBATCH --partition=campus
#SBATCH --qos=campus
#SBATCH --time=24:00:00
#SBATCH --mail-type=BEGIN,END,FAIL
#SBATCH --mail-user=lwy647@vols.utk.edu

java -jar /lustre/isaac24/proj/UTK0032/sniece/DisculaDestructiva_ENA_submission/webin-cli-8.2.0.jar \
        -context=reads \
        -manifest=raw_hic_reads.manifest.txt \
        -userName=Webin-70745 \
        -password=vixzec-6jiFga-bidzaj \
        -submit
```
```
sbatch 02_submit_hic.qsh
```

9. Create subdirectory for raw RNAseq reads.
```
mkdir rnaseq_read_submission
cd  rnaseq_read_submission
```

10. Create manifest files (I had 18 separate RNAseq sample submissions, so I have to make 18 separate manifest files).
```
nano raw_RNAseq_reads_DD_AS111_SPOR_1.manifest.txt
```
```
STUDY   PRJEB90672
SAMPLE  ERS25271960
NAME    RNA-seq of D. destructiva (AS111) (treatment: sporulation, replicate: 1)
INSTRUMENT	Illumina NovaSeq 6000
INSERT_SIZE     150
LIBRARY_SOURCE  TRANSCRIPTOMIC
LIBRARY_SELECTION	cDNA
LIBRARY_STRATEGY        RNA-Seq
FASTQ   /lustre/isaac24/proj/UTK0032/sniece/DisculaDestructiva_RNAseq/analysis/01_read_renaming/AS111_1OAK_combined_R1.fastq.gz
FASTQ   /lustre/isaac24/proj/UTK0032/sniece/DisculaDestructiva_RNAseq/analysis/01_read_renaming/AS111_1OAK_combined_R2.fastq.gz
```

11. Validate & submit raw RNAseq reads (I'm just showing 1 examples out of the 18 I did).
```
nano 01_validate_rnaseq_AS111_SPOR_1.qsh
```
```
#!/bin/bash
#SBATCH --job-name=ena_validate
#SBATCH --nodes=1
#SBATCH --ntasks=10
#SBATCH --mem=10G
#SBATCH -A ACF-UTK0032
#SBATCH --partition=short
#SBATCH --qos=short
#SBATCH --time=3:00:00
#SBATCH --mail-type=BEGIN,END,FAIL
#SBATCH --mail-user=lwy647@vols.utk.edu

java -jar /lustre/isaac24/proj/UTK0032/sniece/DisculaDestructiva_ENA_submission/webin-cli-8.2.0.jar \
        -context=reads \
        -manifest=raw_RNAseq_reads_DD_AS111_SPOR_1.manifest.txt \
        -userName=Webin-70745 \
        -password=vixzec-6jiFga-bidzaj \
        -validate
```
```
sbatch 01_validate_rnaseq_AS111_SPOR_1.qsh
```

```
nano 02_submit_rnaseq_AS111_SPOR_1.qsh
```
```
#!/bin/bash
#SBATCH --job-name=ena_submit
#SBATCH --nodes=1
#SBATCH --ntasks=10
#SBATCH --mem=20G
#SBATCH -A ACF-UTK0032
#SBATCH --partition=campus
#SBATCH --qos=campus
#SBATCH --time=24:00:00
#SBATCH --mail-type=BEGIN,END,FAIL
#SBATCH --mail-user=lwy647@vols.utk.edu

java -jar /lustre/isaac24/proj/UTK0032/sniece/DisculaDestructiva_ENA_submission/webin-cli-8.2.0.jar \
        -context=reads \
        -manifest=raw_RNAseq_reads_DD_AS111_SPOR_1.manifest.txt \
        -userName=Webin-70745 \
        -password=vixzec-6jiFga-bidzaj \
        -submit
```
```
sbatch 02_submit_rnaseq_AS111_SPOR_1.qsh
```

* Now, all 20 runs/experiments should be visible in the Webin account (1 hifi, 1 hi-c, 18 RNAseq).

</p>
</details>

<details><summary> 04. Submit Annotated Genome Assembly </summary>
<p>

* Can submit assembly analyses with Webin-CLI
* Follow steps [here](https://ena-docs.readthedocs.io/en/latest/submit/assembly.html)
* Note: For more info on how to prep files before submission, see [here](https://ena-docs.readthedocs.io/en/latest/submit/fileprep.html)
* EMBL-Bank flat file conversion: [https://github.com/NBISweden/EMBLmyGFF3](https://github.com/NBISweden/EMBLmyGFF3)

1. Create subdirectory for assembly.
```
mkdir  annotated_genome_assembly_submission
cd  annotated_genome_assembly_submission
```

2. In order to create an EMBL-Bank flat file (required for annotated genome assemblies), you will first need to "expose" the translation.json files so you can remove exon and intron features, or else you will get duplicate/complement sequence errors from the conversion of your gff3 file to the embl-bank flat file. I'm using emblmygff3 to create the flat file, which can be conda installed.
```
nano 01_show_json.qsh
```
```
#!/bin/bash
#SBATCH --job-name=emblmygff3
#SBATCH --nodes=1
#SBATCH --ntasks=20
#SBATCH --mem=20G
#SBATCH -A ACF-UTK0032
#SBATCH --partition=short
#SBATCH --qos=short
#SBATCH --time=03:00:00
#SBATCH --mail-type=BEGIN,END,FAIL
#SBATCH --mail-user=lwy647@vols.utk.edu

eval "$(conda shell.bash hook)"
conda activate emblmygff3

## remove intron and exon regions from gff3 by editing .json file per EMBLmyGFF3 dev:
EMBLmyGFF3 --expose_translations
```
```
sbatch 01_show_json.qsh
```

3. After, go into `translation_gff_feature_to_embl_feature.json` and add these:
```
"exon": {
   "remove": true
}

"intron": {
   "remove": true
}
```

4. Create EMBL-Bank flat file.
```
nano 02_create_embl_flatfile.qsh
```
```
#!/bin/bash
#SBATCH --job-name=emblmygff3
#SBATCH --nodes=1
#SBATCH --ntasks=20
#SBATCH --mem=20G
#SBATCH -A ACF-UTK0032
#SBATCH --partition=short
#SBATCH --qos=short
#SBATCH --time=03:00:00
#SBATCH --mail-type=BEGIN,END,FAIL
#SBATCH --mail-user=lwy647@vols.utk.edu

eval "$(conda shell.bash hook)"
conda activate emblmygff3

# Creation of flatfile:
EMBLmyGFF3 /lustre/isaac24/proj/UTK0032/sniece/DisculaDestructiva_Annotation/04_BRAKER/braker_outputs/dd_renamed.gff3 /lustre/isaac24/proj/UTK0032/sniece/DisculaDestructiva_G
enomeAssembly/analysis/15_final_genome_files/dd_as111_nu_mt_genome.fasta \
        --topology linear \
        --molecule_type "genomic DNA" \
        --transl_table 1  \
        --species 'Discula destructiva' \
        --taxonomy FUN \
        --locus_tag DDAS111 \
        --project_id PRJEB90672 \
        -o dd_as111_flatfile.embl
```
```
sbatch 02_create_embl_flatfile.qsh
```

5. Create a chromosome list for the manifest file.
```
nano dd_as111_chr_list.txt
```
```
chr_01  1	Linear-Chromosome
chr_02  2	Linear-Chromosome
chr_03  3	Linear-Chromosome
chr_04  4	Linear-Chromosome
chr_05  5	Linear-Chromosome
chr_06  6	Linear-Chromosome
chr_07  7	Linear-Chromosome
chr_08  8	Linear-Chromosome
MT	MIT     Linear-Chromosome Mitochondrion
```
* this will vary depending on the presence of unplaced scaffolds or not. Please refer to documentation if you have unplaced scaffolds.

6. Gzip the chromosome list and embl-bank flat files.
```
gzip dd_as111_chr_list.txt
gzip dd_as111_flatfile.embl
```

7. Create manifest file.
```
nano assembly_genome.manifest.txt
```
```
STUDY   PRJEB90672
SAMPLE  ERS25271958
ASSEMBLYNAME    DD_AS111_GENOME
ASSEMBLY_TYPE   isolate
COVERAGE        100
PROGRAM hifiasm(v0.19.8)
PLATFORM        PacBio HiFi(Revio)
MOLECULETYPE    genomic DNA
DESCRIPTION     T2T genome assembly of D. destructiva (AS111) using PacBio HiFi reads and Proximo Hi-C reads
RUN_REF ERR15311833,ERR15311206
CHROMOSOME_LIST dd_as111_chr_list.txt.gz
FLAT_FILE	dd_as111_flatfile.embl.gz
```

8. Validate & submit annotated genome assembly.
```
nano 03_validate_annotated_assembly.qsh
```
```
#!/bin/bash
#SBATCH --job-name=ena_submit
#SBATCH --nodes=1
#SBATCH --ntasks=10
#SBATCH --mem=20G
#SBATCH -A ACF-UTK0032
#SBATCH --partition=campus
#SBATCH --qos=campus
#SBATCH --time=24:00:00
#SBATCH --mail-type=BEGIN,END,FAIL
#SBATCH --mail-user=lwy647@vols.utk.edu

java -jar /lustre/isaac24/proj/UTK0032/sniece/DisculaDestructiva_ENA_submission/webin-cli-8.2.0.jar \
        -context=genome \
        -manifest=assembly_genome.manifest.txt \
        -userName=Webin-70745 \
        -password=vixzec-6jiFga-bidzaj \
        -validate
```
```
sbatch 03_validate_annotated_assembly.qsh
```

```
nano 04_submit_annotated_assembly.qsh
```
```
#!/bin/bash
#SBATCH --job-name=ena_submit
#SBATCH --nodes=1
#SBATCH --ntasks=10
#SBATCH --mem=20G
#SBATCH -A ACF-UTK0032
#SBATCH --partition=campus
#SBATCH --qos=campus
#SBATCH --time=24:00:00
#SBATCH --mail-type=BEGIN,END,FAIL
#SBATCH --mail-user=lwy647@vols.utk.edu

java -jar /lustre/isaac24/proj/UTK0032/sniece/DisculaDestructiva_ENA_submission/webin-cli-8.2.0.jar \
        -context=genome \
        -manifest=assembly_genome.manifest.txt \
        -userName=Webin-70745 \
        -password=vixzec-6jiFga-bidzaj \
        -submit
```
```
sbatch 04_submit_annotated_assembly.qsh
```
* Now, the annotated genome assembly should be visible in the Webin account.

</p>
</details>