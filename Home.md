Welcome to the JupyterLab Notebook Provenance wiki!

## Development environment on Windows

### Installation

1. Create workspace directory
    ```powershell
    cd jupyterlab
    ```
2. Create virtual Python environment and install JupyterLab
    ```powershell
    pip install virtualenv
    python -m venv venv
    .\venv\Scripts\activate.ps1
    pip install jupyterlab==0.34.12
    ```
3. Clone extension and build
    ```powershell
    git clone https://github.com/Caleydo/jupyterlab_nbprovenance.git
    cd jupyterlab_nbprovenance
    yarn install --frozen-lockfile
    yarn build
    ```
4. Link extension into JupyterLab
    ```powershell
    jupyter labextension link
    ```

### Run

* First PowerShell
    ```powershell
    cd jupyterlab
    .\venv\Scripts\activate.ps1
    jupyter lab --port=8889 --watch --ip='*' --no-browser --allow-root --NotebookApp.token='' --NotebookApp.password=''
    ```
* Second PowerShell:
    ```powershell
    cd jupyterlab/jupyterlab_nbprovenance
    yarn watch
    ```

The browser should open with http://localhost:8889/lab


