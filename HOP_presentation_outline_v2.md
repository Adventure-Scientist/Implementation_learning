# Presentation Outline — Revised with Take-Home Message Headers
### O'Brien et al., 2023 | *Am J Hum Genet* 110:1249–1265
**Audience:** Statistical Geneticists | **Time:** ~10 minutes

---

## SLIDE 1
**HEADER:** Genomic Discovery Means Nothing If It Never Reaches the People Who Need It

*O'Brien et al., 2023 — Population Screening for Inherited Cancer and Familial Hypercholesterolemia in Oregon*
*American Journal of Human Genetics 110:1249–1265*

Presented through the lens of **genomics implementation science**:
How does genetic discovery become population-level delivery?

---

## SLIDE 2
**HEADER:** Most People Carrying a Pathogenic Variant Will Never Know It — Unless We Actively Go Looking

**Why the standard clinical pathway fails:**
- No strong family history → no referral triggered
- Genetic counseling is not universally accessible
- Testing costs create real and documented barriers
- Primary care is not built to recognize hereditary risk patterns

**The consequence:**
Variants in genes like *BRCA1*, *CHEK2*, and *MLH1* sit silently in the population — undetected, unacted upon — until disease appears.

**The question HOP asked:**
> Can a statewide academic health system offer no-cost genomic screening for inherited cancer and familial hypercholesterolemia at true population scale?

---

## SLIDE 3
**HEADER:** Implementation Science Is the Bridge Between What Genetics Discovers and What Medicine Delivers

**What is implementation science?**
The study of *how* evidence-based interventions get adopted, scaled, and sustained in real-world settings — not just whether they work under ideal conditions.

| What Statistical Genetics Asks | What Implementation Science Asks |
|---|---|
| What is the carrier frequency? | Who actually receives their result? |
| Is the assay analytically valid? | Can one technologist run 1,000 samples/month? |
| Which variants are pathogenic? | What happens when 20% of positives never return a second sample? |
| What gene list is optimal? | What list is optimal, affordable, *and* scalable — simultaneously? |

> I chose this paper because our field is very good at the left column. This paper forces us to reckon with the right.

---

## SLIDE 4
**HEADER:** Population Screening Must Answer Four Questions at Once — and Failing Any One of Them Fails the Mission

Population screening lives at the intersection of **genetics, bioinformatics, implementation science, and equitable health care delivery.**

**The four simultaneous questions:**

1. **Efficiency** — Can we screen thousands of people for variants associated with disease in a cost-effective way?
2. **Penetrance** — How often does carrying a variant actually lead to disease? Population data is essential for answering this.
3. **Delivery** — Who receives results, and do they receive counseling to act on them?
4. **Policy** — What gene list is actionable, affordable, *and* scalable? These three words are not always compatible.

> HOP's value proposition: reach people who would never enter the traditional genetic testing pipeline — before disease onset — and give them actionable knowledge.

---

## SLIDE 5
**HEADER:** HOP Made Population-Scale Screening Real by Removing Every Barrier It Could Identify

**Who was eligible:**
- Any Oregon resident, age 18 or older
- No prior OHSU enrollment or clinical relationship required
- Unselected general population — not targeted by disease history or risk

**How it worked:**
- HIPAA-compliant smartphone app for consent — no in-person visit
- Mail-in mouthwash collection kit — no clinic, no blood draw
- Fully virtual enrollment since October 2020 (COVID as implementation accelerator)
- No cost to participants

**What was tested:**
- 32-gene NGS panel: 31 inherited cancer genes + *LDLR* for familial hypercholesterolemia

**Setting:**
OHSU Knight Diagnostic Laboratories — a 5-FTE academic CLIA/CAP-certified lab, not a commercial testing company. That distinction matters.

---

## SLIDE 6
**HEADER:** The Pipeline Looks Clean on Paper — But 1 in 5 People with a Positive Result Never Received It

```
28,573 consented in HOP app
        ↓
27,454 consented to genetic testing (96%)
        ↓
21,300 requested a mouthwash kit
        ↓
16,125 samples received by the lab
        ↓
13,774 successfully sequenced  ← 0.8% sample failure rate
        ↓
13,670 interpreted
        ↓
12,960 negative → result returned through app
        ↓
710 preliminary positives → contacted for second sample
        ↓
565 returned secondary sample  ← only 80%
        ↓
565/565 confirmed by Sanger sequencing  ← 100% confirmation rate
        ↓
565 positive clinical reports issued + genetic counselor call
        ↓
Navigator follow-up at 1 month
```

**The critical gap:** 145 participants with a preliminary positive finding were never confirmed and never told.
Analytically, the test worked. From a delivery standpoint, the pipeline failed them.

---

## SLIDE 7
**HEADER:** A 5-Person Academic Lab Screened Over 1,000 Samples Per Month for $50 Each — Here Is Exactly How

**Problem:** Academic labs are built for diagnostic throughput — dozens of samples per month, not thousands.

**Five implementation solutions that made it possible:**

**1. Robotics**
Two Janus G3 Workstations — pre-PCR and post-PCR separated. Saved 4–5 manual hours per 96-well plate. One technologist ran four plates per week.

**2. Targeted assay design**
Coding regions only. Germline depth sequencing. Not whole exome, not whole genome.
Cost: ~$50/sample. Tradeoff: no CNVs, no non-coding variants.

**3. Bioinformatics pre-filtering**
15-step variant filter using ClinVar, HGMD, gnomAD (AF <2% threshold), allele balance, and variant type. Analysts see only plausible candidates.

**4. No VUS reporting**
Only P/LP variants returned. Dramatically reduced counseling burden.
Tradeoff: some participants with potentially important variants receive a negative report.

**5. Sanger confirmation before disclosure**
Every preliminary positive confirmed on a second independent sample before any result is issued.
Tradeoff: created the 20% non-return problem.

---

## SLIDE 8
**HEADER:** Every Decision About What the Assay Detects Is Also a Decision About Who Gets Found — and Who Does Not

**What the assay detected:**
- Single nucleotide variants and small indels
- Germline pathogenic or likely pathogenic variants
- Coding regions of 32 genes

**What it intentionally excluded — and why it matters:**

| Excluded | Estimated Impact |
|---|---|
| Copy number variants (CNVs) | ~10% of inherited cancer risk alleles missed |
| Non-coding variants | Unknown contribution not captured |
| Pseudogene-region variants | Affects *CHEK2*, *PMS2* interpretation |
| Variants of uncertain significance | ~99% eventually reclassified benign; counseling load not justified at scale |
| *APOB* and *PCSK9* for FH | >90% of FH variants are in *LDLR* — acceptable tradeoff |

**Clinical sensitivity:** ~90% — by design.
This is a population screening tool, not a comprehensive diagnostic test. Those are fundamentally different instruments serving different purposes.

---

## SLIDE 9
**HEADER:** Who HOP Enrolled Reflects How HOP Recruited — and That Shapes Every Number That Follows

**Participant profile:**
- Mean age 47 years (range 18–97)
- 76% female, 24% male
- 84% self-identified as White — mirrors Oregon census, limits national generalizability

**Known sources of bias:**

| Bias | Mechanism |
|---|---|
| Sex bias | Women more likely to enroll in genetic predisposition research |
| Digital access bias | Smartphone app excluded elderly, low-tech, unbanked participants |
| Self-selection | Cancer risk messaging may have attracted those with family history |
| Cancer enrichment | Targeted MyChart outreach to prior cancer patients added mid-study |

**The implementation science principle here:**
Your recruitment method is not neutral. It actively defines your study population.
The 5.0% carrier rate is real — for this population, under these conditions.
It is not a population parameter for Oregon.

---

## SLIDE 10
**HEADER:** 1 in 20 Oregonians Screened Carried a Reportable Inherited Cancer Variant — Found Through a Mouthwash Kit in the Mail

**Headline results — 13,670 participants interpreted:**

| Finding | Value |
|---|---|
| Total P/LP variants identified | 730 |
| Participants with ≥1 P/LP variant | 710 |
| Genes with at least one finding | 24 of 32 |
| **Inherited cancer carrier rate** | **5.0%** |
| **FH (LDLR) carrier rate** | **0.3%** |
| Variants previously recorded in ClinVar | 98% (719/730) |
| Sanger confirmation rate | 100% (565/565) |

**Translated:**
- ~1 in 20 carried a reportable inherited cancer risk variant
- ~1 in 333 carried a reportable *LDLR* FH variant
- Nearly all findings were in well-characterized, ClinVar-documented variants — this is not a discovery study. It is a *delivery* study.

---

## SLIDE 11
**HEADER:** CHEK2, ATM, and MITF — Three Genes Not on the Standard Clinical List — Drove Half of All Findings

**Inherited cancer findings by gene:**

| Gene | N P/LP variants | % of cancer total |
|---|---|---|
| *CHEK2* | 221 | 30% |
| *ATM* | 78 | 10% |
| *MITF* | 70 | 9% |
| *BRCA2* | 55 | 7% |
| *APC* | 52 | 7% |
| *BRCA1* | 44 | 6% |

**Subtype carrier rates:**
- BRCA1/2 (HBOC): **0.7%** — matches Healthy Nevada Project (0.67%), p = 0.51
- Lynch syndrome (MLH1, MSH2, MSH6, PMS2): **0.4%** — *PMS2* most common, *MLH1* fewest
- Breast cancer broadly (8 additional predisposition genes): **3.2%**

**8 genes had zero P/LP findings** — including *MEN1*, *RB1*, *STK11*, *TSC1*, *CDK4*, *POLD1*, *BAP1*, *BMPR1A*

---

## SLIDE 12
**HEADER:** FH Carrier Rate Was 0.3% — Consistent with Global Estimates, and Almost Certainly an Undercount

**46 participants** carried a P/LP *LDLR* variant → **0.3% carrier rate**

**Variant type pattern — strikingly different from cancer genes:**
- FH (*LDLR*): **84% missense** variants
- Inherited cancer genes: dominated by **frameshift / truncating** variants
- This difference has implications for assay design and ClinVar curation depth

**Benchmarks:**
- Global meta-analysis (Hu et al., 2020): 0.32% ✓
- Healthy Nevada Project (*LDLR* only): 0.3% — not statistically different (p = 0.56)
- Traditional FH prevalence estimates: 0.2–0.5% — this finding sits within range

**Why it is an undercount:**
*APOB* and *PCSK9* were not tested. Since FH penetrance is not 100%, genetic carrier rate ≠ disease prevalence. True FH burden in Oregon is likely higher than 0.3%.

---

## SLIDE 13
**HEADER:** Thirty Percent of All Findings Were Founder Variants — Population Context Is Built Into the Results

**Recurrence:**
82 of 277 unique P/LP variants (30%) were found in more than one participant.
Five variants were found in more than 10 participants each.

**Top recurrent variants:**

| Variant | Gene | Population Context |
|---|---|---|
| c.470T>C (p.Ile157Thr) | *CHEK2* | 13% of all P/LP variants in entire study |
| c.1100del (p.Thr367Metfs*15) | *CHEK2* | Northern European founder |
| c.952G>A (p.Glu318Lys) | *MITF* | Melanoma predisposition |
| c.3920T>A (p.Ile1307Lys) | *APC* | Ashkenazi Jewish founder |
| c.1283C>T (p.Ser428Phe) | *CHEK2* | Recurrent CHEK2 missense |

**Multiple P/LP variants:**
2.8% of positive participants (20/710) carried variants in 2 separate genes.
5 participants carried both a cancer gene variant AND an *LDLR* variant.

**For stat geneticists:** Founder variant enrichment is real, population-specific, and changes yield calculations substantially for different demographic compositions. Your panel's carrier frequency in Oregon is not your panel's carrier frequency in Louisiana.

---

## SLIDE 14
**HEADER:** If HOP Had Used the Standard ACMG Gene List, It Would Have Missed 59% of Its Findings

**The ACMG Secondary Findings (SF) list** is the expert-curated minimum for reporting incidental findings in clinical exome and genome testing.
HOP's panel overlapped with 20 of its 32 genes.

**Counterfactual: ACMG SF genes only**
→ Only **41%** of P/LP variants would have been identified
→ **59% of findings would have been missed entirely**
→ *CHEK2*, *ATM*, *MITF* — the three highest-yield genes — are **not on the ACMG SF list**
→ 5 of the 8 genes with *zero* HOP findings *are* on the ACMG SF list

**What this tells us:**

| ACMG SF List | HOP Panel |
|---|---|
| Curated for clinical incidental findings | Designed for population screening yield |
| Rare, high-penetrance, high-actionability | Includes moderate-penetrance and founder variants |
| Conserves counseling resources | Requires proportionally more counseling capacity |

> The ACMG SF list is a policy document optimized for a different implementation context. Applying it uncritically to population screening is a category error.

---

## SLIDE 15
**HEADER:** The Hardest Limitation Is Not Technical — It Is That 20% of At-Risk People Fell Through the Pipeline

| Limitation | Consequence |
|---|---|
| No CNV detection | ~10% of inherited cancer risk alleles not captured |
| No VUS reporting | Some reclassifiable variants currently invisible to participants |
| **20% of positives unconfirmed** | **Silent risk — analytically found, never delivered** |
| 84% White participants | Results not generalizable to diverse populations |
| Smartphone-required enrollment | Structurally excluded elderly and digitally underserved |
| Cancer history enrichment mid-study | 5.0% carrier rate likely overestimates unselected population |
| No outcome data yet | We do not yet know if results changed health behavior |

**The honest framing:**
Every step in the pipeline — app download, kit request, sample return, secondary confirmation — is a point of attrition. A 100% Sanger confirmation rate is reassuring. A 20% loss-to-follow-up among positives is a public health problem.
Analytical validity and delivery are not the same thing.

---

## SLIDE 16
**HEADER:** Four Things This Paper Should Change About How Statistical Geneticists Think About Population Work

**1. Carrier frequencies are panel-specific and context-specific — treat them that way**
The 5.0% rate drops to 1.7–1.9% when restricted to genes overlapping other published cohorts. No two carrier frequency estimates are directly comparable without knowing the exact panel and the exact population.

**2. Your effective N is not your recruited N**
When 20% of positives never receive results, downstream analysis of screened populations is systematically incomplete. Analytical sensitivity ≠ delivery sensitivity. Power calculations that ignore pipeline attrition are optimistic by design.

**3. Gene list choice is a prior — and that prior determines who gets found**
Excluding *CHEK2* and *ATM* because they are not on the ACMG SF list is not a neutral decision. It is a choice that defines who receives actionable information. That choice should be made explicitly, not by default.

**4. The $50 per sample, 1,000 per month academic lab model is real and reproducible**
This was achieved by a 5-FTE team through robotics, targeted assay design, pre-filtering, and no-VUS reporting. It is not a commercial lab trick. Other institutions can do this.

> The gap between our statistical models and a mouthwash kit in someone's mailbox — that is where this work actually lives.

---

## SLIDE 17
**HEADER:** HOP Is Not Finished — The Most Important Question Is Still Unanswered: Did Any of This Change Health Outcomes?

**What comes next for HOP:**
- 4 additional genes: *SDHB*, *SDHC*, *SDHD*, *VHL* — hereditary paraganglioma-pheochromocytoma
- Clinical trial NCT04494945 closing ~early 2025 with ≥22,000 participants — **outcomes data forthcoming**
- Exploring web-based enrollment to reduce smartphone dependency and improve diversity
- Active protocol discussion: should participants be told of their preliminary positive result *before* returning the second sample? Balancing anxiety against the 20% non-return rate.

**The open questions that matter most:**
- Does receiving a P/LP result actually change screening behavior and health outcomes at the population level?
- Can CNV detection be incorporated cost-effectively at this scale?
- Who is responsible for recontacting participants when a VUS is later reclassified as pathogenic?
- How do we design population screening for communities systematically excluded by digital-first enrollment?
- Is an academic health system the right institutional home for this — or do we need a new model?

> We can now find people at risk. Whether finding them helps them — that is the next paper.

---

*17 slides | ~10 minutes | One slide every ~35 seconds*
*Speaker notes available on request for any slide*
