## remove property time samples
```python
from pxr import Usd, Sdf

stage = hou.pwd().editableStage()
prim = stage.GetPrimAtPath('/path/to/primitive')
attr = prim.GetAttribute('property_name')

# Get current value at current frame
val = attr.Get(hou.frame()) # can be a static frame.

# Clear existing samples and set as default
attr.Clear()
attr.Set(val, Usd.TimeCode.Default())
```