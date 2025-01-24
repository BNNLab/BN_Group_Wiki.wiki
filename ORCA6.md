```
#!/bin/bash
#SBATCH --job-name={molecule.Identifier}
#SBATCH --time={time}
#SBATCH --mem={RAM_per_CPU*CPU_num}G
#SBATCH --ntasks={CPU_num}
#SBATCH --cpus-per-task=1

module load openmpi

# Ensure OpenMPI uses the allocated SLURM resources
export OMPI_MCA_btl=self,tcp
export OMPI_MCA_orte_default_hostfile=$SLURM_JOB_NODELIST

# Create a scratch directory and navigate to it
SCRATCH_DIR=/scratch/$USER/$SLURM_JOB_ID
mkdir -p $SCRATCH_DIR
cd $SCRATCH_DIR

# Copy input files to the scratch directory
cp {user_name_path}{output_dir_name.split("/")[-1]}/{molecule.Identifier}.inp $SCRATCH_DIR

# Run ORCA with MPI
mpirun --bind-to core --map-by slot -np $SLURM_CPUS_PER_TASK {ORCA_exe_dir} {molecule.Identifier}.inp > {molecule.Identifier}.out

# Copy results back to permanent storage
cp {molecule.Identifier}.out {user_name_path}{output_dir_name.split("/")[-1]}/

# Clean up the scratch directory
rm -rf $SCRATCH_DIR
```