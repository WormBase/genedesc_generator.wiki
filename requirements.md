### Variables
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

### Gene data
* Fetch gene IDs file from the EBI FTP site: 
* Example:</ftp://ftp.ebi.ac.uk/pub/databases/wormbase/releases/WS263/species/c_elegans/PRJNA13758/annotation/c_elegans.PRJNA13758.WS263.geneIDs.txt.gz>  
* Ignore dead genes  
* Ignore pseudogenes  
* If CGC name is not present use sequence name

### GO data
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

Evidence code priority:
Within each aspect (M, P and C):  
-For identical GO terms the priority list of experimental evidence codes is (  
-




### Architecture
* Object/class: DataFetcher
* Functions: get_gene_data  
get_go_data  
read_go_data  
read_go_ontology  

