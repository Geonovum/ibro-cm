<section id="informatiemodel_imibro_conceptueel_domein_gebouwen_objecttype_bouwlaag" data-md-element="42143d74-1657-42dd-929c-dc2b67ccd866" data-md-kind="Objecttype">
<h2>Bouwlaag</h2>

<table style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#Bouwlaag</td>
</tr>
<tr data-md-field="naam">
<th>Naam</th>
<td>Bouwlaag</td>
</tr>
<tr data-md-field="herkomst" data-md-detail>
<th>Herkomst</th>
<td>EMSO</td>
</tr>
<tr data-md-field="definitie" data-md-definition>
<th>Definitie</th>
<td>Verzameling van ruimten die zijn gelegen op hetzelfde niveau binnen een gebouw</td>
</tr>
<tr data-md-field="herkomstDefinitie" data-md-detail>
<th>Herkomst definitie</th>
<td>Gebaseerd op de definitie van het begrip Bouwlaag (IfcBuildingStorey) uit de concepten rondom Bouwwerkinformatiemodellen (BIM)</td>
</tr>
<tr data-md-field="toelichting">
<th>Toelichting</th>
<td>In een later stadium zullen registratieregels worden opgesteld waarin een nadere invulling wordt gegeven aan de interpretatie die aan bouwlaag moet worden gegeven.</td>
</tr>
<tr data-md-field="begrip">
<th>Begrip</th>
<td>
<a href="https://definities.geostandaarden.nl/ibro/id/begrip/bouwlaag">https://definities.geostandaarden.nl/ibro/id/begrip/bouwlaag</a></td>
</tr>
<tr data-md-field="populatie">
<th>Populatie</th>
<td>Het betreft hier ten opzichte van de bestaande basisregistraties een nieuw objecttype.</td>
</tr>
<tr data-md-field="datumOpname" data-md-detail>
<th>Datum opname</th>
<td>2025-06-30</td>
</tr>
<tbody>
</tbody>
</table>

<section class="notoc">
<h5>Details generalisaties van Bouwlaag</h5>
<table id="informatiemodel_imibro_conceptueel_domein_gebouwen_objecttype_bouwlaag_generalisatie_reeel_object" data-md-element="1a04e95d-7ad3-43ab-bc33-63d4ddad8efb" data-md-kind="Generalisatie" style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#Bouwlaag.generalisatie-ReeelObject</td>
</tr>
<tr data-md-field="subtype">
<th>Subtype</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_gebouwen_objecttype_bouwlaag" data-md-ref="42143d74-1657-42dd-929c-dc2b67ccd866">Bouwlaag</a>
</td>
</tr>
<tr data-md-field="supertype">
<th>Supertype</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_kern_objecttype_reeel_object" data-md-ref="eb4e8b35-9c7d-47ed-80b7-526f428d64b8">ReeelObject</a>
</td>
</tr>
<tr data-md-field="datumOpname" data-md-detail>
<th>Datum opname</th>
<td>2025-06-30</td>
</tr>
<tr data-md-field="mixin">
<th>Mixin</th>
<td>Nee</td>
</tr>
<tbody>
</tbody>
</table>
<table id="informatiemodel_imibro_conceptueel_domein_gebouwen_objecttype_bouwlaag_generalisatie_gebouw" data-md-element="9c9f4bf2-a041-4732-9209-12fc0d3a6bd9" data-md-kind="Generalisatie" style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#Bouwlaag.generalisatie-Gebouw</td>
</tr>
<tr data-md-field="subtype">
<th>Subtype</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_gebouwen_objecttype_bouwlaag" data-md-ref="42143d74-1657-42dd-929c-dc2b67ccd866">Bouwlaag</a>
</td>
</tr>
<tr data-md-field="supertype">
<th>Supertype</th>
<td>
<a class="link" href="#informatiemodel_nen3610_domein_semantisch_model_objecttype_gebouw" data-md-ref="b62020d5-7481-437d-b09c-656ee55e2bd9">Gebouw (NEN 3610:2022 - Basismodel geo-informatie)</a>
</td>
</tr>
<tr data-md-field="datumOpname" data-md-detail>
<th>Datum opname</th>
<td>2025-06-30</td>
</tr>
<tr data-md-field="mixin">
<th>Mixin</th>
<td>Nee</td>
</tr>
<tbody>
</tbody>
</table>
</section>

<section class="notoc">
<h5>Overzicht attribuutsoorten van Bouwlaag</h5>
<table data-md-summary style="width: 100%">
<colgroup style="width: 25%"></colgroup>
<colgroup style="width: 50%"></colgroup>
<colgroup style="width: 18%"></colgroup>
<colgroup style="width: 7%"></colgroup>
<tbody>
<tr>
  <th>Naam</th>
  <th>Definitie</th>
  <th>Type</th>
  <th>Kard</th>
</tr>
<tr>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_gebouwen_objecttype_bouwlaag_attribuutsoort_bouwlaagnummer" data-md-ref="483f1c46-7209-4ace-8dab-f69090780438">bouwlaagnummer</a>
</td>
<td>
Niveau waarop een bouwlaag zich bevindt</td>
<td>
<a class="external-link" href="https://docs.geostandaarden.nl/mim/mim/#primitief-datatype-1"> Integer</a>
</td>
<td>
1</td>
</tr>
</tbody>
</table>
</section>

<section class="notoc">
<h5>Overzicht relaties van Bouwlaag</h5>
<table data-md-summary style="width: 100%">
<colgroup style="width: 50%"></colgroup>
<colgroup style="width: 50%"></colgroup>
<tbody>
<tr>
  <th>Relatie</th>
  <th>Definitie</th>
</tr>
<tr>
<td>
Bouwlaag <a class="link" href="#informatiemodel_imibro_conceptueel_domein_gebouwen_objecttype_bouwlaag_relatiesoort_ligt_in" data-md-ref="1daec138-36d6-4d7f-820e-d5f2a16874e9">ligtIn</a>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_gebouwen_objecttype_pand" data-md-ref="44edc5f6-a832-45d9-8bdc-4693b58d5c42">Pand</a>
[ 1 ]
</td>
<td>
Object waarin dit object ligt.</td>
</tr>
<tr>
<td>
Bouwlaag <a class="link" href="#informatiemodel_imibro_conceptueel_domein_gebouwen_objecttype_bouwlaag_generalisatie_reeel_object" data-md-ref="1a04e95d-7ad3-43ab-bc33-63d4ddad8efb">is specialisatie van</a>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_kern_objecttype_reeel_object" data-md-ref="eb4e8b35-9c7d-47ed-80b7-526f428d64b8">ReeelObject</a>
</td>
<td>
Geo-object dat zich geheel materieel manifesteert.</td>
</tr>
<tr>
<td>
Bouwlaag <a class="link" href="#informatiemodel_imibro_conceptueel_domein_gebouwen_objecttype_bouwlaag_generalisatie_gebouw" data-md-ref="9c9f4bf2-a041-4732-9209-12fc0d3a6bd9">is specialisatie van</a>
<a class="link" href="#informatiemodel_nen3610_domein_semantisch_model_objecttype_gebouw" data-md-ref="b62020d5-7481-437d-b09c-656ee55e2bd9">Gebouw (NEN 3610:2022 - Basismodel geo-informatie)</a>
</td>
<td>
Overdekte en geheel of gedeeltelijk met wanden omsloten constructie bedoeld voor het in een afgeschermde omgeving onderbrengen van mensen, dieren of voorwerpen of voor de productie van goederen.</td>
</tr>
</tbody>
</table>
</section>

<section class="notoc">
<h5>Details attribuutsoorten van Bouwlaag</h5>
<section class="notoc" id="informatiemodel_imibro_conceptueel_domein_gebouwen_objecttype_bouwlaag_attribuutsoort_bouwlaagnummer" data-md-element="483f1c46-7209-4ace-8dab-f69090780438" data-md-kind="Attribuutsoort">
<h6>bouwlaagnummer</h6>
<p><strong>Attribuutsoort bouwlaagnummer van <a class="link" href="#informatiemodel_imibro_conceptueel_domein_gebouwen_objecttype_bouwlaag" data-md-ref="42143d74-1657-42dd-929c-dc2b67ccd866">Bouwlaag</a></strong></p><table style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#bouwlaagnummer</td>
</tr>
<tr data-md-field="naam">
<th>Naam</th>
<td>bouwlaagnummer</td>
</tr>
<tr data-md-field="herkomst" data-md-detail>
<th>Herkomst</th>
<td>EMSO</td>
</tr>
<tr data-md-field="definitie" data-md-definition>
<th>Definitie</th>
<td>Niveau waarop een bouwlaag zich bevindt</td>
</tr>
<tr data-md-field="herkomstDefinitie" data-md-detail>
<th>Herkomst definitie</th>
<td>EMSO</td>
</tr>
<tr data-md-field="toelichting">
<th>Toelichting</th>
<td>Voor de nummering van de bouwlaag geldt:

* Tweede kelder laag = bouwlaagnummer -2
* Kelder = bouwlaagnummer -1
* Begane grond = bouwlaagnummer 0
* Eerste verdieping = bouwlaagnummer 1
* Tweede verdieping = bouwlaagnummer 2</td>
</tr>
<tr data-md-field="datumOpname" data-md-detail>
<th>Datum opname</th>
<td>2025-06-30</td>
</tr>
<tr data-md-field="identificerend">
<th>Identificerend</th>
<td>Nee</td>
</tr>
<tr data-md-field="type">
<th>Type</th>
<td>
<a class="external-link" href="https://docs.geostandaarden.nl/mim/mim/#primitief-datatype-1"> Integer</a>
</td>
</tr>
<tr data-md-field="kardinaliteit">
<th>Kardinaliteit</th>
<td>1</td>
</tr>
<tr data-md-field="indicatieAfleidbaar">
<th>Indicatie afleidbaar</th>
<td>Nee</td>
</tr>
<tr data-md-field="indicatieClassificerend">
<th>Indicatie classificerend</th>
<td>Nee</td>
</tr>
<tbody>
</tbody>
</table>
</section>
</section>

<section class="notoc">
<h5>Details Relatiesoorten van Bouwlaag</h5>
<section class="notoc" id="informatiemodel_imibro_conceptueel_domein_gebouwen_objecttype_bouwlaag_relatiesoort_ligt_in" data-md-element="1daec138-36d6-4d7f-820e-d5f2a16874e9" data-md-kind="Relatiesoort">
<h6>ligtIn</h6>
<p><strong>Relatiesoort ligtIn van <a class="link" href="#informatiemodel_imibro_conceptueel_domein_gebouwen_objecttype_bouwlaag" data-md-ref="42143d74-1657-42dd-929c-dc2b67ccd866">Bouwlaag</a></strong></p><table style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#ligtIn</td>
</tr>
<tr data-md-field="naam">
<th>Naam</th>
<td>ligtIn</td>
</tr>
<tr data-md-field="alias">
<th>Alias</th>
<td>ligt in</td>
</tr>
<tr data-md-field="herkomst" data-md-detail>
<th>Herkomst</th>
<td>IMIBRO</td>
</tr>
<tr data-md-field="definitie" data-md-definition>
<th>Definitie</th>
<td>Object waarin dit object ligt.</td>
</tr>
<tr data-md-field="herkomstDefinitie" data-md-detail>
<th>Herkomst definitie</th>
<td>IMIBRO</td>
</tr>
<tr data-md-field="datumOpname" data-md-detail>
<th>Datum opname</th>
<td>2025-06-30</td>
</tr>
<tr data-md-field="identificerend">
<th>Identificerend</th>
<td>Nee</td>
</tr>
<tr data-md-field="kardinaliteit">
<th>Kardinaliteit</th>
<td>1</td>
</tr>
<tr data-md-field="kardinaliteitRelatieBron">
<th>Kardinaliteit relatie bron</th>
<td>1..*</td>
</tr>
<tr data-md-field="unidirectioneel">
<th>Unidirectioneel</th>
<td>Ja</td>
</tr>
<tr data-md-field="aggregatietype">
<th>Aggregatietype</th>
<td>Geen</td>
</tr>
<tr data-md-field="indicatieAfleidbaar">
<th>Indicatie afleidbaar</th>
<td>Nee</td>
</tr>
<tr data-md-field="bron">
<th>Bron</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_gebouwen_objecttype_bouwlaag" data-md-ref="42143d74-1657-42dd-929c-dc2b67ccd866">Bouwlaag</a>
</td>
</tr>
<tr data-md-field="doel">
<th>Doel</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_gebouwen_objecttype_pand" data-md-ref="44edc5f6-a832-45d9-8bdc-4693b58d5c42">Pand</a>
</td>
</tr>
<tbody>
</tbody>
</table>
</section>
</section>

</section>
