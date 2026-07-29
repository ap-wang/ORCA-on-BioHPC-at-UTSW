# ORCA-on-BioHPC-at-UTSW
Author: [AP Wang](github.com/ap-wang) | UTSW [Siegwart Lab](https://siegwartlab.com/)

## Overview
This guide details the setup and execution of transition state searches and geometry optimizations using ORCA 6.1.1 on the Red Hat Enterprise Linux (RHEL) nodes of the UTSW BioHPC cluster.

Note: .inp files are not depicted in this README.md, all generated on [Avogadro](https://avogadro.cc/) —please refer to ORCA's documentation on how to make .inp files.

## 1. Acquiring and Installing ORCA
ORCA requires registration and manual download from the official portal. 

Register for a free academic account at the ORCA Portal.

Download the ORCA 6.1.1 Shared Linux x86-64 .tar.xz file to your local machine, then use scp or a cluster graphical interface to transfer it to your BioHPC project directory.

Extract the binaries into your shared space or in your personal directory.

## Navigate to your shared directory
cd /project/SCCC/Siegwart_lab/shared/ORCA/

## Extract the archive
tar -xvf orca_6_1_1_linux_x86-64_shared_openmpi418_nodmrg.tar.xz

## 2. Environment Activation
Be sure you have created an ORCA env to extract these binaries into your env for organization. 

## 3. Workflow Troubleshooting & Best Practices
Transition State scans (ScanTS) are highly sensitive to initial geometries. Keep tabs on all of the .out files to ensure that ORCA has finished running without errors. 

## 4. Indexing: Avogadro vs. ORCA
Avogadro uses a 1-based index (counting starts at 1).

ORCA uses a 0-based index (counting starts at 0).

Rule of thumb: When defining the Scan block in your .inp file, always subtract exactly 1 from the atom ID shown in the Avogadro UI. (e.g., Avogadro C20 & O45 = ORCA B 19 44).

## 5. Job Submission (run_orca.sh)
To keep terminal sessions clean and prevent live execution outputs from flooding the screen, jobs are submitted to SLURM with strict output routing.
submit via: 

  sbatch run_orca.sh


Please see orca_watching.sh slurm script for automated notification system for troubleshooting as well as run_orca.sh slurm script. 









