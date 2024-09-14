In its current version, `cam_ilt` consist of the module `utils` and the subpackage `reg_inv`, which includes the modules `d1`, `d1_project` and `d2`. To provide a quick overview of `cam_ilt`'s functionalities, the following page will just be a list of the functions included in `cam_ilt`. For more detailed information to use a particular function check out its docstring or have a look the [[Tutorial]]. In general, `utils` includes all functions which do not depend on the dimension of the given data, whereas the modules in `reg_inv` are coarsely categorized based on the expected number of dimensions of the to-be-processed data.

### `cam_ilt.utils` functions:
* `norm_noise_and_data(Data, NoiseStd)`
* `min_u(u, S, Y_k, F_k, K, alpha_k, tau)`
* `grad_min_u(u, S, Y_k, F_k, K, alpha_k, tau)`
* `hess_min_u(u, S, Y_k, F_k, K, alpha_k, tau)`
* `min_l2(F, S, K, alpha)`
* `