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

#### uniprot-subcellular-locations (Uniprot)
  * Uniprot website: [http://www.uniprot.org](http://www.uniprot.org)
  * MIRIAM registry: [http://www.ebi.ac.uk/miriam/main/collections/MIR:00000005](http://www.ebi.ac.uk/miriam/main/collections/MIR:00000005)

#### GO-subcellular-locations (Gene Ontology)
  * GO website: [http://amigo.geneontology.org/] (http://amigo.geneontology.org/)
  * MIRIAM registry: [http://www.ebi.ac.uk/miriam/main/collections/MIR:00000022] (http://www.ebi.ac.uk/miriam/main/collections/MIR:00000022)

#### PubChem
  * PubChem website: [http://pubchem.ncbi.nlm.nih.gov/] (http://pubchem.ncbi.nlm.nih.gov/)
  * MIRIAM registry: [http://www.ebi.ac.uk/miriam/main/collections/MIR:00000034] (http://www.ebi.ac.uk/miriam/main/collections/MIR:00000034)

#### hms-drugs (HMS LINCS)
  * XXX website: [http://lincs.hms.harvard.edu/db/sm] (http://lincs.hms.harvard.edu/db/sm)
  * MIRIAM registry: [http://www.ebi.ac.uk/miriam/main/collections/MIR:00000546] (http://www.ebi.ac.uk/miriam/main/collections/MIR:00000546)

#### InterPro-protein-domains
  * XXX website: [] ()
  * MIRIAM registry: [] ()

#### bio_process (Custom: GO & MeSH)
  * This is a custom, hand-curated KB; created from GO and MeSH databases.
  * GO website: [http://amigo.geneontology.org/] (http://amigo.geneontology.org/)
  * MeSH website: [http://id.nlm.nih.gov/mesh/] (http://id.nlm.nih.gov/mesh/)
  * MIRIAM registry (GO): [http://www.ebi.ac.uk/miriam/main/collections/MIR:00000022] (http://www.ebi.ac.uk/miriam/main/collections/MIR:00000022)
  * MIRIAM registry (MeSH): [http://www.ebi.ac.uk/miriam/main/collections/MIR:00000560] (http://www.ebi.ac.uk/miriam/main/collections/MIR:00000560)

#### Species (NCBI Taxonomy)
  * Taxonomy website: [http://www.ncbi.nlm.nih.gov/Taxonomy/] (http://www.ncbi.nlm.nih.gov/Taxonomy/)
  * MIRIAM registry: [http://www.ebi.ac.uk/miriam/main/collections/MIR:00000006] (http://www.ebi.ac.uk/miriam/main/collections/MIR:00000006)

#### Cellosaurus
  * Cellosaurus website: [http://web.expasy.org/cellosaurus/] (http://web.expasy.org/cellosaurus/)

#### atcc
  * XXX website: [] ()
  * MIRIAM registry: [] ()

#### tissue-type (Uniprot)
  * Uniprot Tissue List: [http://www.uniprot.org/docs/tisslist.txt] (http://www.uniprot.org/docs/tisslist.txt)

#### CellOntology
  * XXX website: [] ()
  * MIRIAM registry: [] ()

#### Uberon
  * Uberon website: [http://uberon.github.io] (http://uberon.github.io)
  * MIRIAM registry: [http://www.ebi.ac.uk/miriam/main/collections/MIR:00000446] (http://www.ebi.ac.uk/miriam/main/collections/MIR:00000446)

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


