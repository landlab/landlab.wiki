## Landscape Evolution with Landlab 
by Andy Wickert, University of Minnesota

### The Code
```
# Python packages, including LandLab; you may safely ignore these.
################################################################################
import numpy as np
from landlab import RasterModelGrid, HexModelGrid
from landlab.components import StreamPowerEroder, FlowRouter, \
    PrecipitationDistribution, LinearDiffuser, DepressionFinderAndRouter
from landlab import imshow_grid
from copy import deepcopy
from matplotlib import pyplot as plt
from matplotlib import rc
rc('text', usetex=True)
################################################################################

#####################
# MAKE CHANGES HERE #
#####################

# Toggle plotting of topogrpahy at all times
plotAllTimes = True

# Change these to explore impacts of different process rates
uplift_rate = 0.001 # [m/yr]
K_sp = 1.e-5 # stream power coefficient [meters^(1-2*m_sp)/year]
K_hs = 0.05 # hillslope coefficient [m^2/year]

# Change this to change the size of the domain
ncells_side = 60 # number of raster cells on each side
dxy  = 200 # side length for raster model cells [m]

# Choose 1 model grid
mg = RasterModelGrid((ncells_side, ncells_side), dxy)
#mg = HexModelGrid(ncells_side, ncells_side, dxy, shape='rect')
#mg = HexModelGrid(ncells_side, ncells_side/2, dxy, shape='hex')

# Change this to investigate landscape disequilibrium
tmax = 1E5

# More advanced options: coupling time step, exponents for the stream power law
dt = 20000
m_sp = 0.5
n_sp = 1.

################################################################################

if plotAllTimes:
    plt.ion()
    figIter = plt.figure('EvolvingTopography')

t = np.arange(0, tmax+1, dt)
title_text_z = 'Topography after '+str(tmax/1000.)+' kyr\n'+ '$K_{sp}$='+str(K_sp) + '; $K_{hs}$='+str(K_hs) + '; $dx$='+str(dxy)
title_text_SA = 'Slope-area relationship after '+str(tmax/1000.)+' kyr\n'+ '$K_{sp}$='+str(K_sp) + '; $K_{hs}$='+str(K_hs) + '; $dx$='+str(dxy)

gridlist = []

# add initial noise to produce convergent flow from the initial conditions
np.random.seed(0) # so our figures are reproducible
mg_noise = np.random.rand(mg.number_of_nodes)/1000.

# set up the input fields
zr = mg.add_zeros('node', 'topographic__elevation')
zr += mg_noise

# Landlab sets fixed elevation boundary conditions by default. This is
# what we want, so we will not modify these here.

# instantiate the components:
frr = FlowRouter(mg) # water__unit_flux_in gets automatically ingested
spr = StreamPowerEroder(mg, K_sp=K_sp, m_sp=m_sp, n_sp=1, threshold_sp=0,
                        use_Q=None)
lake = DepressionFinderAndRouter(mg)
    
# Hillslopes
dfn = LinearDiffuser(mg, linear_diffusivity=K_hs)

for ti in t:
    #last_elev = mg.copy()
    if plotAllTimes:
        plt.clf()
        imshow_grid(mg, 'topographic__elevation', grid_units=('m', 'm'),
                        var_name='Elevation (m)')
        plt.xlabel('$x$ [m]', fontsize=16)
        plt.ylabel('$y$ [m]', fontsize=16)
        plt.title('Topography at ' + str(ti/1000) + ' kyr')
        plt.pause(0.05)
    #zr[mg.core_nodes] += uplift_rate*dt
    # Uncomment the two lines below, and comment out the line above, to create
    # two blocks with different uplift rates
    zr[mg.core_nodes[mg.core_nodes >= 1800]] += uplift_rate*dt / 2.
    zr[mg.core_nodes[mg.core_nodes < 1800]] += uplift_rate*dt
    dfn.run_one_step(dt) # hillslopes always diffusive, even when dry
    frr.run_one_step()
    lake.map_depressions()
    spr.run_one_step(dt, flooded_nodes=lake.lake_at_node)
    print (ti/1000, 'kyr elapsed;', str(100*ti/tmax) + '%')

plt.ioff()
#plt.savetxt('landlab_topo.txt', )
# Do some plotting. First the topography:
plt.figure('topo')
imshow_grid(mg, 'topographic__elevation', grid_units=('m', 'm'),
                var_name='Elevation (m)')
plt.xlabel('$x$ [m]', fontsize=16)
plt.ylabel('$y$ [m]', fontsize=16)
plt.title(title_text_z, fontsize=16)
plt.tight_layout()

edge = np.unique(mg.neighbors_at_node[mg.boundary_nodes, :])
not_edge = np.in1d(mg.nodes.flatten(), edge, assume_unique=True,
                       invert=True)
plt.figure('S-A')
plt.loglog(mg.at_node['drainage_area'][not_edge],
           mg.at_node['topographic__steepest_slope'][not_edge], 'x')
#xlim([1.e3, 1.e7])
plt.ylabel('Topographic slope', fontsize=16)
plt.xlabel('Drainage area [m$^2$]', fontsize=16)
plt.tight_layout()

plt.show()
```

### The Assignment

\documentclass[a4paper,10pt]{amsart}
\usepackage[utf8]{inputenc}
\usepackage[left=1in,top=1in,right=1in,bottom=1in]{geometry}
\usepackage{graphicx}
%\usepackage[hyphenbreaks]{breakurl}
\usepackage[hyphens]{url}
\usepackage{float}
\usepackage{caption}
\usepackage{amsmath}
% \usepackage{hyperref}
% \usepackage{movie15}
\usepackage{mdframed}
\usepackage{tcolorbox}
\tcbset{colback=white}
\usepackage{kpfonts}
\newcommand{\volume}{\mathop{\ooalign{\hfil$V$\hfil\cr\kern0.08em--\hfil\cr}}\nolimits}
\usepackage{natbib}
%\usepackage{svg}
\usepackage{amsmath}


%opening
\title{ESCI 4701: Geomorphology}
\author{Lab: Landscape evolution with Landlab}

\begin{document}

\maketitle

\section{Landscape Evolution Modeling}

The field of landscape evolution modeling has developed with the goal of simulating landscape response -- and therefore change -- to external forcings. Such forcings could be climate, tectonics, land-use, ecology, etc., although the first two are most often considered in current and previous work.

We will evolve a landscape based around the core equation:
\begin{equation}
 \frac{\partial z}{\partial t} = -K_\text{sp} A^m S^n + K_\text{hs} \frac{\partial^2 z}{\partial x^2} + U
\end{equation}
Here, $U$ is an externally-applied uplift field, and $S$ is a positive scalar field of the slopes of steepest descent through a landscape. ``sp'' stands for ``stream power'' (i.e. the fluvial portion of erosion) and ``hs'' stands for ``hillslope'', as in the diffusive part of the equation.

Your goal in the class is to modify parameters to gain an intuition for processes that lead to landscape change.

We will be using Landlab; information (including download and installation instructions) and help may be obtained from \url{https://landlab.github.io}. Motivations and theory are provided in the Landlab paper, at \url{http://www.earth-surf-dynam-discuss.net/esurf-2016-45/}.

\vspace{12pt}

\textit{Please print out and hand in or email your assignments to me. They should include images of the plots exported by the code to highlight the observations you have made, as well as (where needed) slope/area plots.}

\vspace{12pt}

\noindent{QUESTIONS:}

\vspace{12pt}

\noindent \textbf{1. (10 pts) Hillslope vs. Fluvial Processes.}
Try changing $K_\text{hs}$ and $K_\text{ch}$. How does this impact the form of the landscape, qualitatively? Next, use the plots of slope and area to estimate where the hillslope--fluvial transition is; measure this (by hand) for several sets of parameters ($K_\text{hs}$ and $K_\text{ch}$) and produce a relationship between the scale of this break and your chosen $K_\text{hs}$ and $K_\text{ch}$. For this second part of the question, feel free to work in groups and share your model runs to come up with enough results to plot a relationship.

\vspace{12pt}

\noindent \textbf{2. (10 pts) Landscape equilibrium.}
Try changing the grid size and/or resolution (i.e. cell size), and/or the uplift rate. By watching the video of the model evolving in time, mark for each of these scenarios when you think the model has reached an equilibrium state (i.e. elevation is not changing in time: erosion equals uplift). Keep records of this, and likewise create a relationship. You may also combine in groups to gather enough model outputs to make a better plot. After doing this, change the total model runtime to capture snapshots of equilibrium and disequilibrium landscapes for a given (constant) set of inputs. Note any qualitative differences you see (or do not see) between them.

\vspace{12pt}

\noindent \textbf{3. (10 pts) Uplift and erosion.}
Now, perform a similar set of exercises in which you vary uplift rate and different erosion efficiencies. Note the maximum equilibrium elevation that you attain for different values of $U$, $K_\text{hs}$, and $K_\text{ch}$.

\vspace{12pt}

\noindent \textbf{4. (10 pts) Free-form exploration.}
Try changing the grid type, grid size, stream power exponents, distribution of uplift rate (e.g., what happens if you have just part of the landscape experience uplift), etc. Based on what you observe, create a consistent geomorphic history of the system. Creativity is expected here!

\end{document}