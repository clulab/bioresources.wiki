## Origin Stories
#### uniprot-proteins (Uniprot)
  * Uniprot website: [http://www.uniprot.org](http://www.uniprot.org)
  * MIRIAM registry: [http://www.ebi.ac.uk/miriam/main/collections/MIR:00000005](http://www.ebi.ac.uk/miriam/main/collections/MIR:00000005)

#### PFAM-families (PFAM)
  * PFAM website: [http://pfam.xfam.org](http://pfam.xfam.org)
  * MIRIAM registry: [http://www.ebi.ac.uk/miriam/main/collections/MIR:00000028](http://www.ebi.ac.uk/miriam/main/collections/MIR:00000028)

#### ProteinFamilies (InterPro)
  * InterPro website: [http://www.ebi.ac.uk/interpro](http://www.ebi.ac.uk/interpro)
  * MIRIAM registry: [http://www.ebi.ac.uk/miriam/main/collections/MIR:00000011] (http://www.ebi.ac.uk/miriam/main/collections/MIR:00000011)

#### uniprot-subcellular-locations
  * Uniprot website: [http://www.uniprot.org](http://www.uniprot.org)
  * MIRIAM registry: [http://www.ebi.ac.uk/miriam/main/collections/MIR:00000005](http://www.ebi.ac.uk/miriam/main/collections/MIR:00000005)

#### GO-subcellular-locations
  * XXX website: [http://amigo.geneontology.org/] (http://amigo.geneontology.org/)
  * MIRIAM registry: [http://www.ebi.ac.uk/miriam/main/collections/MIR:00000022] (http://www.ebi.ac.uk/miriam/main/collections/MIR:00000022)

#### PubChem
  * XXX website: [] ()
  * MIRIAM registry: [] ()

#### hms-drugs
  * XXX website: [] ()
  * MIRIAM registry: [] ()

#### InterPro-protein-domains
  * XXX website: [] ()
  * MIRIAM registry: [] ()

#### bio_process
  * XXX website: [] ()
  * MIRIAM registry: [] ()

#### Species
  * XXX website: [] ()
  * MIRIAM registry: [] ()

#### Cellosaurus
  * XXX website: [] ()
  * MIRIAM registry: [] ()

#### atcc
  * XXX website: [] ()
  * MIRIAM registry: [] ()

#### tissue-type
  * XXX website: [] ()
  * MIRIAM registry: [] ()

#### CellOntology
  * XXX website: [] ()
  * MIRIAM registry: [] ()

#### Uberon
  * XXX website: [] ()
  * MIRIAM registry: [] ()

## Misc Notes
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


