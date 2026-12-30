# Instance-Based Learning

An exploratory Python exercise on classifying handwritten digits with instance-based learning. [mineriaP2.py](mineriaP2.py) loads scikit-learn's built-in digits dataset, prepares features, compares dimensionality-reduction techniques, and uses cross-validation to explore k-nearest neighbours.

## Run locally

Use an isolated Python environment and install NumPy, SciPy, scikit-learn, and Matplotlib.

```sh
python3 -m venv .venv
. .venv/bin/activate
python -m pip install numpy scipy scikit-learn matplotlib
python mineriaP2.py
```

The project predates pinned dependency versions, so compatibility with recent releases has not been verified. See the [experiment report](IBL.pdf) for methodology and results. The PDF was machine-translated from Catalan.
