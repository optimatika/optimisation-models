# qpbenchmark MPC Collection

The model predictive control test set of [qpbenchmark](https://github.com/qpsolvers/qpbenchmark), from [mpc_qpbenchmark](https://github.com/qpsolvers/mpc_qpbenchmark) – all 64 problems, unchanged. They are convex QPs from robotics, under the Apache License 2.0, see [LICENSE](LICENSE) and [NOTICE](NOTICE).

[QPBENCHMARK-MPC.dat](QPBENCHMARK-MPC.dat) lists the models.

## Format

Each file is a NumPy `.npz` archive, as saved by [qpsolvers](https://github.com/qpsolvers/qpsolvers), with the problem

    minimise    ½ xᵀ P x + qᵀ x
    subject to  G x ≤ h
                A x = b
                lb ≤ x ≤ ub

The entries are `P`, `q`, `G`, `h`, `A`, `b`, `lb` and `ub`, dense 64-bit floats in C order. An absent one – no equality constraints, say – is saved as Python's `None`. ojAlgo reads them with `org.ojalgo.netio.NumPy`.

## Problems

| Problems | Count | Variables | Constraints | Source |
|:---------|------:|----------:|:------------|:-------|
| LIPMWALK0–29 | 30 | 16 | 32 inequalities | Humanoid walking pattern generation, linear inverted pendulum model – S. Caron, [paper](https://hal.archives-ouvertes.fr/hal-01875387/document) |
| WHLIPBAL0–29 | 30 | 50 | 100 inequalities | Wheeled biped balance control – S. Caron, [paper](https://inria.hal.science/hal-04198663/) |
| QUADCMPC3, QUADCMPC4 | 2 | 384 | 256 inequalities, 192 equalities, bounds | Quadruped MPC – P.-A. Léziart, [thesis](https://laas.hal.science/tel-03936109/document) |
| QUADCMPC2 | 1 | 576 | 384 inequalities, 288 equalities, bounds | as above |
| QUADCMPC1 | 1 | 768 | 512 inequalities, 384 equalities, bounds | as above |

qpbenchmark's dense subset is LIPMWALK and WHLIPBAL (60 problems), its sparse subset QUADCMPC (4 problems). The matrices are stored dense either way.

There are no reference objective values in the source – qpbenchmark scores solvers on residuals and duality gap. [QPBENCHMARK-MPC.solu](QPBENCHMARK-MPC.solu) has the optimal values, computed with CPLEX and checked against the other solvers – see its header.
