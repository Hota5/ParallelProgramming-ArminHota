# ParallelProgramming-ArminHota

## Lab 12 - Parallel file I/O (MPI-IO)

### What I did

Downloaded the week-12 code and generated the dataset with file_generator.c:

```
gcc -O2 file_generator.c -o file_generator -lm
./file_generator
```

Then I built and ran Example_01, 02 and 03 with 4 processes:

```
make
mpirun --use-hwthread-cpus -n 4 ./version1
mpirun --use-hwthread-cpus -n 4 ./version2
mpirun --use-hwthread-cpus -n 4 ./version3
```

Without `--use-hwthread-cpus` mpirun said "There are not enough slots available in the system" for 4 processes, because it only counts the 2 real cores.

I ran Example_02 and Example_03 3 times each, because the numbers change a bit between runs.

Screenshots: [Example_01](ex1.png) [Example_02](ex2.png) [Example_03](ex3.png)

### Results 

| Example | Run | Read | Compute | Write | Total | Write bandwidth (MB/s) |
|---|---|---|---|---|---|---|
| 01 serial | 1 | 39.3017 | 0.0362 | 0.3184 | 40.7339 | 1078.43 |
| 02 independent | 1 | 11.3664 | 0.0211 | 1.4800 | 13.1332 | 231.98 |
| 02 independent | 2 | 11.6355 | 0.0255 | 2.2209 | 13.7382 | 154.59 |
| 02 independent | 3 | 11.2194 | 0.0217 | 0.9033 | 12.7676 | 380.08 |
| 03 collective + hints | 1 | 11.2928 | 0.0208 | 1.3278 | 12.8852 | 258.57 |
| 03 collective + hints | 2 | 11.8147 | 0.0389 | 1.9516 | 13.4706 | 175.92 |
| 03 collective + hints | 3 | 11.7409 | 0.0212 | 1.4217 | 13.5742 | 241.48 |

Example_03 prints max, min and avg write time, I used the max.

### Main differences between the executions

- **Example_01:** only rank 0 reads the CSV and sends the parts to the others. At the end it collects everything back and writes the file alone.
- **Example_02:** every process reads its own part and writes it to its own place in the same file with MPI_File_write_at. No Scatter or Gather.
- **Example_03:** reads the same way as Example_02, but the processes write together with MPI_File_write_all, and it uses hints.

### Difference between the execution times

Example_01 took 40.73 s, Example_02 about 13.21 s and Example_03 about 13.31 s on average. So the last two are about 3 times faster.

Almost all of the difference is in reading, 39.3 s compared to about 11-12 s. Compute is tiny in all of them. Writing was actually fastest in Example_01 (0.32 s), I think because one process writing to one disk doesn't have to coordinate with anyone.

### Why is there a drastic difference between Example_01 and Example_02/03?

In Example_01 rank 0 reads all 15,000,000 lines alone while the other 3 processes wait. It also has to keep everybody's data in its memory. In Example_02 and 03 each process loads only its own quarter, all at the same time.

It's not 4 times faster because every process still goes through the whole file once to count the lines, and my PC has only 2 real cores.

### What does Example_03 bring ?

It brings collective writing. Some processes  collect the data from the others and write it in fewer, bigger pieces. The hints tell MPI how to do that:

| Hint | Value | What it does |
|---|---|---|
| collective_buffering | true | collect the data before writing |
| cb_buffer_size | 16777216 | 16 MB buffer for each aggregator |
| cb_nodes | 4 | number of aggregators |
| romio_cb_write | enable | always use collective buffering for writes |

Hints are only suggestions, MPI can ignore them.

### Example_02 vs Example_03

Example_02 was a tiny bit better (13.21 s and 13.31 s), but that's basically the same, the runs change more than that on their own.

Example_03 didn't win because I have one PC, one disk and only 4 processes. Each process already writes big blocks, so collecting the data first is just extra work. It would fit better on a cluster with a lot of processes and a parallel filesystem, or with many small writes.
