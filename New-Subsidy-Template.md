```
PREFIX mobiliteit: <https://data.vlaanderen.be/ns/mobiliteit#>
PREFIX lblodSubsidie: <http://lblod.data.gift/vocabularies/subsidie/>
PREFIX dct: <http://purl.org/dc/terms/>
PREFIX subsidie: <http://data.vlaanderen.be/ns/subsidie#>
PREFIX gleif: <https://www.gleif.org/ontology/Base/>
PREFIX mu: <http://mu.semte.ch/vocabularies/core/>
PREFIX cpsv: <http://purl.org/vocab/cpsv#>
PREFIX common: <http://www.w3.org/2007/uwa/context/common.owl#>
PREFIX xkos: <http://rdf-vocabulary.ddialliance.org/xkos#>
PREFIX qb: <http://purl.org/linked-data/cube#>

INSERT DATA {
  GRAPH <http://mu.semte.ch/graphs/public> {
    <http://data.lblod.info/id/subsidy-procedural-steps/SUBSIDY-STEP> a subsidie:Subsidieprocedurestap;
      mu:uuid "SUBSIDY-STEP";
      dct:description """SUBSIDY-STEP-NAME""";
      subsidie:Subsidieprocedurestap.type <http://lblod.data.gift/concepts/ee855aae-eb10-44aa-ae01-38c4f6cca0f6>;
      mobiliteit:periode  <http://data.lblod.info/id/periodes/SUBSIDY-PERIODE>.

    # New application flow
    <http://data.lblod.info/id/subsidie-application-flows/SUBSIDY-FLOW> a lblodSubsidie:ApplicationFlow;
      mu:uuid "SUBSIDY-FLOW";
      xkos:belongsTo  <http://data.lblod.info/id/subsidy-measure-offer-series/SUBSIDY-REEKS> ;
      xkos:next <http://data.lblod.info/id/subsidie-application-flow-steps/SUBSIDY-REEKS-STEP> .

    <http://data.lblod.info/id/subsidie-application-flow-steps/SUBSIDY-REEKS-STEP> a lblodSubsidie:ApplicationStep;
      mu:uuid "SUBSIDY-REEKS-STEP";
      qb:order 0;
      dct:references <http://data.lblod.info/id/subsidy-procedural-steps/SUBSIDY-STEP>;
      dct:isPartOf  <http://data.lblod.info/id/subsidie-application-flows/SUBSIDY-FLOW>;
      dct:source <config://forms/safer-spaces/aanvraag/versions/20250314100240-init/form.ttl>.

    # New subsidy step periode from 15 april 2024 (midnight) to 31 mei 2024
    <http://data.lblod.info/id/periodes/SUBSIDY-PERIODE> a <http://data.europa.eu/m8g/PeriodOfTime>;
      mu:uuid "SUBSIDY-PERIODE";
      <http://data.europa.eu/m8g/startTime> "2024-04-14T22:00:00Z"^^<http://www.w3.org/2001/XMLSchema#dateTime>;
      <http://data.europa.eu/m8g/endTime> "2024-05-31T21:59:00Z"^^<http://www.w3.org/2001/XMLSchema#dateTime>.

    # Create new subsidy and link to reeks
    <http://data.lblod.info/id/subsidy-measure-offers/SUBSIDY-MAATREGEL>
      a <http://data.vlaanderen.be/ns/subsidie#SubsidiemaatregelAanbod>;
      mu:uuid "SUBSIDY-MAATREGEL";
      dct:title """SUBSIDY-MAATREGEL-NAME""";
      skos:prefLabel """SUBSIDY-MAATREGEL-NAME""";
      cpsv:follows <http://data.lblod.info/id/subsidy-procedural-steps/SUBSIDY-STEP> ;
      lblodSubsidie:heeftReeks <http://data.lblod.info/id/subsidy-measure-offer-series/SUBSIDY-REEKS> .

    # New subsidiemaatergelaanbodreeks Oproep
    <http://data.lblod.info/id/subsidy-measure-offer-series/SUBSIDY-REEKS> a lblodSubsidie:SubsidiemaatregelAanbodReeks;
      mu:uuid "SUBSIDY-REEKS";
      dct:title "SUBSIDY-REEKS-NAME"@nl;
      dct:description ""@nl ;
      common:active <http://data.lblod.info/id/subsidie-application-flows/SUBSIDY-FLOW> ;
      mobiliteit:periode <http://data.lblod.info/id/periodes/SUBSIDY-REEKS-PERIODE> ;
      lblodSubsidie:heeftSubsidieprocedurestap <http://data.lblod.info/id/subsidy-procedural-steps/SUBSIDY-STEP>.

    # New subsidy periode from 15 april 2024 (midnight) to 31 mei 2024
    <http://data.lblod.info/id/periodes/SUBSIDY-REEKS-PERIODE> a <http://data.europa.eu/m8g/PeriodOfTime>;
      mu:uuid "SUBSIDY-REEKS-PERIODE";
      <http://data.europa.eu/m8g/startTime> "2024-04-14T22:00:00Z"^^<http://www.w3.org/2001/XMLSchema#dateTime>;
      <http://data.europa.eu/m8g/endTime> "2024-05-31T21:59:00Z"^^<http://www.w3.org/2001/XMLSchema#dateTime>.
  }
}
```

Decide who can CRUD the subsidy

```
;

INSERT DATA {
  GRAPH <http://mu.semte.ch/graphs/public> {
    <http://lblod.data.info/id/subsidy-measure-offers/SUBSIDY-MAATREGEL> <http://data.europa.eu/m8g/hasCriterion>
      <http://data.lblod.info/id/criterions/28fe1648-dd25-4772-b5e9-0eed4e8f4b90>, # Economische Actoren
      <http://data.lblod.info/id/criterions/8c32faa4-1167-4fee-932f-3d453e59b09a>, # Ocmw
      <http://data.lblod.info/id/criterions/f5ea0615-0b0a-47db-a38c-6097ff80815d>. # Gemeente
  }
}
```