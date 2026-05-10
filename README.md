# meta-t_flow

A laboratory adaptation of Meta-T (Lindstedt & Gray, 2015) for cognitive neuroscience research.

## Requirements

Python 3.8. Install dependencies with:

```
pip install -r Meta-T-main/requirements.txt
```

## Usage

```
cd Meta-T-main
python meta-t.py -c <config_name>
```

Config files are in `Meta-T-main/configs/`. The `flow` configurations are used for EEG study conditions. See `Meta-T-main/_README/README_configs.rst` for a full parameter reference.

## References

Lindstedt, J. K., & Gray, W. D. (2015). Meta-T: Tetris as an experimental paradigm for cognitive skills research. *Behavior Research Methods*, 47(4), 945--965. https://doi.org/10.3758/s13428-014-0547-y

Vardal, O., Karapanagiotidis, T., Stafford, T., Drachen, A., & Wade, A. (2025). Unsupervised identification of internal perceptual states influencing psychomotor performance. *NeuroImage*, 310, 121134. https://doi.org/10.1016/j.neuroimage.2025.121134
