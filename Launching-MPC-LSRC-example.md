
Given a system

```
y_{t+1} + a_1 * y_t + a_2 * y_{t−1} = b_1 * u_t + b_2 * u_{t−1} + w_t,
```

where `a_1 = 1.4`, `b_1 = 0.6` are unknown parameters and `w_t` is noise, we want to construct a robust control.
Parameters `a_2 = 1` and `b_2 = 1.6` are known.

The result is presented below:

![](https://image.ibb.co/nMVEAH/matlab10.png)

The yellow set on Figure 5 present a result of system identification. Initially, the set of possible values for unknown parameters `a_1`, `b_1` was the whole blue rectangle, but the algorithm shrunk it to the yellow one. One can check that true values `a_1 = 1.4`, `b_1 = 0.6` belong to the yellow set.

Control built by MPC presented on Figure 2. Also, actual states `y_t` are presented here too.