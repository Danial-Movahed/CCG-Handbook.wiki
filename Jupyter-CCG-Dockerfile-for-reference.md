```dockerfile
# Start from the minimal Jupyter notebook image
FROM quay.io/jupyter/minimal-notebook:latest

# Switch to root to install system packages
USER root

# Install basic dependencies
RUN apt-get update && \
    apt-get install -y \
    git git-lfs pre-commit \
    tmux nano wget curl htop \
    gfortran \
    texlive texlive-latex-extra \
    ncdu rsync \
    build-essential \
    make cmake clang \
    bzip2 \
    podman distrobox \
    openmpi-bin openmpi-common \
    ca-certificates \
    && rm -rf /var/lib/apt/lists/*

# Switch back to jovyan user
USER ${NB_UID}

RUN conda install -y camb pandas numpy astropy h5py scikit-learn networkx sympy emcee corner seaborn getdist joblib opencv pymc tqdm py-xgboost plotly pillow tensorflow scikit-image pytorch mpi4py dask-gateway=2025.4.0 dask=2025.4.0 dask-gateway-server=2025.4.0 distributed=2025.4.0&& conda clean -afy

RUN pip install --no-cache-dir cobaya

RUN git clone https://github.com/changhoonhahn/molino.git && \
    cd molino && \
    pip install --no-cache-dir -e .

COPY --chmod=777 sbulogin /usr/bin

COPY --chmod=777 sbulogout /usr/bin



# Note: We don't specify CMD, so it inherits from jupyter/minimal-notebook

```