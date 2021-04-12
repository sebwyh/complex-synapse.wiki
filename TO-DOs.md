Independent parameters of the complex synapse model with block-wise non-stationarity:
Naively we have 
* Synapses: tau_W, beta, n
* Environment: T_e, sigma, epsilon, z, upsilon

But we can always scale tau_W and beta by a factor and scale sigma and epsilon by the square root of that factor and the equations
don't change. So only 5 out of the above parameters are independent (more specifically, 3 out of tau_W, beta, sigma and epsilon are independent?).
(minor TODO: Explore time-scaling invariance)

Note that when S=1, beta=0 the model is reduced to a simple synapse.


**TODO (week of 19 October):**

1. Run simulations with few (e.g. 3 each) different values of T_e and epsilon. 
2. Things to probe:
   - treat each row of W, as you treated w in the simple synapse case, and plot cos(theta) for that row as a function of 
      time. And similarly, for each row plot the trajectory in the (y, orthog) plane. (Now if S is large, say, 10, don't need to plot every 
      row, but plot every other one.) plots of different in both plot-types could appear on the same axes with different colors (ideally with a fix color-code, e.g. different shades of red, or some other gradient colormap). 
  
   - you are saving the entire history of v (post-synaptic response) and s (signal). Calculate the grand-total (meaning over the entire simulation) correlation coefficient of v and s. This would give you one number per simulation. But then you can plot this number as a function of the parameters you vary over different simulations.

***

**TODO (week of 26 October):**

1. Revise on linear dynamical systems and ordinary differential equations.
    * Start with appendices of Dayan and Abbott book
1. Code optimisation (prerequisite for mass sampling in order to compute experimental variance)
    * Data structure for simulation history (use numpy arrays instead of lists)
    * Time step size: dependent on the fastest intrinsic timescale of the synapse system, i.e. the negative inverse of the smallest eigenvalue of L (note that all of the eigenvalues should be real and negative).
1. Leftovers from before
    * Expand range of epsilon
    * Treat each row of W as w is treated in the simple synapse case, and plot cos(theta) for that row as a function of time. And similarly, for each row plot the trajectory in the (y, orthog) plane
    * Color-mapping for the previous plots (fix the color code for different rows of W)
    * v-s correlation (gives one number per simulation, can plot this number as function of parameters)
    * explore time-scaling invariance

***

**TODO (3 Nov):**

Note: new parameters added, due to new way of updating y.

1. Reading notes (focus: section 4). (Read other materials in parallel with progress in simulations.)
1. Change the way y is randomly updated (keeping block structure), so that it is spread around z, the north pole with a controlled variance. See on Overleaf for details.
1. Run the simulation over more 'blocks' (say 20).
1. New figures:
Keep both tau_W and beta both at unity, maybe play with n.
    * a grid (for different T_e and epsilon values) of axes with cos(theta_{w_i, y}) plotted against t
    * similar to above, but on each axis plot instead cos(theta_{w_i, z}) (and potentially also cos(theta_{y,z}) on the same axes)
Keep all data over all blocks, but plot only a few blocks (keep xlim changable).
1. Leftovers from before
    * v-s correlation (gives one number per simulation, can plot this number as function of parameters)
    * explore time-scaling invariance

***


**TODO (6 Nov):**
1. Presentation
    * Videos on presentation skills
    * By Tuesday 10 Nov: rough structure of presentation, preliminary slides
    * By Friday 13 Nov: completed draft slides
    * By Tuesday 17 Nov: refined slides and practised talked
    * Contents: background, aim, high-level conceptual understanding, current results and intuitions, plans
1. Fix simulation length in terms of t, instead of number of blocks. Choose length that allows the slowest weights to converge to z.
1. Save data and figures.
1. Leftovers from before
    * v-s correlation (gives one number per simulation, can plot this number as function of parameters)
    * explore time-scaling invariance

***

**TODO (27 Nov):**
1. Compute: 
    * correlation coefficient between s and (direction corrected version of) v;
    * mean squared error (see Overleaf notes for definitions).
1. Plot for simple model: same plots of alignment as for complex models. Group plots for different tau_W values on same axes.
1. Summary plots: correlation coefficient and MSE plotted over environmental parameters for both complex and simple models.

***

**TODO (4 Dec):**
1. Check the fixed point ansatz postulated in yashar_notes.tex (last section?): i.e. run a simulation with T_e = T, and check if at the end the steady state is approximately equal to the ansatz in overleaf
1. Vary tau_w in a wide-enough range for simple synapses, try (1, 2, 5, 10, 20, 50, 100). But we should make sure that the intrinsic timescales of the complex synapse also fall within this range (especially for the fast timescales). 
1. Following 2., make precise what is meant by intrinsic timescales in the complex case:
    * eigenvalues of L?
    * eigenvalues of the full linearised system?
    * more "naive" but probably intuitive and useful measurement, e.g. R*C for each variable?

***

**TODO (15 Dec):**
1. Compare convergence of k and r on the same plot.
1. Check if the stability condition from analytics in Section 4 of yashar_notes.tex is satisfied (double check the derivations).
1. Add methods in `Neuron` class to compute:
    * the eigenvalues of L and corresponding time scales;
    * the eigenvalues of the full linearised system as derived in Section 4 of yashar_notes.tex, and corresponding time scales.

***

**TODO (8 Jan):**

Technical milestone report:
1. Divide 6 pages into: 
   * ~1.5 pages Intro/background, here you review the literature and cover the relevant conceptual topics in the order you did it in your talk (Non-stationary statistics/environment, Hebbian learning (HL), complex synapses). Citations: Benna & Fusi 2016, Iigaya et al. Nature Comm. (and relevant references therein -- as they relate to non-stationary environments/statistics with multiple or long timescales), Dayan & Abbott (or other ref's on "simple synapses" and Hebbian learning), and papers covered in the Journal Club on continual learning (the one Clopath lab). 
   * Methods/Model: 1-2 pages, the main technical part: equations for HL with simple and complex synapses, a sentence about simulation algorithm, and if you don't do appendix, then a summary of the fixed pt/stability/eigen analysis. 
   * Results: 1 or 2 figures (1-2 pages) with a brief caption and more thorough discussion/description in main text.
   * Discussion (optional, 0.5 pages -- alternatively you can put the "discussion" towards the end of Results).
   * Future plans (0.5-1 page) 
   * Appendix (optional, 0.5-1 page): technical about e.g. the linearization-based analysis of fixed point, its stability, eigenvalues and eigenvectors.
1. Put a figure for model: panel a: Benna-Fusi beaker picture. panel b: the ffwd perceptron with many BF synapses (as in your slides).
1. For results figures: for this figures you should have first figured out the "timescale matching" issue for comparison of simple vs complex. A small version of the y-angle and z-angle panels. And then make new "summary plots" where you plot R or E (the measures of merit) as a function of T_e and epsilon. 
    * Simulations for summary plots tbc, need to fix the neuron parameters to be used first.
    * Formatting for summary plot needs consideration. For complex model, we could e.g. plot multiple curves, each for a different T_e value, on the same axes of R against epsilon. For simple model we need to also plot for multiple models - may need more axes? Potentially try 3D graphics, but probably won't be very clear.

Future plans: 
1. Make environment more complex/hierarchical:
    * Add at least one extra (longer) timescale: super-blocks. 
    * (probably won't have time for this but: make block lengths random from some distribution.)
1. use another L (YA has some ideas about this to discuss later... use a certain random matrix)
1. optimization of the complex synapse model
    * (least ambitious) a grid search of the parameters of the BF model (n, beta and S). 
    * (low priority?) potentially we could do gradient based optimization of the same parameters (n, beta, S). 
    * (most ambitious) to optimize in the full L-space. Here we really would need gradient-based optimisation. 
    * To discuss: choice of cost function (this could in principle simply be R or E. The complications of stochasticity. 
    * Come up with an "ensemble of environments": we don't want to optimise the complex synapse for a very specific env (meaning one with a given T_e, epsilon, etc). 

***

**TODO (26 Jan):**
1. Introduce a new environment parameter, that controls how quickly u changes. In the current way u is updated (temporally uncorrelated samples), this is simply to change re-sampling u every dt to re-sampling every tau_u.
1. Change the update of u and y from the current form to a smooth, temporally correlated update rule, e.g. Ornstein-Uhlenbeck process (see notes on overleaf).
    * Definition of T_e (maybe we should call it tau_y now instead just to keep things consistent) and now also tau_u would change.


***

**TODO (12 Feb):**
1. Summarise and rationalise current results with both block-update and O-U process environments. 
1. Add a new level to the environmental time-scale hierarchy.
    * Instead of fixing z, make z itself follow a O-U process with zero mean (normalisation?).

***

**TODO (23 Feb):**
1. Re-organise the Overleaf documents, and start taking more lab notes on Overleaf.
1. Add a new parameter to the complex synapse model that independently controls the off-diagonal terms of matrix L, i.e. the "size of the connections" between neighbouring variables. Try to make this larger while keeping the other variables constant. The motivation is to see whether the stronger coupling between variables would lead to better performance, as currently the complex model behaves quite similarly to a simple model with its fastest time scale. 
    * How would this influence the intrinsic time scales of the complex model computed using the functions developed before?
1. Alternative format for summary plots: use `imshow` to plot the colour maps of matrices of E values, for which different rows are for different epsilon values and different columns are for different tau_y values. Plot the absolute value for the complex model, and use bipolar colour map to plot the value differences between all the simple models and the complex model. Similarly treat the plot that compares the complex model with the best of the simple models for each environment.
1. Still pending from before: add a new level to the environmental time-scale hierarchy.
    * Instead of fixing z, make z itself follow a O-U process with zero mean (normalisation?).
    * Implementation is done. What to do with it?

***

**TODO (26 Feb):**
Mostly follow-ups to 23 Feb.
1. We now essentially have proposed two parameters to be added to the original Benna-Fusi model. One is a multiplier on the off-diagonal elements of L (as mentioned above), the other is to separate the base of exponential increase/decrease of beaker size and connection size. This is now detailed on Overleaf. 
    * Check for the stability conditions!
    * If still has attractor, investigate time scales, etc.
1. Colour maps for all previous results.
1. Still pending from before (and unchanged from 23 Feb): add a new level to the environmental time-scale hierarchy.
    * Instead of fixing z, make z itself follow a O-U process with zero mean (normalisation?).
    * Implementation is done. What to do with it?

***

**TODO (5 Mar):**
1. (See first bullet of the first item under 26 Feb) Change of implementation: to check stability conditions, use Eq. 44, 45 in yashar_notes to compute \tilde{lambda} directly from parameters, and compare with 0.
1. Check the steady state norms of weight vectors in different environments when gamma=1.
1. Plot as a benchmark the performance (with colormaps) of a "naive" estimator: one that simply projects input in the z direction (or equivalently, fixes the weight vector to z direction). This should really depend only on sigma_y for long enough trials.
1. Change of implementation: Oja rule update. See Yashar's email on 06/03 for details. 
1. Leftover from before: plot colormaps for old results.
1. NOW THE IMPORTANT STUFF. So far, we have always used only the first row of weight matrix W to represent the actual synaptic efficacies - there is no real reason to only limit ourselves to this kind of representation! 
    * I'm putting detailed discussion of motivation and specific changes to the model in Overleaf notes.

***

**TODO (9 Mar):**
1. Switch the sign in the exponent in the definition of vector p.
1. Check the stability conditions for the new model.
1. Pending from before:
    * Check the steady state norms of weight vectors in different environments when gamma=1.
    * Plot as a benchmark the performance (with colormaps) of a "naive" estimator: one that simply projects input in the z direction (or equivalently, fixes the weight vector to z direction). This should really depend only on sigma_y for long enough trials.
    * Plot colormaps for old results.


***

**12 Mar:**
1. Check how the steady state norms of weight vectors depend on environmental parameters.
1. Change the greyscale colormaps to bipolar mapping, relative to the naive estimator (see last time).
1. Experiment with different sigma_y values.
1. Investigate: Bayesian PCA.
1. Pending from before:
    * Plot colormaps for old results.


***

**26 Mar:**
1. Time convergence: (roughly) constant number of "y-blocks" or absolute time when we change sigma_y?
1. Run simulation with z changing in a blocky fashion over the whole hypersphere. 
1. Pending from before:
    * Plot colormaps for old results.
    * Investigate: Bayesian PCA.

***

**06 April:**
1. Try and see if separate trends for epsilon<1 and epsilon>=1 can be found over all simulations run so far.
1. Generalise "input direction" in a way similar to what has been done to the output direction.
    * Stability?
1. Pending from before:
    * Plot colormaps for old results.
    * Investigate: Bayesian PCA.