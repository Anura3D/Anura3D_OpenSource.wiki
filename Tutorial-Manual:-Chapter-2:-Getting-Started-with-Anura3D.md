_Authors: Alba Yerro, Alexander Rohe, James Fern, Francesca Ceccato, Luis E. Zambrano-Cruzatty_

Anura3D is a software tool for numerical analysis of geotechnical problems developed by the Anura3D MPM Research Community and distributed as open-source code programmed using Fortran. This software is a 2D/3D implementation of the material point method (MPM) and it is used for simulating the physics involved in soil-water-structure interaction and large deformation problems. There is no warranty or liability in any sense for the use of the provided software or results (see "Copyright and Liability Anura3D"). The list of implemented and under development features is provided in [Table 1.1](https://github.com/Anura3D/Anura3D_OpenSource/wiki/Tutorial-Manual-Introduction).

This chapter explains how to get started with Anura3D. The basis to perform a numerical simulation is provided in Section 2.1. Instructions for downloading Anura3D are given in Section 2.2. Then, the process to compile the code is explained in Section 2.3. Subsequently, the installation instructions for both pre- and post-processing software are presented in Sections 2.4 and 2.5. In both cases, the use of third-party software is required.

## 2.1 Calculation process with Anura3D
The process to perform a numerical simulation consists of three parts as follows.
* Creating input data with the pre-processor (e.g., GiD software)
* Performing calculation with the Anura3D software (compiled executable)
* Visualisation of results with the post-processor (e.g., ParaView software)

In this tutorial manual, we will use GiD as the pre-processor and ParaView as the postprocessor, though other pre- and post-processors may be used (the interface between Anura3D and the pre- and post-processing software is completely open). A schematic description of the calculation procedure is presented in Figure 2.1, and each step is explained below in this chapter.

<figure style="text-align: center;" id="figure1">
    <img src="figures/get_started/structure.png" style="width: 300px;" alt="Figure">
    <figcaption class="caption"></figcaption>
</figure>

**Figure 2.1**: List of features available in Anura3D 2023
