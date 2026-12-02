---
title: Software
layout: default
group: software
description: Open-source software from the Fraser Lab - sampleworks for experimentally guided ensemble generation, the Bandicoot model-building program, qFit for multiconformer modeling, and tools for cryo-EM validation and refinement, solution scattering and modified-nucleotide detection.
---

# Software

Code from our papers lives on [GitHub](https://github.com/fraser-lab). These are the main packages.

---

## sampleworks

<div class="row">
<div class="col-sm-8">

A Python framework for integrating generative biomolecular structure models with experimental data. It guides sampling from structure predictors such as Boltz, Protenix and RosettaFold3 toward the conformational ensemble seen in experimental data, mainly X-ray electron density. Each model is wrapped so different kinds of experimental guidance can be plugged in without model-specific code.

Runs on Linux x86-64 with CUDA 12.

</div>
<div class="col-sm-4">
<ul>
<li><a href="https://github.com/prism-science/sampleworks" target="_blank" rel="noopener">GitHub</a></li>
<li><a href="https://prismscience.org/research/sampleworks-new-capabilities-for-structure-predictors" target="_blank" rel="noopener">Blog post</a></li>
<li><a href="https://doi.org/10.82153/jkxj-tw08" target="_blank" rel="noopener">Paper</a> (Chrispens <i>et al.</i>, 2026)</li>
</ul>
</div>
</div>

## Bandicoot

<div class="row">
<div class="col-sm-8">

A stand-alone fork of Coot 0.9.8.95, the macromolecular model-building program. Bandicoot keeps most of Coot 0.9's functionality and look-and-feel, with a rebuilt user interface and new features, including colouring by alternate conformation, ligand restraint generation, a PanDDA Inspect interface and live MolProbity probe-dot preview. It needs no XQuartz on macOS.

Prebuilt for macOS (Apple Silicon), Linux (x86-64) and Windows 11.

</div>
<div class="col-sm-4">
<ul>
<li><a href="https://github.com/fraser-lab/bandicoot/releases/latest/" target="_blank" rel="noopener">Latest release</a></li>
<li><a href="https://fraserlab.com/bandicoot">Website</a></li>
<li><a href="https://github.com/fraser-lab/bandicoot" target="_blank" rel="noopener">GitHub</a></li>
</ul>
</div>
</div>

## qFit

<div class="row">
<div class="col-sm-8">

Automated multiconformer modeling from X-ray and cryo-EM maps. A crystal structure averages over every conformation in the crystal; qFit searches a very large number of combinations of side-chain conformers, backbone fragments and ligand conformations to find the set that explains the density locally, and writes them out as alternate conformations. It models proteins (`qfit_protein`) and small-molecule ligands, including macrocycles and fragments (`qfit_ligand`).

Installs with mamba on Linux and macOS. The refinement scripts need Phenix.

</div>
<div class="col-sm-4">
<ul>
<li><a href="https://github.com/ExcitedStates/qfit-3.0/releases/latest/" target="_blank" rel="noopener">Latest release</a></li>
<li><a href="https://github.com/ExcitedStates/qfit-3.0" target="_blank" rel="noopener">GitHub</a></li>
<li><a href="https://doi.org/10.7554/eLife.90606.3" target="_blank" rel="noopener">Paper</a> (Wankowicz <i>et al.</i>, <i>eLife</i> 2024)</li>
</ul>
</div>
</div>

## Other software

#### EMRinger

<div class="row">
<div class="col-sm-8">

Side-chain-directed model and map validation for cryo-EM. EMRinger is now distributed with [CCTBX](https://github.com/cctbx/cctbx_project) and Phenix; this repository keeps the original scripts and the code used to make the manuscript figures, and is no longer updated.

</div>
<div class="col-sm-4">
<ul>
<li><a href="https://github.com/fraser-lab/EMRinger" target="_blank" rel="noopener">GitHub</a></li>
<li><a href="https://pubmed.ncbi.nlm.nih.gov/26280328/" target="_blank" rel="noopener">Paper</a> (Barad <i>et al.</i>, <i>Nature Methods</i> 2015)</li>
</ul>
</div>
</div>

#### qPTxM

<div class="row">
<div class="col-sm-8">

Quantification of posttranscriptional modifications: detects modified nucleotides in high-resolution cryo-EM maps. Built on CCTBX and Phenix.

</div>
<div class="col-sm-4">
<ul>
<li><a href="https://github.com/fraser-lab/qptm" target="_blank" rel="noopener">GitHub</a></li>
<li><a href="https://pubmed.ncbi.nlm.nih.gov/31989172/" target="_blank" rel="noopener">Paper</a> (Stojković <i>et al.</i>, <i>Nucleic Acids Research</i> 2020)</li>
</ul>
</div>
</div>

#### Solution scattering

<div class="row">
<div class="col-sm-8">

Analysis of solution X-ray scattering data, focused on time-resolved and temperature-jump experiments.

</div>
<div class="col-sm-4">
<ul>
<li><a href="https://github.com/fraser-lab/solution_scattering" target="_blank" rel="noopener">GitHub</a></li>
<li><a href="https://pubmed.ncbi.nlm.nih.gov/31527847/" target="_blank" rel="noopener">Paper</a> (Thompson <i>et al.</i>, <i>Nature Chemistry</i> 2019)</li>
</ul>
</div>
</div>

#### Rosetta EM refinement

<div class="row">
<div class="col-sm-8">

Scripts for running local and global refinement of models into cryo-EM maps with Rosetta.

</div>
<div class="col-sm-4">
<ul>
<li><a href="https://github.com/fraser-lab/ROSETTA_EM_REFINEMENT" target="_blank" rel="noopener">GitHub</a></li>
</ul>
</div>
</div>

#### PLUMED EM MD

<div class="row">
<div class="col-sm-8">

Scripts that simplify setting up and running [PLUMED EM](https://doi.org/10.1016/j.bpj.2018.02.028) molecular dynamics simulations.

</div>
<div class="col-sm-4">
<ul>
<li><a href="https://github.com/fraser-lab/plumed_em_md" target="_blank" rel="noopener">GitHub</a></li>
<li><a href="https://pubmed.ncbi.nlm.nih.gov/31072936/" target="_blank" rel="noopener">Paper</a> (Eshun-Wilson <i>et al.</i>, <i>PNAS</i> 2019)</li>
</ul>
</div>
</div>
