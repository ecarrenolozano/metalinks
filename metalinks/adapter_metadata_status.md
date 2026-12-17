# MetaLinks adapter metadata status

| Name of adapter | Sources used | Format | Metadata Croissant |
|---|---|---|---|
| **scConnect** | `ligands.csv`; `interactions.csv`; `hmdb_mapping.csv` | CSV | [Yes](metadata/scConnect_croissant.jsonld) |
| **NeuronChat** | `NeuronChatDB_human.csv`; `Neuronchat_table.csv`; `missing_symbols.csv`; pypath identifier mappings | CSV; programmatic mappings | [Yes](metadata/neuronchat_croissant.jsonld) |
| **STITCH** | `9606.actions.v5.0.tsv`; `9606.protein_chemical.links.detailed.v5.0.tsv`; HMDB identifiers; Ensembl → UniProt mappings | TSV; XML through pypath; programmatic mappings | [Yes](metadata/stitch_croissant.jsonld) |
| **Cellinker** | `human-sMOL.txt`; `hmdb_mapping.csv` | Tab-separated TXT; CSV | [Yes](metadata/celllinker_croissant.jsonld) |
| **CellPhoneDB** | `Cellphone_suptab4_curated.xlsx`; `missing_symbols.csv`; gene-symbol mappings | XLSX; CSV; programmatic mappings | [Yes](metadata/cellphonedb_croissant.jsonld) |
| **Rhea** | `rhea-reactions.txt`; `rhea2uniprot_human.tsv`; `hmdb_mapping.csv` | Structured TXT → convert; comma-separated `.tsv` → rename to `.csv`; CSV | No |
| **HMR / Human-GEM** | `Human-GEM.mat`; `genes.tsv`; `reactions.tsv`; `metabolites.tsv`; gene-symbol mappings | MATLAB MAT → convert; TSV; programmatic mappings | No |
| **Recon3D** | `Recon3D_301.mat`; `recon_gene_symbols.csv`; `metmap_curated.csv`; `hmdb_mapping.csv`; gene-symbol mappings | MATLAB MAT → convert; semicolon-delimited CSV → normalize; tab-separated `.csv` → rename; CSV; programmatic mappings | No |
| **HMDB** | HMDB metabolite records; `hmdb_protein_mapping.csv`; `hmdb_reactions_full_status.csv`; `TransportDB2.0_translated.tsv` | XML → convert; CSV; TSV | No |
| **UniProt** | UniProt protein annotations; GtoPdb `targets_and_families.csv`; identifier mappings | Programmatic queries → export; CSV | No |

“Yes” indicates an adapter-specific Croissant file exists; it
does not imply every programmatic dependency is documented.

Status is based on the local adapter implementations, `create_knowledge_graph.py`,
and the files in `metalinks/metadata/`, reviewed on 2026-12-15. Cellinker's file
and its two dataset entries were checked on 2026-12-17.

CellPhoneDB's regenerated file and both embedded datasets were checked on
2026-12-17. Validation passed; all 22 Table 11 upstream authors are retained,
Elias Farr is Creator of both dataset versions, and the placeholder creator has
been removed. Both source checksums match. All three workbook sheets (44 fields)
and the fallback mapping table (2 fields) are present with field examples.
The workbook also retains Elias Farr as Publisher; remove that duplicate role
to follow the agreed attribution convention. Advisory warnings concern the two
Git-based versions and the fallback table's missing formal citation. The runtime
mapping snapshot remains undocumented.
