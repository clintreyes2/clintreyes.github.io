+++
date = '2026-07-29T16:12:25-10:00'
draft = false
title = 'Analytical modeling of a wave energy extracting breakwater'
tags = ["potential flow", "modeling","wave energy", "OWC", "breakwater", "non-linear PTO", "energy dissipation"]
+++

![figure](/images/analytical/r1_OWCbreakwater_illust_3c.jpg)
<small>Figure 1 from [Reyes and Huang (2026)](https://www.sciencedirect.com/science/article/abs/pii/S0029801826030568).</small>

In this study we obtain the analytical solution for a [hybrid breakwater](https://clintreyes2.github.io/clintreyes.github.io/posts/owc_expt/) design which combines a wave energy converter with a slotted backwall breakwater.
The theory is governed by linear potential flow theory. A non-linear turbine or power take-off (PTO) system is used. This allows for modeling of a non-linear turbine such as an impulse turbine or an orifice, typically used in laboratory tests. 
The slotted breakwater is parameterized as in Suh et. al., 2006. 

Sketch of the theoretical model: 
![sketch_theory](/images/analytical/owcsb_sketch3.png)
<small>Figure 2 from [Reyes and Huang (2026)](https://www.sciencedirect.com/science/article/abs/pii/S0029801826030568).</small>

Results indicate that the OWC chamber width is the main parameter controlling the peak range of operational frequencies at which the OWC operates. 
Decreasing the size of the slots or the slotted breakwater porosity provides increase in energy extraction efficiency and a decrease in wave transmission. 
However, an increase in wave reflection and total horizontal force on the structure must be accounted for. 
Modeling with a nonlinear PTO allows us to observe the effects of increasing wave amplitude. This feature cannot be observed from linear parameterized PTOs. 
Under increasing incident wave heights, the pneumatic extraction efficiency also increases while the relative wave transmission through the breakwater decreases. 
Finally the variations is chamber draft at the order of 1 meter shows minimal effects and can be ignored. 

This work was presented in the 41st International Association for Hydro-environment Engineering and Research (IAHR) world congress held on June 21-27, 2025 in Singapore. 
Upon discussions with a colleague at the conference, the importance of the energy dissipation at the chamber tips may have quite a significant impact when looking into the effect of the wave amplitude. 
This suggestion has allowed for the development of a [model](https://clintreyes2.github.io/clintreyes.github.io/posts/vortex_losses_model/) to include this phenomenon in present linear potential flow framework. 

Update 1: [This work](https://www.sciencedirect.com/science/article/pii/S0029801826030568) has been published in Ocean Engineering! \
Preprint : [PDF](../../pdf/OE_RH26_preprint.pdf) \
Supplementary material on the numerical implementation can be found here: [![DOI](https://zenodo.org/badge/1317025962.svg)](https://doi.org/10.5281/zenodo.21700609).

If you would like to use the code to obtain the wavenumbers (real and imaginary) from the dispersion relation, you can find it here: [![DOI](https://zenodo.org/badge/1318935136.svg)](https://doi.org/10.5281/zenodo.21732032)

Update 2: 
Further studies show that addition of a horizontal plate below the OWC chamber allows for another parameter (height of the plate from the seabed) to control peak performance of the OWC. In contrast, the length of the plate shows minimal improvement in power generation. 