# One dimensional Inversions
Let's start with the 1d case, just for the sake of easier visualization. Two dimensional inversions will follow pretty much the same syntax with some additional parameters passed. 

To have a comparison with the ground truth, this tutorial works with simulated data generated via `cam_ilt`'s `simulate` functions rather than real experimental data, but the package has been tested with experimental data as well and so far I did noticed any significant differences in inversion results between simulated and experimental data. Hence, let's set up the dictionary which bundles all inputs necessary for data simulation:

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

Most of those inputs should be fairly self-explanatory, but for more details please consult the docstring of `cam_ilt.reg_inv.d1.simulate`.  
