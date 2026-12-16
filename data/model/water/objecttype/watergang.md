<section id="informatiemodel_imibro_conceptueel_domein_water_objecttype_watergang" data-md-element="2ed04a33-21e3-4da8-bcbb-c7f5a4643a3f" data-md-kind="Objecttype">
<h2>Watergang</h2>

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
<h3>Beek</h3>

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
<h3>Gracht</h3>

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
<h3>Kanaal</h3>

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
<h3>Rivier</h3>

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
<h3>Sloot</h3>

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
