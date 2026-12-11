# Asset status — cranium

Copyright (c) 2026 Timothy Charles Holborn. CC BY-NC-ND 4.0.

**Alleged state only. Do not claim more or less than this page.**

| Field | Value |
|---|---|
| id | `cranium` |
| system | skeletal |
| sex | common |
| catalog_status | `working_cad` |
| alleged | **teaching_cut** |
| visual_gate | **FAIL** |
| master_vibe | `master/production/organs/cranium.vibe` (41229 bytes) |
| working_dir | `working/cranium/` |
| working_10d_bytes | 564416 |
| stills_present | true |
| teaching_cut | working/cranium/r9c-retry/  
  stamp `20261202-155528-481295-27940-56e6222f`  
  HMC SHA-256 `81ac509fbc696316880a6228d0a4e6b04ababd40b7cca250e7309e296e66d938` |
| named_parts | frontal, parietals, occipital, temporal, mandible body, ramus left, ramus right, cranial cavity |
| recipe | outer vault loft minus solid cranial cavity, remesh 0.68 CC1; named frontal/parietal/temporal lofts; occipital path-mass; mandible body U plus ramus posts under temporals; cavity fill on coronal bisect fill_cap false. No hollow-shell union. compile_emf [6,6,6]. |
| last_reviewed | 2026-12-02 |

## Welfare claim

Vault plus named frontal, parietals, occipital, temporal and mandible so head injury and dental welfare have bone; cranial cavity on the cut so intracranial mass has a space.

## Evidence

Independent supervisor R9C, native stills only (`r9c-retry/`, `preview-cutaway/`). Front: peach frontal, rose/plum parietals at the vertex flanks, gold temporals as lateral blocks, purple occipital at the posterior vertex, cream mandible as a chin U with two ramus posts climbing toward the gold temporals. A small schematic gap remains at the condyle. Side named: parietal against occipital; ramus tubes sit at the inferior temporal. Three-quarter repeats rami posts and purple occipital. Cutaway front and three-quarter: cyan cranial-cavity ring inside an ivory vault rim; named colours around the rim; mandible fragments on the cut. Side cutaway: ivory posterior slab without a floating occipital island; cyan cavity edge. Overlays remain proud blocks. No readable sutures. Schematic (pelvis-class). Not pathology-grade. Not promoted. Visual gate **FAIL**. Supervisor grades from stills.

## Blockers

- Visual gate is FAIL until a clinician can teach pathology overlays from the cut.
- Do not promote to distribution.
- QualiaPortal `load_emf` remount hang is a kernel issue; do not coarsen CAD for it.

## Next delta

Close the remaining condyle gap so each ramus meets the temporal. Host a named fracture overlay later. Keep the cyan cavity. Do not promote.

## History

- 2026-12-02 — Independent supervisor R9C **teaching_cut**. Native stills: ramus posts under temporals, cyan cavity on coronal cut, occipital no longer a floating island. Visual gate **FAIL**. Not promoted.
- 2026-12-02 — WP-R9C-CRANIUM produce. EXIT=0. stamp `20261202-155528-481295-27940-56e6222f`. HMC SHA-256 `81ac509fbc696316880a6228d0a4e6b04ababd40b7cca250e7309e296e66d938`. Working `.10d` 564416 bytes. Stills copied to `working/cranium/r9c-retry/` (preview-cutaway included). Visual gate **FAIL**. Not promoted.
- 2026-12-02 — Independent supervisor R9 **named_block_in**. Named stills: cream mandible reads as a U but rami hang below with a grey gap under the gold temporals. Side cutaway: purple occipital floats off the ivory vault. Cyan cavity remains on the coronal cut. Visual gate **FAIL**. Not promoted.
- 2026-12-02 — WP-R9-CRANIUM produce. stamp `20261202-153328-403946-36324-674d0776`. EXIT=0. working cranium.10d 774400 bytes.
- 2026-12-02 — Independent supervisor **downgraded** to **named_block_in**. Occipital floats; mandible is a chin blob. Visual gate **FAIL**. Not promoted.
- 2026-12-02 — WP-R5-CRANIUM: outer minus cavity, named frontal/parietals/occipital/temporal/mandible, cavity on coronal cut. Alleged **teaching_cut**. Visual gate **FAIL**. EXIT=0 after safer-remesh retry. stamp `20261202-140016-372424-52444-1c2e85f5`.
- 2026-12-02 — Status log created. Alleged **block_in**. Visual gate **unreviewed**. Source vibe 1686 bytes. Working `.10d` 34280 bytes.
