
The recommended way to run BUVIC is to use docker but it is also possible to run BUVIC directly as a python app. Note that you will probably need docker anyway to execute LibRadtran.

## Requirements

BUVIC requires python >= 3.7 and the libraries listed in [requirements.txt](requirements.txt).
These libraries can be installed with the pip command:
```
pip install -r requirements.txt
```

In addition, you will need docker to execute LibRadtran. It might be possible to edit the file [`libradtran_command.py`](https://github.com/pec0ra/buvic/blob/master/buvic/libradtran_command.py) to use a direct installation of LibRadtran but this has not been tested.

### Directory structure

The directory structure required is the same as for docker.
By default, the `instr` and `uvdata` folders are in [`data`](https://github.com/pec0ra/buvic/tree/master/data) and the `output_dir` folder is at `out`.
