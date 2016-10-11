## Notes
1. Which KBs are used for NER identification is controlled by the [ner_kb.config file](https://github.com/clulab/bioresources/blob/master/ner_kb.config). This file also specifies the mapping of KBs to NER classes and the order in which KBs are searched, if an NER class uses more than a single KB.
2. The current (10/11/2016) mapping from KB to NER class is:
  * uniprot-proteins  =>  Gene_or_gene_product
  * PFAM-families  =>  Family
  * ProteinFamilies  =>  Family
  * uniprot-subcellular-locations  =>  Cellular_component
  * GO-subcellular-locations  =>  Cellular_component
  * PubChem  =>  Simple_chemical
  * hms-drugs  =>  Simple_chemical
  * InterPro-protein-domains  =>  Site
  * bio_process  =>  BioProcess
  * Species  =>  Species
  * Cellosaurus  =>  CellLine
  * atcc  =>  CellLine
  * tissue-type  =>  TissueType
  * CellOntology  =>  CellType
  * Uberon  =>  Organ

## Origin Stories
  * uniprot-proteins
  * PFAM-families
  * ProteinFamilies
  * uniprot-subcellular-locations
  * GO-subcellular-locations
  * PubChem
  * hms-drugs
  * InterPro-protein-domains
  * bio_process
  * Species
  * Cellosaurus
  * atcc
  * tissue-type
  * CellOntology
  * Uberon


