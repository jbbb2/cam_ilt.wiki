In its current version, `cam_ilt` consist of the module `utils` and the subpackage `reg_inv`, which includes the modules `d1`, `d1_project` and `d2`. To provide a quick overview of `cam_ilt`'s functionalities, the following page will just be a list of the functions included in `cam_ilt`. For more detailed information to use a particular function check out its docstring or have a look the [[Tutorial]]. In general, `utils` includes all functions dimension independent, whereas the modules in `reg_inv` are coarsely categorized based on the number of dimensions of the to-be-estimated distribution.

### `cam_ilt.utils` functions:
* `norm_noise_and_data(Data, NoiseStd)`
* `min_u(u, S, Y_k, F_k, K, alpha_k, tau)`
* `grad_min_u(u, S, Y_k, F_k, K, alpha_k, tau)`
* `hess_min_u(u, S, Y_k, F_k, K, alpha_k, tau)`
* `min_l2(F, S, K, alpha)`
* `min_l2_pen(F, S, K, alpha, D)`
* `grad_min_l2(F, S, K, alpha)`
* `grad_min_l2_pen(F, S, K, alpha, D)`
* `hess_min_l2(F, S, K, alpha)`
* `hess_min_l2_pen(F, S, K, alpha, D)`
* `calc_l1_star(vec)`
* `calc_b_mat(K, tau, alpha)`
* `gcv_alpha_primal_dual(CompressedData, K, Y1, F, u, n, alpha, tau)`
* `gcv_alpha_l2(CompressedData, K, F, alpha, n)`
* `brd_beta(CompressedData, K, F, NormNoise, n, beta)`
* `bp_beta(CompressedData, K, F, W, D2, alpha, gamma)`
* `primal_dual_l1(CompressedData, Y1, F, F_tilde, K, B, alpha, tau, sigma)`

