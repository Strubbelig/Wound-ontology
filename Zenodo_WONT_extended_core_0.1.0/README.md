# Wound Ontology extended core, version 0.1.0

The extended core is the Wound Ontology (WONT) 0.1.0 together with 2,998 further classes from an ontology-learning pipeline that drew wound terms from PubMed abstracts: 2,996 that the pipeline placed in the hierarchy over checked edges, below classes of WONT, of the ontologies WONT imports or of BFO, and 2 that the author's axioms name. For these classes the file states their place in the hierarchy and their BFO category; a relation found in the abstracts is stated only where the author accepted it as true of every instance. Each of them carries a label, an editor note and the source mark `wound-ontology-pipeline`; none of them has a textual definition. The whole file is satisfiable under the ELK reasoner.

WONT itself is the curated ontology. The extended core is published so that the result of the extraction can be reused and checked; where only curated content is wanted, use WONT.

WONT is a domain ontology of wounds, wound assessment, wound classification and wound treatment. It is built on the Mid Layer Disease Ontology (MILD) and, through it, on Basic Formal Ontology (BFO 2020). A wound is an injury, and so a MILD material disease entity, that has as part a portion of the skin, alone or in continuity with damaged deeper tissue such as fascia, muscle or bone, and that is the output of a wound development process. Its qualities, such as size, depth, closure and microbial burden, inhere in it. Wound diagnosis and wound classification specialise the diagnostic and classification processes of MILD; a wound classification process has as output a classification result that is about the wound. Wound treatment is a treatment process in which the wound takes part, and a wound dressing is a device that bears a wound coverage function. The kinds of wound healing specialise wound healing of the Gene Ontology. Wound depth is stated through the skin layers of the Foundational Model of Anatomy (FMA), the same FMA that the Comprehensive Ontology of Flaps in Reconstructive Surgery (OFL) uses, and a bridge file binds the part relations of FMA, OFL and BFO to one another. A defect closed by a flap can therefore be described as a WONT wound with the same anatomical classes as the tissues of the flap.

## Facts

- Ontology IRI and version IRI: the same as WONT's (https://bioportal.bioontology.org/ontologies/WONT/0.1.0). The extended core contains all 3,527 triples of WONT unchanged, so it is meant to be used in place of WONT, not together with it.
- Namespace: https://bioportal.bioontology.org/ontologies/WONT/ (prefix `WONT`)
- Created 2026-06-15, last modified 2026-11-01
- 3,446 classes in the WONT namespace: WONT's 448 (443 in use, 5 marked obsolete) and 2,998 added; 48 named individuals, 57 equivalence axioms, 22,413 triples
- 16 object properties, all reused from BFO, RO, OBI and IAO
- Language: OWL 2 DL (Turtle); checked with the ELK reasoner
- Creator: Dr. Moritz Rudolf Franz Valerius Milewski, ORCID https://orcid.org/0009-0006-6251-7592
- License: Creative Commons Attribution 4.0 International (CC BY 4.0)
- Repository and issue tracker: https://github.com/Strubbelig/Wound-ontology

## Files

- `wont_extended_core.ttl`: the ontology.
- `imports/wont_fma_module.owl`: a module of the FMA (OBO release 2020-04-13) with the skin layers WONT's wound depth classes name.
- `imports/fma_ofl_bfo_part_bridge.owl`: binds the part relation of the FMA to that of OFL and OFL's to BFO's.
- `mild/`: MILD 0.1.0 (`mild.ttl`) with its 13 import modules (`mild/modules/`), as WONT imports it.
- `catalog-v001.xml`: maps the import IRIs to the files in this folder, so that Protégé and ROBOT load them locally.

MILD imports BFO 2020 (`http://purl.obolibrary.org/obo/bfo/2020/bfo-core.owl`) and the Relation Ontology (`http://purl.obolibrary.org/obo/ro/releases/2025-12-17/ro.owl`) in full; these are fetched from the web.

## Opening the ontology

Open `wont_extended_core.ttl` in Protégé from this folder; Protégé reads `catalog-v001.xml` automatically. With ROBOT:

    robot --catalog catalog-v001.xml reason --reasoner ELK --input wont_extended_core.ttl --output wont_extended_core-reasoned.owl

## Citation

Milewski MRFV. Wound Ontology extended core, version 0.1.0. 2026. Zenodo. DOI: (assigned on publication).

The extended core was built for the master's thesis "Eine umfassende Ontologie der Wunde" (M.Sc. Biomedical Informatics and Data Science). WONT 0.1.0 and MILD 0.1.0 are also published on their own.
