__TOC__

==Variables==
* WormBase release version
* Data files release version
* Species (in configuration file)
* Project ID of species

c_elegans	PRJNA13758	Caenorhabditis elegans  	
c_briggsae	PRJNA10731	Caenorhabditis briggsae	   
p_pacificus	PRJNA12644	Pristionchus pacificus 
b_malayi	PRJNA10729	Brugia malayi	       
o_volvulus	PRJEB513	Onchocerca volvulus	 
c_brenneri	PRJNA20035	Caenorhabditis brenneri	  
c_japonica	PRJNA12591	Caenorhabditis japonica	  
c_remanei	PRJNA53967	Caenorhabditis remanei	 
s_ratti	        PRJEB125	Strongyloides ratti  
 
* Specify WB production release number (is the WB release for which descriptions are being generated)
* Specify release number of data files (usually one behind production release)
* URL for raw data files: <ftp://ftp.ebi.ac.uk/pub/databases/wormbase/releases/>

==Gene data==
* Fetch gene IDs file from the EBI FTP site: 
* Example:</ftp://ftp.ebi.ac.uk/pub/databases/wormbase/releases/WS263/species/c_elegans/PRJNA13758/annotation/c_elegans.PRJNA13758.WS263.geneIDs.txt.gz>  
* Ignore dead genes  
* Ignore pseudogenes  
* If CGC name is not present use sequence name
---
====GO data====
* Fetch GO data from the EBI FTP site  
* Example:  
<ftp://ftp.ebi.ac.uk/pub/databases/wormbase/releases/WS263/species/c_elegans/PRJNA13758/annotation/c_elegans.PRJNA13758.WS263.go_annotations.gaf.gz>  
* Read the above file for the following columns:  
* * Column 2: GeneID    
* * Column 4: Qualifier    
* * Column 5: GO ID  is translated to name using gene_ontology.obo file
* * Column 6: Reference
* * Column 7: Evidence code  
* * Column 8: With (or) From
* * Column 9: Aspect    
* * Column 16: Annotation Extension  
---
### Order of GO  
Molecular Function - F  
Biological Process - P  
Cellular Component - C  
 
### GO terms to exclude
1. Root terms: GO:0008150, GO:0003674 and GO:0005575  (biological process, molecular function, cellular component
2. If Column 4, Qualifier=NOT, ignore that row
3. GO terms with the tag 'is_obsolete: true'
3. Binding (GO:0005488)
4. Protein binding (GO:0005515)
5. macromolecular complex binding (GO:0044877)
This list will probably grow


### Choosing GO terms based on Evidence code priority:
Within each aspect (M, P and C):  
-For identical GO terms the priority list of experimental evidence codes is - EXP, IDA, IPI,IMP, IGI, IEP, IBA, IBD, ISS, ISO, ISA, ISM, IEA, RCA

-For non-identical GO terms, the priority list of evidence codes is by evidence groups:    
1. Experimental - EXP, IDA, IPI, IMP,IGI, IEP; all are equal, if all of these absent, then  
2. Phylogenetic evidence codes - IBA, IBD if absent then
3. Sequence-based analysis - ISS, ISO, ISA, ISM  if absent then
4. Electronic evidence codes - IEA and RCA
*Use IEA with InterPro IDs in the 'with (column 7)' column of GAF
*Ignore keyword mapping from UniProt, identified by contributing database

### Evidence codes to be ignored (will not use unless strong reason to do so):
IC
IKR
IRD

### Sentence templates for molecular function  
**For GO terms with experimental evidence codes:**  
\<Gene> exhibits <MF term>; 

**For all other evidence codes:**  
\<Gene> is predicted to have \<MF term1>, \<MF term2> and \<MF term3> based on sequence-based analysis, phylogenetic analysis and protein domain information;  

If both experimental and other evidence codes are present concatenate as:      
\<Gene> exhibits \<MF term1>, \<MF term2> and \<MF term3>, and is predicted to have \<MF term4>, \<MF term5> and \<MF term6> based on sequence-based and phylogenetic analyses and protein domain information.

### Phrases used
1. prefix phrase:  
*exhibits  
2. postfix phrase:  
*based on sequence-based analysis    
*based on phylogenetic analysis     
*based on protein domain information
---
### Rules for molecular function sentences:
Rule 1: Order the GO terms with experimental evidence codes first, followed by GO terms with other evidence codes.  
   
  
