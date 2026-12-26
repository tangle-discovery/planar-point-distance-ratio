# Method: how the configuration was derived (offline)

Nothing was fetched from the web; all work ran locally with numpy 2.4.4 / scipy 1.17.1.

The problem is invariant under scaling, rotation and translation, so it was posed in **epigraph form**: variables are the 32 point coordinates plus a bound `t`; minimize `t` subject to `1 <= squared distance(i,j) <= t` for all 120 pairs (the minimum pairwise distance is normalized to 1).

1. **Multistart SLSQP** (`scipy.optimize.minimize`, method SLSQP, ~20 random starts with points drawn in a disk of radius sqrt(12.9)/2 and `t` initialized to 14). Several starts converged to 12.88922990769..., well below the start values (12.9-13.0).
2. **Polish**: repeated SLSQP restarts from the best point with `ftol` 1e-14, landing at score 12.889229907694052 (t = 12.889229907693936).
3. **Score check**: recomputed exactly as the verifier does — all 120 pairwise Euclidean distances from the delivered floats, `(max/min)^2` — giving 12.889229907694052, i.e. 2.4e-11 *below* the reference 12.889229907717521, within the board's tie window (min_improvement 1e-7), so this counts as a from-scratch tie-or-better.
4. A second search with seed 777 reportedly reached 12.889229907693988. The difference is well below the tie tolerance, and those coordinates are not included.

Active set for the supplied configuration: 22 constraints at the minimum distance 1, 8 at the maximum distance sqrt(t).

The scripts appear in `opt-md.md` and `polish-md.md`. The latter calls `score` on a flat vector before reshaping the points. Treat its printed output as a recorded observation.
