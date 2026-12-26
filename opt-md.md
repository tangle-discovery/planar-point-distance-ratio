# opt.py — multistart SLSQP on the epigraph form

```python
import numpy as np
from scipy.optimize import minimize
import sys

rng = np.random.default_rng(12345)
n = 16
pairs = [(i, j) for i in range(n) for j in range(i + 1, n)]

def d2(x, i, j):
    dx = x[2 * i] - x[2 * j]
    dy = x[2 * i + 1] - x[2 * j + 1]
    return dx * dx + dy * dy

cons = []
for (i, j) in pairs:
    cons.append({'type': 'ineq', 'fun': lambda x, i=i, j=j: d2(x, i, j) - 1.0})
    cons.append({'type': 'ineq', 'fun': lambda x, i=i, j=j: x[-1] - d2(x, i, j)})

best, bestv = None, np.inf
nstart = int(sys.argv[1]) if len(sys.argv) > 1 else 200
for s in range(nstart):
    r = np.sqrt(rng.uniform(0, 12.9, n)) * 0.5
    th = rng.uniform(0, 2 * np.pi, n)
    pts = np.stack([r * np.cos(th), r * np.sin(th)], axis=1).ravel()
    x0 = np.concatenate([pts, [14.0]])
    res = minimize(lambda x: x[-1], x0, jac=lambda x: np.eye(len(x))[-1],
                   constraints=cons, method='SLSQP',
                   options={'maxiter': 400, 'ftol': 1e-12})
    v = res.x[-1]
    d2s = np.array([d2(res.x, i, j) for (i, j) in pairs])
    if d2s.min() > 1 - 1e-7 and d2s.max() < v + 1e-7 and v < bestv:
        bestv, best = v, res.x.copy()
        print(s, v, flush=True)

np.save('best.npy', best)
print('BEST', bestv)
```

With 20 starts this printed 12.999999999999988, 12.942483679228175, 12.900008037046357, 12.889229907693991 — the last start reached a similar reported objective.
