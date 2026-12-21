---
layout: post
comments: true
title: "What can junk transcripts outside segmented cells in spatial transcriptomics data can tell us about neurons in Alzheimer's disease?"
author: Prof. Jean Fan and various AI agents
tags: [spatial transcriptomics, AI]
---

## Forward

Disclosure: These analyses were done by various AI agents with prompting by Prof. Fan. This blog post was drafted by various AI agents from an outline by Prof. Fan and compiled then edited by Prof. Fan.

Every year, I give my students (and myself) a mini lab sabbatical in order to have the time, space, and permission to pursue endeavors outside of regular work/studies and explore in a self-guided manner. In order to better advise my PhD students, this lab sabbatical, I am gaining more experience using AI agents to assist in our research. 

The promise of AI agents is palpable: I was able to do the following analyses in a matter of hours rather than weeks. My agents were technically capable, tireless, and always willing to follow through. They conducted literature searches, wrote code, made (way too many) figures, and drafted this blog post (which had to be trimmed substantially to avoid describing all the boring dead-end explorations). But in the end, I still hit an insurmountable roadblock: lack of data. 

Here is a spatial transcriptomics analysis we did on "junk" transcripts detected outside segmented cells to find disruptions in subcellular transport of CAMK2A mRNA to dendrites *may* impact excitatory neurons in Alzheimer's disease. 

---

## Introduction

Imaging-based spatial transcriptomics technologies like MERFISH give us the location of individual RNA molecules in a tissue. That is molecular resolution! And yet, most analysis methods begin by throwing much of that resolution away: molecules are aggregated into segmented cells to build a cell-by-gene count matrix, and that matrix becomes the basis for nearly every downstream analysis, from clustering to differential expression.

As we noted in [Velazquez et al.](https://doi.org/10.1371/journal.pcbi.1014845), how we choose to represent the data, whether as a count matrix or as an image tensor, impacts the insights we can derive from it. If an AI model only ever sees the count matrix, whatever it learns is bounded by the information that survived that encoding. Subcellular organization is one of the first casualties.

Likewise, [Salas et al.](https://www.biorxiv.org/content/10.64898/2025.12.07.692889v1) recently found that roughly 40% of transcripts in imaging-based spatial transcriptomics datasets remain unassigned to any segmented cell so they are treated as 'junk' and ignored. If we throw those transcripts away, then of course any biological insight they carry will remain overlooked.

Neurons are a particularly interesting case. They are highly polarized cells, and their RNAs are not uniformly distributed. In [Wang et al.](https://www.biorxiv.org/content/10.1101/2020.12.07.414060v1), we used MERFISH to map thousands of RNA species inside individual neurons and found distinct transcriptome compositions in somata, dendrites, and axons. This organization is functionally important: localizing mRNAs to dendrites and axons lets neurons translate proteins locally at synapses, which in turn shapes synaptic function and plasticity.

Cell segmentation, however, mostly captures the soma. So a lot of the RNA sitting in dendrites and axons should end up among those "unassigned" transcripts. In this blog post, I explore whether we can use these unassigned 'junk' transcripts to learn something about neurite RNA localization, and whether that localization differs between a healthy brain and an Alzheimer's disease (AD) brain.

## Are there patterns in the RNA outside segmented cells?

First, we needed to establish that the RNA outside segmented cells is not just noise. I downloaded a [publicly available Vizgen MERFISH dataset of a healthy human brain](https://info.vizgen.com/access-to-merfish-2.0-data-release?submissionGuid=847bec52-a8ce-4c1c-ae3f-6c9015194010) and, for each of the 815 genes on the panel, computed the fraction of its transcripts that were not assigned to any segmented cell.

<img src="/assets/blog/unassigned-transcripts-camk2a-alzheimers/fig1_fraction_outside_sorted_barplot.png" width="100%">

The panel also includes 85 "blank" probes, which do not target any real transcript and therefore provide a convenient noise reference. Blank probes have a median of 34% of their detections outside segmented cells, which roughly reflects how much of the imaged tissue lies outside segmented somata by area. Real genes, by contrast, span from about 10% to 75% outside, with about two thirds of genes above the blank-probe baseline. Some genes are clearly kept inside cells; others are clearly enriched outside.

At the very top of the list is *CAMK2A*, with 74.5% of its transcripts outside segmented cells. *CAMK2A* is about as close to a "gold standard" dendritically localized mRNA as it gets: it is abundant in neuronal dendrites, and its dendritic localization and local translation are needed for long-lasting synaptic plasticity and memory. So the unassigned transcripts are not just junk, and at least some of them are behaving the way we would expect dendritic RNA to behave.

This motivated the next question: could we use these unassigned transcripts to look for *differences* in dendritic and axonal RNA localization in neurons between health and disease? To find out, we downloaded a second [publicly available Vizgen MERFISH dataset, this time of an AD brain](https://info.vizgen.com/1000-plex-showcase?submissionGuid=4185c586-ccd3-410e-a11d-3dadd4b041e2).

## Assigning unassigned transcripts and identifying cell types

To look for trends in neurons, we needed to do two things: figure out which cells the unassigned transcripts most likely belong to, and identify cell types like excitatory and inhibitory neurons consistently across the two datasets. 

The assignment algorithm is intentionally simple/greedy. I prompted my AI agents to write a script to assign every transcript to the nearest cell. So for every transcript, we find the nearest segmented cell boundary in the same z-plane, up to 15 µm away, and record the distance to that boundary (0 if the transcript is inside the cell). We then bin these distances in 1 µm increments. Because each 1 µm band around a soma covers a different amount of tissue, and the band area shrinks with distance (few points in tissue are 10+ µm from every soma), we also estimate the area of each distance band using millions of uniformly random probe points assigned in the same way. Dividing counts by area gives us a transcript density at each distance from the soma, for each gene and each cell type.

To identify cell types, I prompted my AI agents to write a script to restrict both datasets to the 815 genes they share, integrated them with Harmony to correct for dataset-specific technical differences, and clustered all ~265,000 cells (147,394 healthy and 117,656 AD) together. This gives us a single set of cell-type labels that means the same thing in both brains, which matters because differences in cell-type annotation could otherwise masquerade as differences in RNA localization.

<img src="/assets/blog/unassigned-transcripts-camk2a-alzheimers/fig2_harmony_integration_summary.png" width="100%">

Before Harmony, the two datasets separate in the UMAP; afterwards, they overlap within each cell type. Marker genes look consistent across datasets for each cell type, and the cell types form sensible spatial patterns in both tissues, such as white matter rich in oligodendrocytes.

Because this is imaging data, we can also simply *look* at these cells and transcripts. Here, we are overlaying the cell segmentations colored by cell type with dendritically (circles) and axonally (triangles) localized transcripts, with all other transcripts in grey.

<img src="/assets/blog/unassigned-transcripts-camk2a-alzheimers/fig3_AD_outlines_with_neurite_transcripts.png" width="100%">

And indeed, if you zoom in, transcripts outside of segmented cells are not randomly scattered. Their densities around neurons seem to form the shapes of proximal dendrites and axons extending away from the somata.

## Comparing unassigned 'junk' transcript trends between healthy and AD

Now we can ask: for a given gene, around a given cell type, how does transcript density change with distance from the soma, and does that relationship differ between healthy and AD? To make the comparison fair across genes with very different expression levels, we plot density relative to the density inside the soma.

<img src="/assets/blog/unassigned-transcripts-camk2a-alzheimers/fig4_selected_gene_profiles_by_celltype.png" width="100%">

*CAMK2A* in excitatory neurons shows an interesting pattern. In the healthy brain, its density falls off gradually as we move away from the soma, from about 0.67 of the inside density just outside the boundary to 0.44 by 14 µm. That is what we would expect if *CAMK2A* mRNA is being carried out into proximal dendrites. In the AD brain, the density drops more sharply at the soma edge (to about 0.5) and then stays flat. The soma-proximal gradient is essentially gone (log2 ratio of density at 0–3 µm vs. 10–15 µm: 0.48 in healthy vs. 0.06 in AD).

This pattern is not the same for other genes in excitatory neurons:
- *CAMK2B*, a closely related gene, keeps its gradient.
- *GRIN2B*, another dendritically localized mRNA, keeps its gradient.
- *MAPT*, an axonally localized mRNA, has nearly overlapping profiles in healthy and AD.
- *SLC17A7*, a known soma-localized excitatory neuron marker, also keeps its shape.

The same trend is also not seen around astrocytes, where *AQP4*, *APOE*, *IL17D*, *FGFR3* and *ITPKB* have very similar profiles in both brains. That reassures us that the approach gives consistent answers when we don't expect a change. In inhibitory neurons, *GAD1*, *TIMP2* and *GRIN2B* are similar between healthy and AD. 

We can also visually inspect these genes to appreciate the differences in their spatial distribution.

<img src="/assets/blog/unassigned-transcripts-camk2a-alzheimers/fig5_CAMK2A_tissue.png" width="100%">

<img src="/assets/blog/unassigned-transcripts-camk2a-alzheimers/fig5_SLC17A7_tissue.png" width="100%">


## What is known about *CAMK2A* in AD?

*CAMK2A* encodes CaMKIIα, a kinase central to synaptic plasticity and memory. In healthy neurons, *CAMK2A* mRNA is transported into dendrites, where it is translated locally in response to synaptic activity, and disrupting this dendritic localization impairs late-phase plasticity and memory consolidation ([Miller et al., 2002](https://doi.org/10.1016/S0896-6273%2802%2900978-9)).

In AD, several lines of evidence point to a disruption of CaMKIIα in dendrites:
- In postmortem hippocampus from people with mild cognitive impairment and AD, [Reese et al. (2011)](https://doi.org/10.1111/j.1471-4159.2011.07447.x) found that the phosphorylated (active) Ca2+/calmodulin-dependent protein kinase-α (ie. CaMKII protein) was redistributed from dendrites to cell bodies.
- Reviewing this literature, [Ghosh and Giese (2015)](https://doi.org/10.1186/s13041-015-0166-2) suggested that such a shift moves CaMKII activity from the synapse to the soma, contributing to synaptic deficits and impaired memory.
- In mouse models of AD, [Meyer-Luehmann et al. (2009)](https://doi.org/10.1523/JNEUROSCI.1948-09.2009) used a reporter built from the *CAMK2A* untranslated regions that direct dendritic translocation and activity-dependent translation. Neurons and dendritic segments near amyloid plaques showed reduced reporter signal. Since CAMKIIα mRNA is transported to the dendrite and locally translated in an activity-dependent manner, this indicates that neuronal activity in dendritic segments in the vicinity of a plaque is decreased and suggests that dendritic mRNA translocation would also be decreased in AD. 

Keep in mind that much of what is known is with regards to the CaMKIIα protein. Still, our mRNA analysis of the *CAMK2A* gene is at least consistent with what is known.

## What else could explain this?

Of course, this is one AD brain and one healthy brain so we would not want to over-interpret it. 

There are limitations to the existing analysis:

- **Transcript assignment:** We have a very crude way of assigning transcripts to cells based on distance, which may work for transcripts within very proximal neuropil but will not be accurate for distal ones.
- **Segmentation:** The datasets were segmented separately, possibly with different settings. If somata are drawn larger or smaller in one dataset, that alone could shift where the "soma edge" falls and change the shape of these profiles.

Additional analyses with more datasets are also needed to rule out potential technical confounders:

- **Detection sensitivity:** The two datasets were profiled with different gene panels and different versions of MERFISH. The AD dataset was profiled using MERFISH 1.0 and the healthy dataset was profiled using MERFISH 2.0. As such the AD dataset detects fewer *CAMK2A* transcripts overall. It's unclear if differences in detection sensitivity could change how dendritic signal compares to background.
- **Tissue region:** The sections come from different donors and it's not clear if the same cortical regions were profiled. 

Finally, even if we do all these analyses, there is still a biological alternative that could explain these trends: if proximal dendrites degenerate in AD, we would also expect less *CAMK2A* in the region just outside neuronal somata, without any change in how individual neurons localize their mRNA. To know for sure, we would need MAP2 staining (or another dendritic marker) in new experiments, so that we can ask whether *CAMK2A* is depleted within dendrites that are still there.

Without more experimental data, in my opinion, this is not a sufficiently substantive piece of work to warrant publishing as a scientific paper and thus is relegated to a blog post. But still, this could be an interesting lead for a student interested in taking this further by establishing collaborations or generate their own new data! 

## Try it out for yourself

- Can you come up with a better algorithm for assigning these unassigned transcripts to cells?
- How can we use the existing datasets or integrate additional public datasets such as the MERFISH and Xenium data from the [SEA-AD consortium](https://brain-map.org/consortia/sea-ad/our-resources#spatial) to address the aforementioned potential technical confounders and improve our statistical power?
- Are there other genes with *CAMK2A*-like trends? Do they share a function, such as postsynaptic signaling?
- How do the distance profiles change if you use a different maximum distance, bin size, or segmentation?
- Can you control for detection sensitivity differences, for example by downsampling the healthy dataset to match the AD transcript counts? Is this reasonable?
- The AD dataset also comes with pTau and APP protein stains. Do neurons near tau pathology show stronger *CAMK2A* changes than neurons farther away?
- How would you design an experiment to distinguish a loss of dendritic mRNA localization from a loss of dendrites themselves?
