# Cell Ranger Cheatsheet

A comprehensive guide to using Cell Ranger for processing and analyzing single-cell RNA-seq data.

## Basic Concepts

- **Cell Ranger**: Set of analysis pipelines for Chromium single-cell data
- **Feature Barcode**: Unique molecular identifier (UMI) for each cell
- **Cell Barcode**: Unique identifier for each cell
- **Gene Expression Matrix**: Count matrix of genes × cells
- **Aggregation**: Combining multiple samples
- **Reanalysis**: Re-running analysis with different parameters

## Installation

```bash
# Download Cell Ranger
wget https://cf.10xgenomics.com/releases/cell-exp/cellranger-7.1.0.tar.gz

# Extract
tar -xzvf cellranger-7.1.0.tar.gz

# Add to PATH
export PATH=/path/to/cellranger-7.1.0:$PATH

# Verify installation
cellranger --version
```

## Basic Usage

### Data Organization

```bash
# Create project directory
mkdir -p ~/cellranger_projects
cd ~/cellranger_projects

# Create sample directory
mkdir -p sample1/outs
```

### Running count

```bash
# Basic count run
cellranger count --id=sample1 \
    --transcriptome=/path/to/refdata-gex-GRCh38-2020-A \
    --fastqs=/path/to/fastqs \
    --sample=sample1

# Run with specific chemistry
cellranger count --id=sample1 \
    --transcriptome=/path/to/refdata-gex-GRCh38-2020-A \
    --fastqs=/path/to/fastqs \
    --sample=sample1 \
    --chemistry=SC3Pv3

# Run with specific number of cells
cellranger count --id=sample1 \
    --transcriptome=/path/to/refdata-gex-GRCh38-2020-A \
    --fastqs=/path/to/fastqs \
    --sample=sample1 \
    --expect-cells=5000
```

## Advanced Operations

### Aggregation

```bash
# Create aggregation CSV
echo "sample_id,molecule_h5
sample1,/path/to/sample1/outs/molecule_info.h5
sample2,/path/to/sample2/outs/molecule_info.h5" > aggregation.csv

# Run aggregation
cellranger aggr --id=aggregated \
    --csv=aggregation.csv \
    --normalize=mapped
```

### Reanalysis

```bash
# Reanalyze with different parameters
cellranger reanalyze --id=reanalysis \
    --matrix=/path/to/sample1/outs/filtered_feature_bc_matrix.h5 \
    --barcodes=/path/to/custom_barcodes.csv \
    --localcores=8 \
    --localmem=64
```

### Feature Barcode Analysis

```bash
# Run with feature barcoding
cellranger count --id=sample1 \
    --transcriptome=/path/to/refdata-gex-GRCh38-2020-A \
    --fastqs=/path/to/fastqs \
    --sample=sample1 \
    --feature-ref=/path/to/feature_reference.csv
```

## Common Workflows

### Single-cell RNA-seq

```bash
# 1. Download reference
cellranger mkref --genome=GRCh38 \
    --fasta=/path/to/genome.fa \
    --genes=/path/to/genes.gtf

# 2. Run count
cellranger count --id=sample1 \
    --transcriptome=/path/to/refdata-gex-GRCh38-2020-A \
    --fastqs=/path/to/fastqs \
    --sample=sample1

# 3. Check results
cellranger mat2csv /path/to/sample1/outs/filtered_feature_bc_matrix.h5 matrix.csv
```

### Multi-sample Analysis

```bash
# 1. Run count for each sample
cellranger count --id=sample1 \
    --transcriptome=/path/to/refdata-gex-GRCh38-2020-A \
    --fastqs=/path/to/fastqs1 \
    --sample=sample1

cellranger count --id=sample2 \
    --transcriptome=/path/to/refdata-gex-GRCh38-2020-A \
    --fastqs=/path/to/fastqs2 \
    --sample=sample2

# 2. Aggregate samples
cellranger aggr --id=aggregated \
    --csv=aggregation.csv \
    --normalize=mapped
```

## Best Practices

1. **Data Organization**
   - Use consistent naming conventions
   - Keep raw data separate
   - Document sample information
   - Maintain reference files

2. **Parameter Selection**
   - Choose appropriate chemistry
   - Set reasonable cell expectations
   - Use appropriate reference
   - Consider memory requirements

3. **Performance**
   - Use appropriate number of cores
   - Monitor memory usage
   - Use fast storage
   - Consider batch processing

4. **Quality Control**
   - Check sequencing metrics
   - Monitor cell counts
   - Verify gene expression
   - Validate results

## Troubleshooting

```bash
# Check system requirements
cellranger testrun --id=testrun

# Check reference compatibility
cellranger mkref --genome=GRCh38 \
    --fasta=/path/to/genome.fa \
    --genes=/path/to/genes.gtf \
    --nthreads=8 \
    --memgb=64

# Check fastq files
cellranger count --id=sample1 \
    --transcriptome=/path/to/refdata-gex-GRCh38-2020-A \
    --fastqs=/path/to/fastqs \
    --sample=sample1 \
    --dry

# Check memory usage
cellranger count --id=sample1 \
    --transcriptome=/path/to/refdata-gex-GRCh38-2020-A \
    --fastqs=/path/to/fastqs \
    --sample=sample1 \
    --localmem=64
```

## Useful Commands

```bash
# Convert matrix to CSV
cellranger mat2csv /path/to/matrix.h5 matrix.csv

# Convert CSV to matrix
cellranger csv2mat matrix.csv matrix.h5

# Check pipeline version
cellranger --version

# List available chemistries
cellranger count --help | grep chemistry

# Check reference compatibility
cellranger mkref --genome=GRCh38 \
    --fasta=/path/to/genome.fa \
    --genes=/path/to/genes.gtf \
    --nthreads=8 \
    --memgb=64
```

## Common Parameters

```
--id : Output directory name
--transcriptome : Path to reference
--fastqs : Path to fastq files
--sample : Sample name
--chemistry : Chemistry version
--expect-cells : Expected number of cells
--localcores : Number of cores to use
--localmem : Memory to use (GB)
--feature-ref : Feature reference file
--dry : Dry run
--no-bam : Skip BAM file generation
--no-libraries : Skip library generation
--no-secondary : Skip secondary analysis
```

## Output Files

1. **filtered_feature_bc_matrix.h5**
   - Gene expression matrix
   - Cell barcodes
   - Feature IDs

2. **cloupe.cloupe**
   - Loupe Browser file
   - Visualization data

3. **outs/analysis**
   - Clustering results
   - Differential expression
   - Feature plots

4. **outs/web_summary.html**
   - Summary statistics
   - Quality metrics
   - Sample information

## Common Issues

1. **Memory Usage**
   - Increase --localmem
   - Reduce --localcores
   - Use fast storage
   - Monitor system resources

2. **Performance**
   - Use appropriate number of cores
   - Process in batches
   - Use fast storage
   - Monitor system resources

3. **Quality**
   - Check sequencing metrics
   - Verify cell counts
   - Monitor gene expression
   - Validate results

4. **Compatibility**
   - Check reference version
   - Verify chemistry
   - Check file formats
   - Validate parameters 