# Migration from ODO (2014–2015) to OCDO

The ontology's content came from an earlier project called ODO (Ocular Disease Ontology). ODO's term IRIs used the prefix `ODO`. The current edit file, `src/ontology/ocdo-edit.owl`, was built from `ODO_merged_3.owl` (29 April 2015), the most complete ODO version. Only ODO's own classes and their axioms were carried over. The merged copies of ND, OGMS, FMA, BFO and other ontologies were dropped and replaced with ODK import modules.

## What was migrated

| Source | Count | New IDs |
| --- | --- | --- |
| `ODO_0000001`–`ODO_0000324` (numbered terms) | 233 | Same number, new prefix: `OCDO_0000001`–`OCDO_0000324` |
| `ODO#Name` (name-based IRIs) | 42 | `OCDO_0000325`–`OCDO_0000366` |
| 2015 placeholder classes (`semanticweb.org/.../ODO_merged_2#...`) | 352 | `OCDO_0000367`–`OCDO_0000718` |

Each migrated class has a `dcterms:replaces` annotation that points to its old IRI. See the [ODO-to-OCDO identifier mapping](https://github.com/Buffalo-Ontology-Group/Ocular-Disease-Ontology/blob/main/src/mappings/odo-to-ocdo-ids.tsv).

349 of the 352 placeholders had no label. They were given labels generated from their old IRIs (underscores replaced by spaces) and the curation status `uncurated` (`IAO:0000124`).

## Editorial fixes after migration

Every change below is listed in [`odo-migration-fixes.tsv`](odo-migration-fixes.tsv).

- **Labels (101).**
  - Corrected spelling, for example "manifestaiton", "diabetes millitus", "diptheria", "emhysema", "anaridia" and "equitorial staphyloma".
  - Completed two truncated names: "osteogenesis" became "osteogenesis imperfecta", and "periarteritis" became "periarteritis nodosa". In both cases the parent class has the full name.
  - Wrote eponyms the way the existing labels do: capitalized and without the possessive, so "addisons disease" became "Addison disease" (compare "Coats disease").
  - Capitalized "Descemet" and "X-linked".
- **Synonyms (7).** The non-standard `obo:synonym` was replaced with scoped `oboInOwl` synonym properties, and "uvueal melanoma" was corrected to "uveal melanoma".
- **Uveal cancer (`OCDO:0000213`).** Its logical definition (*uveal disease and has material basis some uveal disorder*) was logically equivalent to that of *uveal disease* (`OCDO:0000038`), so the reasoner inferred the two classes were the same. The logical definition was removed, and the asserted parent *uveal disease* was kept.

- **Argyll Robertson pupil (`OCDO:0000069`).** Both text definitions were wrong. One was the generic MeSH definition of pupil disorders. The other described defective sympathetic innervation, which is Horner syndrome. Both were replaced with a definition adapted from DOID:14523, and the definition source was changed from a MeSH link (MeSH no longer has an Argyll Robertson Pupil heading) to DOID:14523. The copied MeSH text was removed from the comment, and the editor note was kept: "It seems that Argyll Robertson pupil is a sign of neurosyphillis, not an ocular disease."
- **Nodular scleritis (`OCDO:0000207`).** A veterinary definition about dogs was removed, and the existing human definition was kept.

## Changes to outside references

- **Anatomy.** Ten FMA classes used in logical definitions were replaced with UBERON classes. Nine follow UBERON's own FMA cross-references. `FMA:67390` (*Vitreous humor proper*) has no cross-reference and was mapped by editor decision to `UBERON:0001797` (*vitreous humor*). See the [FMA-to-Uberon mapping](https://github.com/Buffalo-Ontology-Group/Ocular-Disease-Ontology/blob/main/src/mappings/fma-to-uberon.tsv).
- **Relation.** `BFO:0000052` (*inheres in*, BFO 1.1/2 draft) was replaced with `RO:0000052`.
- **Metadata.** `dc:creator` (Dublin Core elements 1.1) was replaced with `dcterms:creator`, as ODK's QC checks require.
- **OGMS.** OGMS was added as an import, because ODO classes use OGMS parents such as *disease*, *disorder* and *manifestation of a disease*.

## Open items

- `BFO:0000113` (*has material basis at all times*) is used in 17 axioms. It comes from a BFO 2 draft and is not in current BFO. No replacement has been chosen yet.
- `ND:0004000` (*results in*) is used in 1 logical definition. It comes from the Neurological Disease Ontology (ND), which no longer resolves.
- *Uveal cancer* needs a corrected logical definition, for example one based on a neoplasm.
- The ROBOT report lists 10 errors carried over from ODO. They don't block the build.
  - *Posterior scleritis* has two text definitions.
  - Eight classes have two logical definitions: *corneal*, *lacrimal apparatus*, *lens*, *pupil*, *retinal*, *scleral* and *vitreal disease*, and *stromal dystrophies*.
- 409 classes have no text definition, mostly the 2015 placeholders.
