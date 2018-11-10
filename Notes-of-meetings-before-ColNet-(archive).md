Welcome to the AIDA_ML_SemTech wiki!


## 12/04/2018

* Soft-FK discovery, column matching, schema reverse engineering
	* ML for FK rule combination, rule mining and outlier detection

* ML augmentation with data ontology, e.g., graph structure

* ML augmentation with semantic similarity e.g., distance between categories 
	* Did you mention symbolic-neural reasoning and learning?

* Ontology alignment with semantic embedding
	* Survey on related work

* Zero-shot learning with ontology 
	* Thinking up a prediction problem related to AIDA, instead of image classification

* Linked Data (or Data of Web) exploration
	* Understanding the meaning of columns, the mapping between columns (or entities and relationship), etc. (related to soft-FK discovery)


## 01/05/2018

* Extend Web Table Annotation to Database 
	* Annotate the web table
        * Map web table columns to database columns
        * Support DB annotation and FK discovery.

* Column vector (technical issues in idea #1)
	* Word2Vec pre-train for column/table/cell embedding
	* enough DB schema (Soft-FK ground truths) for training

* Transfer from one web table set to another (interesting evaluation point)

* Combine KG and semantic embedding with outlier detection


## 15/05/2018

* The idea of semantic embedding for expressive ontology axioms
	* Some papers on new semantic embedding algorithms with logic 

## 06/06/2018

* The idea of column type annotation based on one-vs-rest binary classification of cells
	* Learn from ontology entity-class facts, predict ontology class of table cells
	* Case 1: cells have corresponding ontology entities (prediction is for disambiguation)
	* Case 2: new cells (prediction transfer ontology entities to new cells)

* Tricks with word2vec
	* pre-trained word2vec model e.g., ELMo
	* Element-wise embedding, average the vectors, concatenate the vectors, adopt the first and last word
	* more features e.g., similarity to class name, neighboring cells in the row, etc.
	* Using NN for classification, linear interpretation of the final layer for each class, and analyse the distance between classes, etc.

