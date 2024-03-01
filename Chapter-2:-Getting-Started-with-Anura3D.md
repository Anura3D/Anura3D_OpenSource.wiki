_Authors: Alba Yerro, Alexander Rohe, James Fern, Francesca Ceccato, Luis E. Zambrano-Cruzatty_

Anura3D is a software tool for numerical analysis of geotechnical problems developed by the Anura3D MPM Research Community and distributed as open-source code programmed using Fortran. This software is a 2D/3D implementation of the material point method (MPM) and it is used for simulating the physics involved in soil-water-structure interaction and large deformation problems. There is no warranty or liability in any sense for the use of the provided software or results. The license is available [here](https://github.com/Anura3D/Anura3D_OpenSource/wiki/License). The list of implemented and under development features is provided in [Table 1.1](https://github.com/Anura3D/Anura3D_OpenSource/wiki/Tutorial-Manual-Introduction).

This chapter explains how to get started with Anura3D. The basis to perform a numerical simulation is provided in [Section 2.1](#2.1-Calculation-process-with-Anura3D). Instructions for downloading Anura3D are given in Section 2.2. Then, the process to compile the code is explained in Section 2.3. Subsequently, the installation instructions for both pre- and post-processing software are presented in Sections 2.4 and 2.5. In both cases, the use of third-party software is required.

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


### 2.1.1 Creating input data
Anura3D requires two input files – the GOM file and the CPS file. Both files can be generated with the GiD pre-processing software (the installation instructions of GiD are given in Section 2.4). Both files are text files (ASCII), which can be modified manually by opening them in a text editor and changing the text. This is typically done for parametric analyses for which the value of a specific parameter is changed. Users could eventually create their own GOM and CPS files with alternative pre-processors (different than GiD) if desired.

**Definition of problem: GOM file**
The GOM file describes the geometry of the problem, the material data sets, initial and boundary conditions, loading conditions, excavation phases, contact properties, number of material points, and computational mesh. When a model is created, GiD writes this information into the GOM file.

**Definition of calculation data: CPS file**
The CPS file describes the calculation data such as the computation method, calculation time step data, gravity data, load multipliers, quasi-static convergence, damping, strain smoothing,output data, etc. Unlike the GOM file, a CPS file is required for each calculations phase. GiD is used to define the initial CPS file required to initiate the calculation (i.e., CPS_001 file), whilst the subsequent CPS files are generated at the end of each calculation phase. Additionally, Anura3D utilizes the UMAT format

### 2.1.2 Performing calculation
Anura3D is a stand-alone programme which can be executed from the Windows command line or by running the calculate.bat file in the project folder projectname.A3D. The process to download and compile the code is explained in Sections 2.2 and 2.3.

### 2.1.3 Visualization of results
Anura3D creates results by writing several output files (Figure 2.1). These files have to be treated differently depending on the file type.

**VTK files**
Anura3D stores most of the output information in a set of files with VTK extension. The ParaView post-processing software is recommended to visualise the results stored in those output files (the installation instructions of GiD are given in Section 2.5). There are four different types of VTK files depending on the type of data stored in them, and are as follows.

* projectname_MeshData_SSSTTTTTT.VTK
* projectname_MPScalar_SSSTTTTTT.VTK
* projectname_MPVector_SSSTTTTTT.VTK
* projectname_MPTensor_SSSTTTTTT.VTK

where projectname is the user-defined name of the project and SSS and TTTTTT are the automatically assigned calculation step and time step numbers, respectively. The variables of the VTK files are listed in Figure 2.2.

<figure style="text-align: center;" id="figure1">
    <img src="figures/get_started/vtk_components.png" style="width: 300px;" alt="Figure">
    <figcaption class="caption"></figcaption>
</figure>

**Figure 2.2**: Scalar, vector and tensor components in the VTK files.

The mesh data, such as the mesh location and active elements, is stored in MeshData. The material point data is stored in:
* MPScalar: collects all scalar quantities such as material point number, pore water pressure,
mean and deviatoric stress, etc.
* MPVector: collects all vector quantities such as velocity, displacement, etc. The components of the vector are (X,Y,Z) in global coordinate system. For 2D analysis the third component (Z) is zero.
* MPTensor: collects tensorial quantities such as stress and strain. The tensor has 9 components, that ParaView enumerate from 0 to 8 starting from the top left corner of the matrix, as indicated in Figure 2.3.

<figure style="text-align: center;" id="figure1">
    <img src="figures/get_started/sigma.png" style="width: 300px;" alt="Figure">
    <figcaption class="caption"></figcaption>
</figure>

**Figure 2.3**: Components of the stress tensor in 2D and 3D in Paraview.

