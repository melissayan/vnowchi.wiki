### 1. Log on to the OHSU exacloud server.

### 2. Make sure [installation](https://github.com/melissayan/vnowchi/wiki/Installation) is complete. 

### 3. Setup files and download reference genome of interest for the pipeline.
Modify the following items in `setup.sh`:
* Change USERNAME to your OHSU username
* Change EMAIL to your email for receiving job completion notification
* Change REF_NAME to your reference genome's name
* Change REF_DOWNLOAD_LINK to your reference genome's download link
* Change UNMAPPED_CONTIGS to the pattern found in all unmapped contigs
* Change CHR_X to the genome's X chromosome 
* Change CHR_Y to the genome's Y chromosome 
* Change CHR_M to the genome's Mitochondrial DNA
* Change CHR_KEEP to the genome's remaining chromosomes for copy number results and plots

Run command: 
```
$ chmod +x setup.sh
$ sbatch setup.sh
```

### 4. Copy data to the correct directories.
Manually copy or modify and use `symlinkFiles.sh` to transfer files to the following directories based on the kind of data:

| Directory                                    | Data                          |
| -------------------------------------------- | ----------------------------- |
| CopyNumberPipeline/results/FIBROBLASTS/FASTQ | XX paired-end readsets only * | 
| CopyNumberPipeline/results/fastq/SE          | single-end files              |
| CopyNumberPipeline/results/fastq/PE          | paired-end files              |

<sup></sup>* Only the 5 single cell DNA-seq samples are required.  The 0, 5, and 10 cell reads can be used to check the correct copy numbers are found.  Example of files in FIBROBLASTS/FASTQ:

| Control Description                   | Example File                   |
| ------------------------------------- | ------------------------------ |
| 1 with 0 cells                        | xx-euploid-0                   |
| 5 with 1 cell                         |  xx-euploid-1a - xx-euploid-1e |
| 1 with 5 cells                        | xx-euploid-5                   |
| 1 with 10 cells                       | xx-euploid-10                  |
| 1 with all of the above combined      | xx-euploid_all **              |
| 1 with just the single cells combined | xx-euploid-1_all **            |
|  | <sup></sup>** note: script will generate these 2 files for you | 

Example `symlinkFiles.sh`:

```
$WORKING_DIR=/your/working/dir/CopyNumberPipeline/results/    

#Fibroblasts
ln -s /path/to/src/FIB.R1.gz $WORKING_DIR/FIBROBLASTS/FASTQ/FIB.R1.gz

#SE
ln -s /path/to/src/sampleSE.R1.gz $WORKING_DIR/fastq/SE/sampleSE.R1.gz

#PE
ln -s /path/to/src/samplePE.R1.gz $WORKING_DIR/fastq/SE/samplePE.R1.gz
ln -s /path/to/src/samplePE.R2.gz $WORKING_DIR/fastq/SE/samplePE.R2.gz

```
Run command if using `symlinkFiles.sh`:
```
$ chmod +x symlinkFiles.sh
$ sbatch symlinkFiles.sh
```
After completing, check to ensure the symlinks are light blue ![#99ffff](https://placehold.it/15/99ffff/000000?text=+).  If any symlinks are red ![#ff0000](https://placehold.it/15/ff0000/000000?text=+), the link is broken and must be fixed because the file cannot be found.

### 5. Generate bins for the pipeline using FIBROBLAST data
```
$ chmod +x PIPELINE_bins.sh
$ sbatch PIPELINE_bins.sh
```
### 6. Run the pipeline on actual data
```
$ chmod +x PIPELINE_VNOWCHI.sh
$ sbatch PIPELINE_VNOWCHI.sh
```
or 
```
$ chmod +x PIPELINE_VNOWCHI_sbatch.sh
$ sbatch PIPELINE_VNOWCHI_sbatch.sh

# check the jobs completed using `squeue -u yourUsername`
# comment out the step that just completed and uncomment the next section

$ sbatch PIPELINE_VNOWCHI_sbatch.sh
# repeat until all steps are completed
```
`PIPELINE_VNOWCHI.sh` will run the whole pipeline by using `srun` to submit each command.  `PIPELINE_VNOWCHI_sbatch.sh` requires the user to run the pipeline manually by commenting/uncommenting each step because `sbatch`is used to submit commands that can run in parallel as individual jobs. Use `squeue -u yourUsername` to check the progress of your jobs running on the server.  When the jobs complete, verify the output files from that step were generated before submitting a job for the next step.

Example how to comment/uncomment.
Starting script:
```
<<"COMMENT"
COMMENT

sbatch runSomeScript1.sh

exit
#COMMENT
#***** Please check jobs completed before continuing.

sbatch runSomeScript2.sh

exit
#COMMENT
#***** Please check jobs completed before continuing.
```
Add a `#` in front of `COMMENT` to comment out `sbatch runSomeScript1.sh` and remove the `#` from `#COMMENT` before `sbatch runSomeScript2.sh` to run that part:
```
<<"COMMENT"
#COMMENT

sbatch runSomeScript1.sh

exit
COMMENT
#***** Please check jobs completed before continuing.

sbatch runSomeScript2.sh

exit
#COMMENT
#***** Please check jobs completed before continuing.
```

Feel free to comment sections of `PIPELINE_VNOWCHI_sbatch.sh` and use `sbatch` instead of `srun` to submit the steps that can run in parallel as individual jobs. Just be sure to use `squeue -u username` to check the progress of jobs running on the server and verify the output files from the step were generated when the jobs complete.



### 7. View results
* Plots are in `/your/working/dir/CopyNumberPipeline/results/COUNTS`
* Statistical results are in `/your/working/dir/CopyNumberPipeline/results/VNOWCHI_summary.txt`
