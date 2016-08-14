# Background on OverlandFlow component

# Model parameters and variables

# Setting up the OverlandFlow component
## Step 1. Import the necessary libraries

.. code-block:: python

	#!/usr/env/python

	"""
	overland_flow_driver.py

        OverlandFlow component example, initializing a 30 m square watershed from an 
        ESRI ASCII file, simulating a 5 mm/hr rainfall intensity over 2 hours, the 
        standard storm example from Adams et al., in prep for Geoscientific Model Development.

	Written by Jordan Adams, August 2016
	"""

        from landlab.components.overland_flow import OverlandFlow
        from landlab.grid.structured_quad import links
        from landlab.plot.imshow import imshow_grid
        from landlab import RasterModelGrid

        import numpy as np
        import pylab
        from time import time

## Step 2. Defining the model domain
### Setting up a generic RasterModelGrid
### Reading in a watershed DEM
## Step 3. Pre-processing the DEM (_Optional_)
## Step 4. Setting the boundary conditions
## Step 5. Initializing the OverlandFlow component
### Stability criteria
### Fixed links
## Step 6. Precipitation inputs
### Constant precipitation input
### Single storm event
## Step 7. Iterate through time
### Adaptive time step
### Mapping flux divergence to nodes (_Optional_)

# Plotting and visualization
## Hydrographs
## Water depth maps
## Discharge vs. drainage area plots

# References