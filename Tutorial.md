To have a comparison with the ground truth, this tutorial works with simulated data generated via `cam_ilt`'s `simulate` functions rather than real experimental data, but the package has been tested with experimental data as well and so far I have not noticed any significant differences in inversion results between simulated and experimental data. Also, this tutorial will not explain the meaning of the input and output variables going into the presented functions. Most of them are fairly self-explanatory and for those which are not, every function in the `cam_ilt` package comes with a detailed docstring which should provide sufficient explanation for every variable. However, if there are still open questions, please don't be shy to reach out to me via jbbb2@cantab.ac.uk . If you end up using the package please cite the following references: https://doi.org/10.48550/arXiv.2311.11442 , https://doi.org/10.17863/CAM.104179



# One Dimensional Inversions
Let's start with the 1d case, just for the sake of easier visualization. Two dimensional inversions will follow pretty much the same syntax with some additional parameters passed. Hence, let's set up the dictionary which bundles all inputs necessary for data simulation:

```python3
opt_sim = {'T1 bounds': [0.001, 10],
       '#T1': 128,
       '#t1': 128,
       'exp type': 'T2',
       'weights': [0.5, 0.5],
       'log mean T1': [-2, 0],
       'log std T1': [0.1, 0.25],
       'SNR': 1e2}
```

After setting up above dictionary, the magnetic resonance (MR) signal can be simulated via:

```python3
Sig, Dis, T1, t1, NoiseStd = cam_ilt.reg_inv.d1.simulate(opt_sim)
```
Plotting the results, gives the following:

![Dis](plots/dis_1d.png)

*Figure 1: Distribution used to simulate the MR signal.*


![Signal](plots/sig.png)

*Figure 2: MR Signal simulated from distribution shown in figure 1.*

Let's now try to reconstruct the distribution from the MR signal using the methods included in the `cam_ilt` package. Analogously to the simulation, we will also use a dictionary to bundle all the necessary inputs:

```python3
opt_inv = {'data': Sig,
           'noise': NoiseStd,
           'T1 bounds': [0.001, 10],
           '#T1': 128,
           't1': t1,
           'beta guess': 1e-10,
           'exp type': 'T2',
           'max iter': 500,
           'beta lim': [1e-12, 1e2],
           'inv tol': 1e-3,
           'alpha tol': 1e-2,
           'gamma': 1e-7,
           'pen type': 'gaussian'}
```

This dictionary bundles the inputs for all inversion methods in the package. However, not all inputs are necessary for a particular method, but every method generates local copies of the inputs needed and ignores superfluous parameters in the dictionary. Please consult the docstring of a particular inversion method to see which inputs are necessary. 

Let's start with the most established inversion method which is L2 regularization. In `cam_ilt`, an one dimensional L2 inversion is achieved via:

```python3
Regl2, T1 = cam_ilt.reg_inv.d1.l2_gcv(opt_inv)
```

The L2 reconstructed distribution is shown in figure 3:

![L2](plots/l2_1d.png)

*Figure 3: `l2_gcv` reconstructed distribution.*

As it would be expected the L2 penalty results in a considerably broadened distribution compared to the ground truth. The opposite holds true for the L1 penalty, which can be employed via:

```python3
Regl1, T1 = cam_ilt.reg_inv.d1.l1_gcv(opt_inv)
```
As it can be seen from figure 4, the L1 reconstructed is clearly too sparse in comparison with the ground truth.

![L1](plots/l1_1d.png)

*Figure 4: `l1_gcv` reconstructed distribution.*

This brings us to the MTGV penalized methods included in `cam_ilt`, which should provide a compromise between L1 and L2. Those algorithms use the same regularization penalty but different methods to select regularization hyperparameters. The MTGV based methods are called in the same way as it is the case for L1 and L2:

```python3
Reg, T1, score, hypar = cam_ilt.reg_inv.d1.mtgv_gcv_brd(opt_inv)
Regfb, T1 = cam_ilt.reg_inv.d1.mtgv_gcv_fb(opt_inv)
Regbp, T1 = cam_ilt.reg_inv.d1.mtgv_gcv_bp(opt_inv)
```

For more details, please consult the docstring of the particular methods and if you are really interested in the technical subtleties have a look at the papers referenced in the docstrings. The resulting distributions employing the MTGV based methods for reconstruction are given in figure 5 - 7.

![brd](plots/brd_1d.png)

*Figure 5: `mtgv_gcv_brd` reconstructed distribution.*

![fb](plots/fb_1d.png)

*Figure 6: `mtgv_gcv_fb` reconstructed distribution.*

![fb](plots/bp_1d.png)

*Figure 7: `mtgv_gcv_bp` reconstructed distribution.*

Overall, all three methods provide very similar results somewhere in between L1 and L2, but overall clearly the best estimate in comparison to the real distribution. The critical reader might argue that the reconstructions especially considering the relative peak ratios and widths is still some distance away from a perfect reconstruction, however it should be considered that the signal to noise ratio of the simulated signal is definitely chosen on the lower end what an experimentalist would encounter in real life (at least in the non-medical areas of MR) and due to the ill-posed/conditioned nature of the reconstruction at hand, a perfect reconstruction is inherently unlikely. Under consideration of those two points, the MTGV based reconstruction can be considered as very good results clearly outperforming L1 and L2 regularization. Finally, I want to briefly highlight the differences between the three MTGV based inversion methods, but again for more details the interested reader is referred to the docstrings. The `mtgv_gcv_brd` algorithm provides a small number (usually less than 10 values) but a wide range (multiple orders of magnitude) of possible betas and thus, allowing the user to enforce a particular level of sparsity or smoothness onto the reconstructed distribution depending on their use case. `mtgv_gcv_fb` uses the same beta grid search as `mtgv_gcv_brd`, but interpolates the beta graph to find the optimal beta at the heel of the BRD curve and `mtgv_gcv_bp` employs the balancing principles resulting in a small scale beta grid search usually exploring considerably less then an order of magnitude. 

# Two Dimensional Inversions
For the two dimensional case conceptually identical methods can be used as it is the case for one dimensional inversions, but slight changes to the algorithms are necessary resulting in a separate module. However, employing the 2d methods follows the same routine. The dictionary for the simulation is given as:

```python3
opt_sim = {'T1 bounds': [0.001, 10],
           'T2 bounds': [0.001, 10],
           '#T1': 18,
           '#t1': 18,
           '#T2': 18,
           '#t2': 18,
           'exp type': 'T1T2sat',
           'weights': [0.5, 0.5],
           'log mean T1': [-1, 0],
           'log std T1': [0.1, 0.25],
           'log mean T2': [-2, -1],
           'log std T2': [0.15, 0.20],
           'SNR': 1e2}
```

Compared to the 1d case, the only differences is the inclusion for the parameters describing the second dimension. Hence, the simulated data can be generated as follows:

```python3
Sig, Dis, T1, T2, t1, t2, NoiseStd = cam_ilt.reg_inv.d2.simulate(opt_sim)
```

The same holds true for the dictionary setting up the parameters necessary for inversion:

```python3
opt_inv = {'data': Sig,
           'noise': NoiseStd,
           'T1 bounds': [0.001, 10],
           '#T1': 18,
           't1': t1,
           'T2 bounds': [0.001, 10],
           '#T2': 18,
           't2': t2,
           'beta guess': 1e-10,
           'exp type': 'T1T2sat',
           'max iter': 500,
           'beta lim': [1e-12, 1e2],
           'inv tol': 1e-3,
           'alpha tol': 1e-2,
           'gamma': 1e-7,
           'pen type': 'gaussian'}
```
Again only the parameters necessary to describe the second dimension are added. Consequently, distributions can be reconstructed via the following commands:

```python3
Regl2, T1, T2 = cam_ilt.reg_inv.d2.l2_gcv(opt_inv)
Regl1, T1, T2 = cam_ilt.reg_inv.d2.l1_gcv(opt_inv)
Reg, T1, T2, score, hypar = cam_ilt.reg_inv.d2.mtgv_gcv_brd(opt_inv)
Regfb, T1, T2 = cam_ilt.reg_inv.d2.mtgv_gcv_fb(opt_inv)
Regbp, T1, T2 = cam_ilt.reg_inv.d2.mtgv_gcv_bp(opt_inv)
```

# One Dimensional Distributions from 2D Inversions
The last module of the `cam_ilt` package in its current form is `cam_ilt.reg_inv.d1_project`. Full disclosure, this module is somewhat experimental, but it can help to prevent overfitting in the case of 1d reconstructions. Based on my experience, the 1d algorithms seem to be considerably more prone to overfitting than their 2d counterparts. My suspicion is that the additional datapoints in the 2d case provide some additional regularization effect which is not the case for 1d reconstructions which usually employ significantly less experimental data points, but more research needs to be done here to be fully conclusive. However, in theory it is possible to generate a 1d reconstruction from the marginal distributions of a 2d reconstruction with the same encoding in both dimensions. In experimental practice, this means to set up an exchange style experiment such as T2-T2 with an effective exchange time close to zero. The data is then processed with 2d reconstruction algorithms but a 1d distribution is calculated as the average marginal distribution. This could certainly be achieved with the `cam_ilt.reg_inv.d2` module but `cam_ilt.reg_inv.d1_project` provides some sort of improved short cut for it. 

Again, let's start with setting up the simulation dictionary:

```python3
opt_sim = {'T1 bounds': [0.001, 10],
           '#T1': 18,
           '#t1': 18,
           'exp type': 'T2T2',
           'weights': [0.5, 0.5],
           'log mean T1': [-2, 0],
           'log std T1': [0.1, 0.25],
           'SNR': 1e2}
```

This is close to identical to the 1d case, but note that the number of t1/T1 values is significantly lower. The reason for this is that `cam_ilt.reg_inv.d1_project.simulate` simulates a two dimensional signal with identical encodings in both dimension, hence the number of data points in the signal/distribution will be #t1^2/#T1^2. 

In agreement with the syntax for the other two modules, the simulation is given by the following line of code:

```python3
Sig, Dis, T1, t1, NoiseStd = cam_ilt.reg_inv.d1_project.simulate(opt_sim)
```

Moving to the dictionary used for inversion:

```python3
opt_inv = {'data': Sig,
           'noise': NoiseStd,
           'T1 bounds': [0.001, 10],
           '#T1 2d': 18,
           '#T1 1d': 128,
           't1': t1,
           'beta guess': 1e-10,
           'exp type': 'T2T2',
           'max iter': 500,
           'beta lim': [1e-12, 1e2],
           'inv tol': 1e-3,
           'alpha tol': 1e-2,
           'gamma': 1e-7,
           'pen type': 'gaussian'}
```

This only differs to the 1d case in the parameters #T1 2d/1d. #T1 2d is the number of T1 values in both directions of the 2d distribution resulting in (#T1 2d)^2 data points overall. However, this means that the marginal distributions only have #T1 2d data points which might be a little bit lower than the number of points an experimentalist would usually expect for a 1d distribution. Hence, the `cam_ilt.reg_inv.d1_project` interpolates the marginal 1d distributions to have #T1 1d overall. 

The syntax for inversion is identical to the 1d and 2d case resulting in the following function calls:

```python3
Regl2, T1 = cam_ilt.reg_inv.d1_project.l2_gcv(opt_inv)
Regl1, T1 = cam_ilt.reg_inv.d1_project.l1_gcv(opt_inv)
Reg, T1, score, hypar = cam_ilt.reg_inv.d1_project.mtgv_gcv_brd(opt_inv)
Regfb, T1 = cam_ilt.reg_inv.d1_project.mtgv_gcv_fb(opt_inv)
Regbp, T1 = cam_ilt.reg_inv.d1_project.mtgv_gcv_bp(opt_inv)
```

