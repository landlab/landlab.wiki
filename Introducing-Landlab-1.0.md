Landlab 1.0beta will debut on May 12, 2016. This new version—the first official stable release—introduces some powerful new capabilities. It also brings some standardization, which means changes to certain function names and ways of doing things. In order to minimize the impact of these changes on your work, we've provided here a simple guide to some of the major changes.

Quick summary: how to make your Landlab programs work with version 1.0
======================================================================

Grid element and attribute names
--------------------------------
Old: `link_length`

New: `length_of_link`

(NOTE: `node_x` and `node_y` are still supported, but you can also use ...[TBA])

[ADD MORE LIKE THIS]

Common grid functions
---------------------

[ADD STUFF]

Creating and running components
-------------------------------

[ADD STUFF]


New standardized function usage and syntax
====================================

Syntax of grid properties and functions
---------------------------------------

* arrays that contain information

* arrays that contain numerical attributes

* grid functions


Arrays that contain information about how various grid elements use a naming scheme that looks like this:

  `<element(s)>_at_<element>`

  Examples: `link_at_face`, `node_at_cell`, `node_at_link_tail`, `links_at_node`, `faces_at_cell`

The word before `_at_` indicates what is being returned: the IDs of links, or nodes, or faces, etc. A plural word before `_at_`, such as `links_at_node`, indicates that there are multiple values for each element. For example, there are multiple links connected to every grid node (in a raster grid, most nodes have four links).

The word(s) after `_at_` indicate the dimension of the array returned. For example, `grid.link_at_face` contains an array of the IDs of a link associated with a face. The array length is equal to the number of faces. Element 0 contains the ID of the link that crosses face 0, and so on. 

In general, arrays containing a numerical attribute associated with elements, such as the length of links, are named with the pattern:

  `<attribute>_of_<element>`

  Examples: `length_of_link`, `width_of_face`, `area_of_cell`

Grid functions that return arrays of information have names that hint at the complexity of the underlying computation. In general, names that simply describe a property or attribute, such as `length_of_link`, have minimum computational cost. Often they either simply provide an existing array, or compute the values once but retain them thereafter so that no further cost is incurred on future calls (though creating the array may have an extra memory cost). More computationally expensive functions, such that require one or more multiple floating-point operations at each grid element, have the prefix `calc_`. For example, `calc_grad_at_link` performs a subtraction and division operation at each grid link.

Gradient and flux divergence functions
----------------------------------------

New functionality in Landlab's built-in gradient and flux-divergence methods include:

1 - You can now choose from a variety of different grid-element combinations (for example, divergence of face-based fluxes at cells)

2 - Names are shortened: `calc_` replaces `calculate_`, `div` replaces `divergence`, and `grad` replaces `gradients`

3 - Names are singular. For example, `calc_grad_at_link` replaces `calculate_gradients_at_links`

4 - Gradient and divergence functions no longer accept or return arrays whose length is equal to the number of *active links* or *core nodes*. Only "complete" sets of elements (all links, all nodes, all faces, etc.) are passed and returned.

5 - Net flux functions: Landlab now provides *net flux* functions. For example, `calc_net_face_flux_at_cells` adds up fluxes around the perimeter of each cell and returns an array of net fluxes, positive outward. These are identical to the corresponding flux-divergence functions except that the net flux is not divided by cell area.

These examples illustrate the naming convention for net-flux and flux-divergence functions:

  `calc_net_face_flux_at_cell` - given an array of unit fluxes at the cell faces, calculates and returns the corresponding net flux at each cell

  `calc_link_flux_div_at_node` - given an array of unit fluxes at the grid links, calculates and returns the corresponding net flux at each node (with values either zero or unchanged for perimeter nodes, which have no cells)

  `calc_active_face_flux_div_at_cell` - given an array of unit fluxes at the cell faces, calculates and returns the flux divergence at each cell, *ignoring any flux values associated with inactive faces*

Changes in Component Usage
==========================

[ADD EXPLANATION HERE]

