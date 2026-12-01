# NumPy Array Computing Exercises

A 2022 notebook of numerical computing exercises in Python. The examples use small in-memory arrays to show how shapes, data types, and indexing affect the result of a vectorized operation.

| Exercise area | Examples |
| --- | --- |
| Array fundamentals | Array construction, memory size, indexing, reshaping, and broadcasting |
| Numerical operations | Dot products, matrix rank, bin counts, reductions across axes, and distance calculations |
| Windows and structured data | Rolling windows, structured arrays, and image arrays |
| Simulation and resampling | Random samples, bootstrapped confidence intervals, and a Game of Life exercise |

The exercises calculate array memory footprint, vector distances, group means, counts, ranks, and a bootstrap 95% confidence interval for the mean from the 2.5th and 97.5th percentiles. These are numerical outputs from the exercise inputs.

## Run the notebook

```bash
python -m pip install jupyter numpy pandas
python -m jupyter notebook
```

Open the [NumPy notebook](Numpy_tasks-Basanth-PR.ipynb) and run the setup cell and the exercises you want to inspect. One example uses pandas to cross-check a grouped array calculation. The notebook constructs its arrays in memory. Some random examples have no fixed seed, so values can differ across runs.

Several exercises use low-level stride views to illustrate how arrays share memory. Treat them as small demonstrations and check shape, axis order, and expected output before reusing a transformation on larger inputs.
