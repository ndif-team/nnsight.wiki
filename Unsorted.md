# Some tips and tricks for working with NNsight

```python
with model.trace('...'):

    shape = model.module.output.shape

# Then do other stuff with shape here
```