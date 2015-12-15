What is the difference between a cell and a node?
-----------------------------------------------------

A cell is a polygon surrounding a node. Nodes on the grid perimeter do not have cells. Cells have area, nodes have coordinates.

Why is my node data a 1d array? I'm using a raster...
-----------------------------------------------------

All Landlab data structures have to be compatible with both regular and irregular grids. A 2d structure for node data might make sense for a raster, but it wouldn't work for an irregular grid - and moreover, there is also no sensible way to represent link data as a 2d raster either, even for a raster. Thus, instead, Landlab stores all data in an order set by *node ID number*. For a raster, IDs begin at zero in the bottom left corner of the grid, then run along each row in turn. For links, the IDs also start in the bottom left and run across then up, but in this case all vertical links are listed, then all horizontal links. Here's a sketch summary of this scheme for a 4x5 raster:

::

    NODES:                                    LINKS:
    15------16------17------18------19        *--27-->*--28-->*--29-->*--30-->*
    |       |       |       |       |         ^       ^       ^       ^       ^
    |       |       |       |       |        22      23      24      25      26
    |       |       |       |       |         |       |       |       |       |
    10------11------12------13------14        *--18-->*--19-->*--20-->*--21-->*
    |       |       |       |       |         ^       ^       ^       ^       ^
    |       |       |       |       |        13      14      15      16      17
    |       |       |       |       |         |       |       |       |       |
    5-------6-------7-------8-------9         *---9-->*--10-->*--11-->*--12-->*
    |       |       |       |       |         ^       ^       ^       ^       ^
    |       |       |       |       |         4       5       6       7       8
    |       |       |       |       |         |       |       |       |       |
    0-------1-------2-------3-------4         *---0-->*---1-->*---2-->*---3-->*


How do I set the boundary codes for the edges of a grid?
--------------------------------------------------------

By default, the boundary nodes around the perimeter of a grid are all
open boundaries. For a raster grid, if you want to make one or more sides
closed boundaries, use the grid method `landlab.grid.Raster.RasterModelGrid.set_closed_boundaries_at_grid_edges <http://landlab.readthedocs.org/en/latest/landlab.grid.html#landlab.grid.RasterModelGrid.set_closed_boundaries_at_grid_edges>`_.

The following code snippet sets the southern boundary nodes to be closed.
::

  >>> import landlab
  >>> grid = landlab.RasterModelGrid(3, 4)
  >>> grid.set_closed_boundaries_at_grid_edges(True, False, False, False)
  >>> grid.status_at_node
  array([4, 4, 4, 4, 1, 0, 0, 1, 1, 1, 1, 1], dtype=int8)

It's also possible to set the boundary conditions "by hand", if you know the ID of the element you're trying to change:
::

  >>> from landlab import CLOSED_BOUNDARY, FIXED_VALUE_BOUNDARY
  >>> mynodes_to_close = z < 0.  # if z is some elevation field
  >>> grid.status_at_node[mynodes_to_close] = CLOSED_BOUNDARY
  >>> my_fixed_node = mg.find_nearest_node((1.2, 2.3))
  >>> my_fixed_node
  9
  >>> grid.status_at_node[my_fixed_node] = FIXED_VALUE_BOUNDARY  # to fix the node closest to (1.2, 2.3)

See also:

  `landlab.grid.raster.RasterModelGrid.set_fixed_value_boundaries_at_grid_edges <http://landlab.readthedocs.org/en/latest/manual_index_alt_format.html#landlab.grid.raster.RasterModelGrid.set_fixed_value_boundaries_at_grid_edges>`_,
  `landlab.grid.base.ModelGrid.set_nodata_nodes_to_closed <http://landlab.readthedocs.org/en/latest/landlab.grid.html#landlab.grid.base.ModelGrid.set_nodata_nodes_to_closed>`_


Can I import Landlab output into ParaView or VisIt?
---------------------------------------------------

See `How do I get netCDF output? <https://github.com/landlab/landlab/wiki/FAQs#how-do-i-get-netcdf-output>`_ below.

How do I get netCDF output?
---------------------------

At present, Landlab can write output to a netCDF file if you are using a raster grid
(support for unstructured grids is coming later). A tutorial example is provided in
`Discovering Landlab's Tools and Tricks <http://landlab.readthedocs.org/en/latest/tutorial.html#landlab-tools-and-tricks>`_.  To create netCDF output, use the function
`landlab.io.netcdf.write_netcdf <http://landlab.readthedocs.org/en/latest/landlab.grid.html#landlab.io.netcdf.write_netcdf>`_. This function will write to file
  1. the grid geometry, and
  2. any data arrays that are linked to the grid
this will automatically include any arrays that you created with functions
such as `landlab.grid.base.ModelGrid.add_zeros <http://landlab.readthedocs.org/en/latest/landlab.grid.html#landlab.grid.base.ModelGrid.add_zeros>`_, as long as you
provided a name for the array as one of the arguments.


How do I assign values from nodes to links?
-------------------------------------------

Suppose you have a set of values, such as water depths, that are defined at nodes. How do
you figure out what the corresponding values would be at the links, so you can multiply
these by some other quantity (such as water-surface slope) that is defined on links? Here
are some options:

(1) To assign the *average*
(2) To assign the upstream value
(3) to assign the downstream value
(4) ...


How do I test whether my grid is regular or irregular?
------------------------------------------------------

There are a number of cases when designing Landlab components where you'll want to do
something one way if the grid is a raster, or another if it's a Voronoi-derived type.
The way to do this is:

.. code-block:: python

    from landlab import RasterModelGrid, VoronoiDelaunayGrid
    # ...
    if isinstance(mg, RasterModelGrid):
        print('Doing it one way')
    elif isinstance(mg, VoronoiDelaunayGrid):
        print('Doing it the other way')
    else:
        raise TypeError('Landlab did not recognize your grid type!')


How do I modify boundary conditions for part of the grid where I know the coordinates?
--------------------------------------------------------------------------------------

See http://nbviewer.ipython.org/github/landlab/tutorials/blob/master/boundary_conds/set_BCs_from_xy-EXPANDED.ipynb.

How do I keep in touch with Landlab developments?
--------------------------------------------------------------------------------------

.. _Join the Landlab User Group: knuth@colorado.edu?subject=Landlab User Group&body=Please send me an invite to join the Landlab User Group

There are a few ways to keep up with Landlab developments. You can follow Landlab on `Twitter <https://twitter.com/landlabtoolkit>`_  @landlabtoolkit, you can 'Join the Landlab User Group <knuth@colorado.edu?subject=Landlab%20User%20Group&body=Please%20send%20me%20an%20invite%20to%20join%20the%20Landlab%20User%20 Group>`_, follow releases at `https://github.com/landlab/landlab <https://github.com/landlab/landlab>`_, or you can 'watch' landlab's GitHub repository, file a pull request or an issue at `https://github.com/landlab/landlab <https://github.com/landlab/landlab>`_.

Why are there no other FAQs besides these few?
----------------------------------------------

Because we need your questions. Please feel free to add your own questions to this wiki.
