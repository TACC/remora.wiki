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

### Advanced execution

While Remora does not currently accept the option of monitoring a running process, there's an alternative to achieve that goal. The user will need different terminal windows open. In one window, the user will start the process of interest. On another terminal, the user can start Remora with the sleep command so that Remora is running for all the duration of the  process of interest (i.e. $ remora sleep 3600). Once the target process finishes, the user can kill the sleep process that Remora is waiting for. Right when the sleep process is killed, Remora will finalize and generate the output.

## Output

Remora will create a folder with a number of files that contain the values for the resources indicated above.

Remora also automatically generates a set of HTML files that contain the graphical display of the most relevant results. There is a summary HTML file in the main subfolder with the results that links to all the other results.

The following environment variables control the behavior of the tool:

REMORA_PERIOD - How often memory usage is checked. Default is 10 seconds.
REMORA_VERBOSE - Verbose mode will save all information to a file. Default is 0 (off).
REMORA_MODE - FULL (default) for all stats, BASIC for memory and cpu only.