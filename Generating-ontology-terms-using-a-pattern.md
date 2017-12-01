The main use case for `dosdp-tools` (and the [DOS-DP framework](https://github.com/dosumis/dead_simple_owl_design_patterns)) is managing a set of ontology terms, which all follow a common logical pattern, by simply collecting the unique aspect of each term as a line in a spreadsheet. For example, we may be developing an ontology of environmental exposures. We would like to have terms in our ontology which represent exposure to a variety of stressors, such as chemicals, radiation, social stresses, etc. 

## Creating an ontology of environmental exposures

To maximize reuse and facilitate data integration, we can build our exposure concepts by referencing terms from domain-specific ontologies, such as the [Chemical Entities of Biological Interest Ontology (ChEBI)](https://www.ebi.ac.uk/chebi/) for chemicals. By modeling each exposure concept in the same way, we can use a reasoner to leverage the chemical classification provided by ChEBI to provide a classification for our exposure concepts. Since each exposure concept has a logical definition based on our data model for exposure, there is no need to manually manage the classification hierarchy. Let's say our model for exposure concepts hold that an "exposure" is an event with a particular input (the thing the target is exposed to):

`'exposure to X' EquivalentTo 'exposure event' and 'has input' some X`

If we need an ontology class to represent 'exposure to sarin' (bad news!), we can simply use the term [sarin](http://purl.obolibrary.org/obo/CHEBI_75701) from ChEBI, and create a logical definition:

`'exposure to sarin' EquivalentTo 'exposure event' and 'has input' some sarin`

We can go ahead and create some other concepts we need for our exposure data:

`'exposure to asbestos' EquivalentTo 'exposure event' and 'has input' some asbestos`

`'exposure to chemical substance' EquivalentTo 'exposure event' and 'has input' some 'chemical substance'`

These definitions again can reference terms provided by ChEBI: [asbestos](http://purl.obolibrary.org/obo/CHEBI_46661) and [chemical substance](http://purl.obolibrary.org/obo/CHEBI_59999)

## Classifying our concepts

Since the three concepts we've created all follow the same logical model, their hierarchical relationship can be logically determined by the relationships of the chemicals they reference. ChEBI asserts this structure for those terms:

```
'chemical substance'
         |
         |
   --------------
  |              |
  |              |
sarin        asbestos
```

Based on this, an OWL reasoner can atomically tell us the relationships between our exposure concepts:

```
        'exposure to chemical substance'
                       |
                       |
           --------------------------
          |                          |
          |                          |
'exposure to sarin'        'exposure to asbestos'
```

To support this, we simply need to declare the ChEBI OWL file as an `owl:import` in our exposure ontology, and use an OWL reasoner such as ELK.