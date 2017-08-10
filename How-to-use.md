# How to use REMORA

To use the tool, modify your batch script and include 'remora' before your script, executable, or MPI launcher.

## Use examples

REMORA supports different schedulers and even local execution on a laptop.

### Parallel execution

    ...    
    #SBATCH -n 16    
    #SBATCH -A my_project    
    remora ibrun my_parallel_program [arguments]    

While this example shows ibrun (used at TACC), any other MPI launch command (mpirun, mpiexec, etc) is also permitted.

### Sequential execution (may be threaded)

    ...    
    #SBATCH -n 1    
    #SBATCH -A my_project    
    remora ./my_program [arguments]

### Advanced execution

#### Multiple processes running on the same node

Sometimes users run complex workflows with different applications running simultaneously. Or they might run parametric jobs that use all the cores available in one computing node. In order to use REMORA in this scenario, the best approach is to include all the commands that will be executed within a shell script (i.e. my_script.sh) and then run that script with REMORA. For example:

    #!/bin/bash
    #Content of my_script.sh
    ./command1 &
    ./command2 &
    ./command3 &
    ./command4 &
    ...
    wait

This would be the submission script:

    #Submission script
    ...    
    #SBATCH -n 1    
    #SBATCH -A my_project    
    remora ./my_script.sh

#### Process monitoring

While REMORA does not currently accept the option of monitoring a running process, there's an alternative to achieve that goal. The user will need different terminal windows open. In one window, the user will start the process of interest. On another terminal, the user can start REMORA with the sleep command so that REMORA is running for all the duration of the  process of interest (i.e. $ remora sleep 3600). Once the target process finishes, the user can kill the sleep process that REMORA is waiting for. Right when the sleep process is killed, REMORA will finalize and generate the output.

## Output

REMORA will create a folder with a number of files that contain the values for the resources indicated above.

REMORA also automatically generates a set of HTML files that contain the graphical display of the most relevant results. There is a summary HTML file in the main subfolder with the results that links to all the other results.

The following environment variables control the behavior of the tool:

REMORA_PERIOD - How often memory usage is checked. Default is 10 seconds.
REMORA_VERBOSE - Verbose mode will save all information to a file. Default is 0 (off).
REMORA_MODE - FULL (default) for all stats, BASIC for memory and cpu only.