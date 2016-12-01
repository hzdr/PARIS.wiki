The detector geometry is the foundation of all algorithms inside ddafa. The file has to be provided at program startup using the ``--geometry`` parameter (see [Usage](https://github.com/HZDR-FWDF/ddafa/wiki/Usage) for further instructions).

The file has the following basic layout:

```
var1=value1
var2=value2
[etc.]
```

It needs to contain all of the following variables:

* ``n_row``. Type: ``uint32_t``. Unit: ``px``. Represents the number of pixels per row, i.e. the horizontal dimension of the detector.
* ``n_col``. Type: ``uint32_t``. Unit: ``px``. Represents the number of pixels per column, i.e. the vertical dimension of the detector. Unit: px
* ``l_px_row``. Type: ``float``. Unit: ``mm``. Represents the physical width of a detector pixel.
* ``l_px_col``. Type: ``float``. Unit: ``mm``. Represents the physical height of a detector pixel.
* ``delta_s``. Type: ``float``. Unit: **px**. Represents the horizontal detector offset.
* ``delta_t``. Type: ``float``. Unit: **px**. Represents the vertical detector offset.
* ``d_so``. Type: ``float``. Unit: ``mm``. Represents the distance between the source and the center of rotation.
* ``d_od``. Type: ``float``. Unit: ``mm``. Represents the distance between the center of rotation and the detector.
* ``delta_phi``. Type: ``float``. Unit: ``degree``. Represents the angular distance between two successive projections. This value is ignored if there the user supplies an angle file using the ``--angles`` switch (see [Usage](https://github.com/HZDR-FWDF/ddafa/wiki/Usage)).