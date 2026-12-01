# Set up of lab machines @ unibo

Edit your `.bashrc` file to enable OpenFOAM (e.g., using `kate`)
```bash
kate $HOME/.bashrc &
```

File content
```bash
# $HOME/.bashrc
source /opt/openfoam-13/etc/bashrc
```

Clone this repository to access the OpenFOAM templates (only once!)
```bash
cd large  # the home directory has a very small quota!
git clone https://github.com/capitalaslash/turbulence_modeling
cd ofcases/...
```

Install `pyvista` locally
```bash
python -m pip install pyvista --target $HOME/large/python_packages
```

Then add this line to `.bashrc`
```bash
# $HOME/.bashrc
export PYTHONPATH=$HOME/large/python_packages:$PYTHONPATH
```