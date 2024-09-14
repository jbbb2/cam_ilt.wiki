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


### `cam_ilt.reg_inv.d1` functions:
* `kernel_setup(t1, T1_min, T1_max, DataType, N_T1)`
* `svd_kernel_compression(T1, NormNoise, N_max, NormData, K1)`
* `calc_d2_mat(N_T1)`
* `init_primal_dual(K, N_T1)`
* `primal_dual_mtgv(CompressedData, Y1, Y2, F, W, F_tilde, W_tilde, K, B, D2, alpha, beta, tau, sigma, N_T1)`
* `mtgv_gcv_brd_optim(NormNoise, n, N_max, beta_guess, N_T1, K, alpha_guess, CompressedData, tol_alpha, tol, beta_lim)`
* `mtgv_gcv_bp_optim(NormNoise, n, N_max, beta_guess, N_T1, K, alpha_guess, CompressedData, tol_alpha, tol, gamma)`
* `mtgv_gcv_fb_optim(NormNoise, n, N_max, beta, N_T1, K, alpha_guess, CompressedData, tol_alpha, tol)`
* `l1_gcv_optim(NormNoise, n, N_max, N_T1, K, alpha_guess, CompressedData, tol_alpha, tol)`
* `l2_optim(N_max, CompressedData, K, alpha_guess, n, N_T1, tol, tol_alpha, *args)`
* `mtgv_gcv_brd(opt, *args)`
* `mtgv_gcv_bp(opt, *args)`
* `mtgv_gcv_fb(opt, *args)`
* `l2_gcv(opt, *args)`
* `l1_gcv(opt, *args)`
* `simulate(opt, *args)`


### `cam_ilt.reg_inv.d1_project` functions:
* `mtgv_gcv_brd(opt, *args)`
* `mtgv_gcv_bp(opt, *args)`
* `mtgv_gcv_fb(opt, *args)`
* `l2_gcv(opt, *args)`
* `l1_gcv(opt, *args)`
* `simulate(opt, *args)`


### `cam_ilt.reg_inv.d2` functions:
* `kernel_setup(t1, t2, T1_min, T1_max, T2_min, T2_max, DataType, N_T1, N_T2)`
* `svd_kernel_compression(T1, T2, NormNoise, N_max, NormData, K1, K2)`
* `calc_d2_mat(N_T1, N_T2)`
* `init_primal_dual(K, N_T1, N_T2)`
* `primal_dual_mtgv(CompressedData, Y1, Y2, F, W, F_tilde, W_tilde, K, B, D2, alpha, beta, tau, sigma, N_T1, N_T2)`
* `mtgv_gcv_brd_optim(NormNoise, n, N_max, beta_guess, N_T1, N_T2, K, alpha_guess, CompressedData, tol_alpha, tol, beta_lim)`
* `mtgv_gcv_bp_optim(NormNoise, n, N_max, beta_guess, N_T1, N_T2, K, alpha_guess, CompressedData, tol_alpha, tol, gamma)`
* `mtgv_gcv_fb_optim(NormNoise, n, N_max, beta, N_T1, N_T2, K, alpha_guess, CompressedData, tol_alpha, tol)`
* `l1_gcv_optim(NormNoise, n, N_max, N_T1, N_T2, K, alpha_guess, CompressedData, tol_alpha, tol)`
* `l2_optim(N_max, CompressedData, K, alpha_guess, n, N_T1, N_T2, tol, tol_alpha, *args)`
* `mtgv_gcv_brd(opt, *args)`
* `mtgv_gcv_bp(opt, *args)`
* `mtgv_gcv_fb(opt, *args)`
* `l2_gcv(opt, *args)`
* `l1_gcv(opt, *args)`
* `simulate(opt, *args)`

