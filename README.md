# ParallelProgramming-ArminHota

## Lab 11 - Batch scheduler (Slurm)

### What I did

Downloaded the week-11 files and installed Slurm with the commands from the lab. Ran it on the lab PC:

```
sbatch compute.sh        (3 times)
sbatch overload.sh       (3 times)
salloc -N 1 -n 1 -t 0:05:00
stress --cpu 2 --timeout 30s
stress --cpu 4 --timeout 30s
```

Screenshots: [setup](setup.png) [sinfo](sinfo.png)

### Numbers I used

- hostname: `lab128-5c-e5-cf`
- `nproc` gave 4, so my max is **4 threads**
- `sudo slurmd -C` gave `NodeName=lab128-5c-e5-cf CPUs=4 Boards=1 SocketsPerBoard=1 CoresPerSocket=2 ThreadsPerCore=2 RealMemory=7831`

I put my hostname and this line into slurm.conf, and added `SlurmUser=slurm` because slurmctld crashed with `Failed to set GID to 0`. In compute.sh and overload.sh I set `-n 4`, and `stress --cpu 4` in overload.sh.

Screenshots: [slurm.conf](config.png) [compute.sh SBATCH lines](compute_sbatch.png) [overload.sh](overload_cat.png)

### Results

| Test | CPUs asked | squeue | top |
|---|---|---|---|
| compute.sh x3 | 4 | job 2 R, job 3 PD (Resources), job 4 PD (Priority) | 4 bc processes, CPU almost full |
| overload.sh x3 | 4 | job 5 R, job 6 PD (Resources), job 7 PD (Priority) | 4 stress, about 82-91% each |
| overload.sh without Slurm, 2 terminals | - | - | 8 stress, about 34-71% each |
| salloc, stress 2 threads | 1 | job 9 R | 2 stress, about 100% and 91% |
| salloc, stress 4 threads | 1 | job 9 R | 4 stress, about 83-92% each |

Screenshots: [compute top](compute_top.png) [compute squeue](compute_squeue.png) [overload top](overload_top.png) [overload squeue](overload_squeue.png)

### What happens if overload.sh runs without a batch scheduler (2 terminals)?

I ran `stress --cpu 4 --timeout 60s` in two terminals at the same time. Screenshots: [top with 8 stress](nosched_top.png) [both finished](nosched_done.png)

Nothing stopped me. There were 8 stress processes on 4 CPUs, so each got about half a CPU instead of about 90% with Slurm. The behavior is different, but both runs ended the same way: both finished in 60 s, because the timeout counts real time, but each one only did about half of the work. With Slurm the jobs wait and each one runs at full speed.

### What happens with salloc (1 CPU) and stress on 2 and 4 threads?

Screenshots: [salloc](salloc.png) [top, 2 threads](salloc_top2.png) [top, 4 threads](salloc_top4.png)

They used more than the 1 CPU I allocated: 2 threads used 2 CPUs and 4 threads used all 4. My slurm.conf has `TaskPlugin=task/none`, so nothing limits what a program uses, and `-n 1` only reserves a CPU for the scheduler. I think with limits turned on it would be squeezed onto 1 CPU, but I couldn't test that.
