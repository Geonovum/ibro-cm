<section id="informatiemodel_imibro_conceptueel_domein_water_objecttype_watervlakte" data-md-element="de508ebd-8ab4-4559-83c4-017b93444f4e" data-md-kind="Objecttype">
<h2>Watervlakte</h2>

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
<h3>Meer</h3>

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
<h3>Plas</h3>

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
<h3>Ven</h3>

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
<h3>Vijver</h3>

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
<h3>Zee</h3>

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
