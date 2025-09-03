# Singularity/Apptainer Cheatsheet

A comprehensive guide to Singularity/Apptainer commands, best practices, and common patterns for HPC environments.

## Basic Concepts

- **Image**: A single file containing the container
- **Definition File**: A text file (`.def`) with instructions to build an image
- **Sandbox**: A writable directory containing the container
- **SIF**: Singularity Image Format, the default image format
- **Bind Mounts**: Mounting host directories into the container

## Installation

```bash
# Ubuntu/Debian
sudo apt-get update
sudo apt-get install -y singularity-container

# CentOS/RHEL
sudo yum install -y epel-release
sudo yum install -y singularity

# From source
git clone https://github.com/sylabs/singularity.git
cd singularity
./mconfig
make -C builddir
sudo make -C builddir install
```

## Basic Commands

### Image Management

```bash
# Pull an image
singularity pull docker://ubuntu:latest

# Pull with specific name
singularity pull --name myimage.sif docker://ubuntu:latest

# List local images
singularity cache list

# Clean cache
singularity cache clean

# Remove an image
rm myimage.sif
```

### Running Containers

```bash
# Run a container
singularity run myimage.sif

# Run with specific command
singularity run myimage.sif /bin/bash

# Run in interactive mode
singularity shell myimage.sif

# Run in background
singularity run --background myimage.sif

# Run with specific user
singularity run --userns myimage.sif
```

### Building Images

```bash
# Build from definition file
singularity build myimage.sif myimage.def

# Build in sandbox mode (writable)
singularity build --sandbox myimage/ myimage.def

# Build from Docker image
singularity build myimage.sif docker://ubuntu:latest

# Build from local Docker image
singularity build myimage.sif docker-daemon://local-image:latest
```

## Definition Files

### Basic Definition File

```singularity
Bootstrap: docker
From: ubuntu:20.04

%post
    apt-get update
    apt-get install -y python3 python3-pip
    pip3 install numpy pandas

%environment
    export PATH=/usr/local/bin:$PATH
    export PYTHONPATH=/usr/local/lib/python3.8/site-packages

%runscript
    python3 "$@"

%labels
    Author "Your Name"
    Version "1.0"
```

### Advanced Definition File

```singularity
Bootstrap: docker
From: nvidia/cuda:11.0-base

%post
    # Install system packages
    apt-get update && apt-get install -y \
        python3 \
        python3-pip \
        git \
        wget \
        && rm -rf /var/lib/apt/lists/*

    # Install Python packages
    pip3 install --no-cache-dir \
        torch==1.7.1 \
        torchvision==0.8.2 \
        numpy \
        pandas

    # Create application directory
    mkdir -p /app
    cd /app

    # Clone repository
    git clone https://github.com/username/repo.git

%environment
    export PATH=/usr/local/bin:$PATH
    export PYTHONPATH=/app:$PYTHONPATH
    export CUDA_HOME=/usr/local/cuda
    export LD_LIBRARY_PATH=$CUDA_HOME/lib64:$LD_LIBRARY_PATH

%runscript
    cd /app
    python3 "$@"

%startscript
    echo "Container started at $(date)"

%test
    python3 -c "import torch; print(torch.cuda.is_available())"

%help
    This container includes PyTorch with CUDA support.
    Usage: singularity run myimage.sif script.py
```

## Bind Mounts and Networking

```bash
# Bind mount a directory
singularity run --bind /host/path:/container/path myimage.sif

# Bind mount multiple directories
singularity run --bind /host/path1:/container/path1,/host/path2:/container/path2 myimage.sif

# Bind mount home directory
singularity run --home $HOME myimage.sif

# Bind mount with read-only
singularity run --bind /host/path:/container/path:ro myimage.sif

# Use host network
singularity run --net myimage.sif
```

## GPU Support

```bash
# Run with NVIDIA GPU
singularity run --nv myimage.sif

# Run with specific GPU
singularity run --nv --containall myimage.sif

# Check GPU availability
singularity run --nv myimage.sif nvidia-smi
```

## Best Practices

1. **Image Building**
   - Use specific versions for reproducibility
   - Clean up after package installation
   - Use multi-stage builds when possible
   - Document dependencies

2. **Security**
   - Don't run as root
   - Use read-only mounts when possible
   - Scan images for vulnerabilities
   - Use `--containall` for isolation

3. **Performance**
   - Use appropriate base images
   - Minimize image size
   - Use bind mounts for data
   - Cache frequently used images

4. **HPC Considerations**
   - Use scratch directories
   - Handle job scheduling
   - Manage resource limits
   - Use appropriate bind mounts

## Common Workflows

### Scientific Computing

```bash
# Run Python script
singularity run --bind $PWD:/data python.sif /data/script.py

# Run with GPU
singularity run --nv --bind $PWD:/data pytorch.sif /data/train.py

# Run with specific resources
singularity run --bind $PWD:/data --containall python.sif /data/script.py
```

### Machine Learning

```bash
# Train model
singularity run --nv --bind $PWD:/data pytorch.sif /data/train.py

# Run inference
singularity run --nv --bind $PWD:/data pytorch.sif /data/inference.py

# Run with specific GPU
CUDA_VISIBLE_DEVICES=0 singularity run --nv pytorch.sif
```

## Troubleshooting

```bash
# Check image
singularity check myimage.sif

# Inspect image
singularity inspect myimage.sif

# Debug container
singularity shell --debug myimage.sif

# Check GPU support
singularity run --nv myimage.sif nvidia-smi

# Check bind mounts
singularity run --bind /host/path:/container/path myimage.sif ls /container/path
```

## Useful Commands

```bash
# Convert Docker image
singularity pull docker://ubuntu:latest

# Convert local Docker image
singularity pull docker-daemon://local-image:latest

# Create writable sandbox
singularity build --sandbox myimage/ myimage.def

# Update sandbox
singularity shell --writable myimage/

# Export image
singularity build myimage.tar myimage.sif

# Import image
singularity build myimage.sif myimage.tar
```

## HPC Integration

### SLURM Example

```bash
#!/bin/bash
#SBATCH --job-name=singularity-job
#SBATCH --output=output.log
#SBATCH --error=error.log
#SBATCH --gres=gpu:1
#SBATCH --time=01:00:00

# Load Singularity module
module load singularity

# Run container
singularity run --nv --bind $PWD:/data pytorch.sif /data/train.py
```

### PBS Example

```bash
#!/bin/bash
#PBS -N singularity-job
#PBS -o output.log
#PBS -e error.log
#PBS -l nodes=1:gpus=1
#PBS -l walltime=01:00:00

# Load Singularity module
module load singularity

# Run container
singularity run --nv --bind $PWD:/data pytorch.sif /data/train.py
``` 