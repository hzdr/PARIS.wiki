# Modes

ddafa supports two operation modes:

* The geometry mode simply calculates and prints the target volume dimensions based on the input geometry. This allows the user to specify a region of interest later.
* The reconstruction mode performs an actual backprojection based on input parameters and projections.

## Geometry mode

The geometry mode is invoked by passing only the geometry file:

```
./ddafa --geometry foo.geo
```

## Reconstruction mode

The reconstruction mode needs at least a geometry file, a readable directory containing the projections and a writeable output path:

```
# writes volume to /output/path/vol.ddbvf
./ddafa --geometry foo.geo --input /path/to/projections --output /output/path
```

If a custom name for the output file is needed (the default one is "vol") this can be specified with the ``--name`` parameter:

```
# writes volume to /output/path/bar.ddbvf
./ddafa --geometry foo.geo --input /path/to/projections --output /output/path --name bar
```

In some cases it is not desirable or necessary to reconstruct the whole volume. The user can easily pass a region of interest to ddafa by enabling the ``--roi`` switch:

```
./ddafa --geometry foo.geo --input /path/to/projections --output /output/path --roi [...] # set coordinates here
```