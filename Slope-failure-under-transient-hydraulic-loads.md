_Authors: Veronica Girardi; Gaia Di Carluccio; Francesca Ceccato; Alba Yerro_

In this tutorial, two typical macro-instabilities of water retaining geostructures are simulated with the two-phase formulation for unsaturated soils of Anura3D.
The first mechanism, reported in Figure 1(a), is induced by a rapid draw-down, controlled by a transient total hydraulic head condition applied on the slope boundary.
The second mechanism, reported in Figure 1(b), is triggered by a combination of high saturation of the slope body with an intense rainfall. In this case, rainfall and potential seepage face boundary conditions are applied on the slope.

Both cases are simulated in 2D-plane strain conditions. 
The $K_0$-procedure is used to expedite convergence during the first load step, where gravity is applied and quasi-static conditions considered. 
The $K_0$-procedure, when working with a problem in which the two-phase formulation for unsaturated soils is adopted, requires the user to specify:
* an initial soil surface
* an initial phreatic surface

The initial soil surface is selected by the user, after creating the slope geometry in GID. Whereas, the initial phreatic surface can be specified with one of two available methodologies: sketched by the user while creating the geometry in GID or assigned from an external file, which specifies the coordinates of two or more points associated to the phreatic surface location. 
It is also possible to initialize stresses using an input file in text format as explained in Section ??.
After initialization, the two problems under analysis are modelled in fully dynamic conditions, applying respective hydraulic boundary conditions. Hence, failure and post-failure behaviors can be captured.

This tutorial demonstrates the use of

* two phase formulation for unsaturated soil;
* transient hydraulic boundary conditions (total head, rainfall and seepage face);
* stress initialization using $K_0$-procedure with the user-specified initial soil and phreatic surfaces. The latter can be either specified in the GID preprocessor or assigned considering an external file.
* Stress initialization by mean of an external text file.


<figure style="text-align: center;" id="fig:unsatslope_dimensions">
    <img src="figures/unsat_slopes/UnsatSlopesGeometry.png" style="width: 300px;" alt="Figure">
    <figcaption class="caption"></figcaption>
</figure>

**Figure 12.1**: Problem definition for failure of unsaturated slopes. Two mechanisms are analysed: an instability induced by rapid draw-down (a) and one triggered by the combination of high saturation and rainfall (b).


## Problem definition

The slope geometry and the dimensions of the problem are given in Figure \ref{fig:unsatslope_dimensions}. The soil is modelled with the Mohr-Coulomb model and a linear SWRC with the properties given in Table \ref{tab:unsatslope_materialparameters}.

<table>
<caption>Material parameters </caption>
<tbody>
<tr class="odd">
<td style="text-align: left;"><strong>Material type</strong></td>
<td style="text-align: center;"> unsaturated material - 2-phase with suction effects</td>
</tr>
<td style="text-align: left;"><strong>initial porosity [-]</strong></td>
<td style="text-align: center;"> 0.4</td>
</tr>
<td style="text-align: left;"><strong>density solid [kg/m^3]</strong></td>
<td style="text-align: center;"> 2650</td>
</tr>
<td style="text-align: left;"><strong>density liquid [kg/m^3]  </strong></td>
<td style="text-align: center;"> 1000 </td>
</tr>
	<td style="text-align: left;"><strong>intrinsic permeability liquid [m^2] </strong></td>
     <td style="text-align: center;"> 6e-12 </td>
</tr>
	<td style="text-align: left;"><strong>Bulk modulus liquid [kPa] </strong></td>
	<td style="text-align: center;"> 60000</td>
</tr>
	<td style="text-align: left;"><strong>dynamic viscosity liquid [kPa s] </strong></td>
	<td style="text-align: center;"> 1e-6 </td>
</tr>
	<td style="text-align: left;"><strong>K_0- value [-] </strong></td>
	<td style="text-align: center;"> 0.5 </td>
</tr>
	<td style="text-align: left;"><strong>material model solid  </strong></td>
	<td style="text-align: center;">  Mohr-Coulomb
</tr>
	<td style="text-align: left;"><strong> effective Poisson ratio [-] </strong></td>
	<td style="text-align: center;">  0.3 </td>
</tr>
	<td style="text-align: left;"><strong>effective Young modulus [kPa]  </strong></td>
	<td style="text-align: center;">  30000 </td>
</tr>
	<td style="text-align: left;"><strong>effective cohesion [kPa] </strong></td>
	<td style="text-align: center;">  1 </td>
</tr>
	<td style="text-align: left;"><strong>effective friction angle [deg]  </strong></td>
	<td style="text-align: center;">27 </td>
</tr>
	<td style="text-align: left;"><strong>dilatancy angle [deg] </strong></td>
	<td style="text-align: center;">  0.0 </td>
</tr>
	<td style="text-align: left;"><strong>tensile strength [kPa] </strong></td>
	<td style="text-align: center;">  0.0 </td>
</tr>
	<td style="text-align: left;"><strong>liquid retention curve </strong></td>
	<td style="text-align: center;">  linear </td>
</tr>
	<td style="text-align: left;"><strong>linear coefficient [1/kPa] </strong></td>
	<td style="text-align: center;">  4e-4 </td>
</tr>
	<td style="text-align: left;"><strong>hydraulic conductivity curve </strong></td>
	<td style="text-align: center;">  constant </td>
</tr>	


%========================================================================================================
\section{Rapid Drawdown}
%\Large{\textbf{Rapid Drawdown}}
\label{chp:rapid_Drdown}
%========================================================================================================

%========================================================================================================
\subsection{Creating input data}
\label{chp:unsatslope_problemdefinition}
%========================================================================================================
The geometry, discretization, material properties, and all other input parameters will be defined using the GiD pre-pocessor. 
This follows a similar procedure as described in Section \ref{chp:oedometer_problemdefinition}. Here only the differences with respect to previous examples will be highlighted.