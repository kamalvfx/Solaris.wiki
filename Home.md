''' python
from pxr import Usd, Sdf

stage = hou.pwd().editableStage()
prim = stage.GetPrimAtPath('/tst_crowda/body/skin/GEO/body_c_geo')
attr = prim.GetAttribute('points')

# Get current value at current frame
val = attr.Get(hou.frame()) # can be a static frame.

# Clear existing samples and set as default
attr.Clear()
attr.Set(val, Usd.TimeCode.Default())
'''