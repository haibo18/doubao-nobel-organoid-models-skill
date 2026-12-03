# Organoid Models: Stem-Cell Derived 3D Tissue Models for Disease and Drug Research

- Date / 日期: 2026-12-03 18:08 (Asia/Shanghai)
- Field / 学科: Physiology or Medicine / 生理学或医学
- Status / 状态: Open — formal statement, NOT proved / 形式化表述，未证明

## Research background

An organoid is a three-dimensional in-vitro tissue analogue derived from adult or pluripotent stem cells, with a defined spatial structure that can be serially passaged long-term. It partially recapitulates the structure and function of a real organ, and is used to study development, model disease, screen drugs and advance regenerative medicine.

Key leads identifiable in the public record:

- **Stem-cell marker and first intestinal organoid**: The Hans Clevers team used lineage tracing to establish that Lgr5+ cells mark adult stem cells of the small and large intestine. In 2009, the team seeded single mouse Lgr5+ intestinal stem cells in Matrigel and, under growth-factor conditions including the Wnt agonist R-spondin, the TGF-β inhibitor Noggin and epidermal growth factor, grew small-intestinal organoids with crypt-like and villus-like epithelial regions and multiple terminally differentiated cell types; this is regarded as the birth of modern organoid technology.
- **Researcher and institution**: Hans Clevers is a Dutch stem-cell and cancer biologist, formerly professor of immunology and molecular genetics at Utrecht University, and director (2002–2012) of the Hubrecht Institute in the Netherlands, part of the Royal Netherlands Academy of Arts and Sciences.
- **Publicly traceable recognition**: He received the 2013 Breakthrough Prize; was elected to the US National Academy of Sciences in 2014; and was named a Clarivate Citation Laureate in Physiology or Medicine in 2019. Organoids were listed among Science's top ten scientific technologies of 2013 and named Nature Methods' Method of the Year 2017.
- **Applied expansion**: Subsequent models were established for gastrointestinal tract, esophagus, liver, pancreas, brain, lung, prostate, breast, skin, kidney and heart, among others. Tumor organoids and organoid biobanks are used for anticancer drug screening and personalized medicine; patient-derived organoids in cystic fibrosis have been used for in-vitro drug-response testing. In December 2024, the Clevers team reported in Cell a long-term expandable human fetal pancreatic organoid producing all three pancreatic lineages (acinar, ductal and endocrine).

## Open problem

The core open question is whether a reproducible three-dimensional organoid system can be built that faithfully enough recapitulates the structure, cell-type composition and key functions of a human organ to serve as a validated preclinical disease and drug model, with reproducibility across donors and laboratories.

At the formal level this is expressed as an open goal (see `Topic.lean`): there exists an in-vitro 3D organoid system that recapitulates the structure, major cell types and key functions of a human organ, with reproducibility across donors and laboratories. The current `candidateStatement` uses the placeholder proposition `True`; the proof is left for later.

## Expected contribution

As the field matures it could yield: preclinical disease and drug models closer to human physiology; platforms for personalized drug screening and in-vitro testing of rare diseases; experimental systems to observe organ development, tissue repair and tumor initiation; and engineered tissue sources for regenerative medicine.

## Limitations and risks

- Existing organoids often lack complete vasculature, innervation and immune/stromal interactions; cell-type coverage and maturity for some complex organs remain insufficient. In-vitro models differ from the in-vivo human setting, and predictive validity must continue to be tested in clinical research.
- Culture conditions, donor variation and batch reproducibility remain unresolved challenges; this repo does not present any organoid model as a clinically validated therapy.
- Being "laureate-track" is a topic selection judgment based on public research visibility, influence and existing academic honors; it is **not a prediction of any prize**, and this repo does not claim original research conclusions.
- The cloud runtime has no Lean toolchain or Mathlib cache installed; **`lake build` is not guaranteed to pass**. The `sorry` in `Topic.lean` is an open goal and **does not represent a completed proof**.
- This repo summarizes publicly traceable facts and leads; issue/volume/page details of milestone papers were not individually verified, and primary literature should be treated as authoritative.

## References

- Jiemian: "A field built by one scientist: how Hans Clevers translates research into industry" (2009 intestinal organoid protocol, Lgr5 stem cells, 2013 Breakthrough Prize, 2014 NAS membership, 2019 Citation Laureate, applications), https://m.jiemian.com/article/7732172.html
- The Paper: "The most complex gastric organoid to date, in a Cell journal" (2009 first intestinal organoid, Hubrecht Institute, HUB/Xilis translation background, germ-layer organoid assembly), https://m.thepaper.cn/newsDetail_forward_15836750
- The Paper: "The 'father of organoids' reports in Cell a new organoid containing all key pancreatic cells" (2024-12-02 Cell human fetal pancreatic organoid, three-lineage differentiation and LGR5+ stem cells), https://m.thepaper.cn/newsDetail_forward_29542721
- Science Net / Toutiao: "Biologist accidentally grows miniature organs" (intestinal organoid CF drug testing; 2015 tumor organoid collaboration with Cold Spring Harbor's David Tuveson), http://m.toutiao.com/group/6460637797446844686/
- Second Xiangya Hospital, Central South University: "History of organoid technology" (2007 Lgr5+ lineage tracing, 2009 birth of modern organoid technology, later multi-organ timeline), https://www.xyeyy.com/5/40/120/543/547/content_83828.html
- The Paper: "New human fatty-liver organoids enable CRISPR screening for drug targets" (organoid definition, 2017 breast-cancer organoid biobank, drug and gene screening platforms), https://m.thepaper.cn/newsDetail_forward_22112199

## Repository structure

```
doubao-nobel-organoid-models-skill/
├── README.md            # Chinese abstract
├── README.en.md         # English abstract (section-by-section aligned with Chinese)
├── Topic.lean          # Lean 4 open-conjecture stub (namespace NobelDaily)
├── lakefile.toml        # Lake config; lean_lib named NobelDaily
├── lean-toolchain       # Lean 4 toolchain version pin
├── .gitignore
└── CHANGELOG.md         # 0.1.0 initial entry (bilingual ZH/EN)
```

## License

Repository content is released under Apache-2.0; the Lean stub and documentation do not constitute any research conclusion or prize commitment.
