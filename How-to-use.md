# How to use REMORA

To use the tool, modify your batch script and include 'remora' before your script, executable, or MPI launcher.

## Use examples

### Parallel execution

    ...    
    \#SBATCH -n 16    
    \#SBATCH -A my_project    
    remora ibrun my_parallel_program [arguments]    

### Sequential execution (may be threaded)

    ...    
    \#SBATCH -n 1    
    \#SBATCH -A my_project    
    remora ./my_program [arguments]    

Remora will create a folder with a number of files that contain the values for the resources indicated above.

It is also possible to get plots of those files for an easier analysis. Use the tool 'remora_post'. Within the batch script, 'remora_post' does not need any parameter. From the login node, you can cd to the location that contains the remora_JOBID folder, and once there execute 'remora_post -j JOBID'.

The following environment variables control the behavior of the tool:

REMORA_PERIOD - How often memory usage is checked. Default is 10 seconds.
REMORA_VERBOSE - Verbose mode will save all information to a file. Default is 0 (off).
REMORA_MODE - FULL (default) for all stats, BASIC for memory and cpu only.