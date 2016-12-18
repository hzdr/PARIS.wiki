If there is no need to reconstruct the whole volume the user may specify a region of interest.

Enabling region of interest support is done by passing the ``--roi`` switch to the program:

```
./paris [args] --roi
```

Following the switch the user needs to specify the ROI dimensions as follows:

```
    --roi-x1 [x1] --roi-x2 [x2]
    --roi-y1 [y1] --roi-y2 [y2]
    --roi-z1 [z1] --roi-z2 [z2]
```

The meaning of these coordinates correspond to the images below:

![](https://github.com/HZDR-FWDF/PARIS/blob/gh-15/openmp/doc/roi_0.png)
![](https://github.com/HZDR-FWDF/PARIS/blob/gh-15/openmp/doc/roi_90.png)
![](https://github.com/HZDR-FWDF/PARIS/blob/gh-15/openmp/doc/roi_td.png)