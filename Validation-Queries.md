```sparql
PREFIX nie:     <http://www.semanticdesktop.org/ontologies/2007/01/19/nie#>
PREFIX dcterms: <http://purl.org/dc/terms/>
PREFIX cube:    <http://purl.org/linked-data/cube#>

# CHECK FIRST STEPS FOR MORE THEN 1 IDENTIFIER
SELECT ?applicationForm (COUNT(?identifier) AS ?identifierCount)
WHERE {
  graph ?g {
    ?applicationForm a <http://lblod.data.gift/vocabularies/subsidie/ApplicationForm> ;
                     nie:identifier ?identifier ;
                     dcterms:isPartOf ?applicationFlowStep .
  }
  # Check that this flow step is the one with cube:order 0 in any graph
  GRAPH ?any {
    ?applicationFlowStep cube:order 0 .
  }
}
GROUP BY ?g ?applicationForm
HAVING (COUNT(?identifier) > 1)
ORDER BY DESC(?identifierCount)
```

```sparql
PREFIX nie:     <http://www.semanticdesktop.org/ontologies/2007/01/19/nie#>
PREFIX dcterms: <http://purl.org/dc/terms/>
PREFIX cube:    <http://purl.org/linked-data/cube#>

SELECT DISTINCT ?consumption ?otherForm ?otherIdentifier ?firstIdentifier
WHERE {
    graph ?g {
      # Step 1: Get the first-step form and its identifier
      ?consumption dcterms:source ?firstForm .
      ?firstForm a <http://lblod.data.gift/vocabularies/subsidie/ApplicationForm> ;
                 nie:identifier ?firstIdentifier ;
                 dcterms:isPartOf ?applicationFlowStep .
      }

  GRAPH ?any {
    ?applicationFlowStep cube:order 0 .
  }

  graph ?g {
    # Step 2: Get all other forms linked to the same consumption
    ?consumption dcterms:source ?otherForm .
    ?otherForm a <http://lblod.data.gift/vocabularies/subsidie/ApplicationForm> ;
               nie:identifier ?otherIdentifier .

    # Step 3: Only keep the forms whose identifier is different from the first step
    FILTER(?otherIdentifier != ?firstIdentifier)
  }
}
```

```sparql
PREFIX subsidie: <http://data.vlaanderen.be/ns/subsidie#>
PREFIX adms:     <http://www.w3.org/ns/adms#>
PREFIX dct:      <http://purl.org/dc/terms/>
PREFIX qb:       <http://purl.org/linked-data/cube#>
PREFIX dcterm: <http://purl.org/dc/terms/>

#This query checks for fietsinfrastructuur if there are any forms that are send in but still have status active
SELECT DISTINCT
  *
WHERE {
  # consumptions in the given step, with the given consumption status
  ?consumption a <http://data.vlaanderen.be/ns/subsidie#SubsidiemaatregelConsumptie> ;
   <http://www.w3.org/2007/uwa/context/common.owl#active> <http://lblod.data.info/id/subsidie-application-flow-steps/ad08beb8-b4a5-4a0e-ae99-1174b3b47d47>; #fiets
    adms:status <http://lblod.data.gift/concepts/c849ca98-455d-4f31-9e95-a3d9d06e4497>. #Active

  ?consumption dcterm:source ?form.
  ?form <http://purl.org/dc/terms/isPartOf> ?step.
  ?step <http://purl.org/linked-data/cube#order> 2 .
  ?form adms:status <http://lblod.data.gift/concepts/9bd8d86d-bb10-4456-a84e-91e9507c374c>.


} LIMIT 100
```

```sparql
# Fin applicationforms without dct:source
PREFIX dct: <http://purl.org/dc/terms/>
SELECT DISTINCT ?g ?s ?o {
  GRAPH ?g {
    ?s a <http://lblod.data.gift/vocabularies/subsidie/ApplicationForm>.
  }

  FILTER NOT EXISTS {
    ?source  dct:source  ?s. 
  }
}
```

```sparql
# Find dangling forms (not connected to a consumption)
PREFIX dct: <http://purl.org/dc/terms/>
SELECT DISTINCT ?s {
  GRAPH ?g {
       ?s a <http://lblod.data.gift/vocabularies/subsidie/ApplicationForm>.
  }

FILTER NOT EXISTS {
  ?source  dct:source  ?s. 
}
}
``