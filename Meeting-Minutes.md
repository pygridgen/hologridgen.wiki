# 2020-08-24 Project kickoff

Attendees: Rich Signell, Rob Hetland, Zafer Defne, Jim Bednar, Philipp Rudiger, Jean-Luc Stevens

Rich showed a video made by Zafer of using the older https://github.com/sea-mat/seagrid (Fortran+Matlab GUI) code to generate a (locally) orthogonal, logically rectangular quadmesh grid:
- Starting with coastline and bathymetry for context
- User picks four control points in a UI (starting in top left, going counterclockwise)
- User adjusts curvature of edges as splines
- User adjusts spacing along two axes (how?), with densest regions maybe 5X smaller than the largest grid cells
- Zafer has most of this old seagrid code still working on an old Matlab version.

Rob showed a more complex example of masking a coastline, using pygridgen:
- pygridgen is a shallow Python wrapper around the C gridgen tool
- Start in upper-left corner (denoted with a blue-outlined square)
- Green circle represents a right-hand turn (positive), Red represents left-hand turn (negative)
- User indicates that, right now, though it could be guessed based on the angles in most cases
- Sum of all turns adds up to 4 turns to form an underlying rectangular grid
- Straight lines connect grid points along edges (rendered by the underlying grid generator)
- To control the spacing, they need a 0 to 1 mapping in "x and y", telling where to focus, currently specified as a 1D Gaussian shape (focus point and spread)
- Rich suggests putting up a separate rectangle to work on the grid spacing, independently controlling spacing along x and y
- Some of these tools can deal with non-separable coordinates too, needing a 2D coordinate grid, but Rob suggests sticking with separable axes for now.
- See https://github.com/hetland/pygridgen/blob/master/pygridgen/grid.py#L914, with `shape` a tuple, and focus a 2D array matching the shape
   - Rob to send an example of specifying a grid
   - Other properties like newton, thin, etc. can be buried in a pop-up parameters page, not normally something users would mess with

Proposed Panel-based app
- Interface
    * GUI with control points plotted in the context of coastlines, bathymetry
- Persistence
    * The final output that goes to the simulation is just the actual grid
    * Also want to persist the various control points and matrices that the user manipulates so that a user can re-generate grids later with some modifications
- Focusing
    * Probably will need an extensible class hierarchy with some focus spacing functions, each with their own parameterization
    * See the Focus class https://github.com/hetland/pygridgen/blob/master/pygridgen/grid.py#L512, which is a callable that can be configured to add local Gaussian distortions
- Coastlines
    * Need to display coastlines, which aren't necessarily just Cartopy's coastline files; often it will be a high-res local creekbed shapefile.
    * UI should allow user to input their own coastline shapefile
- Projections
    * Points will need to be projected for display.
    * The projection needs to preserve orthogonality, so actual grid generation needs to use a conformal projection like Mercator or Lambert Conformal
    * Display will thus ideally will also use a conformal projection, but maybe it's not that important
    * Q: Is Web Mercator conformal? A: [No, but almost; maybe ok?](https://en.wikipedia.org/wiki/Web_Mercator_projection#:~:text=Unlike%20the%20ellipsoidal%20Mercator%2C%20however,to%20be%20noticeable%20by%20eye.)
- Nested grids:
    * Needed eventually, but not urgent
    * Should work fine to postpone worrying about that until near the end or after this project completes, as it should slot in to whatever we do.


ACTIONS:

- Jean-Luc: Start github repo
- Rob: Send runnable examples for specifying grids.
    * Two would be great: one very simple, one more ambitious that covers the space of features needed eventually.
    * The simplest one is the most important to have be runnable, but having both runnable would be a bonus.

QUESTIONS:

- Question for Rich/Rob: What's a good name for this tool as a Python library? "gridspec" is already a term in Panel and in Matplotlib, but if you don't mind that, it can continue being called "gridspec"...
- Question for Rich/Rob: Which tools are we going to use for generating the actual grid? seagrid, gridgen, or both?
- Question for Rob: Is https://github.com/pygridgen/pygridgen (with docs at https://pygridgen.readthedocs.io) the most authoritative pygridgen repository for this project's purposes? Or should we focus on https://github.com/hetland/pygridgen (or some other fork)?
- Question for Rob: Is there a "first step" in the pygridgen workflow that's like the "seagrid" workflow above, i.e. explicitly picking the four corners of the rectangular grid? Or does pygridgen figure out those corners from the designated pos/neg control points? It's not obvious how those points are being specified if they are, but also not obvious how they are being computed otherwise. Seeing plots of the _unmasked_ grids for complex examples would help here, e.g. with the masked grid cells shown in some other color, so that we can see the full shape of the quadmesh. But if we have the full grid data for an example, we could plot that.


