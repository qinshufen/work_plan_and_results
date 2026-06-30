eval "$(micromamba shell hook -s bash)"
conda create -n omicverse_env python=3.10 -y
conda activate omicverse_env
pip install ipykernel omicverse
python -m ipykernel install --user --name omicverse_env --display-name "Python (omicverse_env)"