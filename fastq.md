# FASTQ File Processing Cheatsheet

A comprehensive guide to working with FASTQ files, including quality control, processing, and analysis.

## Basic Concepts

- **FASTQ Format**: Text-based format for storing biological sequences and their quality scores
- **Read**: A single sequence from a sequencing instrument
- **Quality Score**: ASCII-encoded quality values for each base
- **Paired-end**: Two FASTQ files containing forward and reverse reads
- **Adapter**: Artificial sequences added during library preparation

## Common Tools

### Installation

```bash
# Install common tools using conda
conda install -c bioconda fastqc trimmomatic cutadapt seqtk

# Install using apt (Ubuntu/Debian)
sudo apt-get install fastqc trimmomatic cutadapt seqtk

# Install using Homebrew (macOS)
brew install fastqc trimmomatic cutadapt seqtk
```

## Quality Control

### FastQC

```bash
# Run FastQC on a single file
fastqc sample.fastq.gz

# Run FastQC on multiple files
fastqc *.fastq.gz

# Run FastQC with specific number of threads
fastqc -t 4 *.fastq.gz

# Run FastQC and specify output directory
fastqc -o qc_reports/ *.fastq.gz

# Run FastQC with noextract option
fastqc --noextract *.fastq.gz
```

### MultiQC

```bash
# Run MultiQC on FastQC results
multiqc qc_reports/

# Run MultiQC with specific output directory
multiqc -o multiqc_results/ qc_reports/

# Run MultiQC with specific config file
multiqc -c config.yaml qc_reports/
```

## Read Processing

### Trimmomatic

```bash
# Basic trimming
trimmomatic PE -phred33 \
    input_1.fastq.gz input_2.fastq.gz \
    output_1_paired.fastq.gz output_1_unpaired.fastq.gz \
    output_2_paired.fastq.gz output_2_unpaired.fastq.gz \
    ILLUMINACLIP:TruSeq3-PE.fa:2:30:10 \
    LEADING:3 TRAILING:3 \
    SLIDINGWINDOW:4:15 \
    MINLEN:36

# Single-end trimming
trimmomatic SE -phred33 \
    input.fastq.gz \
    output.fastq.gz \
    ILLUMINACLIP:TruSeq3-SE.fa:2:30:10 \
    LEADING:3 TRAILING:3 \
    SLIDINGWINDOW:4:15 \
    MINLEN:36
```

### Cutadapt

```bash
# Remove adapters
cutadapt -a ADAPTER -o output.fastq.gz input.fastq.gz

# Remove adapters from paired-end reads
cutadapt -a ADAPTER1 -A ADAPTER2 \
    -o output1.fastq.gz -p output2.fastq.gz \
    input1.fastq.gz input2.fastq.gz

# Remove adapters with quality trimming
cutadapt -a ADAPTER -q 20 -m 30 \
    -o output.fastq.gz input.fastq.gz

# Remove multiple adapters
cutadapt -a ADAPTER1 -a ADAPTER2 \
    -o output.fastq.gz input.fastq.gz
```

## Read Manipulation

### seqtk

```bash
# Extract sequences by ID
seqtk subseq input.fastq.gz ids.txt > output.fastq

# Extract random sequences
seqtk sample input.fastq.gz 1000 > output.fastq

# Convert FASTQ to FASTA
seqtk seq -A input.fastq.gz > output.fasta

# Trim sequences
seqtk trimfq input.fastq.gz > output.fastq
```

### awk

```bash
# Extract sequences with quality scores above threshold
awk 'NR%4==2 {print $0}' input.fastq | \
    awk '{if(length($0)>=30) print $0}' > output.fastq

# Count sequences
awk 'END {print NR/4}' input.fastq

# Calculate average read length
awk 'NR%4==2 {sum+=length($0)} END {print sum/(NR/4)}' input.fastq
```

## Common Operations

### File Compression

```bash
# Compress FASTQ file
gzip input.fastq

# Decompress FASTQ file
gunzip input.fastq.gz

# Compress with specific compression level
gzip -9 input.fastq

# Compress multiple files
gzip *.fastq
```

### File Splitting

```bash
# Split FASTQ file into chunks
split -l 4000000 input.fastq.gz output_prefix

# Split paired-end files
split -l 4000000 input_1.fastq.gz output_1_prefix
split -l 4000000 input_2.fastq.gz output_2_prefix
```

### Quality Filtering

```bash
# Filter by minimum quality score
awk 'NR%4==0 {if($0~/^[!-I]+$/) print $0}' input.fastq > output.fastq

# Filter by minimum length
awk 'NR%4==2 {if(length($0)>=30) print $0}' input.fastq > output.fastq

# Filter by maximum length
awk 'NR%4==2 {if(length($0)<=150) print $0}' input.fastq > output.fastq
```

## Best Practices

1. **Quality Control**
   - Always run FastQC before processing
   - Check for adapter contamination
   - Monitor sequence quality scores
   - Verify read lengths

2. **Processing**
   - Trim adapters first
   - Remove low-quality bases
   - Filter out short reads
   - Keep paired-end reads synchronized

3. **File Management**
   - Use compression for storage
   - Keep original files
   - Document processing steps
   - Use meaningful file names

4. **Performance**
   - Use appropriate compression
   - Process in chunks for large files
   - Utilize multiple threads
   - Monitor disk space

## Common Workflows

### RNA-seq Processing

```bash
# Quality control
fastqc *.fastq.gz
multiqc .

# Trim adapters and low-quality bases
trimmomatic PE -phred33 \
    input_1.fastq.gz input_2.fastq.gz \
    output_1_paired.fastq.gz output_1_unpaired.fastq.gz \
    output_2_paired.fastq.gz output_2_unpaired.fastq.gz \
    ILLUMINACLIP:TruSeq3-PE.fa:2:30:10 \
    LEADING:3 TRAILING:3 \
    SLIDINGWINDOW:4:15 \
    MINLEN:36

# Run FastQC on processed files
fastqc output_*_paired.fastq.gz
```

### Metagenomics Processing

```bash
# Quality control
fastqc *.fastq.gz
multiqc .

# Trim adapters
cutadapt -a ADAPTER -o trimmed.fastq.gz input.fastq.gz

# Filter by quality and length
seqtk trimfq trimmed.fastq.gz | \
    seqtk seq -L 50 -q 20 - > filtered.fastq.gz

# Run FastQC on processed files
fastqc filtered.fastq.gz
```

## Troubleshooting

```bash
# Check file integrity
gzip -t input.fastq.gz

# Check file format
head -n 4 input.fastq

# Check file size
ls -lh input.fastq.gz

# Check number of reads
awk 'END {print NR/4}' input.fastq

# Check average read length
awk 'NR%4==2 {sum+=length($0)} END {print sum/(NR/4)}' input.fastq
```

## Useful Commands

```bash
# Count sequences in compressed file
zcat input.fastq.gz | awk 'END {print NR/4}'

# Extract first N sequences
zcat input.fastq.gz | head -n N > output.fastq

# Extract sequences by ID
zcat input.fastq.gz | grep -A 3 "SEQUENCE_ID" > output.fastq

# Calculate GC content
zcat input.fastq.gz | awk 'NR%4==2 {print $0}' | \
    awk '{gc=0; for(i=1;i<=length($0);i++) if(substr($0,i,1)~/[GC]/) gc++; print gc/length($0)}'
``` 