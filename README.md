# Neural Nets From Scratch

Neural networks built from nothing but NumPy, one small piece at a time: a single neuron, then
gradients, then whole networks, training tricks, image layers, and finally attention and a tiny
transformer.

## Why

Libraries like PyTorch do the hard parts for you, which makes it easy to use a model without knowing
what happens inside. Here every forward and backward pass is written out by hand, every gradient is
checked against a slow numerical version, and every training trick gets tested on real data to see
whether it actually helps. The write-up below keeps the results that didn't work too.

## How to run this yourself

```bash
pip3 install -r requirements.txt
```

The packages in `requirements.txt` are pinned to the exact versions I ran this with, on Python
3.14.7, so installing from it gets the same ones.

## Testing and git

Tests go in `tests/` and run with `python3 -m pytest tests/`. Most of them compare a hand-written
gradient with a numerical one.

The tests also run on GitHub on every push (`.github/workflows/tests.yml`), on Ubuntu with Python
3.14 and the pinned versions from `requirements.txt`.

## Tools used

Python and NumPy for everything, scikit-learn only for the digits dataset and one comparison model.
