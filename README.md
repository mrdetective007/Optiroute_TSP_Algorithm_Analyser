# TSP solver launcher and benchmark

A Tkinter launcher, plots and benchmark results on top of the travelling salesman solvers from [rameziophobia/Travelling_Salesman_Optimization](https://github.com/rameziophobia/Travelling_Salesman_Optimization).

- **Theirs (MIT licence):** the solvers in `algorithm/` with small edits, most of `test_data/` and the images in `doc/`.
- **Mine:** `gui.py`, `pvis_algos_vs_cost.py`, `pyvis_points_vs_time.py` and `results/`.

## Result at 512 cities

| Solver | Tour cost | Time (s) |
|---|---|---|
| Simulated annealing | 20,468 | 1.8 |
| Genetic algorithm | 20,999 | 136.0 |
| Particle swarm | 21,048 | 119.8 |
| Greedy | 21,065 | 42.0 |
| Divide and conquer | 22,769 | 37.1 |

One run per solver and size, 8 to 512 cities, so small differences in cost may be noise. Dynamic programming was run only up to 16 cities. Brute force was not benchmarked.

## Run

```bash
pip install numpy pandas matplotlib
python gui.py
```
