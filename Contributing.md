# Getting Started

## File Structure

NNsight uses [Sphinx](https://www.sphinx-doc.org/en/master/faq.html) to create static documentation from .rst (reStructuredText) files. 

The source documentation is stored within the [nnsight/docs](https://github.com/ndif-team/nnsight/tree/main/docs) directory of the project. Within this directory, you'll find the following.


`_static` 
- Contains static assets including `/css` stylesheets, `/js` for animations and custom components, and various images.

`_templates`
- `.html` patterns which extend the base documentation.
    - `layout.html` extends the bese `<head>` with links to the site's `.css` files. When the documentation is generated, these links include a version reference so user's browser renders the new `.css`.
    - `ndif_status.html` is a script which changes the color/icon of the status icon.

`documentation`
- We use the [autodoc](https://www.sphinx-doc.org/en/master/usage/extensions/autodoc.html) extension to generate documentation from docstrings in the source code. On each page, you'll find automodule "directives" with references to NNsight source files.

`notebooks`
- `features` contains notebook tutorials for core NNsight features.
- `tutorials` contains notebooks for the tutorials section.

`conf.py`
- The [build configuration file](https://www.sphinx-doc.org/en/master/usage/configuration.html) contains configs for customizing Sphinx input and output behavior. There's a lot happening here, so see the section **Documentation Configs** for more.

`index.rst`
- Like `index.html`, this is the default page for the website. We use the `raw` directive to use `.html` directly within `.rst` files.

`...`
- Then, all the other `.rst` files for documentation pages.

## Installing and Building Documentation

### Installing Requirements
Run `pip install -r requirements.txt` from the `nnsight/docs` directory. This installs the list of requirements from [here](https://github.com/ndif-team/nnsight/blob/docs/docs/requirements.txt).

### Generating Documentation
To build the documentation, run `make dirhtml` from the `docs/source` directory. This will create a `docs/build/dirhtml` directory containing the generated html. 

### Viewing Edits
To see your changes live, start a python server `python3 -m http.server` from the `build/dirhtml` directory.

### Pushing to nnsight.net
If you would like changes to be reflected on the actual website, clone the [ndif-website](https://github.com/ndif-team/nnsight-website) repository. Then, copy the files from `docs/build/dirhtml` into the `public` folder inside `ndif-website`.

# Documentation Configs

`conf.py` is a configuration file for the Sphinx documentation builder. 

`extensions` is a list of extensions which enable special features in our documentation. Two notable extensions are: 
- `sphinx.ext.napoleon` for automatically generating documentation from NumPy and Google style docstrings. 
- `nbsphinx` for automaticaly rendering `.ipynb` (Jupyter notebooks) as html output. 

`html_context` adds variables that are accessible across all html templates.

Our documentation uses the PyData Theme. Theme specific settings are under `html_theme_options`. You can read more in the [PyData User Guide](https://pydata-sphinx-theme.readthedocs.io/en/stable/user_guide/index.html).