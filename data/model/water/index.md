<h2 id="informatiemodel_imibro_conceptueel_domein_water" data-md-element="da1db502-849e-4d47-a9a4-374bcb34e055" data-md-kind="Domein">Domein Water</h2>

<figure data-md-diagram="34525629-bc17-4daa-8e7e-9e81f88c8c46">
<div data-include="data/model/water/package-view.svg" data-include-format="html"><img src="data/model/water/package-view.png" alt="Domein Water" loading="lazy"></div>
<figcaption>Domein Water</figcaption>
</figure>

### Objecttypen

<section id="informatiemodel_imibro_conceptueel_domein_water_objecttype_oppervlaktewater" data-md-element="e9e25b2a-aef1-498d-9ff7-6bc41ad16532" data-md-kind="Objecttype">
<h4>Oppervlaktewater</h4>

<table style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#Oppervlaktewater</td>
</tr>
<tr data-md-field="naam">
<th>Naam</th>
<td>Oppervlaktewater</td>
</tr>
<tr data-md-field="herkomst" data-md-detail>
<th>Herkomst</th>
<td>EMSO</td>
</tr>
<tr data-md-field="definitie" data-md-definition>
<th>Definitie</th>
<td>Massa van water dat de bodem bedekt of in normale omstandigheden kan bedekken.</td>
</tr>
<tr data-md-field="herkomstDefinitie" data-md-detail>
<th>Herkomst definitie</th>
<td>NEN 3610:2022 nl</td>
</tr>
<tr data-md-field="toelichting">
<th>Toelichting</th>
<td>Dit objecttype is gelijk aan het objecttype Oppervlaktewater uit NEN 3610, maar is opgenomen als specialisatie daarvan omdat er specifieke kenmerken voor zijn gedefinieerd.</td>
</tr>
<tr data-md-field="begrip">
<th>Begrip</th>
<td>
<a href="https://definities.geostandaarden.nl/ibro/id/begrip/oppervlaktewater">https://definities.geostandaarden.nl/ibro/id/begrip/oppervlaktewater</a></td>
</tr>
<tr data-md-field="datumOpname" data-md-detail>
<th>Datum opname</th>
<td>2025-06-30</td>
</tr>
<tbody>
</tbody>
</table>

<section class="notoc">
<h5>Details generalisaties van Oppervlaktewater</h5>
<table id="informatiemodel_imibro_conceptueel_domein_water_objecttype_oppervlaktewater_generalisatie_reeel_object" data-md-element="8d0d52b6-7ca9-4704-9cff-1b2dd1a0956c" data-md-kind="Generalisatie" style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#Oppervlaktewater.generalisatie-ReeelObject</td>
</tr>
<tr data-md-field="subtype">
<th>Subtype</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_water_objecttype_oppervlaktewater" data-md-ref="e9e25b2a-aef1-498d-9ff7-6bc41ad16532">Oppervlaktewater</a>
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
<table id="informatiemodel_imibro_conceptueel_domein_water_objecttype_oppervlaktewater_generalisatie_oppervlaktewater" data-md-element="4d593fb9-d1e6-468a-827b-358fba86f249" data-md-kind="Generalisatie" style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#Oppervlaktewater.generalisatie-Oppervlaktewater</td>
</tr>
<tr data-md-field="subtype">
<th>Subtype</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_water_objecttype_oppervlaktewater" data-md-ref="e9e25b2a-aef1-498d-9ff7-6bc41ad16532">Oppervlaktewater</a>
</td>
</tr>
<tr data-md-field="supertype">
<th>Supertype</th>
<td>
<a class="link" href="#informatiemodel_nen3610_domein_semantisch_model_objecttype_oppervlaktewater" data-md-ref="011f032f-bc22-4fad-9fc9-ae861370e303">Oppervlaktewater (NEN 3610:2022 - Basismodel geo-informatie)</a>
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
<h5>Overzicht relaties van Oppervlaktewater</h5>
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
Oppervlaktewater <a class="link" href="#informatiemodel_imibro_conceptueel_domein_water_objecttype_oppervlaktewater_generalisatie_reeel_object" data-md-ref="8d0d52b6-7ca9-4704-9cff-1b2dd1a0956c">is specialisatie van</a>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_kern_objecttype_reeel_object" data-md-ref="eb4e8b35-9c7d-47ed-80b7-526f428d64b8">ReeelObject</a>
</td>
<td>
Geo-object dat zich geheel materieel manifesteert.</td>
</tr>
<tr>
<td>
Oppervlaktewater <a class="link" href="#informatiemodel_imibro_conceptueel_domein_water_objecttype_oppervlaktewater_generalisatie_oppervlaktewater" data-md-ref="4d593fb9-d1e6-468a-827b-358fba86f249">is specialisatie van</a>
<a class="link" href="#informatiemodel_nen3610_domein_semantisch_model_objecttype_oppervlaktewater" data-md-ref="011f032f-bc22-4fad-9fc9-ae861370e303">Oppervlaktewater (NEN 3610:2022 - Basismodel geo-informatie)</a>
</td>
<td>
Massa van water dat de bodem bedekt of in normale omstandigheden kan bedekken.</td>
</tr>
</tbody>
</table>
</section>

<section id="informatiemodel_imibro_conceptueel_domein_water_objecttype_watervlakte" data-md-element="de508ebd-8ab4-4559-83c4-017b93444f4e" data-md-kind="Objecttype">
<h5>Watervlakte</h5>

<table style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#Watervlakte</td>
</tr>
<tr data-md-field="naam">
<th>Naam</th>
<td>Watervlakte</td>
</tr>
<tr data-md-field="herkomst" data-md-detail>
<th>Herkomst</th>
<td>EMSO</td>
</tr>
<tr data-md-field="definitie" data-md-definition>
<th>Definitie</th>
<td>Een niet langgerekte verlaging in het aardoppervlak van natuurlijke of kunstmatige oorsprong, die permanent of periodiek water bevat.</td>
</tr>
<tr data-md-field="herkomstDefinitie" data-md-detail>
<th>Herkomst definitie</th>
<td>gebaseerd op Aquo-standaard</td>
</tr>
<tr data-md-field="toelichting">
<th>Toelichting</th>
<td>Het betreft hier enkel het aanwezige water bij het voorgeschreven waterpeil. Het bij dit waterpeil droog liggende gedeelte van de oever valt niet binnen de afbakening van dit object.</td>
</tr>
<tr data-md-field="begrip">
<th>Begrip</th>
<td>
<a href="https://definities.geostandaarden.nl/ibro/id/begrip/watervlakte">https://definities.geostandaarden.nl/ibro/id/begrip/watervlakte</a></td>
</tr>
<tr data-md-field="populatie">
<th>Populatie</th>
<td>Het betreft hier grotendeels de bestaande populatie watervlakte en zee zoals deze is opgenomen in de basisregistratie grootschalige topografie.</td>
</tr>
<tr data-md-field="datumOpname" data-md-detail>
<th>Datum opname</th>
<td>2025-06-30</td>
</tr>
<tbody>
</tbody>
</table>

<section class="notoc">
<h5>Details generalisaties van Watervlakte</h5>
<table id="informatiemodel_imibro_conceptueel_domein_water_objecttype_watervlakte_generalisatie_oppervlaktewater" data-md-element="c83079c6-f9d3-4247-aa5c-9d614a62d0c4" data-md-kind="Generalisatie" style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#Watervlakte.generalisatie-Oppervlaktewater</td>
</tr>
<tr data-md-field="subtype">
<th>Subtype</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_water_objecttype_watervlakte" data-md-ref="de508ebd-8ab4-4559-83c4-017b93444f4e">Watervlakte</a>
</td>
</tr>
<tr data-md-field="supertype">
<th>Supertype</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_water_objecttype_oppervlaktewater" data-md-ref="e9e25b2a-aef1-498d-9ff7-6bc41ad16532">Oppervlaktewater</a>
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
<h5>Overzicht attribuutsoorten van Watervlakte</h5>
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
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_water_objecttype_watervlakte_attribuutsoort_indicatie_primair" data-md-ref="928389ad-13bc-4770-b5e9-64ceb9243336">indicatiePrimair</a>
</td>
<td>
Deze watervlakte is al dan niet een hoofdverbinding in het watersysteem.</td>
<td>
<a class="external-link" href="https://docs.geostandaarden.nl/mim/mim/#primitief-datatype-1"> Boolean</a>
</td>
<td>
1</td>
</tr>
</tbody>
</table>
</section>

<section class="notoc">
<h5>Overzicht relaties van Watervlakte</h5>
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
Watervlakte <a class="link" href="#informatiemodel_imibro_conceptueel_domein_water_objecttype_watervlakte_generalisatie_oppervlaktewater" data-md-ref="c83079c6-f9d3-4247-aa5c-9d614a62d0c4">is specialisatie van</a>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_water_objecttype_oppervlaktewater" data-md-ref="e9e25b2a-aef1-498d-9ff7-6bc41ad16532">Oppervlaktewater</a>
</td>
<td>
Massa van water dat de bodem bedekt of in normale omstandigheden kan bedekken.</td>
</tr>
</tbody>
</table>
</section>

<section class="notoc">
<h5>Details attribuutsoorten van Watervlakte</h5>
<section class="notoc" id="informatiemodel_imibro_conceptueel_domein_water_objecttype_watervlakte_attribuutsoort_indicatie_primair" data-md-element="928389ad-13bc-4770-b5e9-64ceb9243336" data-md-kind="Attribuutsoort">
<h6>indicatiePrimair</h6>
<p><strong>Attribuutsoort indicatiePrimair van <a class="link" href="#informatiemodel_imibro_conceptueel_domein_water_objecttype_watervlakte" data-md-ref="de508ebd-8ab4-4559-83c4-017b93444f4e">Watervlakte</a></strong></p><table style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#indicatiePrimair</td>
</tr>
<tr data-md-field="naam">
<th>Naam</th>
<td>indicatiePrimair</td>
</tr>
<tr data-md-field="alias">
<th>Alias</th>
<td>indicatie primair</td>
</tr>
<tr data-md-field="herkomst" data-md-detail>
<th>Herkomst</th>
<td>EMSO</td>
</tr>
<tr data-md-field="definitie" data-md-definition>
<th>Definitie</th>
<td>Deze watervlakte is al dan niet een hoofdverbinding in het watersysteem.</td>
</tr>
<tr data-md-field="herkomstDefinitie" data-md-detail>
<th>Herkomst definitie</th>
<td>EMSO</td>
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
<a class="external-link" href="https://docs.geostandaarden.nl/mim/mim/#primitief-datatype-1"> Boolean</a>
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

<section id="informatiemodel_imibro_conceptueel_domein_water_objecttype_meer" data-md-element="28dd6f85-3f86-4d8e-be5e-5e7bdfd5f642" data-md-kind="Objecttype">
<h6>Meer</h6>

<table style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#Meer</td>
</tr>
<tr data-md-field="naam">
<th>Naam</th>
<td>Meer</td>
</tr>
<tr data-md-field="herkomst" data-md-detail>
<th>Herkomst</th>
<td>EMSO</td>
</tr>
<tr data-md-field="definitie" data-md-definition>
<th>Definitie</th>
<td>Watervlakte (meestal zoet) die op natuurlijke wijze dan wel door menselijk ingrijpen (ingraving of afsluiting) is ontstaan.</td>
</tr>
<tr data-md-field="herkomstDefinitie" data-md-detail>
<th>Herkomst definitie</th>
<td>EMSO</td>
</tr>
<tr data-md-field="begrip">
<th>Begrip</th>
<td>
<a href="https://definities.geostandaarden.nl/ibro/id/begrip/meer">https://definities.geostandaarden.nl/ibro/id/begrip/meer</a></td>
</tr>
<tr data-md-field="datumOpname" data-md-detail>
<th>Datum opname</th>
<td>2025-06-30</td>
</tr>
<tbody>
</tbody>
</table>

<section class="notoc">
<h5>Details generalisaties van Meer</h5>
<table id="informatiemodel_imibro_conceptueel_domein_water_objecttype_meer_generalisatie_watervlakte" data-md-element="de98fdd2-454f-4f03-b6f8-89cb9c73b7ae" data-md-kind="Generalisatie" style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#Meer.generalisatie-Watervlakte</td>
</tr>
<tr data-md-field="subtype">
<th>Subtype</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_water_objecttype_meer" data-md-ref="28dd6f85-3f86-4d8e-be5e-5e7bdfd5f642">Meer</a>
</td>
</tr>
<tr data-md-field="supertype">
<th>Supertype</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_water_objecttype_watervlakte" data-md-ref="de508ebd-8ab4-4559-83c4-017b93444f4e">Watervlakte</a>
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
<h5>Overzicht relaties van Meer</h5>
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
Meer <a class="link" href="#informatiemodel_imibro_conceptueel_domein_water_objecttype_meer_generalisatie_watervlakte" data-md-ref="de98fdd2-454f-4f03-b6f8-89cb9c73b7ae">is specialisatie van</a>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_water_objecttype_watervlakte" data-md-ref="de508ebd-8ab4-4559-83c4-017b93444f4e">Watervlakte</a>
</td>
<td>
Een niet langgerekte verlaging in het aardoppervlak van natuurlijke of kunstmatige oorsprong, die permanent of periodiek water bevat.</td>
</tr>
</tbody>
</table>
</section>

</section>

<section id="informatiemodel_imibro_conceptueel_domein_water_objecttype_plas" data-md-element="941dde73-b81e-4c35-8c5e-73f8d71bb930" data-md-kind="Objecttype">
<h6>Plas</h6>

<table style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#Plas</td>
</tr>
<tr data-md-field="naam">
<th>Naam</th>
<td>Plas</td>
</tr>
<tr data-md-field="herkomst" data-md-detail>
<th>Herkomst</th>
<td>EMSO</td>
</tr>
<tr data-md-field="definitie" data-md-definition>
<th>Definitie</th>
<td>Waterpartij, ontstaan door de winning van delfstoffen in dagbouw, die in contact staat met de vrije grondwaterspiegel.</td>
</tr>
<tr data-md-field="herkomstDefinitie" data-md-detail>
<th>Herkomst definitie</th>
<td>EMSO</td>
</tr>
<tr data-md-field="begrip">
<th>Begrip</th>
<td>
<a href="https://definities.geostandaarden.nl/ibro/id/begrip/plas">https://definities.geostandaarden.nl/ibro/id/begrip/plas</a></td>
</tr>
<tr data-md-field="datumOpname" data-md-detail>
<th>Datum opname</th>
<td>2025-06-30</td>
</tr>
<tbody>
</tbody>
</table>

<section class="notoc">
<h5>Details generalisaties van Plas</h5>
<table id="informatiemodel_imibro_conceptueel_domein_water_objecttype_plas_generalisatie_watervlakte" data-md-element="42cfead9-0541-4be3-8f73-8fd2d76773e2" data-md-kind="Generalisatie" style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#Plas.generalisatie-Watervlakte</td>
</tr>
<tr data-md-field="subtype">
<th>Subtype</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_water_objecttype_plas" data-md-ref="941dde73-b81e-4c35-8c5e-73f8d71bb930">Plas</a>
</td>
</tr>
<tr data-md-field="supertype">
<th>Supertype</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_water_objecttype_watervlakte" data-md-ref="de508ebd-8ab4-4559-83c4-017b93444f4e">Watervlakte</a>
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
<h5>Overzicht relaties van Plas</h5>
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
Plas <a class="link" href="#informatiemodel_imibro_conceptueel_domein_water_objecttype_plas_generalisatie_watervlakte" data-md-ref="42cfead9-0541-4be3-8f73-8fd2d76773e2">is specialisatie van</a>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_water_objecttype_watervlakte" data-md-ref="de508ebd-8ab4-4559-83c4-017b93444f4e">Watervlakte</a>
</td>
<td>
Een niet langgerekte verlaging in het aardoppervlak van natuurlijke of kunstmatige oorsprong, die permanent of periodiek water bevat.</td>
</tr>
</tbody>
</table>
</section>

</section>

<section id="informatiemodel_imibro_conceptueel_domein_water_objecttype_ven" data-md-element="e2ff72b4-a1bb-4f70-a378-ef7c3e09e2fe" data-md-kind="Objecttype">
<h6>Ven</h6>

<table style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#Ven</td>
</tr>
<tr data-md-field="naam">
<th>Naam</th>
<td>Ven</td>
</tr>
<tr data-md-field="herkomst" data-md-detail>
<th>Herkomst</th>
<td>EMSO</td>
</tr>
<tr data-md-field="definitie" data-md-definition>
<th>Definitie</th>
<td>Natuurlijk ontstaan meer op zandgrond.</td>
</tr>
<tr data-md-field="herkomstDefinitie" data-md-detail>
<th>Herkomst definitie</th>
<td>EMSO</td>
</tr>
<tr data-md-field="begrip">
<th>Begrip</th>
<td>
<a href="https://definities.geostandaarden.nl/ibro/id/begrip/ven">https://definities.geostandaarden.nl/ibro/id/begrip/ven</a></td>
</tr>
<tr data-md-field="datumOpname" data-md-detail>
<th>Datum opname</th>
<td>2025-06-30</td>
</tr>
<tbody>
</tbody>
</table>

<section class="notoc">
<h5>Details generalisaties van Ven</h5>
<table id="informatiemodel_imibro_conceptueel_domein_water_objecttype_ven_generalisatie_watervlakte" data-md-element="505216b9-a00c-4764-89ee-7b9868bd821f" data-md-kind="Generalisatie" style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#Ven.generalisatie-Watervlakte</td>
</tr>
<tr data-md-field="subtype">
<th>Subtype</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_water_objecttype_ven" data-md-ref="e2ff72b4-a1bb-4f70-a378-ef7c3e09e2fe">Ven</a>
</td>
</tr>
<tr data-md-field="supertype">
<th>Supertype</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_water_objecttype_watervlakte" data-md-ref="de508ebd-8ab4-4559-83c4-017b93444f4e">Watervlakte</a>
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
<h5>Overzicht relaties van Ven</h5>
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
Ven <a class="link" href="#informatiemodel_imibro_conceptueel_domein_water_objecttype_ven_generalisatie_watervlakte" data-md-ref="505216b9-a00c-4764-89ee-7b9868bd821f">is specialisatie van</a>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_water_objecttype_watervlakte" data-md-ref="de508ebd-8ab4-4559-83c4-017b93444f4e">Watervlakte</a>
</td>
<td>
Een niet langgerekte verlaging in het aardoppervlak van natuurlijke of kunstmatige oorsprong, die permanent of periodiek water bevat.</td>
</tr>
</tbody>
</table>
</section>

</section>

<section id="informatiemodel_imibro_conceptueel_domein_water_objecttype_vijver" data-md-element="c2153b5a-4856-40dd-b912-01d2331a6be5" data-md-kind="Objecttype">
<h6>Vijver</h6>

<table style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#Vijver</td>
</tr>
<tr data-md-field="naam">
<th>Naam</th>
<td>Vijver</td>
</tr>
<tr data-md-field="herkomst" data-md-detail>
<th>Herkomst</th>
<td>EMSO</td>
</tr>
<tr data-md-field="definitie" data-md-definition>
<th>Definitie</th>
<td>Gegraven waterpartij, aangelegd in stedelijke omgeving of in een parklandschap.</td>
</tr>
<tr data-md-field="herkomstDefinitie" data-md-detail>
<th>Herkomst definitie</th>
<td>EMSO</td>
</tr>
<tr data-md-field="begrip">
<th>Begrip</th>
<td>
<a href="https://definities.geostandaarden.nl/ibro/id/begrip/vijver">https://definities.geostandaarden.nl/ibro/id/begrip/vijver</a></td>
</tr>
<tr data-md-field="datumOpname" data-md-detail>
<th>Datum opname</th>
<td>2025-06-30</td>
</tr>
<tbody>
</tbody>
</table>

<section class="notoc">
<h5>Details generalisaties van Vijver</h5>
<table id="informatiemodel_imibro_conceptueel_domein_water_objecttype_vijver_generalisatie_watervlakte" data-md-element="0e240709-285e-4fdd-8bfe-1185f2100e6d" data-md-kind="Generalisatie" style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#Vijver.generalisatie-Watervlakte</td>
</tr>
<tr data-md-field="subtype">
<th>Subtype</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_water_objecttype_vijver" data-md-ref="c2153b5a-4856-40dd-b912-01d2331a6be5">Vijver</a>
</td>
</tr>
<tr data-md-field="supertype">
<th>Supertype</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_water_objecttype_watervlakte" data-md-ref="de508ebd-8ab4-4559-83c4-017b93444f4e">Watervlakte</a>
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
<h5>Overzicht relaties van Vijver</h5>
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
Vijver <a class="link" href="#informatiemodel_imibro_conceptueel_domein_water_objecttype_vijver_generalisatie_watervlakte" data-md-ref="0e240709-285e-4fdd-8bfe-1185f2100e6d">is specialisatie van</a>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_water_objecttype_watervlakte" data-md-ref="de508ebd-8ab4-4559-83c4-017b93444f4e">Watervlakte</a>
</td>
<td>
Een niet langgerekte verlaging in het aardoppervlak van natuurlijke of kunstmatige oorsprong, die permanent of periodiek water bevat.</td>
</tr>
</tbody>
</table>
</section>

</section>

<section id="informatiemodel_imibro_conceptueel_domein_water_objecttype_zee" data-md-element="8666b7e5-ff1f-4c82-a6f3-5fb90cd5181f" data-md-kind="Objecttype">
<h6>Zee</h6>

<table style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#Zee</td>
</tr>
<tr data-md-field="naam">
<th>Naam</th>
<td>Zee</td>
</tr>
<tr data-md-field="herkomst" data-md-detail>
<th>Herkomst</th>
<td>EMSO</td>
</tr>
<tr data-md-field="definitie" data-md-definition>
<th>Definitie</th>
<td>Uitgestrekt oppervlak zout water.</td>
</tr>
<tr data-md-field="herkomstDefinitie" data-md-detail>
<th>Herkomst definitie</th>
<td>EMSO</td>
</tr>
<tr data-md-field="begrip">
<th>Begrip</th>
<td>
<a href="https://definities.geostandaarden.nl/ibro/id/begrip/zee">https://definities.geostandaarden.nl/ibro/id/begrip/zee</a></td>
</tr>
<tr data-md-field="datumOpname" data-md-detail>
<th>Datum opname</th>
<td>2025-06-30</td>
</tr>
<tbody>
</tbody>
</table>

<section class="notoc">
<h5>Details generalisaties van Zee</h5>
<table id="informatiemodel_imibro_conceptueel_domein_water_objecttype_zee_generalisatie_watervlakte" data-md-element="5ec177f3-66b0-4cff-a610-41d08c765d89" data-md-kind="Generalisatie" style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#Zee.generalisatie-Watervlakte</td>
</tr>
<tr data-md-field="subtype">
<th>Subtype</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_water_objecttype_zee" data-md-ref="8666b7e5-ff1f-4c82-a6f3-5fb90cd5181f">Zee</a>
</td>
</tr>
<tr data-md-field="supertype">
<th>Supertype</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_water_objecttype_watervlakte" data-md-ref="de508ebd-8ab4-4559-83c4-017b93444f4e">Watervlakte</a>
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
<h5>Overzicht relaties van Zee</h5>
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
Zee <a class="link" href="#informatiemodel_imibro_conceptueel_domein_water_objecttype_zee_generalisatie_watervlakte" data-md-ref="5ec177f3-66b0-4cff-a610-41d08c765d89">is specialisatie van</a>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_water_objecttype_watervlakte" data-md-ref="de508ebd-8ab4-4559-83c4-017b93444f4e">Watervlakte</a>
</td>
<td>
Een niet langgerekte verlaging in het aardoppervlak van natuurlijke of kunstmatige oorsprong, die permanent of periodiek water bevat.</td>
</tr>
</tbody>
</table>
</section>

</section>
</section>

<section id="informatiemodel_imibro_conceptueel_domein_water_objecttype_watergang" data-md-element="2ed04a33-21e3-4da8-bcbb-c7f5a4643a3f" data-md-kind="Objecttype">
<h5>Watergang</h5>

<table style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#Watergang</td>
</tr>
<tr data-md-field="naam">
<th>Naam</th>
<td>Watergang</td>
</tr>
<tr data-md-field="herkomst" data-md-detail>
<th>Herkomst</th>
<td>EMSO</td>
</tr>
<tr data-md-field="definitie" data-md-definition>
<th>Definitie</th>
<td>Langgerekte verlaging in het aardoppervlak van natuurlijke of kunstmatige oorsprong die permanent of periodiek water bevat.</td>
</tr>
<tr data-md-field="herkomstDefinitie" data-md-detail>
<th>Herkomst definitie</th>
<td>AQUO lex</td>
</tr>
<tr data-md-field="toelichting">
<th>Toelichting</th>
<td>Het betreft hier enkel het aanwezige water bij het voorgeschreven waterpeil. Het bij dit waterpeil droog liggende gedeelte van de oever valt niet binnen de afbakening van dit object.</td>
</tr>
<tr data-md-field="begrip">
<th>Begrip</th>
<td>
<a href="https://definities.geostandaarden.nl/ibro/id/begrip/watergang">https://definities.geostandaarden.nl/ibro/id/begrip/watergang</a></td>
</tr>
<tr data-md-field="populatie">
<th>Populatie</th>
<td>Het betreft hier grotendeels de bestaande populatie waterloop zoals deze is opgenomen in de basisregistratie grootschalige topografie.</td>
</tr>
<tr data-md-field="datumOpname" data-md-detail>
<th>Datum opname</th>
<td>2025-06-30</td>
</tr>
<tbody>
</tbody>
</table>

<section class="notoc">
<h5>Details generalisaties van Watergang</h5>
<table id="informatiemodel_imibro_conceptueel_domein_water_objecttype_watergang_generalisatie_oppervlaktewater" data-md-element="289b03ea-f252-4c40-b6d4-85dff5d1273d" data-md-kind="Generalisatie" style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#Watergang.generalisatie-Oppervlaktewater</td>
</tr>
<tr data-md-field="subtype">
<th>Subtype</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_water_objecttype_watergang" data-md-ref="2ed04a33-21e3-4da8-bcbb-c7f5a4643a3f">Watergang</a>
</td>
</tr>
<tr data-md-field="supertype">
<th>Supertype</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_water_objecttype_oppervlaktewater" data-md-ref="e9e25b2a-aef1-498d-9ff7-6bc41ad16532">Oppervlaktewater</a>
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
<h5>Overzicht attribuutsoorten van Watergang</h5>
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
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_water_objecttype_watergang_attribuutsoort_indicatie_primair" data-md-ref="91b541a6-0cb7-4aff-857a-2d8a8ca643d6">indicatiePrimair</a>
</td>
<td>
Deze watergang is al dan niet een hoofdverbinding in het watersysteem.</td>
<td>
<a class="external-link" href="https://docs.geostandaarden.nl/mim/mim/#primitief-datatype-1"> Boolean</a>
</td>
<td>
1</td>
</tr>
</tbody>
</table>
</section>

<section class="notoc">
<h5>Overzicht relaties van Watergang</h5>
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
Watergang <a class="link" href="#informatiemodel_imibro_conceptueel_domein_water_objecttype_watergang_generalisatie_oppervlaktewater" data-md-ref="289b03ea-f252-4c40-b6d4-85dff5d1273d">is specialisatie van</a>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_water_objecttype_oppervlaktewater" data-md-ref="e9e25b2a-aef1-498d-9ff7-6bc41ad16532">Oppervlaktewater</a>
</td>
<td>
Massa van water dat de bodem bedekt of in normale omstandigheden kan bedekken.</td>
</tr>
</tbody>
</table>
</section>

<section class="notoc">
<h5>Details attribuutsoorten van Watergang</h5>
<section class="notoc" id="informatiemodel_imibro_conceptueel_domein_water_objecttype_watergang_attribuutsoort_indicatie_primair" data-md-element="91b541a6-0cb7-4aff-857a-2d8a8ca643d6" data-md-kind="Attribuutsoort">
<h6>indicatiePrimair</h6>
<p><strong>Attribuutsoort indicatiePrimair van <a class="link" href="#informatiemodel_imibro_conceptueel_domein_water_objecttype_watergang" data-md-ref="2ed04a33-21e3-4da8-bcbb-c7f5a4643a3f">Watergang</a></strong></p><table style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#indicatiePrimair</td>
</tr>
<tr data-md-field="naam">
<th>Naam</th>
<td>indicatiePrimair</td>
</tr>
<tr data-md-field="herkomst" data-md-detail>
<th>Herkomst</th>
<td>EMSO</td>
</tr>
<tr data-md-field="definitie" data-md-definition>
<th>Definitie</th>
<td>Deze watergang is al dan niet een hoofdverbinding in het watersysteem.</td>
</tr>
<tr data-md-field="herkomstDefinitie" data-md-detail>
<th>Herkomst definitie</th>
<td>EMSO</td>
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
<a class="external-link" href="https://docs.geostandaarden.nl/mim/mim/#primitief-datatype-1"> Boolean</a>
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

<section id="informatiemodel_imibro_conceptueel_domein_water_objecttype_beek" data-md-element="5423f1b5-037a-466f-a82a-c5bd9c05ad82" data-md-kind="Objecttype">
<h6>Beek</h6>

<table style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#Beek</td>
</tr>
<tr data-md-field="naam">
<th>Naam</th>
<td>Beek</td>
</tr>
<tr data-md-field="herkomst" data-md-detail>
<th>Herkomst</th>
<td>EMSO</td>
</tr>
<tr data-md-field="definitie" data-md-definition>
<th>Definitie</th>
<td>Natuurlijke smalle watergang zonder getij, die veelal doorwaadbaar is en afwatert op een rivier.</td>
</tr>
<tr data-md-field="herkomstDefinitie" data-md-detail>
<th>Herkomst definitie</th>
<td>EMSO</td>
</tr>
<tr data-md-field="begrip">
<th>Begrip</th>
<td>
<a href="https://definities.geostandaarden.nl/ibro/id/begrip/beek">https://definities.geostandaarden.nl/ibro/id/begrip/beek</a></td>
</tr>
<tr data-md-field="datumOpname" data-md-detail>
<th>Datum opname</th>
<td>2025-06-30</td>
</tr>
<tbody>
</tbody>
</table>

<section class="notoc">
<h5>Details generalisaties van Beek</h5>
<table id="informatiemodel_imibro_conceptueel_domein_water_objecttype_beek_generalisatie_watergang" data-md-element="0c8a98fc-45c4-4f6f-8fd7-55d7c09853d1" data-md-kind="Generalisatie" style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#Beek.generalisatie-Watergang</td>
</tr>
<tr data-md-field="subtype">
<th>Subtype</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_water_objecttype_beek" data-md-ref="5423f1b5-037a-466f-a82a-c5bd9c05ad82">Beek</a>
</td>
</tr>
<tr data-md-field="supertype">
<th>Supertype</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_water_objecttype_watergang" data-md-ref="2ed04a33-21e3-4da8-bcbb-c7f5a4643a3f">Watergang</a>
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
<h5>Overzicht relaties van Beek</h5>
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
Beek <a class="link" href="#informatiemodel_imibro_conceptueel_domein_water_objecttype_beek_generalisatie_watergang" data-md-ref="0c8a98fc-45c4-4f6f-8fd7-55d7c09853d1">is specialisatie van</a>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_water_objecttype_watergang" data-md-ref="2ed04a33-21e3-4da8-bcbb-c7f5a4643a3f">Watergang</a>
</td>
<td>
Langgerekte verlaging in het aardoppervlak van natuurlijke of kunstmatige oorsprong die permanent of periodiek water bevat.</td>
</tr>
</tbody>
</table>
</section>

</section>

<section id="informatiemodel_imibro_conceptueel_domein_water_objecttype_gracht" data-md-element="62d27fb1-a090-4715-a37b-65c15124e014" data-md-kind="Objecttype">
<h6>Gracht</h6>

<table style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#Gracht</td>
</tr>
<tr data-md-field="naam">
<th>Naam</th>
<td>Gracht</td>
</tr>
<tr data-md-field="herkomst" data-md-detail>
<th>Herkomst</th>
<td>EMSO</td>
</tr>
<tr data-md-field="definitie" data-md-definition>
<th>Definitie</th>
<td>Gegraven watergang die hoofdzakelijk voorkomt in oude steden.</td>
</tr>
<tr data-md-field="herkomstDefinitie" data-md-detail>
<th>Herkomst definitie</th>
<td>EMSO</td>
</tr>
<tr data-md-field="begrip">
<th>Begrip</th>
<td>
<a href="https://definities.geostandaarden.nl/ibro/id/begrip/gracht">https://definities.geostandaarden.nl/ibro/id/begrip/gracht</a></td>
</tr>
<tr data-md-field="datumOpname" data-md-detail>
<th>Datum opname</th>
<td>2025-06-30</td>
</tr>
<tbody>
</tbody>
</table>

<section class="notoc">
<h5>Details generalisaties van Gracht</h5>
<table id="informatiemodel_imibro_conceptueel_domein_water_objecttype_gracht_generalisatie_watergang" data-md-element="62a82eba-475d-4c88-9368-5f562e140977" data-md-kind="Generalisatie" style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#Gracht.generalisatie-Watergang</td>
</tr>
<tr data-md-field="subtype">
<th>Subtype</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_water_objecttype_gracht" data-md-ref="62d27fb1-a090-4715-a37b-65c15124e014">Gracht</a>
</td>
</tr>
<tr data-md-field="supertype">
<th>Supertype</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_water_objecttype_watergang" data-md-ref="2ed04a33-21e3-4da8-bcbb-c7f5a4643a3f">Watergang</a>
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
<h5>Overzicht relaties van Gracht</h5>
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
Gracht <a class="link" href="#informatiemodel_imibro_conceptueel_domein_water_objecttype_gracht_generalisatie_watergang" data-md-ref="62a82eba-475d-4c88-9368-5f562e140977">is specialisatie van</a>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_water_objecttype_watergang" data-md-ref="2ed04a33-21e3-4da8-bcbb-c7f5a4643a3f">Watergang</a>
</td>
<td>
Langgerekte verlaging in het aardoppervlak van natuurlijke of kunstmatige oorsprong die permanent of periodiek water bevat.</td>
</tr>
</tbody>
</table>
</section>

</section>

<section id="informatiemodel_imibro_conceptueel_domein_water_objecttype_kanaal" data-md-element="11e5276a-d9f5-4e32-859d-a701d940658f" data-md-kind="Objecttype">
<h6>Kanaal</h6>

<table style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#Kanaal</td>
</tr>
<tr data-md-field="naam">
<th>Naam</th>
<td>Kanaal</td>
</tr>
<tr data-md-field="herkomst" data-md-detail>
<th>Herkomst</th>
<td>EMSO</td>
</tr>
<tr data-md-field="definitie" data-md-definition>
<th>Definitie</th>
<td>Gegraven grote watergang die dient voor scheepvaart en/of watertransport.</td>
</tr>
<tr data-md-field="herkomstDefinitie" data-md-detail>
<th>Herkomst definitie</th>
<td>EMSO</td>
</tr>
<tr data-md-field="begrip">
<th>Begrip</th>
<td>
<a href="https://definities.geostandaarden.nl/ibro/id/begrip/kanaal">https://definities.geostandaarden.nl/ibro/id/begrip/kanaal</a></td>
</tr>
<tr data-md-field="datumOpname" data-md-detail>
<th>Datum opname</th>
<td>2025-06-30</td>
</tr>
<tbody>
</tbody>
</table>

<section class="notoc">
<h5>Details generalisaties van Kanaal</h5>
<table id="informatiemodel_imibro_conceptueel_domein_water_objecttype_kanaal_generalisatie_watergang" data-md-element="9a4a2bb7-5396-460e-b02e-b38e51242059" data-md-kind="Generalisatie" style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#Kanaal.generalisatie-Watergang</td>
</tr>
<tr data-md-field="subtype">
<th>Subtype</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_water_objecttype_kanaal" data-md-ref="11e5276a-d9f5-4e32-859d-a701d940658f">Kanaal</a>
</td>
</tr>
<tr data-md-field="supertype">
<th>Supertype</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_water_objecttype_watergang" data-md-ref="2ed04a33-21e3-4da8-bcbb-c7f5a4643a3f">Watergang</a>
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
<h5>Overzicht relaties van Kanaal</h5>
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
Kanaal <a class="link" href="#informatiemodel_imibro_conceptueel_domein_water_objecttype_kanaal_generalisatie_watergang" data-md-ref="9a4a2bb7-5396-460e-b02e-b38e51242059">is specialisatie van</a>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_water_objecttype_watergang" data-md-ref="2ed04a33-21e3-4da8-bcbb-c7f5a4643a3f">Watergang</a>
</td>
<td>
Langgerekte verlaging in het aardoppervlak van natuurlijke of kunstmatige oorsprong die permanent of periodiek water bevat.</td>
</tr>
</tbody>
</table>
</section>

</section>

<section id="informatiemodel_imibro_conceptueel_domein_water_objecttype_rivier" data-md-element="bcd4068f-f810-44af-a78f-542cb3d4211a" data-md-kind="Objecttype">
<h6>Rivier</h6>

<table style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#Rivier</td>
</tr>
<tr data-md-field="naam">
<th>Naam</th>
<td>Rivier</td>
</tr>
<tr data-md-field="herkomst" data-md-detail>
<th>Herkomst</th>
<td>EMSO</td>
</tr>
<tr data-md-field="definitie" data-md-definition>
<th>Definitie</th>
<td>Water dat door atmosferische neerslag op hellende terreinen valt, vloeit, voor zover het niet verdampt of door planten wordt opgenomen, tezamen tot een watergang en stroomt naar laaggelegen streken.</td>
</tr>
<tr data-md-field="herkomstDefinitie" data-md-detail>
<th>Herkomst definitie</th>
<td>EMSO</td>
</tr>
<tr data-md-field="begrip">
<th>Begrip</th>
<td>
<a href="https://definities.geostandaarden.nl/ibro/id/begrip/rivier">https://definities.geostandaarden.nl/ibro/id/begrip/rivier</a></td>
</tr>
<tr data-md-field="datumOpname" data-md-detail>
<th>Datum opname</th>
<td>2025-06-30</td>
</tr>
<tbody>
</tbody>
</table>

<section class="notoc">
<h5>Details generalisaties van Rivier</h5>
<table id="informatiemodel_imibro_conceptueel_domein_water_objecttype_rivier_generalisatie_watergang" data-md-element="c26b7b09-d2f9-4952-9717-1928810c0edd" data-md-kind="Generalisatie" style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#Rivier.generalisatie-Watergang</td>
</tr>
<tr data-md-field="subtype">
<th>Subtype</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_water_objecttype_rivier" data-md-ref="bcd4068f-f810-44af-a78f-542cb3d4211a">Rivier</a>
</td>
</tr>
<tr data-md-field="supertype">
<th>Supertype</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_water_objecttype_watergang" data-md-ref="2ed04a33-21e3-4da8-bcbb-c7f5a4643a3f">Watergang</a>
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
<h5>Overzicht relaties van Rivier</h5>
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
Rivier <a class="link" href="#informatiemodel_imibro_conceptueel_domein_water_objecttype_rivier_generalisatie_watergang" data-md-ref="c26b7b09-d2f9-4952-9717-1928810c0edd">is specialisatie van</a>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_water_objecttype_watergang" data-md-ref="2ed04a33-21e3-4da8-bcbb-c7f5a4643a3f">Watergang</a>
</td>
<td>
Langgerekte verlaging in het aardoppervlak van natuurlijke of kunstmatige oorsprong die permanent of periodiek water bevat.</td>
</tr>
</tbody>
</table>
</section>

</section>

<section id="informatiemodel_imibro_conceptueel_domein_water_objecttype_sloot" data-md-element="ef38635a-3ace-4cc2-a336-52c1ae41e4e9" data-md-kind="Objecttype">
<h6>Sloot</h6>

<table style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#Sloot</td>
</tr>
<tr data-md-field="naam">
<th>Naam</th>
<td>Sloot</td>
</tr>
<tr data-md-field="herkomst" data-md-detail>
<th>Herkomst</th>
<td>EMSO</td>
</tr>
<tr data-md-field="definitie" data-md-definition>
<th>Definitie</th>
<td>Watergang van beperkte breedte die stilstaand of langzaam stromend water bevat, en die is aangelegd met als doel het beheersen van het waterpeil.</td>
</tr>
<tr data-md-field="herkomstDefinitie" data-md-detail>
<th>Herkomst definitie</th>
<td>EMSO</td>
</tr>
<tr data-md-field="begrip">
<th>Begrip</th>
<td>
<a href="https://definities.geostandaarden.nl/ibro/id/begrip/sloot">https://definities.geostandaarden.nl/ibro/id/begrip/sloot</a></td>
</tr>
<tr data-md-field="datumOpname" data-md-detail>
<th>Datum opname</th>
<td>2025-06-30</td>
</tr>
<tbody>
</tbody>
</table>

<section class="notoc">
<h5>Details generalisaties van Sloot</h5>
<table id="informatiemodel_imibro_conceptueel_domein_water_objecttype_sloot_generalisatie_watergang" data-md-element="266ed2d2-ee4a-4111-a93f-3d4f553ce013" data-md-kind="Generalisatie" style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#Sloot.generalisatie-Watergang</td>
</tr>
<tr data-md-field="subtype">
<th>Subtype</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_water_objecttype_sloot" data-md-ref="ef38635a-3ace-4cc2-a336-52c1ae41e4e9">Sloot</a>
</td>
</tr>
<tr data-md-field="supertype">
<th>Supertype</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_water_objecttype_watergang" data-md-ref="2ed04a33-21e3-4da8-bcbb-c7f5a4643a3f">Watergang</a>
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
<h5>Overzicht relaties van Sloot</h5>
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
Sloot <a class="link" href="#informatiemodel_imibro_conceptueel_domein_water_objecttype_sloot_generalisatie_watergang" data-md-ref="266ed2d2-ee4a-4111-a93f-3d4f553ce013">is specialisatie van</a>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_water_objecttype_watergang" data-md-ref="2ed04a33-21e3-4da8-bcbb-c7f5a4643a3f">Watergang</a>
</td>
<td>
Langgerekte verlaging in het aardoppervlak van natuurlijke of kunstmatige oorsprong die permanent of periodiek water bevat.</td>
</tr>
</tbody>
</table>
</section>

</section>
</section>

<section id="informatiemodel_imibro_conceptueel_domein_water_objecttype_getijdengebied" data-md-element="ce5ea523-3ee2-41ce-9371-a57a1983078e" data-md-kind="Objecttype">
<h5>Getijdengebied</h5>

<table style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#Getijdengebied</td>
</tr>
<tr data-md-field="naam">
<th>Naam</th>
<td>Getijdengebied</td>
</tr>
<tr data-md-field="herkomst" data-md-detail>
<th>Herkomst</th>
<td>EMSO</td>
</tr>
<tr data-md-field="definitie" data-md-definition>
<th>Definitie</th>
<td>Geheel of gedeeltelijk droogvallende gronden die buitendijks gelegen zijn.</td>
</tr>
<tr data-md-field="herkomstDefinitie" data-md-detail>
<th>Herkomst definitie</th>
<td>Basisregistratie Topografie: Catalogus en Productspecificaties (versie 1.2.0.1)</td>
</tr>
<tr data-md-field="begrip">
<th>Begrip</th>
<td>
<a href="https://definities.geostandaarden.nl/ibro/id/begrip/getijdengebied">https://definities.geostandaarden.nl/ibro/id/begrip/getijdengebied</a></td>
</tr>
<tr data-md-field="populatie">
<th>Populatie</th>
<td>Het betreft hier de bestaande populatie ondersteunend waterdeel; Type slik en begroeide terreindelen; Type kwelder zoals deze is opgenomen in de basisregistratie grootschalige topografie.</td>
</tr>
<tr data-md-field="datumOpname" data-md-detail>
<th>Datum opname</th>
<td>2025-06-30</td>
</tr>
<tbody>
</tbody>
</table>

<section class="notoc">
<h5>Details generalisaties van Getijdengebied</h5>
<table id="informatiemodel_imibro_conceptueel_domein_water_objecttype_getijdengebied_generalisatie_oppervlaktewater" data-md-element="bc54ca5e-6da7-4121-82cc-ee6a2398123d" data-md-kind="Generalisatie" style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#Getijdengebied.generalisatie-Oppervlaktewater</td>
</tr>
<tr data-md-field="subtype">
<th>Subtype</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_water_objecttype_getijdengebied" data-md-ref="ce5ea523-3ee2-41ce-9371-a57a1983078e">Getijdengebied</a>
</td>
</tr>
<tr data-md-field="supertype">
<th>Supertype</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_water_objecttype_oppervlaktewater" data-md-ref="e9e25b2a-aef1-498d-9ff7-6bc41ad16532">Oppervlaktewater</a>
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
<h5>Overzicht relaties van Getijdengebied</h5>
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
Getijdengebied <a class="link" href="#informatiemodel_imibro_conceptueel_domein_water_objecttype_getijdengebied_generalisatie_oppervlaktewater" data-md-ref="bc54ca5e-6da7-4121-82cc-ee6a2398123d">is specialisatie van</a>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_water_objecttype_oppervlaktewater" data-md-ref="e9e25b2a-aef1-498d-9ff7-6bc41ad16532">Oppervlaktewater</a>
</td>
<td>
Massa van water dat de bodem bedekt of in normale omstandigheden kan bedekken.</td>
</tr>
</tbody>
</table>
</section>

<section id="informatiemodel_imibro_conceptueel_domein_water_objecttype_schor" data-md-element="410536b1-2074-4050-a525-b5a00aadb0a9" data-md-kind="Objecttype">
<h6>Schor</h6>

<table style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#Schor</td>
</tr>
<tr data-md-field="naam">
<th>Naam</th>
<td>Schor</td>
</tr>
<tr data-md-field="herkomst" data-md-detail>
<th>Herkomst</th>
<td>EMSO</td>
</tr>
<tr data-md-field="definitie" data-md-definition>
<th>Definitie</th>
<td>Buitendijks aangeslibd land, dat bij gewone vloed niet meer onderloopt en doorgaans begroeid is.</td>
</tr>
<tr data-md-field="herkomstDefinitie" data-md-detail>
<th>Herkomst definitie</th>
<td>EMSO</td>
</tr>
<tr data-md-field="begrip">
<th>Begrip</th>
<td>
<a href="https://definities.geostandaarden.nl/ibro/id/begrip/schor">https://definities.geostandaarden.nl/ibro/id/begrip/schor</a></td>
</tr>
<tr data-md-field="datumOpname" data-md-detail>
<th>Datum opname</th>
<td>2025-06-30</td>
</tr>
<tbody>
</tbody>
</table>

<section class="notoc">
<h5>Details generalisaties van Schor</h5>
<table id="informatiemodel_imibro_conceptueel_domein_water_objecttype_schor_generalisatie_getijdengebied" data-md-element="ef76f95b-1ddd-4cf2-9454-be148dabb45d" data-md-kind="Generalisatie" style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#Schor.generalisatie-Getijdengebied</td>
</tr>
<tr data-md-field="subtype">
<th>Subtype</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_water_objecttype_schor" data-md-ref="410536b1-2074-4050-a525-b5a00aadb0a9">Schor</a>
</td>
</tr>
<tr data-md-field="supertype">
<th>Supertype</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_water_objecttype_getijdengebied" data-md-ref="ce5ea523-3ee2-41ce-9371-a57a1983078e">Getijdengebied</a>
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
<h5>Overzicht relaties van Schor</h5>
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
Schor <a class="link" href="#informatiemodel_imibro_conceptueel_domein_water_objecttype_schor_generalisatie_getijdengebied" data-md-ref="ef76f95b-1ddd-4cf2-9454-be148dabb45d">is specialisatie van</a>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_water_objecttype_getijdengebied" data-md-ref="ce5ea523-3ee2-41ce-9371-a57a1983078e">Getijdengebied</a>
</td>
<td>
Geheel of gedeeltelijk droogvallende gronden die buitendijks gelegen zijn.</td>
</tr>
</tbody>
</table>
</section>

</section>

<section id="informatiemodel_imibro_conceptueel_domein_water_objecttype_slik" data-md-element="ddf405a2-615f-429d-ab35-71322bac9a4f" data-md-kind="Objecttype">
<h6>Slik</h6>

<table style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#Slik</td>
</tr>
<tr data-md-field="naam">
<th>Naam</th>
<td>Slik</td>
</tr>
<tr data-md-field="herkomst" data-md-detail>
<th>Herkomst</th>
<td>EMSO</td>
</tr>
<tr data-md-field="definitie" data-md-definition>
<th>Definitie</th>
<td>Buitendijks aangeslibde, onbegroeide grond die bij vrijwel elk hoogwater onderloopt.</td>
</tr>
<tr data-md-field="herkomstDefinitie" data-md-detail>
<th>Herkomst definitie</th>
<td>EMSO</td>
</tr>
<tr data-md-field="begrip">
<th>Begrip</th>
<td>
<a href="https://definities.geostandaarden.nl/ibro/id/begrip/slik">https://definities.geostandaarden.nl/ibro/id/begrip/slik</a></td>
</tr>
<tr data-md-field="datumOpname" data-md-detail>
<th>Datum opname</th>
<td>2025-06-30</td>
</tr>
<tbody>
</tbody>
</table>

<section class="notoc">
<h5>Details generalisaties van Slik</h5>
<table id="informatiemodel_imibro_conceptueel_domein_water_objecttype_slik_generalisatie_getijdengebied" data-md-element="5bc1db0b-ca9f-481c-a12f-563141a34c2c" data-md-kind="Generalisatie" style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#Slik.generalisatie-Getijdengebied</td>
</tr>
<tr data-md-field="subtype">
<th>Subtype</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_water_objecttype_slik" data-md-ref="ddf405a2-615f-429d-ab35-71322bac9a4f">Slik</a>
</td>
</tr>
<tr data-md-field="supertype">
<th>Supertype</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_water_objecttype_getijdengebied" data-md-ref="ce5ea523-3ee2-41ce-9371-a57a1983078e">Getijdengebied</a>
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
<h5>Overzicht relaties van Slik</h5>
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
Slik <a class="link" href="#informatiemodel_imibro_conceptueel_domein_water_objecttype_slik_generalisatie_getijdengebied" data-md-ref="5bc1db0b-ca9f-481c-a12f-563141a34c2c">is specialisatie van</a>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_water_objecttype_getijdengebied" data-md-ref="ce5ea523-3ee2-41ce-9371-a57a1983078e">Getijdengebied</a>
</td>
<td>
Geheel of gedeeltelijk droogvallende gronden die buitendijks gelegen zijn.</td>
</tr>
</tbody>
</table>
</section>

</section>
</section>

<section id="informatiemodel_imibro_conceptueel_domein_water_objecttype_greppel" data-md-element="30823113-ae6c-4470-abcf-8ab698686fcd" data-md-kind="Objecttype">
<h5>Greppel</h5>

<table style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#Greppel</td>
</tr>
<tr data-md-field="naam">
<th>Naam</th>
<td>Greppel</td>
</tr>
<tr data-md-field="herkomst" data-md-detail>
<th>Herkomst</th>
<td>IMGEO 1.0</td>
</tr>
<tr data-md-field="definitie" data-md-definition>
<th>Definitie</th>
<td>Een ten behoeve van de waterbeheersing gegraven geul die al dan niet met water bedekt is.</td>
</tr>
<tr data-md-field="herkomstDefinitie" data-md-detail>
<th>Herkomst definitie</th>
<td>IMGEO 1.0</td>
</tr>
<tr data-md-field="begrip">
<th>Begrip</th>
<td>
<a href="https://definities.geostandaarden.nl/ibro/id/begrip/greppel">https://definities.geostandaarden.nl/ibro/id/begrip/greppel</a></td>
</tr>
<tr data-md-field="populatie">
<th>Populatie</th>
<td>Het betreft hier grotendeels de bestaande populatie greppel/droge sloot zoals deze is opgenomen in de basisregistratie grootschalige topografie.</td>
</tr>
<tr data-md-field="datumOpname" data-md-detail>
<th>Datum opname</th>
<td>2025-06-30</td>
</tr>
<tbody>
</tbody>
</table>

<section class="notoc">
<h5>Details generalisaties van Greppel</h5>
<table id="informatiemodel_imibro_conceptueel_domein_water_objecttype_greppel_generalisatie_oppervlaktewater" data-md-element="e5a55b42-c115-49c4-840f-96abfd27c0f6" data-md-kind="Generalisatie" style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#Greppel.generalisatie-Oppervlaktewater</td>
</tr>
<tr data-md-field="subtype">
<th>Subtype</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_water_objecttype_greppel" data-md-ref="30823113-ae6c-4470-abcf-8ab698686fcd">Greppel</a>
</td>
</tr>
<tr data-md-field="supertype">
<th>Supertype</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_water_objecttype_oppervlaktewater" data-md-ref="e9e25b2a-aef1-498d-9ff7-6bc41ad16532">Oppervlaktewater</a>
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
<h5>Overzicht relaties van Greppel</h5>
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
Greppel <a class="link" href="#informatiemodel_imibro_conceptueel_domein_water_objecttype_greppel_generalisatie_oppervlaktewater" data-md-ref="e5a55b42-c115-49c4-840f-96abfd27c0f6">is specialisatie van</a>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_water_objecttype_oppervlaktewater" data-md-ref="e9e25b2a-aef1-498d-9ff7-6bc41ad16532">Oppervlaktewater</a>
</td>
<td>
Massa van water dat de bodem bedekt of in normale omstandigheden kan bedekken.</td>
</tr>
</tbody>
</table>
</section>

</section>
</section>
