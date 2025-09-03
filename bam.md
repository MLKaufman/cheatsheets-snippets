# BAM File Processing Cheatsheet

A comprehensive guide to working with BAM files, including manipulation, analysis, and visualization.

## Basic Concepts

- **BAM**: Binary version of SAM (Sequence Alignment/Map) format
- **SAM**: Text-based format for storing sequence alignments
- **Read**: A single sequence alignment
- **CIGAR**: Compact Idiosyncratic Gapped Alignment Report
- **FLAG**: Bitwise flag indicating alignment properties
- **MD Tag**: Mismatch information
- **MAPQ**: Mapping quality score

## Common Tools

### Installation

```bash
# Install using conda
conda install -c bioconda samtools bedtools bwa

# Install using apt (Ubuntu/Debian)
sudo apt-get install samtools bedtools bwa

# Install using Homebrew (macOS)
brew install samtools bedtools bwa
```

## Basic Operations

### samtools

```bash
# Convert SAM to BAM
samtools view -bS input.sam > output.bam

# Sort BAM file
samtools sort input.bam -o sorted.bam

# Index BAM file
samtools index sorted.bam

# View BAM file
samtools view sorted.bam

# View specific region
samtools view sorted.bam chr1:1000-2000

# View header
samtools view -H sorted.bam

# Count reads
samtools view -c sorted.bam

# Count reads in region
samtools view -c sorted.bam chr1:1000-2000
```

### File Manipulation

```bash
# Merge BAM files
samtools merge merged.bam input1.bam input2.bam

# Split BAM by chromosome
samtools split input.bam -f output_prefix

# Filter by mapping quality
samtools view -q 30 input.bam > filtered.bam

# Filter by FLAG
samtools view -f 4 input.bam > unmapped.bam
samtools view -F 4 input.bam > mapped.bam

# Extract specific reads
samtools view input.bam read1 read2 > extracted.bam
```

## Advanced Operations

### Alignment Statistics

```bash
# Generate alignment statistics
samtools flagstat input.bam

# Generate depth statistics
samtools depth input.bam > depth.txt

# Calculate coverage
samtools coverage input.bam

# Generate per-position depth
samtools mpileup input.bam > coverage.txt

# Calculate insert size distribution
samtools stats input.bam | grep ^IS
```

### bedtools

```bash
# Convert BAM to BED
bedtools bamtobed -i input.bam > output.bed

# Calculate coverage
bedtools coverage -a regions.bed -b input.bam > coverage.bed

# Find overlaps
bedtools intersect -a input1.bam -b input2.bam > overlaps.bam

# Find closest features
bedtools closest -a input.bam -b features.bed > closest.bed

# Calculate genome coverage
bedtools genomecov -ibam input.bam > coverage.txt
```

## Quality Control

### Alignment Quality

```bash
# Check mapping quality distribution
samtools view input.bam | awk '{print $5}' | sort | uniq -c

# Check alignment length distribution
samtools view input.bam | awk '{print length($10)}' | sort | uniq -c

# Check insert size distribution
samtools view -f 0x2 input.bam | awk '{print $9}' | sort | uniq -c

# Check read orientation
samtools view -f 0x10 input.bam | wc -l  # Reverse
samtools view -F 0x10 input.bam | wc -l  # Forward
```

### Duplicate Marking

```bash
# Mark duplicates
samtools markdup input.bam marked.bam

# Remove duplicates
samtools rmdup input.bam dedup.bam

# Count duplicates
samtools view -f 0x400 input.bam | wc -l
```

## Common Workflows

### RNA-seq Analysis

```bash
# Sort and index
samtools sort input.bam -o sorted.bam
samtools index sorted.bam

# Filter for proper pairs
samtools view -f 0x2 sorted.bam > proper_pairs.bam

# Calculate coverage
samtools coverage sorted.bam > coverage.txt

# Generate bigwig for visualization
bedtools genomecov -ibam sorted.bam -bg > coverage.bedgraph
bedGraphToBigWig coverage.bedgraph genome.chrom.sizes coverage.bw
```

### Variant Calling

```bash
# Generate pileup
samtools mpileup -f reference.fa input.bam > variants.pileup

# Call variants
bcftools mpileup -f reference.fa input.bam | bcftools call -mv > variants.vcf

# Filter variants
bcftools filter variants.vcf -i 'QUAL>30' > filtered.vcf
```

## Best Practices

1. **File Management**
   - Always keep sorted and indexed BAM files
   - Use appropriate compression
   - Document processing steps
   - Keep original files

2. **Quality Control**
   - Check mapping quality
   - Monitor duplicate rates
   - Verify proper pairing
   - Check coverage distribution

3. **Performance**
   - Use appropriate compression
   - Process in chunks for large files
   - Utilize multiple threads
   - Monitor disk space

4. **Analysis**
   - Use appropriate filters
   - Consider biological context
   - Document parameters
   - Validate results

## Troubleshooting

```bash
# Check BAM file integrity
samtools quickcheck input.bam

# Check BAM header
samtools view -H input.bam

# Check specific read
samtools view input.bam read_id

# Check alignment statistics
samtools flagstat input.bam

# Check file size
ls -lh input.bam
```

## Useful Commands

```bash
# Extract unmapped reads
samtools view -f 4 input.bam > unmapped.sam

# Extract mapped reads
samtools view -F 4 input.bam > mapped.sam

# Extract proper pairs
samtools view -f 0x2 input.bam > proper_pairs.sam

# Extract reads with high mapping quality
samtools view -q 30 input.bam > high_quality.sam

# Calculate average coverage
samtools depth input.bam | awk '{sum+=$3} END {print sum/NR}'

# Calculate percentage of mapped reads
samtools flagstat input.bam | grep "mapped" | awk '{print $5}'

# Check read length distribution
samtools view input.bam | awk '{print length($10)}' | sort | uniq -c

# Check insert size distribution
samtools view -f 0x2 input.bam | awk '{print $9}' | sort | uniq -c
```

## Common FLAG Values

```
0x1   - Read is paired
0x2   - Read is mapped in proper pair
0x4   - Read is unmapped
0x8   - Mate is unmapped
0x10  - Read is reverse complemented
0x20  - Mate is reverse complemented
0x40  - First in pair
0x80  - Second in pair
0x100 - Not primary alignment
0x200 - Read fails platform/vendor quality checks
0x400 - Read is PCR or optical duplicate
0x800 - Supplementary alignment
```

## CIGAR Operations

```
M - Match or mismatch
I - Insertion
D - Deletion
N - Skipped region
S - Soft clipping
H - Hard clipping
P - Padding
= - Sequence match
X - Sequence mismatch
``` 