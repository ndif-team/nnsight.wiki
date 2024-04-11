# Getting Started

## File Structure

NNsight employs Sphinx, a documentation generator, to create static documentation from .rst (reStructuredText) files. 

The source documentation is stored within the [nnsight/docs](https://github.com/ndif-team/nnsight/tree/main/docs) directory of the project. Within this directory, you'll find:
```
src/
_static/
├─ css/
├─ js/
├─ images/
documentation/
├─ features/
├─ tutorials/
notebooks/
conf.py
index.rst
...
```


Once generated, the HTML files are made available through the `ndif-team/nnsight-website` repository.

## Installing Documentation Requirements

Run `pip install -r requirements.txt` from the `nnsight/docs` directory. You can see a list of requirements [here](https://github.com/ndif-team/nnsight/blob/docs/docs/requirements.txt).


