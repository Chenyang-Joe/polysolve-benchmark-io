# Manifest column dictionary

Generated from `tools/polysolve_bench/schema.py`. x_k is the Newton iterate at which the system (A, b) was assembled; M is the lumped mass matrix; an empty value means "not defined for this row".

## summary.csv

Dataset statistics, the place to start. Row `level = total` is the whole dataset, then one row per scene (`level = scene`) and one per mesh (`level = mesh`, i.e. one config_id). Counts of linear systems (one A/b pair each) next to the time steps and Newton iterations they were sampled from.

| Column | Type | Unit | Description |
|---|---|---|---|
| `level` | str |  | `total`, `scene` or `mesh`. |
| `scene` | str |  | Scene of the row; empty for `total`. |
| `run_id` | str |  | Generation run of the row; empty for `total`. |
| `nv` | int |  | Vertex count of the mesh; empty for `total` and `scene` rows. |
| `meshes` | int |  | Number of meshes (config_ids). golf_ball and ball_rollers use the same six sphere mesh files for nv ≥ 349 633, counted once per scene. |
| `systems` | int |  | Linear systems in the dataset, i.e. stored A/b pairs (`{step}_{iter}_{A,b,meta}.bin`). |
| `systems_al` | int |  | Systems of the AL phase (n = n_full). |
| `systems_reduced` | int |  | Systems of the reduced phase (n = n_reduced). |
| `systems_contact_active` | int |  | Systems with at least one contact pair within dhat (`contact_active`). |
| `steps` | int |  | Simulated time steps in the logs (rows of steps.csv), including the unfinished last step of a stopped run. |
| `steps_complete` | int |  | Time steps that finished. |
| `steps_with_systems` | int |  | Time steps with at least one stored system; the others had all their Newton iterations dropped by the random sampling at generation. |
| `newton_iterations` | int |  | Logged Newton iterations (rows of iterations.parquet), stored or not. |
| `iterations_with_systems` | int |  | Newton iterations whose system (A/b) is stored (`has_matrix` in iterations.parquet). Each stored system is one Newton iteration, so this equals `systems`; iterations_with_systems / newton_iterations is the kept fraction. |
| `equations_total` | int |  | Σ n over the systems: total number of equations (= unknowns) of all stored systems. |
| `n_min` | int |  | Smallest system size n. |
| `n_median` | int |  | Median system size n (rounded). |
| `n_max` | int |  | Largest system size n. |
| `nnz_total` | int |  | Σ nnz(A) over the systems (both triangles stored). |
| `nnz_min` | int |  | Smallest nnz(A). |
| `nnz_max` | int |  | Largest nnz(A). |
| `gib` | float | GiB | Σ (bytes_A + bytes_b) over the systems, in GiB (2³⁰ B). |

## systems_core.csv

The one-table view: one row per linear system in the dataset, with the most-used columns and the paths to load it. Everything here is also in systems.parquet.

| Column | Type | Unit | Description |
|---|---|---|---|
| `system_id` | str |  | Unique key `<scene>/<run_id>/<nv>/<step>_<iter>`; the files are `systems/<scene>/<run_id>/<nv>/<step>_<iter>_{A,b,meta}.bin`. |
| `scene` | str |  | `golf_ball`, `mat_twist` or `ball_rollers`. |
| `nv` | int |  | Vertex count of the deformable mesh (the leaf directory name). |
| `time_step` | int |  | Time step, 1-based; the step ends at time t0 + step·dt. |
| `newton_iter` | int |  | Newton iteration within the time step, 1-based, counting on across all nonlinear solves of the step (AL subsolves, then the reduced-space solve). Equals the `<iter>` of the file name. |
| `newton_iter_in_solve` | int |  | Newton iteration k within its nonlinear solve, 0-based (log `iters=k`). Known when the system is dumped (k = Newton iterations already finished in this solve = iter − the solve's first iter), so it is filled also for the 7 iterations interrupted by the stop of their run (iteration_complete = False). |
| `iteration_complete` | bool |  | False if the run was stopped between the dump of this system and the end of its Newton iteration (7 systems, the last one of each run stopped mid-step; A and b are complete). The values logged at the end of the iteration — grad_norm, grad_norm_rel, delta_f, dx_norm, dx_norm_rel, dx_dot_grad, step sizes, wall_iter_s — are then empty; iter_in_solve is still known. |
| `selection` | str |  | Which rule put this system in the dataset (README "How the systems were sampled"): `bernoulli` = the random draw at generation, each Newton iteration kept independently with probability p (5 % golf and mat, 3 % ball; 1 700 systems); `janitor` = mat only, drawn, then its finished step (>= 12) was cut to 3 kept systems, the first / middle / last in lexicographic file-name order (61); `thinner` = mat 696768 step 16 below iteration 849, drawn, then the in-progress thinner kept iterations = 1 (mod 20) (6); `thinner+janitor` = mat 457705 step 16, both (2); `last_dump` = the newest system of a run stopped inside a step, never decided by the draw and so always kept (7). |
| `n` | int |  | System size (rows = columns of A, length of b). |
| `nnz` | int |  | Stored non-zeros of A (both triangles of the symmetric matrix). |
| `is_al_phase` | bool |  | phase == `AL` (see systems.parquet `phase`). |
| `al_weight` | float |  | Penalty weight of the AL subsolve (log `Solving AL Problem with weight W`); empty in the reduced phase. |
| `is_contact_active` | bool |  | min_distance < dhat, i.e. at least one contact pair contributes a barrier term to A (decision D5). |
| `min_contact_distance` | float | length | Minimum distance over the contact pairs within dhat at x_k (log `Minimum distance during solve`, printed after the previous line search); empty if no pair is within dhat. The contact forces themselves are not logged. |
| `dhat` | float | length | Barrier activation distance of the scene (config `contact.dhat`). |
| `grad_norm` | float | solver units | ‖∇f(x_k)‖ in the mass-weighted norm √(gᵀM⁻¹g) (polyfem NLProblem::grad_norm, norm_type L2). Not the Euclidean ‖b‖₂, which is b_norm2. |
| `rel_grad_norm` | float |  | grad_norm / grad_norm at iter_in_solve = 0 of the same nonlinear solve; empty at iter_in_solve = 0. |
| `path_A` | str |  | Path of A (`.bin`, see README for the format), relative to the dataset root. |
| `path_b` | str |  | Path of b, relative to the dataset root. |

## systems.parquet

All per-system columns: file statistics (A), position and state in the nonlinear solve (B), and the most-filtered setup values (C, copied from configs.csv). One row per linear system; also as systems.csv.gz.

| Column | Type | Unit | Description |
|---|---|---|---|
| `system_id` | str |  | Unique key `<scene>/<run_id>/<nv>/<step>_<iter>`; the files are `systems/<scene>/<run_id>/<nv>/<step>_<iter>_{A,b,meta}.bin`. |
| `scene` | str |  | `golf_ball`, `mat_twist` or `ball_rollers`. |
| `run_id` | str |  | Generation run (`golf_v1`, `mat_v1`, `ball_v1_large`, `ball_v1_small`); see runs.csv. |
| `nv` | int |  | Vertex count of the deformable mesh (the leaf directory name). |
| `step` | int |  | Time step, 1-based; the step ends at time t0 + step·dt. |
| `iter` | int |  | Newton iteration within the time step, 1-based, counting on across all nonlinear solves of the step (AL subsolves, then the reduced-space solve). Equals the `<iter>` of the file name. |
| `config_id` | str |  | `<run_id>/<nv>`; key into configs.csv. |
| `path_A` | str |  | Path of `<step>_<iter>_A.bin`, relative to the dataset root. |
| `path_b` | str |  | Path of `<step>_<iter>_b.bin`. |
| `path_meta` | str |  | Path of `<step>_<iter>_meta.bin` (one int32 = PSD projection applied; 1 for every v1 system). |
| `bytes_A` | int | B | File size of A; equals 56 + 16·nnz + 8·n. |
| `bytes_b` | int | B | File size of b; equals 16 + 8·n. |
| `n` | int |  | System size (rows = columns of A). |
| `nnz` | int |  | Stored non-zeros of A (both triangles; A is symmetric up to round-off, |A − Aᵀ| ≲ 1e-17·max|A|). |
| `nnz_per_row` | float |  | nnz / n. |
| `b_norm2` | float |  | ‖b‖₂, the Euclidean norm of the right-hand side b = −∇f(x_k). |
| `b_norm_inf` | float |  | max |bᵢ|. |
| `sha256_A` | str |  | SHA-256 of the A file as stored on the RCS share (read back after the copy); empty until that copy is verified. |
| `sha256_b` | str |  | SHA-256 of the b file (as sha256_A). |
| `sha256_meta` | str |  | SHA-256 of the meta file (as sha256_A). |
| `solve_id` | str |  | `<scene>/<run_id>/<nv>/<step>/<solve_index_in_step>`; key into solves.csv. |
| `solve_index_in_step` | int |  | 1-based position of the nonlinear solve within its time step. |
| `phase` | str |  | `AL`: augmented-Lagrangian subsolve in the full space (prescribed DOFs kept, enforced by a penalty), n = n_full. `reduced`: prescribed DOFs eliminated, n = n_reduced. |
| `al_weight` | float |  | Penalty weight of the AL subsolve (log `Solving AL Problem with weight W`); empty in the reduced phase. |
| `strategy` | str |  | Newton strategy that produced the system; `SparseProjectedNewton` (Hessian with per-element PSD projection) for every v1 system. |
| `iter_in_solve` | int |  | Newton iteration k within its nonlinear solve, 0-based (log `iters=k`). Known when the system is dumped (k = Newton iterations already finished in this solve = iter − the solve's first iter), so it is filled also for the 7 iterations interrupted by the stop of their run (iteration_complete = False). |
| `iters_in_solve` | int |  | Number of Newton iterations of the nonlinear solve (log `Finished: … (iters=N)`); empty if the solve never finished. |
| `pos_in_solve` | float |  | iter_in_solve / iters_in_solve, in [0, 1); empty if either is empty. |
| `iteration_complete` | bool |  | False if the run was stopped between the dump of this system and the end of its Newton iteration (7 systems, the last one of each run stopped mid-step; A and b are complete). The values logged at the end of the iteration — grad_norm, grad_norm_rel, delta_f, dx_norm, dx_norm_rel, dx_dot_grad, step sizes, wall_iter_s — are then empty; iter_in_solve is still known. |
| `selection` | str |  | Which rule put this system in the dataset (README "How the systems were sampled"): `bernoulli` = the random draw at generation, each Newton iteration kept independently with probability p (5 % golf and mat, 3 % ball; 1 700 systems); `janitor` = mat only, drawn, then its finished step (>= 12) was cut to 3 kept systems, the first / middle / last in lexicographic file-name order (61); `thinner` = mat 696768 step 16 below iteration 849, drawn, then the in-progress thinner kept iterations = 1 (mod 20) (6); `thinner+janitor` = mat 457705 step 16, both (2); `last_dump` = the newest system of a run stopped inside a step, never decided by the draw and so always kept (7). |
| `grad_norm` | float | solver units | ‖∇f(x_k)‖ in the mass-weighted norm √(gᵀM⁻¹g) (polyfem NLProblem::grad_norm, norm_type L2). Not the Euclidean ‖b‖₂, which is b_norm2. |
| `grad_norm_rel` | float |  | grad_norm / grad_norm at iter_in_solve = 0 of the same nonlinear solve; empty at iter_in_solve = 0. |
| `delta_f` | float | energy | |f(x_{k−1}) − f(x_k)|, the energy change into this iterate; empty at iter_in_solve = 0. |
| `dx_norm` | float | solver units | Norm √(ΔxᵀMΔx) of the Newton direction Δx computed from this system (the in-simulation solution of A Δx = b), before line-search scaling. |
| `dx_norm_rel` | float |  | dx_norm / dx_norm at iter_in_solve = 0 of the same solve; empty at iter_in_solve = 0. |
| `dx_dot_grad` | float |  | Δx · ∇f(x_k) (Euclidean); negative for a descent direction. |
| `nan_free_step_size` | float |  | Largest step along Δx with a finite energy (log `Line search finished`). |
| `collision_free_step_size` | float |  | Largest intersection-free step along Δx from continuous collision detection. |
| `descent_step_size` | float |  | Step accepted by the Armijo backtracking. |
| `final_step_size` | float |  | Step actually taken: x_{k+1} = x_k + final_step_size·Δx. |
| `min_distance` | float | length | Minimum distance over the contact pairs within dhat at x_k (log `Minimum distance during solve`, printed after the previous line search); empty if no pair is within dhat. The contact forces themselves are not logged. |
| `dhat` | float | length | Barrier activation distance of the scene (config `contact.dhat`). |
| `contact_active` | bool |  | min_distance < dhat, i.e. at least one contact pair contributes a barrier term to A (decision D5). |
| `barrier_stiffness` | float |  | Adaptive IPC barrier stiffness in force when the system was assembled (log `Setting adaptive barrier stiffness`). |
| `wall_iter_s` | float | s | Wall time between this Newton iteration's log line and the previous one (or the solve start): assembly + matrix dump I/O + in-simulation linear solve + line search. An upper bound on the in-simulation solve time. |
| `step_complete` | bool |  | True if the time step finished (log `<step>/<total>  t=…`); False only for the last step of a run that was stopped or killed. |
| `sim_time_t` | float | s (sim) | Simulated time at the end of the step, t0 + step·dt. |
| `lagging_converged` | bool |  | ball_rollers only: friction-lagging check at the end of the step passed (`Lagging converged`) or not (`Lagging failed to converge`). With friction_iterations = 1 a failed check is not re-solved; the step is accepted with a friction residual of lagging_grad_norm. Empty for golf/mat (no friction) and for incomplete steps. |
| `dt` | float | s (sim) | Time-step size (configs.csv). |
| `in_sim_linear_solver` | str |  | Linear solver PolyFEM used during generation (log `Solver X is the highest priority available solver`); AMGCL for all of v1. |
| `friction_coefficient` | float |  | Coulomb friction coefficient μ (0 = no friction). |
| `E` | float | Pa | Young's modulus of the deformable body (materials[0]). |
| `nu` | float |  | Poisson's ratio (materials[0]). |
| `rho` | float | kg/m³ | Density (materials[0]). |
| `mesh_file` | str |  | File name of the deformable mesh; see meshes.csv. |

## iterations.parquet

Every Newton iteration logged up to TARGET_STEPS, whether or not its matrix was kept: the full trajectory around each system. Also as iterations.csv.gz.

| Column | Type | Unit | Description |
|---|---|---|---|
| `system_id` | str |  | Unique key `<scene>/<run_id>/<nv>/<step>_<iter>`; the files are `systems/<scene>/<run_id>/<nv>/<step>_<iter>_{A,b,meta}.bin`. |
| `scene` | str |  | `golf_ball`, `mat_twist` or `ball_rollers`. |
| `run_id` | str |  | Generation run (`golf_v1`, `mat_v1`, `ball_v1_large`, `ball_v1_small`); see runs.csv. |
| `nv` | int |  | Vertex count of the deformable mesh (the leaf directory name). |
| `step` | int |  | Time step, 1-based; the step ends at time t0 + step·dt. |
| `iter` | int |  | Newton iteration within the time step, 1-based, counting on across all nonlinear solves of the step (AL subsolves, then the reduced-space solve). Equals the `<iter>` of the file name. |
| `solve_id` | str |  | `<scene>/<run_id>/<nv>/<step>/<solve_index_in_step>`; key into solves.csv. |
| `solve_index_in_step` | int |  | 1-based position of the nonlinear solve within its time step. |
| `phase` | str |  | `AL`: augmented-Lagrangian subsolve in the full space (prescribed DOFs kept, enforced by a penalty), n = n_full. `reduced`: prescribed DOFs eliminated, n = n_reduced. |
| `al_weight` | float |  | Penalty weight of the AL subsolve (log `Solving AL Problem with weight W`); empty in the reduced phase. |
| `strategy` | str |  | Newton strategy that produced the system; `SparseProjectedNewton` (Hessian with per-element PSD projection) for every v1 system. |
| `iter_in_solve` | int |  | Newton iteration k within its nonlinear solve, 0-based (log `iters=k`). Known when the system is dumped (k = Newton iterations already finished in this solve = iter − the solve's first iter), so it is filled also for the 7 iterations interrupted by the stop of their run (iteration_complete = False). |
| `iters_in_solve` | int |  | Number of Newton iterations of the nonlinear solve (log `Finished: … (iters=N)`); empty if the solve never finished. |
| `pos_in_solve` | float |  | iter_in_solve / iters_in_solve, in [0, 1); empty if either is empty. |
| `iteration_complete` | bool |  | False if the run was stopped between the dump of this system and the end of its Newton iteration (7 systems, the last one of each run stopped mid-step; A and b are complete). The values logged at the end of the iteration — grad_norm, grad_norm_rel, delta_f, dx_norm, dx_norm_rel, dx_dot_grad, step sizes, wall_iter_s — are then empty; iter_in_solve is still known. |
| `grad_norm` | float | solver units | ‖∇f(x_k)‖ in the mass-weighted norm √(gᵀM⁻¹g) (polyfem NLProblem::grad_norm, norm_type L2). Not the Euclidean ‖b‖₂, which is b_norm2. |
| `grad_norm_rel` | float |  | grad_norm / grad_norm at iter_in_solve = 0 of the same nonlinear solve; empty at iter_in_solve = 0. |
| `delta_f` | float | energy | |f(x_{k−1}) − f(x_k)|, the energy change into this iterate; empty at iter_in_solve = 0. |
| `dx_norm` | float | solver units | Norm √(ΔxᵀMΔx) of the Newton direction Δx computed from this system (the in-simulation solution of A Δx = b), before line-search scaling. |
| `dx_norm_rel` | float |  | dx_norm / dx_norm at iter_in_solve = 0 of the same solve; empty at iter_in_solve = 0. |
| `dx_dot_grad` | float |  | Δx · ∇f(x_k) (Euclidean); negative for a descent direction. |
| `nan_free_step_size` | float |  | Largest step along Δx with a finite energy (log `Line search finished`). |
| `collision_free_step_size` | float |  | Largest intersection-free step along Δx from continuous collision detection. |
| `descent_step_size` | float |  | Step accepted by the Armijo backtracking. |
| `final_step_size` | float |  | Step actually taken: x_{k+1} = x_k + final_step_size·Δx. |
| `min_distance` | float | length | Minimum distance over the contact pairs within dhat at x_k (log `Minimum distance during solve`, printed after the previous line search); empty if no pair is within dhat. The contact forces themselves are not logged. |
| `dhat` | float | length | Barrier activation distance of the scene (config `contact.dhat`). |
| `contact_active` | bool |  | min_distance < dhat, i.e. at least one contact pair contributes a barrier term to A (decision D5). |
| `barrier_stiffness` | float |  | Adaptive IPC barrier stiffness in force when the system was assembled (log `Setting adaptive barrier stiffness`). |
| `wall_iter_s` | float | s | Wall time between this Newton iteration's log line and the previous one (or the solve start): assembly + matrix dump I/O + in-simulation linear solve + line search. An upper bound on the in-simulation solve time. |
| `config_id` | str |  | `<run_id>/<nv>`; key into configs.csv. |
| `has_matrix` | bool |  | True if A and b of this iteration are in the dataset (about 3–5 % were kept at generation time). |

## solves.csv

One row per nonlinear solve (one AL subsolve or one reduced-space solve).

| Column | Type | Unit | Description |
|---|---|---|---|
| `solve_id` | str |  | `<scene>/<run_id>/<nv>/<step>/<solve_index_in_step>`; key into solves.csv. |
| `scene` | str |  | `golf_ball`, `mat_twist` or `ball_rollers`. |
| `run_id` | str |  | Generation run (`golf_v1`, `mat_v1`, `ball_v1_large`, `ball_v1_small`); see runs.csv. |
| `nv` | int |  | Vertex count of the deformable mesh (the leaf directory name). |
| `step` | int |  | Time step, 1-based; the step ends at time t0 + step·dt. |
| `solve_index_in_step` | int |  | 1-based position of the nonlinear solve within its time step. |
| `phase` | str |  | `AL`: augmented-Lagrangian subsolve in the full space (prescribed DOFs kept, enforced by a penalty), n = n_full. `reduced`: prescribed DOFs eliminated, n = n_reduced. |
| `al_weight` | float |  | Penalty weight of the AL subsolve (log `Solving AL Problem with weight W`); empty in the reduced phase. |
| `strategy` | str |  | Newton strategy that produced the system; `SparseProjectedNewton` (Hessian with per-element PSD projection) for every v1 system. |
| `config_id` | str |  | `<run_id>/<nv>`; key into configs.csv. |
| `line_search` | str |  | Line-search method (`RobustArmijo`). |
| `f0` | float | energy | Energy at the start of the solve (log `Starting … f₀=`). |
| `tol_iters` | int |  | Iteration limit of the solve. |
| `tol_delta_f` | float | energy | Stopping tolerance on delta_f (0 = disabled). |
| `tol_grad_norm` | float | solver units | Absolute stopping tolerance on grad_norm (rescaled by PolyFEM's characteristic length). |
| `tol_grad_norm_rel` | float |  | Relative stopping tolerance on grad_norm_rel. |
| `tol_dx_norm` | float | solver units | Stopping tolerance on dx_norm (0 = disabled). |
| `tol_dx_norm_rel` | float |  | Stopping tolerance on dx_norm_rel (0 = disabled). |
| `barrier_stiffness_start` | float |  | Barrier stiffness when the solve started. |
| `barrier_stiffness_max_start` | float |  | Upper bound of the adaptive barrier stiffness at the start. |
| `n_barrier_updates` | int |  | Barrier-stiffness updates logged during the solve. |
| `n_iterations` | int |  | Newton iterations (= dumped systems) of the solve. |
| `iter_first` | int |  | First `iter` of the solve within its step. |
| `iter_last` | int |  | Last `iter` of the solve within its step. |
| `finished` | bool |  | The solve printed `Finished`; False only for the solve a run was killed in. |
| `finish_reason` | str |  | Stopping reason as logged (e.g. `Gradient vector norm too small`, `Relative gradient vector too small`). |
| `iters_in_solve` | int |  | Number of Newton iterations of the nonlinear solve (log `Finished: … (iters=N)`); empty if the solve never finished. |
| `final_delta_f` | float | energy | delta_f at the final iterate. |
| `final_grad_norm` | float | solver units | grad_norm at the final iterate (no system is dumped there). |
| `final_grad_norm_rel` | float |  | grad_norm_rel at the final iterate. |
| `wall_s` | float | s | Wall time of the solve as logged (`took Ts`). |
| `t_f` | float | s | Time in energy evaluations. |
| `t_grad_f` | float | s | Time in gradient evaluations. |
| `t_update_direction` | float | s | Time computing Newton directions (assembly + matrix dump + linear solve). |
| `t_line_search` | float | s | Time in line search. |
| `t_constraint_set_update` | float | s | Time updating the contact constraint set. |
| `t_assembly` | float | s | Hessian assembly time (strategy timing line). |
| `t_linear_solve` | float | s | In-simulation linear solve time (strategy timing line). |
| `t_ls_constraint_set_update` | float | s | Line search: constraint-set updates. |
| `t_ls_checking_for_nan_inf` | float | s | Line search: NaN/Inf checks. |
| `t_ls_broad_phase_ccd` | float | s | Line search: broad-phase continuous collision detection. |
| `t_ls_narrow_phase_ccd` | float | s | Line search: narrow-phase continuous collision detection. |
| `t_ls_classical_line_search` | float | s | Line search: backtracking. |
| `al_error_after` | float |  | AL subsolves: constraint violation after the subsolve (log `Current error`). |
| `al_eta_after` | float |  | AL subsolves: the `eta` value logged after the subsolve (`Current eta`), as printed by polyfem's ALSolver. |
| `n_extra_mindist_lines` | int |  | QC counter: Newton iterations that logged more than one minimum-distance line (0 everywhere in v1). |

## steps.csv

One row per time step, up to TARGET_STEPS.

| Column | Type | Unit | Description |
|---|---|---|---|
| `scene` | str |  | `golf_ball`, `mat_twist` or `ball_rollers`. |
| `run_id` | str |  | Generation run (`golf_v1`, `mat_v1`, `ball_v1_large`, `ball_v1_small`); see runs.csv. |
| `nv` | int |  | Vertex count of the deformable mesh (the leaf directory name). |
| `step` | int |  | Time step, 1-based; the step ends at time t0 + step·dt. |
| `step_complete` | bool |  | True if the time step finished (log `<step>/<total>  t=…`); False only for the last step of a run that was stopped or killed. |
| `sim_time_t` | float | s (sim) | Simulated time at the end of the step, t0 + step·dt. |
| `lagging_converged` | bool |  | ball_rollers only: friction-lagging check at the end of the step passed (`Lagging converged`) or not (`Lagging failed to converge`). With friction_iterations = 1 a failed check is not re-solved; the step is accepted with a friction residual of lagging_grad_norm. Empty for golf/mat (no friction) and for incomplete steps. |
| `config_id` | str |  | `<run_id>/<nv>`; key into configs.csv. |
| `initial_error` | float |  | Violation of the prescribed boundary conditions at the start of the step, as logged (`Initial error`). Whether AL subsolves follow is recorded in n_al_solves (ball steps 1-8 have a non-zero error and no AL). |
| `n_solves` | int |  | Nonlinear solves in the step. |
| `n_al_solves` | int |  | AL subsolves in the step. |
| `n_iterations` | int |  | Newton iterations (dumped systems) in the step. |
| `iter_first` | int |  | First `iter` of the step (1). |
| `iter_last` | int |  | Last `iter` of the step. |
| `lagging_iterations` | int |  | Friction-lagging iterations performed (1 everywhere: friction_iterations = 1). |
| `lagging_grad_norm` | float |  | Euclidean gradient norm after re-evaluating friction at the step's solution (log `Lagging convergence grad_norm=`). |
| `lagging_tol` | float |  | Friction-lagging tolerance = friction_convergence_tol × characteristic length. |
| `lagging_dx_inf` | float | length | ‖Δx‖∞ between the step's start and end positions (log `||Δx||`). |
| `wall_s` | float | s | Wall time of the step. |

## configs.csv

One row per (run, mesh): the generation setup (block C). `cfg.*` columns are the explicit keys of the resolved config (config.json merged into common.json, the way polyfem applies `common`), flattened with dots; lists are JSON strings. Keys absent from the config took PolyFEM's spec defaults of the generator version and are not expanded here.

| Column | Type | Unit | Description |
|---|---|---|---|
| `config_id` | str |  | `<run_id>/<nv>`; key into configs.csv. |
| `scene` | str |  | `golf_ball`, `mat_twist` or `ball_rollers`. |
| `run_id` | str |  | Generation run (`golf_v1`, `mat_v1`, `ball_v1_large`, `ball_v1_small`); see runs.csv. |
| `nv` | int |  | Vertex count of the deformable mesh (the leaf directory name). |
| `config_resolved` | str |  | Path of the resolved config JSON in the leaf directory. |
| `common_source` | str |  | Where the common.json used for resolving came from (archived in the leaf, or the archived copy for ball_v1_large). |
| `mesh_file` | str |  | Deformable mesh file; see meshes.csv. |
| `n_full` | int |  | Full-space size = 3 × all nodes incl. fixed and obstacle nodes (√ of the log's `sparsity` denominator). The size of AL-phase systems. |
| `n_reduced` | int |  | Reduced-space size (prescribed DOFs eliminated). The size of reduced-phase systems. |
| `n_constrained_dofs` | int |  | n_full − n_reduced: golf 24 (fixed wall cube), ball 1836 (rollers and floor), mat 6 255 … 26 217 (clamped ends). |
| `in_sim_linear_solver` | str |  | Linear solver used during generation (AMGCL). |
| `t0` | float | s (sim) | Start time. |
| `dt` | float | s (sim) | Time-step size. |
| `tend` | float | s (sim) | Configured end time (runs were stopped at target_steps). |
| `step_total` | int |  | tend / dt: steps the configuration would run. |
| `target_steps` | int |  | Steps the generation was run for (TARGET_STEPS); later logged steps are cut. |
| `steps_complete` | int |  | Complete steps ≤ target_steps. |
| `material_model` | str |  | Constitutive model (NeoHookean). |
| `E` | float | Pa | Young's modulus (materials[0]). |
| `nu` | float |  | Poisson's ratio. |
| `rho` | float | kg/m³ | Density. |
| `hmin` | float | length | Minimum edge length (log). |
| `hmax` | float | length | Maximum edge length (log). |
| `havg` | float | length | Average edge length (log). |
| `average_mass` | float | kg | Average lumped nodal mass (log). |
| `n_bases_log` | int |  | Number of basis nodes reported in the log. |
| `obstacles` | str |  | JSON list of the other geometry files (obstacles / fixed bodies). |
| `nullspace_sidecars` | bool |  | The leaf has coords.bin and boundary_dofs.bin, from which polysolve_bench.nullspace builds the rigid-body modes (near-null space) of its systems. |
| `cfg.*` | mixed |  | Explicit keys of the resolved config, e.g. `cfg.contact.dhat`, `cfg.solver.nonlinear.rel_grad_norm_tol`, `cfg.materials`. |

## meshes.csv

One row per mesh file shipped in meshes/.

| Column | Type | Unit | Description |
|---|---|---|---|
| `file` | str |  | File name. |
| `release_path` | str |  | Path relative to the dataset root. |
| `role` | str |  | `deformable` (the simulated body), `obstacle` (prescribed-motion collision geometry) or `fixed` (Dirichlet-fixed body). |
| `nv` | int |  | Vertex count for deformable meshes. |
| `mesher` | str |  | fTetWild (sphere ladder) or gmsh HXT (mat plates). |
| `size_param` | str |  | Mesher size parameter from the file name (fTetWild `iel` ideal edge length, gmsh `h`). |
| `bytes` | int | B | File size. |
| `sha256` | str |  | SHA-256 of the file. |
| `used_by` | str |  | Scenes using the file. |

## runs.csv

One row per generation run: provenance.

| Column | Type | Unit | Description |
|---|---|---|---|
| `run_id` | str |  | Generation run (`golf_v1`, `mat_v1`, `ball_v1_large`, `ball_v1_small`); see runs.csv. |
| `scene` | str |  | `golf_ball`, `mat_twist` or `ball_rollers`. |
| `source` | str |  | Where the run's files were taken from. |
| `scripts` | str |  | Generation scripts (BenchPolyFEM). |
| `generator` | str |  | Generator code state as far as it is recoverable (the logs carry no version). |
| `in_sim_linear_solver` | str |  | Linear solver used during generation. |
| `target_steps` | int |  | TARGET_STEPS of the generation engine. |
| `per_iter_keep_pct` | int | % | Probability with which each dumped system was kept. |
| `retention` | str |  | Full retention policy. |
| `common_json` | str |  | Provenance of common.json. |
| `n_meshes` | int |  | Meshes in the run. |
| `n_systems` | int |  | Systems in the dataset. |
| `generated_from` | str |  | First log timestamp. |
| `generated_to` | str |  | Last log timestamp. |
| `caveats` | str |  | Known peculiarities. |

## excluded.csv

Files present at the source but not shipped, with the reason.

| Column | Type | Unit | Description |
|---|---|---|---|
| `scene` | str |  | `golf_ball`, `mat_twist` or `ball_rollers`. |
| `run_id` | str |  | Generation run (`golf_v1`, `mat_v1`, `ball_v1_large`, `ball_v1_small`); see runs.csv. |
| `nv` | int |  | Vertex count of the deformable mesh (the leaf directory name). |
| `file` | str |  | File name, or a glob for a counted group. |
| `count` | int |  | Number of files. |
| `reason` | str |  | Why it is not shipped. |
