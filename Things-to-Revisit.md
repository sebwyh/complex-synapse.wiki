1. Time-step size: currently a weak criterion is used (stability) to decide whether or not a time-step size is small enough, and it seem that approximately one order of magnitude smaller than the fastest mode is fine. But more rigorous criterion can be implemented to assess whether or not the results obtained is "accurate enough". 

1. Change of direction of alignment, and effects of different parameters on this.

1. Utilise HPC.

1. Currently to compute correlation and error, the first third of a 1000 time unit trial is cut off to exclude the first transient. This should be done with more finesse.

1. Explore time-scaling invariance.

1. Are the current slow time scales "too slow"? Averaging over only a few blocks should be enough, currently convergence of the slowest timescales takes place over ~10 blocks. Options: changing S or n.

1. Instead of fixing z, make z itself follow a O-U process with zero mean (normalisation?).
    * Implementation is done. What to do with it?