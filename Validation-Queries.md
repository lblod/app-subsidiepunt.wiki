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
PREFIX m8g: <http://data.europa.eu/m8g/>
PREFIX xsd: <http://www.w3.org/2001/XMLSchema#>

# Sociale cohesieplan 
# Step Aanvraag
# END DATES -> 16 february 2026 - 23:59:59
DELETE {
  GRAPH ?g {
    ?s m8g:endTime ?oldEndTime .
  }
}
INSERT {
  GRAPH ?g {
    <http://data.lblod.info/id/periodes/d8f205d1-4c5e-4f5f-9f84-a6868e11eff5> m8g:endTime "2026-02-16T22:59:59Z"^^xsd:dateTime .
    <http://data.lblod.info/id/periodes/0a9c9627-7f6b-4c11-bef3-f8de493d5211> m8g:endTime "2026-02-16T22:59:59Z"^^xsd:dateTime .
  }
}
WHERE {
  GRAPH ?g {
    VALUES ?s {
      <http://data.lblod.info/id/periodes/d8f205d1-4c5e-4f5f-9f84-a6868e11eff5>
      <http://data.lblod.info/id/periodes/0a9c9627-7f6b-4c11-bef3-f8de493d5211>
    }
    ?s m8g:endTime ?oldEndTime .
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