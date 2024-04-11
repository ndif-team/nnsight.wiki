# Getting Started

## File Structure

NNsight uses [Sphinx](https://www.sphinx-doc.org/en/master/faq.html) to create static documentation from .rst (reStructuredText) files. 

The source documentation is stored within the [nnsight/docs](https://github.com/ndif-team/nnsight/tree/main/docs) directory of the project. Within this directory, you'll find the following.


`_static` 
Contains static assets including `/css` stylesheets, `/js` for animations and custom components, and various images.
<br/>

`_templates`
`.html` patterns which extend the base documentation.
- `layout.html` extends the bese `<head>` with links to the site's `.css` files. When the documentation is generated, these links include a version reference so user's browser renders the new `.css`.
- `ndif_status.html` is a script which changes the color/icon of the status icon.
<br/>

`documentation`
We use the [autodoc](https://www.sphinx-doc.org/en/master/usage/extensions/autodoc.html) extension to generate documentation from docstrings in the source code. On each page, you'll find automodule "directives" with references to NNsight source files.
<br/>

`notebooks`
- `features` contains notebook tutorials for core NNsight features.
- `tutorials` contains notebooks for the tutorials section.
<br/>

`conf.py`
The [build configuration file](https://www.sphinx-doc.org/en/master/usage/configuration.html) contains configs for customizing Sphinx input and output behavior. There's a lot happening here, so see the section **Documentation Configs** for more.
<br/>

`index.rst`
Like `index.html`, this is the default page for the website. We use the `raw` directive to use `.html` directly within `.rst` files.
<br/>

`...`
Then, all the other `.rst` files for documentation pages.

## Installing Documentation Requirements

Run `pip install -r requirements.txt` from the `nnsight/docs` directory. You can see a list of requirements [here](https://github.com/ndif-team/nnsight/blob/docs/docs/requirements.txt).


