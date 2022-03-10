<!DOCTYPE html>
<html xmlns="http://www.w3.org/1999/xhtml" lang="" xml:lang="">
<head>
  <meta charset="utf-8" />
  <meta name="generator" content="pandoc" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0, user-scalable=yes" />
  <title>chp_introduction</title>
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
<p><strong>Complementary reading:</strong> <span class="citation"
data-cites="Fern2019"></span> Fern E.J., Rohe A., Soga K., Alonso E.E.
(2019) The Material Point Method for Geotechnical Engineering â€“ A
Practical Guide. CRC Press, London.</p>
<p><img src="figures/MPMbookCoverPage" alt="image" /></p>
<h1 id="chp:introduction">Introduction</h1>
<p><em>Authors: Alba Yerro; Alexander Rohe; James Fern; Francesca
Ceccato; Veronica Girardi</em></p>
<h2 id="chp:trainingcourse">Large deformations and soilâ€“waterâ€“structure
interaction</h2>
<div class="wrapfigure">
<p><span>r</span><span>0.4</span> <img
src="figures/introduction/dike_failure.png" alt="image" /> <img
src="figures/introduction/internal_erosion.jpg" alt="image" /> <span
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