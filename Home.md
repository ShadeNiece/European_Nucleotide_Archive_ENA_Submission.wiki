### General Information

* Main Directory: `/lustre/isaac24/proj/UTK0032/sniece/DisculaDestructiva_ENA_submission`
* I have separated each type of submission into its own directory because it can get messy if you have a lot of sample submissions. I've split my directories into one for each type of raw reads (hifi, hi-c, RNAseq) and the annotated genome assembly.
* ENA Documentation to follow steps: [https://ena-docs.readthedocs.io/en/latest/](https://ena-docs.readthedocs.io/en/latest/)
<img width="571" height="335" alt="image" src="https://github.com/user-attachments/assets/f6f392de-f541-46a9-9850-ad429287b026" />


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

3. Create subdirectory for hifi raw reads.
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

6. Create subdirectory for hi-c raw reads.
```
mkdir  hic_read_submission
cd  hic_read_submission
```

7. 

</p>
</details>

***

### Tips