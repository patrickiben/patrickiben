# Patrick Iben, MS

**Applied mathematician** · **Clinical biostatistician** · **Research software engineer**

I build computer-assisted proofs, design clinical trials and turn research methods into software you can run. My **12 years in research** include **seven in clinical biostatistics**, where I served as lead biostatistician on **15+ early-phase clinical pharmacology studies**.

**[Research map · 15 manuscripts](https://github.com/patrickiben/patrickiben/blob/main/RESEARCH_MAP.md)** · **[Project directory · 33 repositories](https://github.com/patrickiben/patrickiben/blob/main/PORTFOLIO.md)** · **[36 public data consoles](https://patrickiben.github.io/public-data-consoles/)** · **[17 video tutorials](#user-content-video-tutorials)**

[CV](https://github.com/patrickiben/patrickiben/blob/main/careers/Patrick_Iben_CV.pdf) · [Résumé](https://github.com/patrickiben/patrickiben/blob/main/careers/Patrick_Iben_Resume.pdf) · [ORCID](https://orcid.org/0009-0005-2443-7973) · [LinkedIn](https://www.linkedin.com/in/patrickiben) · [Email](mailto:patrickiben@gmail.com) · St. Petersburg, Florida · Remote across the US

## Explore the work

[Search all 33 projects](https://patrickiben.github.io/patrickiben/#projects) by subject or keyword, or show just the projects with video tutorials.

- **Geometry** · [Explore a continuous family of G₂ metrics](https://patrickiben.github.io/joyce-g2-interval/education/Lesson.html) and see what happens when the scale triples.
- **Clinical trials** · [Run a study from randomization to reporting](https://patrickiben.github.io/biometrics-ai-portfolio/study/) with the 23-module Trial Biostatistics Toolkit.
- **AI and data quality** · [Reassign every donor in a CellGemma study](https://patrickiben.github.io/cellgemma-matching-bounds/education/CellGemma_Interactive_Lab.html) and see how all 65 decisions can stay the same.
- **Plasma physics** · [Rotate three stellarator equilibria](https://patrickiben.github.io/stellarator-mhd-cap/) to see which ripples in a plasma boundary survive the numerical error bounds.
- **Public data** · [Replay Hurricane Helene in St. Petersburg](https://patrickiben.github.io/public-data-consoles/consoles/coastal-water-resilience/) and compare water levels with the elevations of wastewater lift stations.
- **Research software and creative tools** · [Find connections between two libraries in Callosum](https://patrickiben.github.io/callosum/research/) or [turn a drum hit into a spiral of particles](https://patrickiben.github.io/generative-av-labs/nebula.html).

## Full G₂ holonomy across a continuous interval

My [interval paper](https://doi.org/10.5281/zenodo.25308285) constructs a smooth family of torsion-free G₂ structures on a single marked Joyce resolution for **every real scale from 1/300 through 1/100**. The corresponding metrics have full G₂ holonomy.

You can also start with a period and recover the scale. For any period from π/90,000 to π/10,000, solve **p = πa²** for the scale *a*. Tripling the scale gives a ninefold range of periods. With the marking fixed, different periods identify different cohomology classes. The computer-assisted proof covers 70 closed subintervals and all 69 joins.

**[Watch the interval tutorial · 15:27](https://youtu.be/aqZXUMOGEQg)** · [Explore the 70 intervals](https://patrickiben.github.io/joyce-g2-interval/education/Lesson.html) · [Choose a period in the lab](https://patrickiben.github.io/joyce-g2-interval/education/Marked_G2_Interactive_Lab.html) · [Study guide](https://patrickiben.github.io/joyce-g2-interval/education/START_HERE.html) · [GitHub](https://github.com/patrickiben/joyce-g2-interval)

The earlier work includes the [1/250 construction](https://github.com/patrickiben/joyce-g2-a250), the [self-contained proof at 1/300](https://github.com/patrickiben/joyce-g2-a300) and a study of [topology and M-theory](https://github.com/patrickiben/joyce-g2-mtheory). The 1/300 verification kit combines exact arithmetic, rigorous numerical bounds and Lean 4 proofs of selected steps.

<details>
<summary>Explore the earlier 1/300 proof and its seven-term diagram</summary>

**[Watch the 1/300 introduction · 5:16](https://youtu.be/dUPDVfj7xZI)** · [Interactive guide](https://patrickiben.github.io/patrickiben/g2/) · [Transcript and captions](https://patrickiben.github.io/patrickiben/g2/tutorial/transcript.html) · [Papers and verification kits](https://patrickiben.github.io/patrickiben/g2/#papers)

<a href="https://patrickiben.github.io/patrickiben/g2/"><picture><source media="(max-width: 600px)" srcset="https://raw.githubusercontent.com/patrickiben/patrickiben/main/profile/g2-compact.svg"><img src="https://raw.githubusercontent.com/patrickiben/patrickiben/main/profile/g2-form.svg" alt="Seven signed coordinate triples of the flat G₂ form. Positive terms 123, 145, 167 and 246. Negative terms 257, 347 and 356." width="100%"></picture></a>
<sub>The seven terms of the [flat three-form](https://github.com/patrickiben/joyce-g2-a300/blob/a10c8fb8c9c0232e5af12fce7826f85bca34328c/manuscript/paper_a300.tex#L195-L198). Select the diagram to trace each term. The top vertex is coordinate 1.</sub>

**[Read the 1/300 paper](https://github.com/patrickiben/joyce-g2-a300/blob/main/manuscript/paper_a300.pdf)** · [Plain-language companion](https://github.com/patrickiben/joyce-g2-a300/blob/main/education/G2_A300_Companion.pdf) · [Run the checks](https://github.com/patrickiben/joyce-g2-a300#one-command-end-to-end-verification) · [Archived kit](https://doi.org/10.5281/zenodo.25029991)

</details>

## Plasma physics and information theory

- **[Stellarator equilibria](https://github.com/patrickiben/stellarator-mhd-cap)** · I proved local existence and uniqueness in the prescribed class for three explicit three-dimensional plasma equilibria. [Rotate the surfaces](https://patrickiben.github.io/stellarator-mhd-cap/) to see the two helical ripples that survive the error bounds, then [test the proof](https://github.com/patrickiben/stellarator-mhd-cap/blob/main/VALIDATE.md).
- **[E₈ lattice coding](https://github.com/patrickiben/E8_TIT_Submission_2026-12-14)** · My paper compares a 992-byte E₈ encoding with the 1,088-byte scalar minimum at a 2⁻¹²⁸ decryption failure target in a rank-three uniform-matrix model with deterministic compression. [Explore the comparison](https://patrickiben.github.io/E8_TIT_Submission_2026-12-14/) · [Earlier verification kit](https://github.com/patrickiben/E8_MLKEM_Cert)

## Clinical biostatistics

As lead biostatistician, I worked on first-in-human, dose-escalation, crossover and bioequivalence studies. My work spans protocol design, randomization, statistical analysis plans, pharmacokinetics, CDISC datasets and clinical study reports. I also wrote the extraction and normalization programs for an opioid use disorder study across four rural clinics. The authors acknowledged that work in [*Addiction*](https://doi.org/10.1111/add.16338).

**[Trial Biostatistics Toolkit](https://patrickiben.github.io/biometrics-ai-portfolio/)** brings that workflow into **23 browser-accessible modules** covering Phase I through IV. The library includes 221 R programs for tables, listings and figures, SAS reference programs, study planning tools and safety monitoring.

[Follow a synthetic 40-participant crossover study](https://patrickiben.github.io/biometrics-ai-portfolio/study/) · [See which of 18 planted errors the checks detect](https://patrickiben.github.io/biometrics-ai-portfolio/validation_harness/) · [Watch the full walkthrough](https://youtu.be/yfhggtwq2B0) · [Practice workbook](https://patrickiben.github.io/patrickiben/biostatistics/practice/)

<details>
<summary>Trial Biostatistics Toolkit · transcript, guides and practice files</summary>

**[Watch the Trial Biostatistics Toolkit tutorial · 44:59](https://youtu.be/yfhggtwq2B0)** · [Search the transcript](https://patrickiben.github.io/patrickiben/biostatistics/) · [Open the toolkit](https://patrickiben.github.io/biometrics-ai-portfolio/)

<a href="https://youtu.be/yfhggtwq2B0"><img src="https://raw.githubusercontent.com/patrickiben/patrickiben/main/docs/biostatistics/cover.png" alt="Watch Trial Biostatistics Toolkit, Phase I to IV, on YouTube with English captions" width="560"></a>

[User’s Guide (PDF)](https://patrickiben.github.io/patrickiben/biostatistics/practice/pdf/Trial_Biostatistics_Users_Guide.pdf) · [Interactive workbook](https://patrickiben.github.io/patrickiben/biostatistics/practice/) · [Printable workbook (PDF)](https://patrickiben.github.io/patrickiben/biostatistics/practice/pdf/Trial_Biostatistics_Practice_Workbook.pdf) · [Download the learning kit](https://github.com/patrickiben/biometrics-ai-portfolio/releases/download/phase-i-to-iv-tutorial/Trial_Biostatistics_Learning_Kit.zip)

The examples use synthetic data for teaching and evaluation. The toolkit has not been validated for regulatory use.

</details>

I also study [spillover in cluster randomized trials](https://github.com/patrickiben/crt-design-demo), [regression with error-prone records](https://github.com/patrickiben/catmech) and [why equally good rankings can yield very different risk estimates](https://github.com/patrickiben/calibrated-clinical-ml).

## AI evaluation and empirical research

- **[CellGemma and donor matching](https://github.com/patrickiben/cellgemma-matching-bounds)** · In the full-release analysis, **81.82%** of permissible complete mismatches preserved all 65 laboratory orders. In the viewer subset the share was **0.0067%**. [Reassign the donors](https://patrickiben.github.io/cellgemma-matching-bounds/education/CellGemma_Interactive_Lab.html) to see how the choice of cells changes the answer.
- **[Adaptive decision support](https://github.com/patrickiben/frozen-rules-decision-support)** · A simulated system passed 76 tests and still made the same decisions after 1,500 reports of success. [Try the experiment](https://patrickiben.github.io/patrickiben/studies/frozen/).
- **[A False Floor](https://github.com/patrickiben/false-floor)** · Fifteen methods shared a blind spot in image recognition. A stronger baseline overturned my original claim about what the images could reveal. [Trace the reversal](https://patrickiben.github.io/patrickiben/studies/floor/).

My other studies examine [who starts a network cascade](https://github.com/patrickiben/directed-asymmetry-contagion), [emotion signals in the amygdala](https://github.com/patrickiben/amygdala-invariance), [gene sets](https://github.com/patrickiben/consilience-engine), [DNA duplication hotspots](https://github.com/patrickiben/conjecture-152), [same-site allele comparisons](https://github.com/patrickiben/alphagenome-allele-demo) and [how preprocessing changes allele rankings](https://github.com/patrickiben/contact-map-anchor-audit).

## Public data, research tools and creative software

- **[Public Data Consoles](https://github.com/patrickiben/public-data-consoles)** · Explore hazards, health, access to care and markets in 36 browser dashboards. Start with [Coastal Water Resilience in St. Petersburg](https://patrickiben.github.io/public-data-consoles/consoles/coastal-water-resilience/) and work through the [practice lab](https://patrickiben.github.io/public-data-consoles/tutorials/coastal-water-resilience/practice.html).
- **[Callosum](https://patrickiben.github.io/callosum/)** · Compare personal maps of ideas. In [Callosum Research](https://patrickiben.github.io/callosum/research/), judge connections between libraries before revealing their scores. [Browser source](https://github.com/patrickiben/callosum) · [Native Rust edition for macOS](https://github.com/patrickiben/callosum/tree/main/desktop)
- **AI evaluation** · [Check numbers in drafts](https://github.com/patrickiben/numguard), [trace claims to tool outputs](https://github.com/patrickiben/tool-grounded-agent), [inspect retrieved evidence](https://github.com/patrickiben/grounded-rag) or [run the checks through FastAPI](https://github.com/patrickiben/guarded-llm-service).
- **Signals, sound and images** · [Body Signal Labs](https://patrickiben.github.io/body-signal-labs/) turns wearable signals into interactive scenes. [Nebula](https://patrickiben.github.io/generative-av-labs/nebula.html) keeps the last twelve seconds of your playing suspended in light. [Displacer](https://patrickiben.github.io/generative-av-labs/displacer.html) uses optimal transport to move one sound into another. [All six instruments](https://patrickiben.github.io/generative-av-labs/)
- **Imaging and motion** · [Myco-Fusion](https://patrickiben.github.io/myco-fusion/) tests how much of a 27-band spectrum a simulated camera can recover from three color channels using 532 measured samples. [PetRand](https://patrickiben.github.io/petrand/) explores a bouncing ball as an experimental source of randomness.

## Video tutorials

[YouTube channel](https://www.youtube.com/@patrickiben) · [Interactive lessons](https://patrickiben.github.io/patrickiben/studies/) · [Download seven lessons](https://github.com/patrickiben/patrickiben/releases/download/research-tutorials-2026-12-15/SevenResearchTutorials.zip)

Select a project for its code and references, or a video title to watch on YouTube.

### Geometry and physics

- **[G₂ intervals](https://github.com/patrickiben/joyce-g2-interval)** · [One smooth family, a ninefold range of periods](https://youtu.be/aqZXUMOGEQg)  
  [Lesson](https://patrickiben.github.io/joyce-g2-interval/education/Lesson.html) · [Interactive lab](https://patrickiben.github.io/joyce-g2-interval/education/Marked_G2_Interactive_Lab.html) · [Companion PDF](https://github.com/patrickiben/joyce-g2-interval/blob/main/education/Marked_G2_Companion.pdf) · [Paper and verification files](https://doi.org/10.5281/zenodo.25308285)

- **[G₂ at 1/300](https://github.com/patrickiben/joyce-g2-a300)** · [How small is small enough?](https://youtu.be/dUPDVfj7xZI)  
  [Interactive guide](https://patrickiben.github.io/patrickiben/g2/) · [Contraction lab](https://patrickiben.github.io/patrickiben/g2/tutorial/lab.html#sec-sandbox) · [Transcript](https://patrickiben.github.io/patrickiben/g2/tutorial/transcript.html) · [Companion PDF](https://github.com/patrickiben/joyce-g2-a300/blob/main/education/G2_A300_Companion.pdf)

- **[Stellarator equilibria](https://github.com/patrickiben/stellarator-mhd-cap)** · [Can a plasma edge keep two ripples?](https://youtu.be/GJ5-mfIPD3U)  
  [Explore the surfaces](https://patrickiben.github.io/stellarator-mhd-cap/) · [Transcript](https://patrickiben.github.io/stellarator-mhd-cap/tutorial/transcript.html) · [Companion PDF](https://github.com/patrickiben/stellarator-mhd-cap/blob/main/education/teaching/Stellarator_JMP_Companion.pdf)

### Clinical studies and data analysis

- **[Trial Biostatistics Toolkit](https://github.com/patrickiben/biometrics-ai-portfolio)** · [Phase I to IV](https://youtu.be/yfhggtwq2B0)  
  [Open the toolkit](https://patrickiben.github.io/biometrics-ai-portfolio/) · [Transcript](https://patrickiben.github.io/patrickiben/biostatistics/) · [Exercises](https://patrickiben.github.io/patrickiben/biostatistics/practice/) · [Guide PDF](https://patrickiben.github.io/patrickiben/biostatistics/practice/pdf/Trial_Biostatistics_Users_Guide.pdf)

- **[Spatial trials](https://github.com/patrickiben/crt-design-demo)** · [Better estimates, more false alarms?](https://youtu.be/QWviWLJDFaE)  
  [Interactive lesson](https://patrickiben.github.io/patrickiben/studies/trials/) · [Transcript](https://patrickiben.github.io/patrickiben/studies/trials/transcript.html) · [Companion PDF](https://github.com/patrickiben/crt-design-demo/blob/main/education/COMPANION.pdf)

- **[Decision support](https://github.com/patrickiben/frozen-rules-decision-support)** · [Why 76 passing tests missed a learning failure](https://youtu.be/w6sFw_LR8KM)  
  [Interactive lesson](https://patrickiben.github.io/patrickiben/studies/frozen/) · [Transcript](https://patrickiben.github.io/patrickiben/studies/frozen/transcript.html) · [Companion PDF](https://github.com/patrickiben/frozen-rules-decision-support/blob/main/education/FrozenRules_Companion.pdf)

- **[Networks](https://github.com/patrickiben/directed-asymmetry-contagion)** · [Who starts a cascade?](https://youtu.be/VhPkQuYxkJI)  
  [Interactive lesson](https://patrickiben.github.io/patrickiben/studies/arrows/) · [Transcript](https://patrickiben.github.io/patrickiben/studies/arrows/transcript.html) · [Companion PDF](https://github.com/patrickiben/directed-asymmetry-contagion/blob/main/education/COMPANION.pdf)

- **[Error limits](https://github.com/patrickiben/false-floor)** · [How 15 methods shared a blind spot in mushroom photos](https://youtu.be/sEHDuGSFsPM)  
  [Interactive lesson](https://patrickiben.github.io/patrickiben/studies/floor/) · [Transcript](https://patrickiben.github.io/patrickiben/studies/floor/transcript.html) · [Companion PDF](https://github.com/patrickiben/false-floor/blob/main/education/COMPANION.pdf)

- **[Neuroscience](https://github.com/patrickiben/amygdala-invariance)** · [What can 442 neurons tell us about AI and emotion?](https://youtu.be/PGsBdz6xVm0)  
  [Interactive lesson](https://patrickiben.github.io/patrickiben/studies/signal/) · [Transcript](https://patrickiben.github.io/patrickiben/studies/signal/transcript.html) · [Companion PDF](https://github.com/patrickiben/amygdala-invariance/blob/main/education/COMPANION.pdf)

### Genetics and donor matching

- **[Chromatin maps](https://github.com/patrickiben/contact-map-anchor-audit)** · [Can preprocessing change an allele ranking?](https://youtu.be/FLhaqN04uEo)  
  [Interactive lesson](https://patrickiben.github.io/patrickiben/studies/contact/) · [Transcript](https://patrickiben.github.io/patrickiben/studies/contact/transcript.html) · [Companion PDF](https://github.com/patrickiben/contact-map-anchor-audit/blob/main/education/COMPANION.pdf)

- **[Gene sets](https://github.com/patrickiben/consilience-engine)** · [What holds a gene set together?](https://youtu.be/RjR7vs8NzeQ)  
  [Interactive lesson](https://patrickiben.github.io/patrickiben/studies/lenses/) · [Transcript](https://patrickiben.github.io/patrickiben/studies/lenses/transcript.html) · [Companion PDF](https://github.com/patrickiben/consilience-engine/blob/main/education/COMPANION.pdf)

- **[Human genetics](https://github.com/patrickiben/conjecture-152)** · [Which parent made this mutation?](https://youtu.be/Xs3vUGE08Y8)  
  [Compare the counts](https://patrickiben.github.io/conjecture-152/) · [Methods](https://github.com/patrickiben/conjecture-152#how-it-counts)

- **[CellGemma](https://github.com/patrickiben/cellgemma-matching-bounds)** · [Can wrong donor matches leave all decisions intact?](https://youtu.be/mqsvwC9OHnc)  
  [Interactive lab](https://patrickiben.github.io/cellgemma-matching-bounds/education/CellGemma_Interactive_Lab.html) · [Transcript](https://github.com/patrickiben/cellgemma-matching-bounds/blob/main/education/CellGemma_Transcript.md) · [Companion PDF](https://github.com/patrickiben/cellgemma-matching-bounds/blob/main/education/CellGemma_Companion.pdf)

### Interactive tools

- **[Coastal Water Resilience](https://github.com/patrickiben/public-data-consoles)** · [St. Petersburg user’s guide](https://youtu.be/gxUPbaMbeeY)  
  [Open the console](https://patrickiben.github.io/public-data-consoles/consoles/coastal-water-resilience/) · [Transcript](https://patrickiben.github.io/public-data-consoles/tutorials/coastal-water-resilience/transcript.html) · [Practice lab](https://patrickiben.github.io/public-data-consoles/tutorials/coastal-water-resilience/practice.html) · [Guide PDF](https://patrickiben.github.io/public-data-consoles/tutorials/coastal-water-resilience/Users_Guide.pdf)

- **[Autonomic](https://github.com/patrickiben/body-signal-labs/tree/main/autonomic)** · [Biofeedback, work, rest and replay](https://youtu.be/dZqz1fkPHvA)  
  [Open Autonomic](https://patrickiben.github.io/body-signal-labs/autonomic/Autonomic_Telemetry_Console.html) · [Field guide](https://patrickiben.github.io/body-signal-labs/field-guide.html#autonomic)

- **[Callosum](https://github.com/patrickiben/callosum#personal-maps)** · [Find common ground between two maps](https://youtu.be/MnJPQFhY2jk)  
  [Open Callosum](https://patrickiben.github.io/callosum/) · [Transcript](https://github.com/patrickiben/callosum/blob/main/education/Callosum_Transcript.md) · [Companion PDF](https://github.com/patrickiben/callosum/blob/main/education/Callosum_Companion.pdf)

- **[Callosum Research](https://github.com/patrickiben/callosum#callosum-research)** · [Does a link hold up in a blind test?](https://youtu.be/Dy8dLrSTCYA)  
  [Open Callosum Research](https://patrickiben.github.io/callosum/research/) · [Transcript](https://github.com/patrickiben/callosum/blob/main/education/Callosum_Research_Transcript.md) · [Companion PDF](https://github.com/patrickiben/callosum/blob/main/education/Callosum_Research_Companion.pdf)

---

**[All papers and evidence](https://github.com/patrickiben/patrickiben/blob/main/RESEARCH_MAP.md)** · **[Full project directory](https://github.com/patrickiben/patrickiben/blob/main/PORTFOLIO.md)** · [Career documents](https://github.com/patrickiben/patrickiben/tree/main/careers)

If you try to reproduce a result, I’d like to hear where your run agrees or first diverges. Open an issue in the project or [email me](mailto:patrickiben@gmail.com) with the version, input and check you ran.
