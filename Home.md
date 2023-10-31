Welcome to the OMAACS_NUM wiki!

# Numerics

## ode reprensetation

ordenary differential equations are represented by providing a state, a left-hand-site and a propagator.

general we assume the structure 

$$ \dot x = f(x, t) $$

where f is the left hand site of the ode.

The propagator is defines

$$ x_1 + x_2 * dt = propagator(x_1, x_2, dt) $$

```cpp
typedef struct ode{
  void* state;
  left_hand_side* lhs_pointer;
  propagator* propagator;
  unsigned int state_size;
} ode;
```

where propagator and left_hand_side are

``` cpp
typedef void(left_hand_side)(void* result, void* state, double t);

typedef void(propagator)(void* result, void* state, void* dx, double dt);

```
