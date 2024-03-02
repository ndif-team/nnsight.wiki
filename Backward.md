# General Notes

- Trace will collect gradients by default. You can use `torch.no_grad()` to speed things up if you're not working with gradients.

# Multiple Backward Passes

Calling `.backward()` on any tensor in the tracing context informs nnsight that future calls to `.grad` should use refer to the gradients of the next backward pass.

```python
with model.trace('test'):
    x = model.gpt_neox.layers[0].mlp.output
    w = model.gpt_neox.layers[3].mlp.output

    g1 = x.grad.save()
    w.value[...,0].backward(retain_graph=True)
    g2 = x.grad.save()
    w.value[...,1].backward()
```



