Welcome to the dcs-gap-spinua wiki!

# Integrating SAR interferometry and GNSS for studying tectonic processes in Indonesia

## ABSTRACT:
In the present document, we illustrate the results of a feasibility analysis aimed at the porting of SPINUA processing chain in the ESA Geohazards Exploitation Platform (GEP).
SPINUA (Stable Point INterferometry even over Un-urbanized Areas) technique is a joint effort of GAP, the Remote Sensing Group of the Department of Physics of Politecnico di Bari and the CNR-ISSIA institute of Bari, Italy; it allows multi-temporal processing of SAR data for the generation of displacement maps for the monitoring of several geohazards related to landslides, earthquakes, subsidence phenomena or single building instabilities.
The study presented here required several interactions (including opening of some tickets) with GEP technical support for the installation of the Cloud Developer Sandbox where SPINUA integration tests will be carried out. 
It was also necessary to analyse in detail all the main SPINUA processing modules with the aim to identify for each of them hardware and software requirements. Particular effort was devoted to software reuse. More specifically, where possible, SPINUA modules were replaced with software already available in the GEP.
Moreover, security and SPINUA rights were also taken into account in the present analysis.
The result of this activity shows that the following software must be available in order to perform a successful porting of SPINUA: SNAP, DORIS, Matlab, gcc and a bash script interpreter. According to the interactions with GEP technical support, the major issue is related to the need to run Matlab code in the Cloud Developer Sandbox. A possible workaround has been proposed and positively evaluated by the GEP technical support.

The work described in this report was done under ESA contract. Responsibility for the contents resides in the author or organisation that prepared it.

Names of authors:

DIF – Maria Teresa Chiaradia, Khalid Tijani, Raffaele Nutricato, Alberto Morea, Davide Oscar Nitti
CNR-ISSIA – Fabio Bovenga
