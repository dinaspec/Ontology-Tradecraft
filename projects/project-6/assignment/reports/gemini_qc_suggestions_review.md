# LLM-suggested QC constraints

Model: gemini-3.5-flash-lite. Each suggestion was tested on `generated/accepted_mappings.ttl`. Review each one and copy the useful ones into `shapes/` or `queries/`.

## 1. same_namespace_mapping_check (SPARQL)

**Purpose:** Detects mapping axioms where both the source and target classes belong to the same ontology namespace.

**Automatic test:** Runs: 0 problem(s) found

```sparql
PREFIX owl: <http://www.w3.org/2002/07/owl#>
PREFIX rdf: <http://www.w3.org/1999/02/22-rdf-syntax-ns#>

SELECT ?axiom ?entity
WHERE {
    ?axiom rdf:type owl:Axiom ;
           owl:annotatedSource ?source ;
           owl:annotatedTarget ?target .
    
    # Check if both share the CommonCoreOntologies namespace
    FILTER(
        (CONTAINS(STR(?source), "CommonCoreOntologies") && CONTAINS(STR(?target), "CommonCoreOntologies")) ||
        (CONTAINS(STR(?source), "obo/MF_") && CONTAINS(STR(?target), "obo/MF_")) ||
        (CONTAINS(STR(?source), "obo/MFOEM_") && CONTAINS(STR(?target), "obo/MFOEM_"))
    )
    BIND(?axiom AS ?entity)
}
```

**Human decision:** _adopt / adapt / reject, and why_

## 2. many_to_one_equivalence_check (SPARQL)

**Purpose:** Catches cases where a single source class is mapped via owl:equivalentClass to multiple distinct target classes.

**Automatic test:** Runs: 0 problem(s) found

```sparql
PREFIX owl: <http://www.w3.org/2002/07/owl#>
PREFIX rdf: <http://www.w3.org/1999/02/22-rdf-syntax-ns#>

SELECT ?source ?entity
WHERE {
    ?axiom1 rdf:type owl:Axiom ;
            owl:annotatedProperty owl:equivalentClass ;
            owl:annotatedSource ?source ;
            owl:annotatedTarget ?target1 .
            
    ?axiom2 rdf:type owl:Axiom ;
            owl:annotatedProperty owl:equivalentClass ;
            owl:annotatedSource ?source ;
            owl:annotatedTarget ?target2 .
            
    FILTER(?target1 != ?target2)
    BIND(?source AS ?entity)
}
```

**Human decision:** _adopt / adapt / reject, and why_

## 3. cyclic_subclass_mapping_check (SPARQL)

**Purpose:** Detects reciprocal subClassOf mappings asserted between the same pair of classes in opposite directions.

**Automatic test:** Runs: 0 problem(s) found

```sparql
PREFIX owl: <http://www.w3.org/2002/07/owl#>
PREFIX rdfs: <http://www.w3.org/2000/01/rdf-schema#>
PREFIX rdf: <http://www.w3.org/1999/02/22-rdf-syntax-ns#>

SELECT ?axiom1 ?entity
WHERE {
    ?axiom1 rdf:type owl:Axiom ;
            owl:annotatedProperty rdfs:subClassOf ;
            owl:annotatedSource ?classA ;
            owl:annotatedTarget ?classB .
            
    ?axiom2 rdf:type owl:Axiom ;
            owl:annotatedProperty rdfs:subClassOf ;
            owl:annotatedSource ?classB ;
            owl:annotatedTarget ?classA .
            
    BIND(?classA AS ?entity)
}
```

**Human decision:** _adopt / adapt / reject, and why_

## 4. unreified_triple_mapping_check (SPARQL)

**Purpose:** Finds graph mapping triples (equivalentClass or subClassOf) that lack a corresponding reified owl:Axiom annotation wrapper.

**Automatic test:** Runs: 0 problem(s) found

```sparql
PREFIX owl: <http://www.w3.org/2002/07/owl#>
PREFIX rdfs: <http://www.w3.org/2000/01/rdf-schema#>
PREFIX rdf: <http://www.w3.org/1999/02/22-rdf-syntax-ns#>

SELECT ?source ?entity
WHERE {
    {
        ?source owl:equivalentClass ?target .
    }
    UNION
    {
        ?source rdfs:subClassOf ?target .
    }
    FILTER(isIRI(?source) && isIRI(?target))
    
    FILTER NOT EXISTS {
        ?axiom rdf:type owl:Axiom ;
               owl:annotatedSource ?source ;
               owl:annotatedTarget ?target .
    }
    
    BIND(?source AS ?entity)
}
```

**Human decision:** _adopt / adapt / reject, and why_
