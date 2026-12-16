---
layout: lesson
root: .  # Is the only page that doesn't follow the pattern /:path/index.html
permalink: index.html  # Is the only page that doesn't follow the pattern /:path/index.html
---

{% include gh_variables.html %}

> ## Links 
> * [CMSDAS at LPC2027](https://indico.cern.ch/event/1731650/)
> * [EGamma shortEx github repo](https://github.com/FNALLPC/EGammaDAS)
> * [SLIDES: NEED TO UPDATE]()
> * [CMS EGamma POG docs](https://egammapog.docs.cern.ch/)
{: .callout}

> ## Prerequisites
> * Use the cmslpc computing cluster
> * Checkout git repositories (but you can do this during the session)
> * Access the grid via their CMS grid certificate. If you don't have it then follow this procedure [here](https://twiki.cern.ch/twiki/bin/view/CMSPublic/WorkBookStartingGrid#ObtainingCert)
{: .prereq}

## Goal of this exercise

During this short exercise students will learn the basics of electron and photon reconstruction in CMS. Students will gain familiarity with the fundamental components of reconstruction and identification, use common algorithms, and will be introduced to the general EGamma requirements of standard CMS analyses. This will be done using the values stored in the NanoAOD data tier and using the Coffea framework.

This exercise will introduce the participants to the reconstruction, identification and isolation of electrons and photons. In particular, we will cover:

 - The ideas of the reconstruction algorithms developed for the LHC Run-2 and Run-3
 - How to access their collection in the standard CMSSW event record
 - The electron/photon quantities used for typical selection and background rejection
 - Computation of selection efficiencies
 - Cut optimization and ROC curves
 - Use of electron/photon objects in CMS data analyses
 - Reconstruction of a Z boson mass peak from dielectron events (bonus)
 - A Z-> ee analysis exercise: reconstruction of Z from di-electrons. (bonus)

This page is mainly for planning and reference. It is okay to skim the day of.

> ## Facilitators CMSDAS LPC {{ site.year }}
> #### Lead Contact
> * [Chris Cosby](#facilitators), FNAL ([ccosby@fnal.gov](mailto:ccosby@fnal.gov))
>  
> #### All Facilitators  
> * [Suman Das Gupta](#facilitators), Saha Institute of Nuclear Physics  ([ADD EMAIL](mailto:<email>))
> * [Wesley Terrill](#facilitators), Univeristy of Buffalo ([wterrill@buffalo.edu](mailto:wterrill@buffalo.edu))
> * [Samuel Bein](#facilitators), Universität Hamburg ([ADD EMAIL](mailto:<email>)) 
> * [Grace Cummings](#facilitators), FNAL ([gcumming@fnal.gov](mailto:gcumming@fnal.gov)) 
> * [Chiara Amendola](#facilitators), Carnegie Mellon ([ADD EMAIL](mailto:<email>)) 
{: .testimonial}


## Support


> ## Mattermost Chat
> **The [EGamma Short Exercise](https://mattermost.web.cern.ch/cmsdaslpc2027/channels/shortexegamma) channel will be available once you join the [CMSDAS@LPC2027](https://mattermost.web.cern.ch/cmsdaslpc2027/channels/town-square) team. 
{: .discussion}

### Previous editions:

 - [CMSDAS 2026](https://github.com/FNALLPC/EGammaDAS/tree/2026)
 - [CMSDAS 2025](https://twiki.cern.ch/twiki/bin/view/CMS/SWGuideCMSDataAnalysisSchoolLPC2025ShortExEGamma)
 - [CMSDAS 2024](https://twiki.cern.ch/twiki/bin/view/CMS/SWGuideCMSDataAnalysisSchoolLPC2024EGammaShortExercise)
 - [CMSDAS 2023](https://twiki.cern.ch/twiki/bin/view/CMS/SWGuideCMSDataAnalysisSchoolLPC2023EGammaShortExercise)
 - [CMSDAS 2021](https://twiki.cern.ch/twiki/bin/view/CMS/SWGuideCMSDataAnalysisSchoolLPC2021EGammaExercise)
 - [CMSDAS 2020](https://twiki.cern.ch/twiki/bin/view/CMS/SWGuideCMSDataAnalysisSchoolLPC2020EGammaExercise)


{% include links.md %}

