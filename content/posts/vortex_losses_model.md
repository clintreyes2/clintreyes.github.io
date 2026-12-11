+++
date = '2025-09-24T16:12:25-10:00'
draft = false
title = 'Modeling energy dissipation in linear potential flow theory'
tags = ["linear theory", "energy dissipation", "modeling", "OWC"]
+++

![vortex](/images/vortex/lin2025_fig5.png)\
<small>Vorticity at the front chamber edge of an OWC (Taken from Figure 5 of [Lin et. al., (2025)](https://pubs.aip.org/aip/pof/article-abstract/37/6/065173/3350964/Experimental-investigation-of-vortex-induced-flow?redirectedFrom=fulltext)).</small>

Modeling of ocean structures such as wave energy converters and coastal structures typically make use of potential flow based models to provide guided decision making for the design of such structures and devices. This is due to the fast computational time of such models able to cover a wide range of wave conditions in a short amount of time.  
However, such models typically neglect viscous damping of energy e.g. energy dissipation due to vortex shedding and hence for wave energy devices, which results to an overprediction in the estimated power efficiency obtained from the linear model. 

For an oscillating water column (OWC) wave energy converter, viscous dissipation is dominant at the chamber edges, wherein vortices are shed. 
In this study, we consider the energy dissipation to shed vortices in the potential flow framework. 
Previous work have focused on an empirical viscous correction at the free-surface boundary condition to account for such losses. 
However, such methods remove the physical meaning of the coefficients associated with the energy dissipation. 
<!-- Previous work have focused on either empirically correcting to include viscous dissipation or artificially include the dissipation as viscous damping on the free surface boundary condition. -->
<!-- Both provide a simple fix, however do not give us coefficients that would have physical meaning.  -->

Knowing where the vortices are shed is important as this allows us to perform a parameterization at the location of vortex shedding i.e. at the plate edges. 
In this work we implement a so-called "perforated region" at the submerged chamber edges of the OWC to account for vortex-induced energy losses. 
We first implement this for two surface piercing plates separated by a finite distance. After such, we consider the addition of an OWC in the region between the two plates.  
Attaching a perforated region would allow for the dissipation of energy using two main parameters (1) a perforated region size or length which represents the vortex size or length, and (2) a damping coefficient, which represents the magnitude of the vorticity. 
Our recent [paper](https://www.mdpi.com/2073-4441/18/5/608) successfully models this and shows that a constant dissipation parameter can be obtained from a wide range of perforated region sizes.

![vortex2](/images/vortex/reyes2026_fig1.png)\
<small>Modeling energy dissipation with a short perforated region attached to the plate edges (Taken from Figure 1 of [Reyes and Huang, (2026)](https://www.mdpi.com/2073-4441/18/5/608)).</small>

The next step is to extend the theory to consider the OWC, and will come up shortly in a follow up paper. Stay tuned!

<!-- By using this model, engineers are able to consider energy losses due to vortex shedding in the design optimization stage, which will save time and money in the final design stages, where time consuming CFD simulations are performed.  -->

<!-- complete modeling framework in order to account for vortex induced losses in linear solvers. 
We perform the approach for a simple case of a single submerged vertical plate and extend this for the case of two vertical plates. 
This is performed by introducing a porous region at the submerged ends of the vertical plates. 
We determine the spatial extent of the porous region by performing a sensitivity of the reflection coefficient, while the dissipation coefficient is obtained by an optimization with a existing loss curve.
This methodology is easy to apply to multiple plates and can be easily performed on various geometries provided the availability experimental test results. 
By using this model, engineers are able to consider energy losses due to vortex shedding in the design optimization stage, which will save time and money in the final design stages, where time consuming CFD simulations are performed.  -->

<!-- I am working on a short manuscript to demonstrate this methodology, hopefully it will be released soon!  -->

<!-- In this study we develop an analytical model in order to optimize and further understand the physical mechanisms behind the proposed [hybrid breakwater](https://clintreyes2.github.io/clintreyes.github.io/posts/owc_expt/) design which incorporates a wave energy converter into a slotted breakwater.
The theory is governed by linear potential flow with a non-linear pressure drop boundary condition at the internal air-water interface of the oscillating water column (OWC) air chamber. The slotted breakwater is also modeled with a pressure drop boundary condition, however a linear implementation is used as existing studies (Suh et al., 2006) show sufficient applicability of the linear model. A dimensional analysis was performed to determine important parameters. 

Sketch of the theoretical model: 
![sketch_theory](/images/owc_theory_sketch.png)

Results show that the chamber width is the main controlling parameter for changing the peak and range of operational frequencies at which the OWC operates. 
Decreasing the size of the slots or the slotted breakwater porosity provides increase in energy extraction efficiency and decrease in wave transmission. However, an increase in wave reflection and total horizontal force on the structure must be accounted for. 
It was shown that under increasing amplitudes, the energy extraction efficiency also increases while dropping the relative wave transmission through the breakwater. Finally the variations is chamber draft at the scale of tidal changes show minimal effects for long waves, however might be important for shorter or deep water waves. 

This work was presented in the 41st International Association for Hydro-environment Engineering and Research (IAHR) world congress held on June 21-27, 2025 in Singapore. 
Upon discussions with a colleague at the conference, the importance of the energy dissipation at the chamber tips may have quite a significant impact when looking into the effect of the wave amplitude. 
Work is currently ongoing on developing a model to include this phenomenon in existing linear models.  -->

