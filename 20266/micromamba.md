eval "$(micromamba shell hook -s bash)"
conda create -n omicverse_env python=3.10 -y
micromamba activate omicverse
micromamba install ipykernel omicverse -y
python -m ipykernel install --user --name omicverse --display-name "Python (omicverse)"
micromamba install mofax -y
micromamba install -c conda-forge "decoupler-py=2.0.4" -y
micromamba install -c conda-forge mofax "decoupler-py=2.0.4" ipykernel omicverse -y
