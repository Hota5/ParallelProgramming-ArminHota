# ParallelProgramming-ArminHota
## Lab 13 - MapReduce word count

### What I did

Downloaded the week-13 code and the dataset. Ran it in Debian on WSL on my PC, which has 6 cores and 12 threads:

```
gcc -O3 sequential_wordcount.c -o wordcount
./wordcount "../D1.7GB"

mpicc -O3 mpi_wordcount.c -o wordcount
mpirun --use-hwthread-cpus -np 2 ./wordcount "../D1.7GB"
```

Then the same with 4, 8 and 12 processes. I added --use-hwthread-cpus so MPI can use all 12 threads, not only the 6 cores.

Screenshots: [sequential](seq.png) [2](np2.png) [4](np4.png) [8](np8.png) [12](np12.png)

### Results

Every run counted 197572278 words and 9631226 unique words. The first "Unique words" line in the parallel output is smaller because it's only rank 0's words, before merging.

| Version | Processes | Time in s | Speedup |
|---|---|---|---|
| Sequential | 1 | 72.00 | 1.0 |
| Parallel | 2 | 41.75 | 1.7 |
| Parallel | 4 | 23.01 | 3.1 |
| Parallel | 8 | 20.14 | 3.6 |
| Parallel | 12 | 16.74 | 4.3 |

### How is the parallel version different from the sequential one?

- Rank 0 makes the list of files and sends it to everyone with MPI_Bcast.
- The files are split between the processes, and each one counts its own files in its own hash table.
- MPI_Reduce adds up the total number of words.
- Each process turns its hash table into an array and sends it to rank 0, using MPI_Gather for the sizes and MPI_Gatherv for the words.
- Rank 0 merges everything into one table, because the same word can be in more than one process. Then it sorts and prints.

The sequential version does all the files in one table, so it has nothing to send or merge.

### Different numbers of processes

The time goes down with more processes, but not evenly. 2 to 4 almost halves it, but 4 to 8 only saves about 3 s.

I think this is because my PC has only 6 real cores, and collecting, merging and sorting on rank 0 is not parallel. The files are also split by number and not by size, so some processes can get more work.

### Sequential vs parallel

The best run, with 12 processes, was 4.3 times faster than sequential. The parts that stay on one process limit the speedup, which is Amdahl's law.

### Would sorting instead of a hash table change the time?

I think it would be slower. To group by sorting you have to keep all 197 million words and sort them so the same words end up next to each other. With 64 bytes per word that is about 12 GB of memory. The hash table only keeps each unique word once and adds 1 to its counter.
