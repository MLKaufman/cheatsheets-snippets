# featureCounts Cheatsheet

A comprehensive guide to using featureCounts for quantifying gene expression from RNA-seq data.

## Basic Concepts

- **featureCounts**: A highly efficient general-purpose read summarization program
- **GTF/GFF**: Gene annotation file format
- **BAM/SAM**: Alignment file formats
- **Count Matrix**: Output format with gene/feature counts
- **Multi-mapping**: Reads that map to multiple locations
- **Overlap**: Reads that overlap with multiple features

## Installation

```bash
# Install using conda
conda install -c bioconda subread

# Install using apt (Ubuntu/Debian)
sudo apt-get install subread

# Install using Homebrew (macOS)
brew install subread
```

## Basic Usage

### Single-end RNA-seq

```bash
# Basic usage with default parameters
featureCounts -a annotation.gtf -o counts.txt aligned.bam

# Specify output format
featureCounts -a annotation.gtf -o counts.txt -F GTF aligned.bam

# Count at gene level
featureCounts -a annotation.gtf -o counts.txt -g gene_id aligned.bam

# Count at transcript level
featureCounts -a annotation.gtf -o counts.txt -g transcript_id aligned.bam
```

### Paired-end RNA-seq

```bash
# Basic paired-end counting
featureCounts -a annotation.gtf -o counts.txt -p aligned.bam

# Specify fragment length
featureCounts -a annotation.gtf -o counts.txt -p --minOverlap 10 aligned.bam

# Count fragments instead of reads
featureCounts -a annotation.gtf -o counts.txt -p -B aligned.bam
```

## Advanced Options

### Read Assignment

```bash
# Allow multi-mapping reads
featureCounts -a annotation.gtf -o counts.txt -M aligned.bam

# Fractional counting for multi-mapping reads
featureCounts -a annotation.gtf -o counts.txt -M --fraction aligned.bam

# Count reads that overlap with multiple features
featureCounts -a annotation.gtf -o counts.txt -O aligned.bam

# Count reads that overlap with any feature
featureCounts -a annotation.gtf -o counts.txt -C aligned.bam
```

### Quality Control

```bash
# Filter by mapping quality
featureCounts -a annotation.gtf -o counts.txt -Q 10 aligned.bam

# Filter by minimum overlap
featureCounts -a annotation.gtf -o counts.txt --minOverlap 10 aligned.bam

# Filter by feature type
featureCounts -a annotation.gtf -o counts.txt -t exon aligned.bam
```

### Performance

```bash
# Use multiple threads
featureCounts -a annotation.gtf -o counts.txt -T 4 aligned.bam

# Process in chunks
featureCounts -a annotation.gtf -o counts.txt --byRead aligned.bam

# Memory efficient mode
featureCounts -a annotation.gtf -o counts.txt --byRead --minOverlap 10 aligned.bam
```

## Common Workflows

### RNA-seq Analysis Pipeline

```bash
# 1. Align reads (using STAR)
STAR --genomeDir genome_index --readFilesIn reads.fastq.gz --outFileNamePrefix aligned

# 2. Sort and index BAM
samtools sort aligned.bam -o aligned.sorted.bam
samtools index aligned.sorted.bam

# 3. Count reads
featureCounts -a annotation.gtf -o counts.txt -p aligned.sorted.bam

# 4. Generate summary
featureCounts -a annotation.gtf -o counts.txt -p -v aligned.sorted.bam
```

### Differential Expression Analysis

```bash
# 1. Count reads for all samples
featureCounts -a annotation.gtf -o all_counts.txt -p \
    sample1.bam sample2.bam sample3.bam

# 2. Generate count matrix for DESeq2
cut -f1,7- all_counts.txt > count_matrix.txt

# 3. Run DESeq2 in R
Rscript deseq2_analysis.R count_matrix.txt
```

## Best Practices

1. **Input Preparation**
   - Use sorted and indexed BAM files
   - Ensure GTF/GFF file is compatible
   - Check alignment quality
   - Verify paired-end status

2. **Parameter Selection**
   - Choose appropriate feature type
   - Set reasonable overlap threshold
   - Consider multi-mapping reads
   - Use appropriate quality filters

3. **Performance Optimization**
   - Use multiple threads
   - Process in chunks for large files
   - Monitor memory usage
   - Use appropriate compression

4. **Quality Control**
   - Check count distribution
   - Verify feature coverage
   - Monitor multi-mapping rates
   - Validate results

## Troubleshooting

```bash
# Check if BAM file is sorted
samtools view -H input.bam | grep "^@HD" | grep "SO:coordinate"

# Check if BAM file is indexed
samtools index input.bam

# Check GTF file format
head -n 5 annotation.gtf

# Check feature types in GTF
grep -v "^#" annotation.gtf | cut -f3 | sort | uniq -c

# Check mapping quality distribution
samtools view input.bam | awk '{print $5}' | sort | uniq -c
```

## Useful Commands

```bash
# Count reads per feature type
featureCounts -a annotation.gtf -o counts.txt -t exon aligned.bam

# Count reads with specific attributes
featureCounts -a annotation.gtf -o counts.txt -g gene_id -t exon aligned.bam

# Generate detailed summary
featureCounts -a annotation.gtf -o counts.txt -v aligned.bam

# Count reads in specific regions
featureCounts -a annotation.gtf -o counts.txt -L regions.bed aligned.bam

# Count reads with specific flags
featureCounts -a annotation.gtf -o counts.txt -F 0x2 aligned.bam
```

## Common Parameters

```
-a : Annotation file (GTF/GFF)
-o : Output file
-t : Feature type to count
-g : Attribute type to summarize counts
-p : Count fragments instead of reads
-T : Number of threads
-M : Count multi-mapping reads
-O : Count reads that overlap with multiple features
-C : Count reads that overlap with any feature
-Q : Minimum mapping quality
--minOverlap : Minimum overlap length
--fraction : Fractional counting for multi-mapping reads
-v : Verbose output
```

## Output Format

The output file contains:
1. Gene/feature identifiers
2. Chromosome
3. Start position
4. End position
5. Strand
6. Length
7. Counts for each sample

## Common Issues

1. **Memory Usage**
   - Use --byRead for large files
   - Increase chunk size
   - Monitor system resources

2. **Performance**
   - Use appropriate number of threads
   - Process in chunks
   - Use sorted BAM files

3. **Accuracy**
   - Check mapping quality
   - Verify feature types
   - Monitor multi-mapping rates

4. **Compatibility**
   - Ensure GTF/GFF format is correct
   - Check BAM file format
   - Verify paired-end status 