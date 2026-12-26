# polish.py — polish and verifier-style scoring

```python
import numpy as np, json
from scipy.optimize import minimize

x = np.load('best.npy')
n = 16
pairs = [(i, j) for i in range(n) for j in range(i + 1, n)]

def d2(x, i, j):
    dx = x[2 * i] - x[2 * j]; dy = x[2 * i + 1] - x[2 * j + 1]
    return dx * dx + dy * dy

def score(P):
    D = np.linalg.norm(P[:, None, :] - P[None, :, :], axis=2)
    d = D[np.triu_indices(n, 1)]
    return (d.max() / d.min()) ** 2

cons = []
for (i, j) in pairs:
    cons.append({'type': 'ineq', 'fun': lambda x, i=i, j=j: d2(x, i, j) - 1.0})
    cons.append({'type': 'ineq', 'fun': lambda x, i=i, j=j: x[-1] - d2(x, i, j)})

xx = x.copy()
for it in range(3):
    res = minimize(lambda x: x[-1], xx, jac=lambda x: np.eye(len(x))[-1],
                   constraints=cons, method='SLSQP',
                   options={'maxiter': 300, 'ftol': 1e-14})
    xx = res.x
    print('iter', it, repr(score(xx[:-1])), flush=True)

d2s = np.array([d2(xx, i, j) for (i, j) in pairs])
print('active min', sum(v < 1 + 1e-6 for v in d2s),
      'active max', sum(v > xx[-1] - 1e-6 for v in d2s))
P = xx[:-1].reshape(n, 2)
D = np.linalg.norm(P[:, None, :] - P[None, :, :], axis=2)
d = D[np.triu_indices(n, 1)]
print('score', repr(float((d.max() / d.min()) ** 2)))
assert d.min() > 1e-12
json.dump({'vectors': [[float(a), float(b)] for a, b in P]},
          open('construction.json', 'w'), indent=1)
```

Output: score 12.889229907694052, minimum distance 0.9999999999999958, maximum distance 3.590157365310599, 22 active minimum and 8 active maximum constraints.
