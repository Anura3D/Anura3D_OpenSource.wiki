<!DOCTYPE html>
<html xmlns="http://www.w3.org/1999/xhtml" lang="" xml:lang="">
<head>
  <meta charset="utf-8" />
  <meta name="generator" content="pandoc" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0, user-scalable=yes" />
  
  <!--[if lt IE 9]>
    <script src="//cdnjs.cloudflare.com/ajax/libs/html5shiv/3.7.3/html5shiv-printshiv.min.js"></script>
  <![endif]-->
</head>
<body>
<p><strong>Complementary reading:</strong> <span class="citation"
data-cites="Fern2019"></span> Fern E.J., Rohe A., Soga K., Alonso E.E.
(2019) The Material Point Method for Geotechnical Engineering - A
Practical Guide. CRC Press, London.</p>
<p><img src="https://github.com/Anura3D/Anura3D_OpenSource/blob/main/images/MPMbookCoverPage.jpg" alt="image" /></p>
<h1 id="chp:introduction">Introduction</h1>
<p><em>Authors: Alba Yerro; Alexander Rohe; James Fern; Francesca
Ceccato; Veronica Girardi</em></p>
<h2 id="chp:trainingcourse">Large deformations and soil-water-structure
interaction</h2>
<div class="wrapfigure">
<p><span>r</span><span>0.4</span> <img
src="https://github.com/Anura3D/Anura3D_OpenSource/blob/main/images/dike_failure.png" alt="image" /> <img
src="https://github.com/Anura3D/Anura3D_OpenSource/blob/main/images/internal_erosion.jpg" alt="image" /> <span
id="fig:dike_failure" label="fig:dike_failure"></span></p>
</div>
<p>Interactions between soil, water, and structures plays an important
role in geotechnical, environmental and civil engineering problems, such
as landslides induced by seepage and rain, liquefaction or fluidisation,
and sedimentation processes in submerged slopes, internal erosion in
dykes, scouring around offshore structures, consolidation-induced
settlement or pile installation in saturated soils. In many cases, the
material involved can experience large deformations, which can lead to
dramatic events. The numerical modelling of these processes is
challenging because the treatment of soil-water coupling, soil-structure
interaction, and large deformations is not straightforward.</p>
<p>MPM is a point-based numerical method capable of modelling large
deformations, which has been extended and implemented in the software to
cope with advanced soil-water-structure interaction problems. This
tutorial manual provides instructions on how to perform numerical
simulations with . More detailed information on the material point
method and its applications is given by <span class="citation"
data-cites="Fern2019"></span> and a list of publications based on
Anura3D is in our website.</p>
<h2 id="chp:mpmcommunity">Anura3D MPM Research Community</h2>
<p>The Software is being developed by the Anura3D MPM Research
Community. In this international collaboration the complementary
expertise of different groups that carry out research on numerical
modelling of large deformations and soilâ€“waterâ€“structure interaction is
brought together. For more information visit the website <a
href="www.anura3d.com">www.anura3d.com</a> of the Anura3D MPM Research
Community.</p>
<p>The Anura3D MPM Research Community is collaborating with CIMNE
(International Center for Numerical Methods in Engineering) is granting
free temporal licences for the academic purposes of the Anura3D MPM
Research Community. The software is using GiD as pre-processing software
and for mesh generation. The support of CIMNE is greatly
acknowledged.</p>
<h2 id="chp:aboutAnurasoftware">About </h2>
<p>is a research-oriented software developed by the Research Community
(Sec. <a href="#chp:mpmcommunity" data-reference-type="ref"
data-reference="chp:mpmcommunity">1.2</a>). The code has been validated
and tested with a limited number of problems. The Anura3D MPM Research
Community shall not be responsible for losses of any kind, resulting
from the use of this program. The is an open source software under the
GNU Lesser General Public License version 3.</p>
<p>The most relevant publications related to the development and
application of the software is available online on the website of the
Anura3D MPM Research Community where direct links to the respective
journals or theses for download are provided: <a href="www.anura3d.com">
www.anura3d.com â€“&gt; menu "Publications"</a>. The development of the
current code started in 2008 and is ongoing.</p>
<p>The features implemented in the open source are briefly summarized in
Table <a href="#tab:AnuraFeatures" data-reference-type="ref"
data-reference="tab:AnuraFeatures">[tab:AnuraFeatures]</a>. While some
of them have been tested, others are still under developemnt. The
examples provided in this tutorial provide guidance to the user through
the available tested features.</p>
<div id="tab:addlabel">
<table>
<caption>List of features available in </caption>
<thead>
<tr class="header">
<th style="text-align: left;"><strong>Name of the feature</strong></th>
<th style="text-align: center;"><strong>Under development</strong></th>
<th style="text-align: center;"><strong>Tested</strong></th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td style="text-align: left;"><strong>Geometrical
dimensions</strong></td>
<td style="text-align: center;"></td>
<td style="text-align: center;"></td>
</tr>
<tr class="even">
<td style="text-align: left;">2D - plane strain</td>
<td style="text-align: center;"></td>
<td style="text-align: center;">X</td>
</tr>
<tr class="odd">
<td style="text-align: left;">2D - axisymmetric</td>
<td style="text-align: center;">X</td>
<td style="text-align: center;"></td>
</tr>
<tr class="even">
<td style="text-align: left;">3D - cartesian</td>
<td style="text-align: center;"></td>
<td style="text-align: center;">X</td>
</tr>
<tr class="odd">
<td style="text-align: left;">3D - cylindrical</td>
<td style="text-align: center;"></td>
<td style="text-align: center;">X</td>
</tr>
<tr class="even">
<td style="text-align: left;"><strong>Computational
methods</strong></td>
<td style="text-align: center;"></td>
<td style="text-align: center;"></td>
</tr>
<tr class="odd">
<td style="text-align: left;">MPM-MP</td>
<td style="text-align: center;"></td>
<td style="text-align: center;">X</td>
</tr>
<tr class="even">
<td style="text-align: left;">MPM-MIXED</td>
<td style="text-align: center;"></td>
<td style="text-align: center;">X</td>
</tr>
<tr class="odd">
<td style="text-align: left;">UL-FEM</td>
<td style="text-align: center;"></td>
<td style="text-align: center;">X</td>
</tr>
<tr class="even">
<td style="text-align: left;">FEM</td>
<td style="text-align: center;"></td>
<td style="text-align: center;">X</td>
</tr>
<tr class="odd">
<td style="text-align: left;"><strong>Integration schemes</strong></td>
<td style="text-align: center;"></td>
<td style="text-align: center;"></td>
</tr>
<tr class="even">
<td style="text-align: left;">Explicit</td>
<td style="text-align: center;"></td>
<td style="text-align: center;">X</td>
</tr>
<tr class="odd">
<td style="text-align: left;">Implicit</td>
<td style="text-align: center;">X</td>
<td style="text-align: center;"></td>
</tr>
<tr class="even">
<td style="text-align: left;"><strong>Multiphase
formulations</strong></td>
<td style="text-align: center;"></td>
<td style="text-align: center;"></td>
</tr>
<tr class="odd">
<td style="text-align: left;">1-phase (dry material, undrained,
drained)</td>
<td style="text-align: center;"></td>
<td style="text-align: center;">X</td>
</tr>
<tr class="even">
<td style="text-align: left;">2-phase single-point for saturated
soil</td>
<td style="text-align: center;"></td>
<td style="text-align: center;">X</td>
</tr>
<tr class="odd">
<td style="text-align: left;">2-phase double-point</td>
<td style="text-align: center;">X</td>
<td style="text-align: center;"></td>
</tr>
<tr class="even">
<td style="text-align: left;">3-phase single-point</td>
<td style="text-align: center;">X</td>
<td style="text-align: center;"></td>
</tr>
<tr class="odd">
<td style="text-align: left;"><strong>Constitutive models</strong></td>
<td style="text-align: center;"></td>
<td style="text-align: center;"></td>
</tr>
<tr class="even">
<td style="text-align: left;">Linear elastic</td>
<td style="text-align: center;"></td>
<td style="text-align: center;">X</td>
</tr>
<tr class="odd">
<td style="text-align: left;">Mohr-Coulomb</td>
<td style="text-align: center;"></td>
<td style="text-align: center;">X</td>
</tr>
<tr class="even">
<td style="text-align: left;"><strong>Other features</strong></td>
<td style="text-align: center;"></td>
<td style="text-align: center;"></td>
</tr>
<tr class="odd">
<td style="text-align: left;">Contact algorithm</td>
<td style="text-align: center;"></td>
<td style="text-align: center;">X</td>
</tr>
<tr class="even">
<td style="text-align: left;">Moving mesh</td>
<td style="text-align: center;"></td>
<td style="text-align: center;">X</td>
</tr>
<tr class="odd">
<td style="text-align: left;">Excavation</td>
<td style="text-align: center;"></td>
<td style="text-align: center;">X</td>
</tr>
<tr class="even">
<td style="text-align: left;">Rigid body</td>
<td style="text-align: center;"></td>
<td style="text-align: center;">X</td>
</tr>
<tr class="odd">
<td style="text-align: left;">Bulk viscosity</td>
<td style="text-align: center;"></td>
<td style="text-align: center;">X</td>
</tr>
<tr class="even">
<td style="text-align: left;">Submerged analysis</td>
<td style="text-align: center;"></td>
<td style="text-align: center;">X</td>
</tr>
<tr class="odd">
<td style="text-align: left;">Output of reaction forces at surfaces</td>
<td style="text-align: center;"></td>
<td style="text-align: center;">X</td>
</tr>
<tr class="even">
<td style="text-align: left;"><strong>Boundary and initial
conditions</strong></td>
<td style="text-align: center;"></td>
<td style="text-align: center;"></td>
</tr>
<tr class="odd">
<td style="text-align: left;">Remove fixity</td>
<td style="text-align: center;"></td>
<td style="text-align: center;">X</td>
</tr>
<tr class="even">
<td style="text-align: left;">Initial conditions</td>
<td style="text-align: center;"></td>
<td style="text-align: center;">X</td>
</tr>
<tr class="odd">
<td style="text-align: left;">Prescribed velocity</td>
<td style="text-align: center;"></td>
<td style="text-align: center;">X</td>
</tr>
<tr class="even">
<td style="text-align: left;">Absorbing boundary</td>
<td style="text-align: center;"></td>
<td style="text-align: center;">X</td>
</tr>
<tr class="odd">
<td style="text-align: left;"><span
class="math inline"><em>K</em><sub>0</sub></span> stress
initialization</td>
<td style="text-align: center;"></td>
<td style="text-align: center;">X</td>
</tr>
<tr class="even">
<td style="text-align: left;">Stress initialization with quasi-static
convergence</td>
<td style="text-align: center;"></td>
<td style="text-align: center;">X</td>
</tr>
</tbody>
</table>
</div>
<p><span id="tab:addlabel" label="tab:addlabel"></span></p>
<p>The current state of the has the following limitations concerning the
tested features:</p>
<ul>
<li><p>3D-Cylindrical: y-axis is the axis of symmetry, gravity can only
be applied in y-axis direction.</p></li>
<li><p>Multiphase formulations: a combination of different material
types can cause problems for certain combinations (undrained total
stress and undrained effective stress), no water flow is transferred
between saturated and dry materials.</p></li>
<li><p>Contact algorithm: the maximum number of contact materials is
four (4), the maximum number of master materials is one (1). Contact is
fixed on the mesh nodes.</p></li>
<li><p>Moving mesh: works only for prismatic bodies in 3D and trapezium
areas in 2D, the moving mesh direction is constrained only in one
direction. the moving mesh needs an extension and/or compression
mesh.</p></li>
<li><p>Excavation: limited to 30 excavation stages.</p></li>
<li><p>Rigid body: can be applied only to one body in the system, only
works together with the contact algorithm, only moves in one direction,
it canâ€™t rotate.</p></li>
<li><p>Fixities and traction boundary conditions: only aligned with the
coordinate axes</p></li>
<li><p><span class="math inline"><em>K</em><sub>0</sub></span> stress
initialization: limited only to horizontal surfaces, one homogeneous
material (otherwise, use gravity together with local damping and stress
initialization with quasi-static convergence criteria)</p></li>
</ul>
<p>The user should also take into account the following warnings:</p>
<ul>
<li><p>Multiple materials: the use of several drainage material types on
the same model is not recommended.</p></li>
<li><p>Absorbing boundaries: do not prevent material points from leaving
the mesh.</p></li>
</ul>
</body>
</html>
<!DOCTYPE html>
<html xmlns="http://www.w3.org/1999/xhtml" lang="" xml:lang="">
<head>
  <meta charset="utf-8" />
  <meta name="generator" content="pandoc" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0, user-scalable=yes" />
  <title>chp_getting_started</title>
  <style>
    html {
      line-height: 1.5;
      font-family: Georgia, serif;
      font-size: 20px;
      color: #1a1a1a;
      background-color: #fdfdfd;
    }
    body {
      margin: 0 auto;
      max-width: 36em;
      padding-left: 50px;
      padding-right: 50px;
      padding-top: 50px;
      padding-bottom: 50px;
      hyphens: auto;
      overflow-wrap: break-word;
      text-rendering: optimizeLegibility;
      font-kerning: normal;
    }
    @media (max-width: 600px) {
      body {
        font-size: 0.9em;
        padding: 1em;
      }
      h1 {
        font-size: 1.8em;
      }
    }
    @media print {
      body {
        background-color: transparent;
        color: black;
        font-size: 12pt;
      }
      p, h2, h3 {
        orphans: 3;
        widows: 3;
      }
      h2, h3, h4 {
        page-break-after: avoid;
      }
    }
    p {
      margin: 1em 0;
    }
    a {
      color: #1a1a1a;
    }
    a:visited {
      color: #1a1a1a;
    }
    img {
      max-width: 100%;
    }
    h1, h2, h3, h4, h5, h6 {
      margin-top: 1.4em;
    }
    h5, h6 {
      font-size: 1em;
      font-style: italic;
    }
    h6 {
      font-weight: normal;
    }
    ol, ul {
      padding-left: 1.7em;
      margin-top: 1em;
    }
    li > ol, li > ul {
      margin-top: 0;
    }
    blockquote {
      margin: 1em 0 1em 1.7em;
      padding-left: 1em;
      border-left: 2px solid #e6e6e6;
      color: #606060;
    }
    code {
      font-family: Menlo, Monaco, 'Lucida Console', Consolas, monospace;
      font-size: 85%;
      margin: 0;
    }
    pre {
      margin: 1em 0;
      overflow: auto;
    }
    pre code {
      padding: 0;
      overflow: visible;
      overflow-wrap: normal;
    }
    .sourceCode {
     background-color: transparent;
     overflow: visible;
    }
    hr {
      background-color: #1a1a1a;
      border: none;
      height: 1px;
      margin: 1em 0;
    }
    table {
      margin: 1em 0;
      border-collapse: collapse;
      width: 100%;
      overflow-x: auto;
      display: block;
      font-variant-numeric: lining-nums tabular-nums;
    }
    table caption {
      margin-bottom: 0.75em;
    }
    tbody {
      margin-top: 0.5em;
      border-top: 1px solid #1a1a1a;
      border-bottom: 1px solid #1a1a1a;
    }
    th {
      border-top: 1px solid #1a1a1a;
      padding: 0.25em 0.5em 0.25em 0.5em;
    }
    td {
      padding: 0.125em 0.5em 0.25em 0.5em;
    }
    header {
      margin-bottom: 4em;
      text-align: center;
    }
    #TOC li {
      list-style: none;
    }
    #TOC ul {
      padding-left: 1.3em;
    }
    #TOC > ul {
      padding-left: 0;
    }
    #TOC a:not(:hover) {
      text-decoration: none;
    }
    code{white-space: pre-wrap;}
    span.smallcaps{font-variant: small-caps;}
    span.underline{text-decoration: underline;}
    div.column{display: inline-block; vertical-align: top; width: 50%;}
    div.hanging-indent{margin-left: 1.5em; text-indent: -1.5em;}
    ul.task-list{list-style: none;}
    .display.math{display: block; text-align: center; margin: 0.5rem auto;}
  </style>
  <!--[if lt IE 9]>
    <script src="//cdnjs.cloudflare.com/ajax/libs/html5shiv/3.7.3/html5shiv-printshiv.min.js"></script>
  <![endif]-->
</head>
<body>
<h1 id="chp:Get_started_A3D">Getting started with Anura3D</h1>
<p><em>Authors: Alba Yerro; Alexander Rohe; James Fern; Francesca
Ceccato; Luis E. Zambrano-Cruzatty</em></p>
<p>is a software tool for numerical analysis of geotechnical problems
developed by the Anura3D MPM Research Community and distributed as
open-source code programmed using Fortran. This software is a 2D/3D
implementation of the material point method (MPM) and it is used for
simulating the physics involved in soil-water-structure interaction and
large deformation problems. There is no warranty or liability in any
sense for the use of the provided software or results (see "Copyright
and Liability Anura3D" at the beginning of this document). The list of
implemented and under development features is provided in Table <a
href="#tab:AnuraFeatures" data-reference-type="ref"
data-reference="tab:AnuraFeatures">[tab:AnuraFeatures]</a>.</p>
<p>This chapter explains how to get started with . First, the software
required to interface the code and the process to compile it are
explained in SectionÂ <a href="#chp:Compilation"
data-reference-type="ref" data-reference="chp:Compilation">1.2</a>. the
basis to perform a numerical simulation (SectionÂ <a
href="#chp:introduction_numericalcalculation" data-reference-type="ref"
data-reference="chp:introduction_numericalcalculation">1.1</a>).
Subsequently, the installation instructions for both pre- and
post-processing osftware are presented in SectionsÂ <a
href="#chp:installation_gid" data-reference-type="ref"
data-reference="chp:installation_gid">1.3</a> and <a
href="#chp:installation_paraview" data-reference-type="ref"
data-reference="chp:installation_paraview">1.4</a>. In both cases, the
use of third-party software is required.</p>
<h2 id="chp:introduction_numericalcalculation">Calculation process with
Anura3D</h2>
<p>The process to perform a numerical simulation consists of three parts
as follows.</p>
<ul>
<li><p>Creating input data with the GiD software
(pre-processing)</p></li>
<li><p>Performing calculation with the software (compiled
executable)</p></li>
<li><p>Visualisation of results with the ParaView software
(post-processing)</p></li>
</ul>
<p>A schematic description of this procedure is presented in FigureÂ <a
href="#fig:procedure" data-reference-type="ref"
data-reference="fig:procedure">1.1</a>, and each step is explained below
in this chapter.</p>
<figure>
<img src="figures/get_started/structure.png" id="fig:procedure"
alt="Procedure for performing a numerical simulation with including pre- and post-processing." />
<figcaption aria-hidden="true">Procedure for performing a numerical
simulation with including pre- and post-processing.</figcaption>
</figure>
<h3 id="chp:introduction_gid">Creating input data</h3>
<p>requires two input files â€“ the <em>GOM</em> file and the <em>CPS</em>
file. Both files can be generated with the GiD pre-processing software
(the installation instructions of GiD are given in SectionÂ <a
href="#chp:installation_gid" data-reference-type="ref"
data-reference="chp:installation_gid">1.3</a>). Both files are text
files (ASCII), which can be modified manually by opening them in a text
editor and changing the text. This is typically done for parametric
analyses for which the value of a specific parameter is changed.</p>
<p><strong>Definition of problem: <em>GOM</em> file</strong><br />
The <em>GOM</em> file describes the geometry of the problem, the
material data sets, initial and boundary conditions, loading conditions,
excavation phases, contact properties, number of material points, and
computational mesh. When a model is created, GiD writes all information
into the <em>GOM</em> file.</p>
<p><strong>Definition of calculation data: <em>CPS</em>
file</strong><br />
The <em>CPS</em> file describes the calculation data such as the
computation method, calculation time step data, gravity data, load
multipliers, quasi-static convergence, damping, strain smoothing, output
data, etc. Unlike the <em>GOM</em> file, a <em>CPS</em> file is required
for each calculations phase. GiD is used to define the initial
<em>CPS</em> file, whilst the subsequent CPS files are generated at the
end of each calculation phase.</p>
<p>Additionally, utilizes the UMAT format for the use of constitutive
models, which are interfaced as dynamic link libraries (DLL files).</p>
<h3 id="chp:calculation">Performing calculation</h3>
<p>is a stand-alone programme which can be executed from the Windows
command line or by running the <code>calculate.bat</code> file in the
project folder <code>projectname.A3D</code>. The process to compile the
code is explained in SectionÂ <a href="#chp:Compilation"
data-reference-type="ref" data-reference="chp:Compilation">1.2</a>.</p>
<h3 id="chp:introduction_paraview">Visualisation of results</h3>
<p>creates results by writing several output files (FigureÂ <a
href="#fig:procedure" data-reference-type="ref"
data-reference="fig:procedure">1.1</a>). These files have to be treated
differently depending on the file type.</p>
<p><strong>VTK files</strong><br />
stores most of the output information in a set of files with
<em>VTK</em> extension. The ParaView post-processing software is
recommended to visualise the results stored in those output files (the
installation instructions of GiD are given in SectionÂ <a
href="#chp:installation_paraview" data-reference-type="ref"
data-reference="chp:installation_paraview">1.4</a>). There are four
different types of <em>VTK</em> files depending on the type of data
stored in them, and are as follows.</p>
<ul>
<li><p><code>projectname_MeshData_SSSTTTTTT.VTK</code></p></li>
<li><p><code>projectname_MPScalar_SSSTTTTTT.VTK</code></p></li>
<li><p><code>projectname_MPVector_SSSTTTTTT.VTK</code></p></li>
<li><p><code>projectname_MPTensor_SSSTTTTTT.VTK</code></p></li>
</ul>
<p>where <code>projectname</code> is the user-defined name of the
project and <code>SSS</code> and <code>TTTTTT</code> are the
automatically assigned calculation step and time step numbers,
respectively. The variables of the VTK files are listed in <a
href="#fig:vtkcomponents" data-reference-type="ref"
data-reference="fig:vtkcomponents">1.2</a>.</p>
<figure>
<img src="figures/get_started/vtk_components.png" id="fig:vtkcomponents"
alt="Scalar, vector and tensor components in the VTK files." />
<figcaption aria-hidden="true">Scalar, vector and tensor components in
the VTK files.</figcaption>
</figure>
<p>The mesh data, such as the mesh location and active elements, is
stored in <code>MeshData</code>. The material point data is stored
in:</p>
<ul>
<li><p><code>MPScalar</code>: collects all scalar quantities such as
material point number, pore water pressure, mean and deviatoric stress,
etc.</p></li>
<li><p><code>MPVector</code>: collects all vector quantities such as
velocity, displacement, etc. The components of the vector are <span
class="math display">(<em>X</em>,<em>Y</em>,<em>Z</em>)</span> in global
coordinate system. For 2D analysis the third component (Z) is
zero.</p></li>
<li><p><code>MPTensor</code>: collects tensorial quantities such as
stress and strain. The tensor has 9 components, that ParaView enumerate
from 0 to 8 starting from the top left corner of the matrix, as
indicated in Figure <a href="#fig:sigma" data-reference-type="ref"
data-reference="fig:sigma">1.3</a>.</p></li>
</ul>
<figure>
<img src="figures/get_started/sigma.png" id="fig:sigma"
alt="Components of the stress tensor in 2D and 3D in Paraview." />
<figcaption aria-hidden="true">Components of the stress tensor in 2D and
3D in Paraview.</figcaption>
</figure>
<p><strong>Other output files</strong><br />
Any text editor or spreadsheet software can be used to visualise the
other output files such as the files <em>*.PAR</em> and <em>*.ENG</em>).
The <em>PAR</em> file stores data from a given material point, which has
to be specified in the <em>CPS</em> file,
<code>$$OUTPUT_MATERIAL_POINTS</code>. The <em>ENG</em> files gives the
values of kinetic energy, internal work of the system and time step
information. ChapterÂ <a href="#chp:oedometer_PAR"
data-reference-type="ref"
data-reference="chp:oedometer_PAR">[chp:oedometer_PAR]</a> explains how
to create and read text output files.</p>
<h2 id="chp:Compilation">Compiling Anura3D</h2>
<p>Before performing any simulation with , it is required to compile the
code and create an executable file.</p>
<h3 id="ch:Prerequisites">Prerequisites</h3>
<p>is written in Fortran language and requires a text editor and a
compiler to visualize the code and create the executable. The current
version (<em>Anura3D 2021- Centro</em>) is supported only on Windows
operating systems and requires Visual Studio (VS) and a Fortran
Compiler, distributed in the oneAPI package (Base + HPC Toolkits). Since
VS is a dependency for the oneAPI software, not all combinations of VS
and oneAPI are compatible. Check the compatibility requirements using
this <a
href="https://software.intel.com/content/www/us/en/develop/articles/intel-compilers-compatibility-with-microsoft-visual-studio-and-xcode.html">link</a>.
Make sure to include the Intel oneAPI Math Kernel Library (oneMKL),
during the installation of the Intel oneAPI Base Toolkit.</p>
<p>The <a
href="https://visualstudio.microsoft.com/vs/older-downloads/">VS
Community version 2017</a> is recommended because it is freely
distributed. Similarly, the <a
href="https://software.intel.com/content/www/us/en/develop/tools/oneapi/base-toolkit/download.html">oneAPI
release</a> is suggested. Intel offers academic licenses, provided an
active <em>.edu</em> email address. Visit the sites shown bellow to
download VS Community 2017 and the oneAPI (base and high performance
computing toolkit) release.</p>
<pre style="website"><code></code></pre>
<pre style="website"><code></code></pre>
<pre style="website"><code></code></pre>
<p>The following steps are recommended for the successful installation
of VS and oneAPI.</p>
<ol>
<li><p>Check that the minimum hardware requirements for VS and oneAPI
are fulfilled.</p></li>
<li><p>Download and <strong>install VS first</strong>.</p></li>
<li><p>When installing VS version 2017, the user is prompt to select
custom <em>workloads</em>. Select <em>"Desktop development with
C++"</em> as shown in Figure <a href="#fig:Installing_visual_1"
data-reference-type="ref"
data-reference="fig:Installing_visual_1">1.4</a>.</p>
<figure>
<img src="figures/get_started/Visual_install_1.png"
id="fig:Installing_visual_1"
alt="Visual Studio installer- Workload tab." />
<figcaption aria-hidden="true">Visual Studio installer- Workload
tab.</figcaption>
</figure></li>
<li><p>For different versions of VS the corresponding C++ components
must be installed. Consult <a
href="https://software.intel.com/content/www/us/en/develop/articles/intel-parallel-studio-xe-compilers-required-microsoft-visual-studio.html">this
siteâ€™s information</a> to get help.</p></li>
<li><p>Continue with the installation process following the instructions
provided in the VS installer.</p></li>
<li><p>Download and execute the installation file for the oneAPI (base
and high performance computing toolkit). Check that oneAPI is compatible
with the previously installed VS version.</p></li>
<li><p>Depending on the oneAPI version, the installation manager will
indicate if VS was installed successfully. If that is not the case,
instructions are provided by the oneAPI installation manager.</p></li>
<li><p>In case VS was installed successfully, proceed to install oneAPI
following the instructions on the screen.</p></li>
<li><p>Once the installation is completed, open a new project in VS as
shown in Figure <a href="#fig:Opening_Visual" data-reference-type="ref"
data-reference="fig:Opening_Visual">1.5</a>.</p>
<figure>
<img src="figures/get_started/Visual_open_1.png" id="fig:Opening_Visual"
alt="Visual Studio 2017: Creating a new project." />
<figcaption aria-hidden="true">Visual Studio 2017: Creating a new
project.</figcaption>
</figure></li>
<li><p>Select <em>Console application</em> under the <em>Intel(R) Visual
Fortran</em> drop-down list as it is shown in figure <a
href="#fig:Opening_Visual2" data-reference-type="ref"
data-reference="fig:Opening_Visual2">1.6</a>. If you can see the options
displayed in Figure <a href="#fig:Opening_Visual2"
data-reference-type="ref" data-reference="fig:Opening_Visual2">1.6</a>,
the installation of VS and oneAPI is successful, and they are integrated
correctly.</p>
<figure>
<img src="figures/get_started/Visual_open_2.png"
id="fig:Opening_Visual2"
alt="If Visual Studio 2017 and Intel Parallel Studio XE 2019 are integrated correctly this option should be available." />
<figcaption aria-hidden="true">If Visual Studio 2017 and Intel Parallel
Studio XE 2019 are integrated correctly this option should be
available.</figcaption>
</figure></li>
</ol>
<h3 id="ch:compilation">Compiling Anura3D</h3>
<p>Once the installation of VS and oneAPI is completed, the code can be
compiled. The following steps show how to build the code and its
included constitutive models.</p>
<ol>
<li><p>Navigate the code folder to the <code>".../Anura3D/VS"</code>
folder.</p></li>
<li><p>Find and double click on the <code>DynamicMPM.sln</code>
file.</p></li>
<li><p>VS should initialize and show the screen observed in Figure <a
href="#fig:Anura3D_code" data-reference-type="ref"
data-reference="fig:Anura3D_code">1.7</a>.</p>
<figure>
<img src="figures/get_started/Anura3D_code.png" id="fig:Anura3D_code"
alt="Anura3D code in Visual Basic 2017. To compile the code click on the Build menu." />
<figcaption aria-hidden="true">Anura3D code in Visual Basic 2017. To
compile the code click on the Build menu.</figcaption>
</figure></li>
<li><p>Click on the <em>Build</em> menu (Figure <a
href="#fig:Anura3D_code" data-reference-type="ref"
data-reference="fig:Anura3D_code">1.7</a>).</p></li>
<li><p>Click on <em>Build Solution</em> (Figure <a
href="#fig:Anura3D_build" data-reference-type="ref"
data-reference="fig:Anura3D_build">1.8</a>). This will compile the
Anura3D executable together with the consitutive models (DLL files).</p>
<figure>
<img src="figures/get_started/Compile_Anura3D.png"
id="fig:Anura3D_build"
alt="The code will be compiled after clicking on Build Solution." />
<figcaption aria-hidden="true">The code will be compiled after clicking
on <em>Build Solution</em>.</figcaption>
</figure></li>
<li><p>If the compilation is completed successfully, the executable is
stored in the <code>".../Anura3D/VS/External"</code> folder.</p></li>
<li><p>The constitutive modelsâ€™ <code>DLL</code> files can be found in
the <code>".../Anura3D/VS/External/SoilModels"</code> folder.</p></li>
<li><p>For troubleshooting look at the error messages shown in the
<em>Error List</em> or the <em>Output</em> window as it is shown in
Figure <a href="#fig:Visual_Error" data-reference-type="ref"
data-reference="fig:Visual_Error">1.9</a> and direct your questions to
the forum at <a href="www.Anura3D.com">www.Anura3D.com</a> specifying
your VS and oneAPI versions with the error message displayed a the
<em>Error List</em> or <em>Output</em> window.</p>
<figure>
<img src="figures/get_started/Visual_Error.png" id="fig:Visual_Error"
alt="Error List window in Visual Studio Community 2017." />
<figcaption aria-hidden="true">Error List window in Visual Studio
Community 2017.</figcaption>
</figure></li>
</ol>
<h2 id="chp:installation_gid">Installation of GiD (pre-processor)</h2>
<p>GiD is a licensed software with free one-month license for first-time
user, and can be renewed for free up to three times. The installation
process is as follows.</p>
<h3 id="installation-instructions">Installation instructions</h3>
<ol>
<li><p>Download the installation files (i.e. v14.0.1) at</p>
<pre style="website"><code></code></pre></li>
<li><p>Check the version number and operating system, and click on the
"Download" button as shown in FigureÂ <a href="#fig:gid_installation"
data-reference-type="ref"
data-reference="fig:gid_installation">1.10</a>.</p>
<figure>
<img src="figures/get_started/gid_installation.png"
id="fig:gid_installation"
alt="Download GiD v14.0.1 installation files." />
<figcaption aria-hidden="true">Download GiD v14.0.1 installation
files.</figcaption>
</figure></li>
<li><p>Start the installation and follow the on-screen
instructions.</p></li>
<li><p>Obtain the one-month free license at:</p>
<pre style="website"><code></code></pre></li>
<li><p>Select the version number, license type, and time period as shown
in FigureÂ <a href="#fig:gid_password" data-reference-type="ref"
data-reference="fig:gid_password">1.11</a>.</p>
<figure>
<img src="figures/get_started/gid_password.png" id="fig:gid_password"
alt="Obtain one-month free password for GiD." />
<figcaption aria-hidden="true">Obtain one-month free password for
GiD.</figcaption>
</figure></li>
<li><p>Follow the instructions on the website and provide the required
information. A one-month free password will directly be provided (at the
bottom of the website).</p></li>
<li><p>Enter the password in the "Enter password window" in GiD as shown
in FigureÂ <a href="#fig:gid_enterpassword" data-reference-type="ref"
data-reference="fig:gid_enterpassword">1.12</a>.</p>
<figure>
<img src="figures/get_started/gid_enterpassword.png"
id="fig:gid_enterpassword" alt="Enter password in GiD." />
<figcaption aria-hidden="true">Enter password in GiD.</figcaption>
</figure></li>
</ol>
<p>problemtype is meant to be used with GiD v14.0.1. GiD community and
Anura3D community do not support the use of different versions.</p>
<h3 id="ch:problem_type">The problemtype</h3>
<p>The "problemtype" folder is needed to use the Software features in
the GID pre-processor (more in section <a
href="#chp:introduction_numericalcalculation" data-reference-type="ref"
data-reference="chp:introduction_numericalcalculation">1.1</a>). The
folder is partially pre-assembled and distributed with the Anura3D code.
The "problemtype" folder must have the structure shown in Figure <a
href="#fig:Problem_type_structure" data-reference-type="ref"
data-reference="fig:Problem_type_structure">1.13</a> to be completely
functional, which include the executable and other dependencies.</p>
<figure>
<img src="figures/get_started/Proble_type_structure.png"
id="fig:Problem_type_structure"
alt="&quot;Pproblemtype&quot; folder structure. The green files represent the path where the Anura3D_2021.exe and the constitutive models *.DLL files must be pasted." />
<figcaption aria-hidden="true">"Pproblemtype" folder structure. The
green files represent the path where the <em>Anura3D_2021.exe</em> and
the constitutive models <em>*.DLL</em> files must be
pasted.</figcaption>
</figure>
<p>To complete the assembling of the file and ensure its functionality
proceed with the following steps:</p>
<ol>
<li><p>Copy the executable file from
<code>".../Anura3D/VS/External/"</code> to
<code>"...Anura3D_2021.gid/exec/"</code>.</p></li>
<li><p>Copy the DLL files in
<code>"...Anura3D_2021.gid/DLL/"</code>.</p></li>
<li><p>Finally, copy the "problemtype" into the GiD installation
directory as shown in FigureÂ <a href="#fig:gid_problemtype_copy"
data-reference-type="ref"
data-reference="fig:gid_problemtype_copy">1.14</a>.</p>
<figure>
<img src="figures/get_started/problemtype.png"
id="fig:gid_problemtype_copy"
alt="Copy problemtype into GiD installation directory." />
<figcaption aria-hidden="true">Copy problemtype into GiD installation
directory.</figcaption>
</figure></li>
</ol>
<h2 id="chp:installation_paraview">Installation of ParaView
(post-processor)</h2>
<p>ParaView is an open-source software under a permissive BSD license
and is, thus, free to use with . The original ParaView software will be
used without any modifications of its source code. The following steps
have to be performed to install ParaView.</p>
<ol>
<li><p>Download the installation files of the latest supported ParaView
version (i.e. v5.0.1) at:</p>
<pre style="website"><code></code></pre></li>
<li><p>Select the version number, download type and operating system,
and click on the &lt;Download&gt; button as shown in FigureÂ <a
href="#fig:paraview_installation" data-reference-type="ref"
data-reference="fig:paraview_installation">1.15</a>.</p>
<figure>
<img src="figures/get_started/paraview_installation.png"
id="fig:paraview_installation"
alt="Download ParaView v5.0.1 installation files." />
<figcaption aria-hidden="true">Download ParaView v5.0.1 installation
files.</figcaption>
</figure></li>
<li><p>Start the installation executable and follow the on-screen
installation instructions.</p></li>
</ol>
<p>After installation ParaView is ready for use to post-process
calculation results.</p>
<p><strong>Important note for the first time use of
ParaView</strong><br />
If you use ParaView for the first time after installation, the following
changes are recommended to secure an improved visualisation of the
results.</p>
<ol>
<li><p>In the ParaView main menu, choose &lt;Edit&gt;
&lt;Settings...&gt; as indicated in FigureÂ <a
href="#fig:paraview_settings" data-reference-type="ref"
data-reference="fig:paraview_settings">1.16</a> and the "Settings"
dialogue box will open.</p>
<figure>
<img src="figures/get_started/paraview_settings.png"
id="fig:paraview_settings" alt="Change settings in ParaView." />
<figcaption aria-hidden="true">Change settings in ParaView.</figcaption>
</figure></li>
<li><p>Select the tab "Color Palette" as indicated in FigureÂ <a
href="#fig:paraview_colorpalette" data-reference-type="ref"
data-reference="fig:paraview_colorpalette">1.17</a></p></li>
<li><p>Click on &lt;Select palette to load...&gt; drop down menu and
select the option &lt;Print Background&gt; as shown in FigureÂ <a
href="#fig:paraview_colorpalette" data-reference-type="ref"
data-reference="fig:paraview_colorpalette">1.17</a>.</p></li>
<li><p>The colours should be updated. Click on &lt;OK&gt; to save the
changes.</p>
<figure>
<img src="figures/get_started/paraview_colorpalette.png"
id="fig:paraview_colorpalette"
alt="Change of &quot;Color Palette&quot; in ParaView." />
<figcaption aria-hidden="true">Change of "Color Palette" in
ParaView.</figcaption>
</figure></li>
<li><p>Choose &lt;View&gt; from the menu and select the options of the
drop down menu as indicated in FigureÂ <a href="#fig:paraview_viewmenu"
data-reference-type="ref"
data-reference="fig:paraview_viewmenu">1.18</a>.</p>
<figure>
<img src="figures/get_started/paraview_viewmenu.png"
id="fig:paraview_viewmenu"
alt="Select &quot;View&quot; options in ParaView." />
<figcaption aria-hidden="true">Select "View" options in
ParaView.</figcaption>
</figure></li>
</ol>
<p>This is a one-time action and the choices will be stored as default
for any further use of ParaView.</p>
</body>
</html>
