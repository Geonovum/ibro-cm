<section id="informatiemodel_imibro_conceptueel_domein_kunstwerken_objecttype_waterstaatkundig_kunstwerk" data-md-element="b91edd8f-4f0c-4405-8c4e-84e5eb573a5a" data-md-kind="Objecttype">
<h2>WaterstaatkundigKunstwerk</h2>

<table style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#WaterstaatkundigKunstwerk</td>
</tr>
<tr data-md-field="naam">
<th>Naam</th>
<td>WaterstaatkundigKunstwerk</td>
</tr>
<tr data-md-field="herkomst" data-md-detail>
<th>Herkomst</th>
<td>EMSO</td>
</tr>
<tr data-md-field="definitie" data-md-definition>
<th>Definitie</th>
<td>Kunstwerk voor de beheersing van het oppervlaktewater en alles wat daarin voorkomt.</td>
</tr>
<tr data-md-field="herkomstDefinitie" data-md-detail>
<th>Herkomst definitie</th>
<td>EMSO</td>
</tr>
<tr data-md-field="toelichting">
<th>Toelichting</th>
<td>De kerende functie kan worden vastgelegd middels de functionele ruimte kering van het type water.</td>
</tr>
<tr data-md-field="begrip">
<th>Begrip</th>
<td>
<a href="https://definities.geostandaarden.nl/ibro/id/begrip/waterstaatkundig_kunstwerk">https://definities.geostandaarden.nl/ibro/id/begrip/waterstaatkundig_kunstwerk</a></td>
</tr>
<tr data-md-field="populatie">
<th>Populatie</th>
<td>Het betreft hier grotendeels de bestaande populatie kunstwerkdeel zoals deze is opgenomen in de basisregistratie grootschalige topografie.</td>
</tr>
<tr data-md-field="datumOpname" data-md-detail>
<th>Datum opname</th>
<td>2025-06-30</td>
</tr>
<tbody>
</tbody>
</table>

<section class="notoc">
<h5>Details generalisaties van WaterstaatkundigKunstwerk</h5>
<table id="informatiemodel_imibro_conceptueel_domein_kunstwerken_objecttype_waterstaatkundig_kunstwerk_generalisatie_kunstwerk" data-md-element="bf726545-d51a-4921-bc6b-857f77407a76" data-md-kind="Generalisatie" style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#WaterstaatkundigKunstwerk.generalisatie-Kunstwerk</td>
</tr>
<tr data-md-field="subtype">
<th>Subtype</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_kunstwerken_objecttype_waterstaatkundig_kunstwerk" data-md-ref="b91edd8f-4f0c-4405-8c4e-84e5eb573a5a">WaterstaatkundigKunstwerk</a>
</td>
</tr>
<tr data-md-field="supertype">
<th>Supertype</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_kunstwerken_objecttype_kunstwerk" data-md-ref="7442771b-125c-4d3e-81ae-459a6e93cb51">Kunstwerk</a>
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
<h5>Overzicht relaties van WaterstaatkundigKunstwerk</h5>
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
WaterstaatkundigKunstwerk <a class="link" href="#informatiemodel_imibro_conceptueel_domein_kunstwerken_objecttype_waterstaatkundig_kunstwerk_relatiesoort_heeft_functie" data-md-ref="32a43596-5c84-4c0b-b67b-be2e0786c6ce">heeftFunctie</a>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_functionele_ruimten_objecttype_kering" data-md-ref="c7b7b36a-f176-4a70-be4d-dadf752ea442">Kering</a>
[ 0..1 ]
</td>
<td>
Functie die dit object vervult.</td>
</tr>
<tr>
<td>
WaterstaatkundigKunstwerk <a class="link" href="#informatiemodel_imibro_conceptueel_domein_kunstwerken_objecttype_waterstaatkundig_kunstwerk_generalisatie_kunstwerk" data-md-ref="bf726545-d51a-4921-bc6b-857f77407a76">is specialisatie van</a>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_kunstwerken_objecttype_kunstwerk" data-md-ref="7442771b-125c-4d3e-81ae-459a6e93cb51">Kunstwerk</a>
</td>
<td>
Civiel-technische constructie voor de infrastructuur van wegen, water, spoorbanen, waterkeringen en/of leidingen.</td>
</tr>
</tbody>
</table>
</section>

<section class="notoc">
<h5>Details Relatiesoorten van WaterstaatkundigKunstwerk</h5>
<section class="notoc" id="informatiemodel_imibro_conceptueel_domein_kunstwerken_objecttype_waterstaatkundig_kunstwerk_relatiesoort_heeft_functie" data-md-element="32a43596-5c84-4c0b-b67b-be2e0786c6ce" data-md-kind="Relatiesoort">
<h6>heeftFunctie</h6>
<p><strong>Relatiesoort heeftFunctie van <a class="link" href="#informatiemodel_imibro_conceptueel_domein_kunstwerken_objecttype_waterstaatkundig_kunstwerk" data-md-ref="b91edd8f-4f0c-4405-8c4e-84e5eb573a5a">WaterstaatkundigKunstwerk</a></strong></p><table style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#heeftFunctie</td>
</tr>
<tr data-md-field="naam">
<th>Naam</th>
<td>heeftFunctie</td>
</tr>
<tr data-md-field="alias">
<th>Alias</th>
<td>heeft functie</td>
</tr>
<tr data-md-field="herkomst" data-md-detail>
<th>Herkomst</th>
<td>EMSO</td>
</tr>
<tr data-md-field="definitie" data-md-definition>
<th>Definitie</th>
<td>Functie die dit object vervult.</td>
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
<tr data-md-field="kardinaliteit">
<th>Kardinaliteit</th>
<td>0..1</td>
</tr>
<tr data-md-field="kardinaliteitRelatieBron">
<th>Kardinaliteit relatie bron</th>
<td>0..*</td>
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
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_kunstwerken_objecttype_waterstaatkundig_kunstwerk" data-md-ref="b91edd8f-4f0c-4405-8c4e-84e5eb573a5a">WaterstaatkundigKunstwerk</a>
</td>
</tr>
<tr data-md-field="doel">
<th>Doel</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_functionele_ruimten_objecttype_kering" data-md-ref="c7b7b36a-f176-4a70-be4d-dadf752ea442">Kering</a>
</td>
</tr>
<tbody>
</tbody>
</table>
</section>
</section>

<section id="informatiemodel_imibro_conceptueel_domein_kunstwerken_objecttype_bodemval" data-md-element="bc305ddd-2a79-4bd8-bd03-97cb8201e3b9" data-md-kind="Objecttype">
<h3>Bodemval</h3>

<table style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#Bodemval</td>
</tr>
<tr data-md-field="naam">
<th>Naam</th>
<td>Bodemval</td>
</tr>
<tr data-md-field="herkomst" data-md-detail>
<th>Herkomst</th>
<td>EMSO</td>
</tr>
<tr data-md-field="definitie" data-md-definition>
<th>Definitie</th>
<td>Sprong in de bodem van een watergang.</td>
</tr>
<tr data-md-field="herkomstDefinitie" data-md-detail>
<th>Herkomst definitie</th>
<td>EMSO</td>
</tr>
<tr data-md-field="begrip">
<th>Begrip</th>
<td>
 http://definities.acceptatie.geostandaarden.nl/imgeo/id/begrip/Bodemval</td>
</tr>
<tr data-md-field="datumOpname" data-md-detail>
<th>Datum opname</th>
<td>2025-06-30</td>
</tr>
<tbody>
</tbody>
</table>

<section class="notoc">
<h5>Details generalisaties van Bodemval</h5>
<table id="informatiemodel_imibro_conceptueel_domein_kunstwerken_objecttype_bodemval_generalisatie_waterstaatkundig_kunstwerk" data-md-element="3bb73f6a-ed74-4490-9865-9e3f561c58b2" data-md-kind="Generalisatie" style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#Bodemval.generalisatie-WaterstaatkundigKunstwerk</td>
</tr>
<tr data-md-field="subtype">
<th>Subtype</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_kunstwerken_objecttype_bodemval" data-md-ref="bc305ddd-2a79-4bd8-bd03-97cb8201e3b9">Bodemval</a>
</td>
</tr>
<tr data-md-field="supertype">
<th>Supertype</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_kunstwerken_objecttype_waterstaatkundig_kunstwerk" data-md-ref="b91edd8f-4f0c-4405-8c4e-84e5eb573a5a">WaterstaatkundigKunstwerk</a>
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
<h5>Overzicht relaties van Bodemval</h5>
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
Bodemval <a class="link" href="#informatiemodel_imibro_conceptueel_domein_kunstwerken_objecttype_bodemval_generalisatie_waterstaatkundig_kunstwerk" data-md-ref="3bb73f6a-ed74-4490-9865-9e3f561c58b2">is specialisatie van</a>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_kunstwerken_objecttype_waterstaatkundig_kunstwerk" data-md-ref="b91edd8f-4f0c-4405-8c4e-84e5eb573a5a">WaterstaatkundigKunstwerk</a>
</td>
<td>
Kunstwerk voor de beheersing van het oppervlaktewater en alles wat daarin voorkomt.</td>
</tr>
</tbody>
</table>
</section>

</section>

<section id="informatiemodel_imibro_conceptueel_domein_kunstwerken_objecttype_coupure" data-md-element="2fb12f7d-be7e-4959-bd2d-d9a11acf0739" data-md-kind="Objecttype">
<h3>Coupure</h3>

<table style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#Coupure</td>
</tr>
<tr data-md-field="naam">
<th>Naam</th>
<td>Coupure</td>
</tr>
<tr data-md-field="herkomst" data-md-detail>
<th>Herkomst</th>
<td>EMSO</td>
</tr>
<tr data-md-field="definitie" data-md-definition>
<th>Definitie</th>
<td>Onderbreking in een waterkering voor de doorvoer van een weg of spoorweg, die bij extreme waterstanden afsluitbaar is.</td>
</tr>
<tr data-md-field="herkomstDefinitie" data-md-detail>
<th>Herkomst definitie</th>
<td>EMSO</td>
</tr>
<tr data-md-field="begrip">
<th>Begrip</th>
<td>
<a href="https://definities.geostandaarden.nl/ibro/id/begrip/coupure">https://definities.geostandaarden.nl/ibro/id/begrip/coupure</a></td>
</tr>
<tr data-md-field="datumOpname" data-md-detail>
<th>Datum opname</th>
<td>2025-06-30</td>
</tr>
<tbody>
</tbody>
</table>

<section class="notoc">
<h5>Details generalisaties van Coupure</h5>
<table id="informatiemodel_imibro_conceptueel_domein_kunstwerken_objecttype_coupure_generalisatie_waterstaatkundig_kunstwerk" data-md-element="2b9fcfaa-d36d-48fe-9df1-920d1850abc0" data-md-kind="Generalisatie" style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#Coupure.generalisatie-WaterstaatkundigKunstwerk</td>
</tr>
<tr data-md-field="subtype">
<th>Subtype</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_kunstwerken_objecttype_coupure" data-md-ref="2fb12f7d-be7e-4959-bd2d-d9a11acf0739">Coupure</a>
</td>
</tr>
<tr data-md-field="supertype">
<th>Supertype</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_kunstwerken_objecttype_waterstaatkundig_kunstwerk" data-md-ref="b91edd8f-4f0c-4405-8c4e-84e5eb573a5a">WaterstaatkundigKunstwerk</a>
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
<h5>Overzicht relaties van Coupure</h5>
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
Coupure <a class="link" href="#informatiemodel_imibro_conceptueel_domein_kunstwerken_objecttype_coupure_generalisatie_waterstaatkundig_kunstwerk" data-md-ref="2b9fcfaa-d36d-48fe-9df1-920d1850abc0">is specialisatie van</a>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_kunstwerken_objecttype_waterstaatkundig_kunstwerk" data-md-ref="b91edd8f-4f0c-4405-8c4e-84e5eb573a5a">WaterstaatkundigKunstwerk</a>
</td>
<td>
Kunstwerk voor de beheersing van het oppervlaktewater en alles wat daarin voorkomt.</td>
</tr>
</tbody>
</table>
</section>

</section>

<section id="informatiemodel_imibro_conceptueel_domein_kunstwerken_objecttype_damwand" data-md-element="7b289c03-6455-4177-aff3-c85d498c4aa8" data-md-kind="Objecttype">
<h3>Damwand</h3>

<table style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#Damwand</td>
</tr>
<tr data-md-field="naam">
<th>Naam</th>
<td>Damwand</td>
</tr>
<tr data-md-field="herkomst" data-md-detail>
<th>Herkomst</th>
<td>EMSO</td>
</tr>
<tr data-md-field="definitie" data-md-definition>
<th>Definitie</th>
<td>Grondkerende of waterkerende constructie bestaande uit (nagenoeg) verticaal in de grond aangebrachte elementen die door middel van een langsprofiel in elkaar grijpen.</td>
</tr>
<tr data-md-field="herkomstDefinitie" data-md-detail>
<th>Herkomst definitie</th>
<td>EMSO</td>
</tr>
<tr data-md-field="begrip">
<th>Begrip</th>
<td>
 https://definities.geostandaarden.nl/ibro/id/begrip/damwand</td>
</tr>
<tr data-md-field="datumOpname" data-md-detail>
<th>Datum opname</th>
<td>2025-06-30</td>
</tr>
<tbody>
</tbody>
</table>

<section class="notoc">
<h5>Details generalisaties van Damwand</h5>
<table id="informatiemodel_imibro_conceptueel_domein_kunstwerken_objecttype_damwand_generalisatie_waterstaatkundig_kunstwerk" data-md-element="0e5dad2a-e93c-4724-9e49-14023e845b79" data-md-kind="Generalisatie" style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#Damwand.generalisatie-WaterstaatkundigKunstwerk</td>
</tr>
<tr data-md-field="subtype">
<th>Subtype</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_kunstwerken_objecttype_damwand" data-md-ref="7b289c03-6455-4177-aff3-c85d498c4aa8">Damwand</a>
</td>
</tr>
<tr data-md-field="supertype">
<th>Supertype</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_kunstwerken_objecttype_waterstaatkundig_kunstwerk" data-md-ref="b91edd8f-4f0c-4405-8c4e-84e5eb573a5a">WaterstaatkundigKunstwerk</a>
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
<h5>Overzicht relaties van Damwand</h5>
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
Damwand <a class="link" href="#informatiemodel_imibro_conceptueel_domein_kunstwerken_objecttype_damwand_generalisatie_waterstaatkundig_kunstwerk" data-md-ref="0e5dad2a-e93c-4724-9e49-14023e845b79">is specialisatie van</a>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_kunstwerken_objecttype_waterstaatkundig_kunstwerk" data-md-ref="b91edd8f-4f0c-4405-8c4e-84e5eb573a5a">WaterstaatkundigKunstwerk</a>
</td>
<td>
Kunstwerk voor de beheersing van het oppervlaktewater en alles wat daarin voorkomt.</td>
</tr>
</tbody>
</table>
</section>

</section>

<section id="informatiemodel_imibro_conceptueel_domein_kunstwerken_objecttype_dijklichaam" data-md-element="781a9a36-6884-40a3-9aec-9249b5354cb9" data-md-kind="Objecttype">
<h3>Dijklichaam</h3>

<table style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#Dijklichaam</td>
</tr>
<tr data-md-field="naam">
<th>Naam</th>
<td>Dijklichaam</td>
</tr>
<tr data-md-field="herkomst" data-md-detail>
<th>Herkomst</th>
<td>EMSO</td>
</tr>
<tr data-md-field="definitie" data-md-definition>
<th>Definitie</th>
<td>Aangelegde waterkering van grond, die het achterliggende land beschermt tegen overstromingen.</td>
</tr>
<tr data-md-field="herkomstDefinitie" data-md-detail>
<th>Herkomst definitie</th>
<td>EMSO</td>
</tr>
<tr data-md-field="begrip">
<th>Begrip</th>
<td>
<a href="https://definities.geostandaarden.nl/ibro/id/begrip/dijklichaam">https://definities.geostandaarden.nl/ibro/id/begrip/dijklichaam</a></td>
</tr>
<tr data-md-field="datumOpname" data-md-detail>
<th>Datum opname</th>
<td>2025-06-30</td>
</tr>
<tbody>
</tbody>
</table>

<section class="notoc">
<h5>Details generalisaties van Dijklichaam</h5>
<table id="informatiemodel_imibro_conceptueel_domein_kunstwerken_objecttype_dijklichaam_generalisatie_waterstaatkundig_kunstwerk" data-md-element="04911990-77e2-4b25-b346-2b938bbec243" data-md-kind="Generalisatie" style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#Dijklichaam.generalisatie-WaterstaatkundigKunstwerk</td>
</tr>
<tr data-md-field="subtype">
<th>Subtype</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_kunstwerken_objecttype_dijklichaam" data-md-ref="781a9a36-6884-40a3-9aec-9249b5354cb9">Dijklichaam</a>
</td>
</tr>
<tr data-md-field="supertype">
<th>Supertype</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_kunstwerken_objecttype_waterstaatkundig_kunstwerk" data-md-ref="b91edd8f-4f0c-4405-8c4e-84e5eb573a5a">WaterstaatkundigKunstwerk</a>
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
<h5>Overzicht relaties van Dijklichaam</h5>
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
Dijklichaam <a class="link" href="#informatiemodel_imibro_conceptueel_domein_kunstwerken_objecttype_dijklichaam_generalisatie_waterstaatkundig_kunstwerk" data-md-ref="04911990-77e2-4b25-b346-2b938bbec243">is specialisatie van</a>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_kunstwerken_objecttype_waterstaatkundig_kunstwerk" data-md-ref="b91edd8f-4f0c-4405-8c4e-84e5eb573a5a">WaterstaatkundigKunstwerk</a>
</td>
<td>
Kunstwerk voor de beheersing van het oppervlaktewater en alles wat daarin voorkomt.</td>
</tr>
</tbody>
</table>
</section>

</section>

<section id="informatiemodel_imibro_conceptueel_domein_kunstwerken_objecttype_gemaal" data-md-element="06bb8fb9-8345-484e-b81c-af194a711e0c" data-md-kind="Objecttype">
<h3>Gemaal</h3>

<table style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#Gemaal</td>
</tr>
<tr data-md-field="naam">
<th>Naam</th>
<td>Gemaal</td>
</tr>
<tr data-md-field="herkomst" data-md-detail>
<th>Herkomst</th>
<td>EMSO</td>
</tr>
<tr data-md-field="definitie" data-md-definition>
<th>Definitie</th>
<td>Kunstwerk in principe bedoeld om water van een laag peil naar een hoog peil te brengen.</td>
</tr>
<tr data-md-field="herkomstDefinitie" data-md-detail>
<th>Herkomst definitie</th>
<td>EMSO</td>
</tr>
<tr data-md-field="begrip">
<th>Begrip</th>
<td>
<a href="https://definities.geostandaarden.nl/ibro/id/begrip/gemaal">https://definities.geostandaarden.nl/ibro/id/begrip/gemaal</a></td>
</tr>
<tr data-md-field="datumOpname" data-md-detail>
<th>Datum opname</th>
<td>2025-06-30</td>
</tr>
<tbody>
</tbody>
</table>

<section class="notoc">
<h5>Details generalisaties van Gemaal</h5>
<table id="informatiemodel_imibro_conceptueel_domein_kunstwerken_objecttype_gemaal_generalisatie_waterstaatkundig_kunstwerk" data-md-element="eac5b8e9-532a-40d4-8a2e-f19c8fed4e42" data-md-kind="Generalisatie" style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#Gemaal.generalisatie-WaterstaatkundigKunstwerk</td>
</tr>
<tr data-md-field="subtype">
<th>Subtype</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_kunstwerken_objecttype_gemaal" data-md-ref="06bb8fb9-8345-484e-b81c-af194a711e0c">Gemaal</a>
</td>
</tr>
<tr data-md-field="supertype">
<th>Supertype</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_kunstwerken_objecttype_waterstaatkundig_kunstwerk" data-md-ref="b91edd8f-4f0c-4405-8c4e-84e5eb573a5a">WaterstaatkundigKunstwerk</a>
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
<h5>Overzicht relaties van Gemaal</h5>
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
Gemaal <a class="link" href="#informatiemodel_imibro_conceptueel_domein_kunstwerken_objecttype_gemaal_generalisatie_waterstaatkundig_kunstwerk" data-md-ref="eac5b8e9-532a-40d4-8a2e-f19c8fed4e42">is specialisatie van</a>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_kunstwerken_objecttype_waterstaatkundig_kunstwerk" data-md-ref="b91edd8f-4f0c-4405-8c4e-84e5eb573a5a">WaterstaatkundigKunstwerk</a>
</td>
<td>
Kunstwerk voor de beheersing van het oppervlaktewater en alles wat daarin voorkomt.</td>
</tr>
</tbody>
</table>
</section>

</section>

<section id="informatiemodel_imibro_conceptueel_domein_kunstwerken_objecttype_krib" data-md-element="82d8d1bb-adc2-4381-afb9-5830e8158fa2" data-md-kind="Objecttype">
<h3>Krib</h3>

<table style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#Krib</td>
</tr>
<tr data-md-field="naam">
<th>Naam</th>
<td>Krib</td>
</tr>
<tr data-md-field="herkomst" data-md-detail>
<th>Herkomst</th>
<td>EMSO</td>
</tr>
<tr data-md-field="definitie" data-md-definition>
<th>Definitie</th>
<td>Kunstmatig lichaam van aarde, steen, turf of rijshout (en tegenwoordig beton of staal), om water te keren of te leiden.</td>
</tr>
<tr data-md-field="herkomstDefinitie" data-md-detail>
<th>Herkomst definitie</th>
<td>EMSO</td>
</tr>
<tr data-md-field="begrip">
<th>Begrip</th>
<td>
<a href="https://definities.geostandaarden.nl/ibro/id/begrip/krib">https://definities.geostandaarden.nl/ibro/id/begrip/krib</a></td>
</tr>
<tr data-md-field="datumOpname" data-md-detail>
<th>Datum opname</th>
<td>2025-06-30</td>
</tr>
<tbody>
</tbody>
</table>

<section class="notoc">
<h5>Details generalisaties van Krib</h5>
<table id="informatiemodel_imibro_conceptueel_domein_kunstwerken_objecttype_krib_generalisatie_waterstaatkundig_kunstwerk" data-md-element="0143cc82-badf-494b-8ddd-1cb62cd28d36" data-md-kind="Generalisatie" style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#Krib.generalisatie-WaterstaatkundigKunstwerk</td>
</tr>
<tr data-md-field="subtype">
<th>Subtype</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_kunstwerken_objecttype_krib" data-md-ref="82d8d1bb-adc2-4381-afb9-5830e8158fa2">Krib</a>
</td>
</tr>
<tr data-md-field="supertype">
<th>Supertype</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_kunstwerken_objecttype_waterstaatkundig_kunstwerk" data-md-ref="b91edd8f-4f0c-4405-8c4e-84e5eb573a5a">WaterstaatkundigKunstwerk</a>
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
<h5>Overzicht relaties van Krib</h5>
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
Krib <a class="link" href="#informatiemodel_imibro_conceptueel_domein_kunstwerken_objecttype_krib_generalisatie_waterstaatkundig_kunstwerk" data-md-ref="0143cc82-badf-494b-8ddd-1cb62cd28d36">is specialisatie van</a>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_kunstwerken_objecttype_waterstaatkundig_kunstwerk" data-md-ref="b91edd8f-4f0c-4405-8c4e-84e5eb573a5a">WaterstaatkundigKunstwerk</a>
</td>
<td>
Kunstwerk voor de beheersing van het oppervlaktewater en alles wat daarin voorkomt.</td>
</tr>
</tbody>
</table>
</section>

</section>

<section id="informatiemodel_imibro_conceptueel_domein_kunstwerken_objecttype_ponton" data-md-element="f6b7994a-fa0e-4354-97d1-845ed958bd44" data-md-kind="Objecttype">
<h3>Ponton</h3>

<table style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#Ponton</td>
</tr>
<tr data-md-field="naam">
<th>Naam</th>
<td>Ponton</td>
</tr>
<tr data-md-field="herkomst" data-md-detail>
<th>Herkomst</th>
<td>EMSO</td>
</tr>
<tr data-md-field="definitie" data-md-definition>
<th>Definitie</th>
<td>Vastliggend drijflichaam, dat dienst doet als aanlegplaats van vaartuigen of daartoe toegang geeft.</td>
</tr>
<tr data-md-field="herkomstDefinitie" data-md-detail>
<th>Herkomst definitie</th>
<td>EMSO</td>
</tr>
<tr data-md-field="begrip">
<th>Begrip</th>
<td>
<a href="https://definities.geostandaarden.nl/ibro/id/begrip/ponton">https://definities.geostandaarden.nl/ibro/id/begrip/ponton</a></td>
</tr>
<tr data-md-field="datumOpname" data-md-detail>
<th>Datum opname</th>
<td>2025-06-30</td>
</tr>
<tbody>
</tbody>
</table>

<section class="notoc">
<h5>Details generalisaties van Ponton</h5>
<table id="informatiemodel_imibro_conceptueel_domein_kunstwerken_objecttype_ponton_generalisatie_waterstaatkundig_kunstwerk" data-md-element="ffeb4b2f-eecb-4577-80ab-8b9c034faf7e" data-md-kind="Generalisatie" style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#Ponton.generalisatie-WaterstaatkundigKunstwerk</td>
</tr>
<tr data-md-field="subtype">
<th>Subtype</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_kunstwerken_objecttype_ponton" data-md-ref="f6b7994a-fa0e-4354-97d1-845ed958bd44">Ponton</a>
</td>
</tr>
<tr data-md-field="supertype">
<th>Supertype</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_kunstwerken_objecttype_waterstaatkundig_kunstwerk" data-md-ref="b91edd8f-4f0c-4405-8c4e-84e5eb573a5a">WaterstaatkundigKunstwerk</a>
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
<h5>Overzicht relaties van Ponton</h5>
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
Ponton <a class="link" href="#informatiemodel_imibro_conceptueel_domein_kunstwerken_objecttype_ponton_generalisatie_waterstaatkundig_kunstwerk" data-md-ref="ffeb4b2f-eecb-4577-80ab-8b9c034faf7e">is specialisatie van</a>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_kunstwerken_objecttype_waterstaatkundig_kunstwerk" data-md-ref="b91edd8f-4f0c-4405-8c4e-84e5eb573a5a">WaterstaatkundigKunstwerk</a>
</td>
<td>
Kunstwerk voor de beheersing van het oppervlaktewater en alles wat daarin voorkomt.</td>
</tr>
</tbody>
</table>
</section>

</section>

<section id="informatiemodel_imibro_conceptueel_domein_kunstwerken_objecttype_schot" data-md-element="741b9caa-dec8-45e3-963b-100d776b0e46" data-md-kind="Objecttype">
<h3>Schot</h3>

<table style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#Schot</td>
</tr>
<tr data-md-field="naam">
<th>Naam</th>
<td>Schot</td>
</tr>
<tr data-md-field="herkomst" data-md-detail>
<th>Herkomst</th>
<td>EMSO</td>
</tr>
<tr data-md-field="definitie" data-md-definition>
<th>Definitie</th>
<td>Permanente afscheiding, verticaal in het water geplaatst, bedoeld om het waterpeil van het aan beide zijden aanwezige water te regelen.</td>
</tr>
<tr data-md-field="herkomstDefinitie" data-md-detail>
<th>Herkomst definitie</th>
<td>EMSO</td>
</tr>
<tr data-md-field="begrip">
<th>Begrip</th>
<td>
<a href="https://definities.geostandaarden.nl/ibro/id/begrip/schot">https://definities.geostandaarden.nl/ibro/id/begrip/schot</a></td>
</tr>
<tr data-md-field="datumOpname" data-md-detail>
<th>Datum opname</th>
<td>2025-06-30</td>
</tr>
<tbody>
</tbody>
</table>

<section class="notoc">
<h5>Details generalisaties van Schot</h5>
<table id="informatiemodel_imibro_conceptueel_domein_kunstwerken_objecttype_schot_generalisatie_waterstaatkundig_kunstwerk" data-md-element="8747da8f-6388-46e8-a3bc-b8254c9800e9" data-md-kind="Generalisatie" style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#Schot.generalisatie-WaterstaatkundigKunstwerk</td>
</tr>
<tr data-md-field="subtype">
<th>Subtype</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_kunstwerken_objecttype_schot" data-md-ref="741b9caa-dec8-45e3-963b-100d776b0e46">Schot</a>
</td>
</tr>
<tr data-md-field="supertype">
<th>Supertype</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_kunstwerken_objecttype_waterstaatkundig_kunstwerk" data-md-ref="b91edd8f-4f0c-4405-8c4e-84e5eb573a5a">WaterstaatkundigKunstwerk</a>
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
<h5>Overzicht relaties van Schot</h5>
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
Schot <a class="link" href="#informatiemodel_imibro_conceptueel_domein_kunstwerken_objecttype_schot_generalisatie_waterstaatkundig_kunstwerk" data-md-ref="8747da8f-6388-46e8-a3bc-b8254c9800e9">is specialisatie van</a>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_kunstwerken_objecttype_waterstaatkundig_kunstwerk" data-md-ref="b91edd8f-4f0c-4405-8c4e-84e5eb573a5a">WaterstaatkundigKunstwerk</a>
</td>
<td>
Kunstwerk voor de beheersing van het oppervlaktewater en alles wat daarin voorkomt.</td>
</tr>
</tbody>
</table>
</section>

</section>

<section id="informatiemodel_imibro_conceptueel_domein_kunstwerken_objecttype_sluis" data-md-element="0bc40a34-2587-4b07-a444-c6c9f493a814" data-md-kind="Objecttype">
<h3>Sluis</h3>

<table style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#Sluis</td>
</tr>
<tr data-md-field="naam">
<th>Naam</th>
<td>Sluis</td>
</tr>
<tr data-md-field="herkomst" data-md-detail>
<th>Herkomst</th>
<td>EMSO</td>
</tr>
<tr data-md-field="definitie" data-md-definition>
<th>Definitie</th>
<td>Kunstmatige, afsluitbare waterkering die een scheepvaartverbinding tussen twee wateren met verschillende waterpeilen mogelijk maakt.</td>
</tr>
<tr data-md-field="herkomstDefinitie" data-md-detail>
<th>Herkomst definitie</th>
<td>EMSO</td>
</tr>
<tr data-md-field="begrip">
<th>Begrip</th>
<td>
<a href="https://definities.geostandaarden.nl/ibro/id/begrip/sluis">https://definities.geostandaarden.nl/ibro/id/begrip/sluis</a></td>
</tr>
<tr data-md-field="datumOpname" data-md-detail>
<th>Datum opname</th>
<td>2025-06-30</td>
</tr>
<tbody>
</tbody>
</table>

<section class="notoc">
<h5>Details generalisaties van Sluis</h5>
<table id="informatiemodel_imibro_conceptueel_domein_kunstwerken_objecttype_sluis_generalisatie_waterstaatkundig_kunstwerk" data-md-element="32593bc2-784d-498f-9b28-604cb6e7afdb" data-md-kind="Generalisatie" style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#Sluis.generalisatie-WaterstaatkundigKunstwerk</td>
</tr>
<tr data-md-field="subtype">
<th>Subtype</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_kunstwerken_objecttype_sluis" data-md-ref="0bc40a34-2587-4b07-a444-c6c9f493a814">Sluis</a>
</td>
</tr>
<tr data-md-field="supertype">
<th>Supertype</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_kunstwerken_objecttype_waterstaatkundig_kunstwerk" data-md-ref="b91edd8f-4f0c-4405-8c4e-84e5eb573a5a">WaterstaatkundigKunstwerk</a>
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
<h5>Overzicht relaties van Sluis</h5>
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
Sluis <a class="link" href="#informatiemodel_imibro_conceptueel_domein_kunstwerken_objecttype_sluis_generalisatie_waterstaatkundig_kunstwerk" data-md-ref="32593bc2-784d-498f-9b28-604cb6e7afdb">is specialisatie van</a>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_kunstwerken_objecttype_waterstaatkundig_kunstwerk" data-md-ref="b91edd8f-4f0c-4405-8c4e-84e5eb573a5a">WaterstaatkundigKunstwerk</a>
</td>
<td>
Kunstwerk voor de beheersing van het oppervlaktewater en alles wat daarin voorkomt.</td>
</tr>
</tbody>
</table>
</section>

</section>

<section id="informatiemodel_imibro_conceptueel_domein_kunstwerken_objecttype_steiger" data-md-element="cc15162b-d743-41f2-b6ff-db7ad6c46eb7" data-md-kind="Objecttype">
<h3>Steiger</h3>

<table style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#Steiger</td>
</tr>
<tr data-md-field="naam">
<th>Naam</th>
<td>Steiger</td>
</tr>
<tr data-md-field="herkomst" data-md-detail>
<th>Herkomst</th>
<td>EMSO</td>
</tr>
<tr data-md-field="definitie" data-md-definition>
<th>Definitie</th>
<td>Vaste (niet drijvende) waterbouwkundige constructie, verbonden met de wal, voor het aanleggen van schepen en bedoeld om deze schepen vanaf de wal te laden en te lossen.</td>
</tr>
<tr data-md-field="herkomstDefinitie" data-md-detail>
<th>Herkomst definitie</th>
<td>EMSO</td>
</tr>
<tr data-md-field="begrip">
<th>Begrip</th>
<td>
<a href="https://definities.geostandaarden.nl/ibro/id/begrip/steiger">https://definities.geostandaarden.nl/ibro/id/begrip/steiger</a></td>
</tr>
<tr data-md-field="datumOpname" data-md-detail>
<th>Datum opname</th>
<td>2025-06-30</td>
</tr>
<tbody>
</tbody>
</table>

<section class="notoc">
<h5>Details generalisaties van Steiger</h5>
<table id="informatiemodel_imibro_conceptueel_domein_kunstwerken_objecttype_steiger_generalisatie_waterstaatkundig_kunstwerk" data-md-element="7feb828c-77b4-4c6c-835b-0b78e96ef813" data-md-kind="Generalisatie" style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#Steiger.generalisatie-WaterstaatkundigKunstwerk</td>
</tr>
<tr data-md-field="subtype">
<th>Subtype</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_kunstwerken_objecttype_steiger" data-md-ref="cc15162b-d743-41f2-b6ff-db7ad6c46eb7">Steiger</a>
</td>
</tr>
<tr data-md-field="supertype">
<th>Supertype</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_kunstwerken_objecttype_waterstaatkundig_kunstwerk" data-md-ref="b91edd8f-4f0c-4405-8c4e-84e5eb573a5a">WaterstaatkundigKunstwerk</a>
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
<h5>Overzicht relaties van Steiger</h5>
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
Steiger <a class="link" href="#informatiemodel_imibro_conceptueel_domein_kunstwerken_objecttype_steiger_generalisatie_waterstaatkundig_kunstwerk" data-md-ref="7feb828c-77b4-4c6c-835b-0b78e96ef813">is specialisatie van</a>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_kunstwerken_objecttype_waterstaatkundig_kunstwerk" data-md-ref="b91edd8f-4f0c-4405-8c4e-84e5eb573a5a">WaterstaatkundigKunstwerk</a>
</td>
<td>
Kunstwerk voor de beheersing van het oppervlaktewater en alles wat daarin voorkomt.</td>
</tr>
</tbody>
</table>
</section>

</section>

<section id="informatiemodel_imibro_conceptueel_domein_kunstwerken_objecttype_stormvloedkering" data-md-element="07587efe-ac5e-4efa-9ea6-1c9260645ca5" data-md-kind="Objecttype">
<h3>Stormvloedkering</h3>

<table style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#Stormvloedkering</td>
</tr>
<tr data-md-field="naam">
<th>Naam</th>
<td>Stormvloedkering</td>
</tr>
<tr data-md-field="herkomst" data-md-detail>
<th>Herkomst</th>
<td>EMSO</td>
</tr>
<tr data-md-field="definitie" data-md-definition>
<th>Definitie</th>
<td>Waterkerende constructie die gesloten wordt bij zeer hoge buitenwaterstanden.</td>
</tr>
<tr data-md-field="herkomstDefinitie" data-md-detail>
<th>Herkomst definitie</th>
<td>EMSO</td>
</tr>
<tr data-md-field="begrip">
<th>Begrip</th>
<td>
<a href="https://definities.geostandaarden.nl/ibro/id/begrip/stormvloedkering">https://definities.geostandaarden.nl/ibro/id/begrip/stormvloedkering</a></td>
</tr>
<tr data-md-field="datumOpname" data-md-detail>
<th>Datum opname</th>
<td>2025-06-30</td>
</tr>
<tbody>
</tbody>
</table>

<section class="notoc">
<h5>Details generalisaties van Stormvloedkering</h5>
<table id="informatiemodel_imibro_conceptueel_domein_kunstwerken_objecttype_stormvloedkering_generalisatie_waterstaatkundig_kunstwerk" data-md-element="ad52cc79-7d46-4cc8-b6fe-95d4054f8b77" data-md-kind="Generalisatie" style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#Stormvloedkering.generalisatie-WaterstaatkundigKunstwerk</td>
</tr>
<tr data-md-field="subtype">
<th>Subtype</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_kunstwerken_objecttype_stormvloedkering" data-md-ref="07587efe-ac5e-4efa-9ea6-1c9260645ca5">Stormvloedkering</a>
</td>
</tr>
<tr data-md-field="supertype">
<th>Supertype</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_kunstwerken_objecttype_waterstaatkundig_kunstwerk" data-md-ref="b91edd8f-4f0c-4405-8c4e-84e5eb573a5a">WaterstaatkundigKunstwerk</a>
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
<h5>Overzicht relaties van Stormvloedkering</h5>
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
Stormvloedkering <a class="link" href="#informatiemodel_imibro_conceptueel_domein_kunstwerken_objecttype_stormvloedkering_generalisatie_waterstaatkundig_kunstwerk" data-md-ref="ad52cc79-7d46-4cc8-b6fe-95d4054f8b77">is specialisatie van</a>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_kunstwerken_objecttype_waterstaatkundig_kunstwerk" data-md-ref="b91edd8f-4f0c-4405-8c4e-84e5eb573a5a">WaterstaatkundigKunstwerk</a>
</td>
<td>
Kunstwerk voor de beheersing van het oppervlaktewater en alles wat daarin voorkomt.</td>
</tr>
</tbody>
</table>
</section>

</section>

<section id="informatiemodel_imibro_conceptueel_domein_kunstwerken_objecttype_strekdam" data-md-element="4c57782f-d6b4-461a-ad3c-f59c5dffb605" data-md-kind="Objecttype">
<h3>Strekdam</h3>

<table style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#Strekdam</td>
</tr>
<tr data-md-field="naam">
<th>Naam</th>
<td>Strekdam</td>
</tr>
<tr data-md-field="herkomst" data-md-detail>
<th>Herkomst</th>
<td>EMSO</td>
</tr>
<tr data-md-field="definitie" data-md-definition>
<th>Definitie</th>
<td>Dam in de richting van de loop van de rivier of kanaal, ter beveiliging van de oevers of brugpijlers of ter beheersing van de rivier.</td>
</tr>
<tr data-md-field="herkomstDefinitie" data-md-detail>
<th>Herkomst definitie</th>
<td>EMSO</td>
</tr>
<tr data-md-field="begrip">
<th>Begrip</th>
<td>
<a href="https://definities.geostandaarden.nl/ibro/id/begrip/strekdam">https://definities.geostandaarden.nl/ibro/id/begrip/strekdam</a></td>
</tr>
<tr data-md-field="datumOpname" data-md-detail>
<th>Datum opname</th>
<td>2025-06-30</td>
</tr>
<tbody>
</tbody>
</table>

<section class="notoc">
<h5>Details generalisaties van Strekdam</h5>
<table id="informatiemodel_imibro_conceptueel_domein_kunstwerken_objecttype_strekdam_generalisatie_waterstaatkundig_kunstwerk" data-md-element="a7efc7f3-2704-4e2b-807f-c7e734f538c7" data-md-kind="Generalisatie" style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#Strekdam.generalisatie-WaterstaatkundigKunstwerk</td>
</tr>
<tr data-md-field="subtype">
<th>Subtype</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_kunstwerken_objecttype_strekdam" data-md-ref="4c57782f-d6b4-461a-ad3c-f59c5dffb605">Strekdam</a>
</td>
</tr>
<tr data-md-field="supertype">
<th>Supertype</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_kunstwerken_objecttype_waterstaatkundig_kunstwerk" data-md-ref="b91edd8f-4f0c-4405-8c4e-84e5eb573a5a">WaterstaatkundigKunstwerk</a>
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
<h5>Overzicht relaties van Strekdam</h5>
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
Strekdam <a class="link" href="#informatiemodel_imibro_conceptueel_domein_kunstwerken_objecttype_strekdam_generalisatie_waterstaatkundig_kunstwerk" data-md-ref="a7efc7f3-2704-4e2b-807f-c7e734f538c7">is specialisatie van</a>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_kunstwerken_objecttype_waterstaatkundig_kunstwerk" data-md-ref="b91edd8f-4f0c-4405-8c4e-84e5eb573a5a">WaterstaatkundigKunstwerk</a>
</td>
<td>
Kunstwerk voor de beheersing van het oppervlaktewater en alles wat daarin voorkomt.</td>
</tr>
</tbody>
</table>
</section>

</section>

<section id="informatiemodel_imibro_conceptueel_domein_kunstwerken_objecttype_stuw" data-md-element="8eed85e2-6b23-4169-bafb-d68a8cda6b04" data-md-kind="Objecttype">
<h3>Stuw</h3>

<table style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#Stuw</td>
</tr>
<tr data-md-field="naam">
<th>Naam</th>
<td>Stuw</td>
</tr>
<tr data-md-field="herkomst" data-md-detail>
<th>Herkomst</th>
<td>EMSO</td>
</tr>
<tr data-md-field="definitie" data-md-definition>
<th>Definitie</th>
<td>Vaste of beweegbare constructie in het water die dient om de waterstand bovenstrooms en/of benedenstrooms van de constructie te regelen.</td>
</tr>
<tr data-md-field="herkomstDefinitie" data-md-detail>
<th>Herkomst definitie</th>
<td>EMSO</td>
</tr>
<tr data-md-field="begrip">
<th>Begrip</th>
<td>
<a href="https://definities.geostandaarden.nl/ibro/id/begrip/stuw">https://definities.geostandaarden.nl/ibro/id/begrip/stuw</a></td>
</tr>
<tr data-md-field="datumOpname" data-md-detail>
<th>Datum opname</th>
<td>2025-06-30</td>
</tr>
<tbody>
</tbody>
</table>

<section class="notoc">
<h5>Details generalisaties van Stuw</h5>
<table id="informatiemodel_imibro_conceptueel_domein_kunstwerken_objecttype_stuw_generalisatie_waterstaatkundig_kunstwerk" data-md-element="514f57e2-0770-4ac5-9af8-e24b796a0ab1" data-md-kind="Generalisatie" style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#Stuw.generalisatie-WaterstaatkundigKunstwerk</td>
</tr>
<tr data-md-field="subtype">
<th>Subtype</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_kunstwerken_objecttype_stuw" data-md-ref="8eed85e2-6b23-4169-bafb-d68a8cda6b04">Stuw</a>
</td>
</tr>
<tr data-md-field="supertype">
<th>Supertype</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_kunstwerken_objecttype_waterstaatkundig_kunstwerk" data-md-ref="b91edd8f-4f0c-4405-8c4e-84e5eb573a5a">WaterstaatkundigKunstwerk</a>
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
<h5>Overzicht relaties van Stuw</h5>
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
Stuw <a class="link" href="#informatiemodel_imibro_conceptueel_domein_kunstwerken_objecttype_stuw_generalisatie_waterstaatkundig_kunstwerk" data-md-ref="514f57e2-0770-4ac5-9af8-e24b796a0ab1">is specialisatie van</a>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_kunstwerken_objecttype_waterstaatkundig_kunstwerk" data-md-ref="b91edd8f-4f0c-4405-8c4e-84e5eb573a5a">WaterstaatkundigKunstwerk</a>
</td>
<td>
Kunstwerk voor de beheersing van het oppervlaktewater en alles wat daarin voorkomt.</td>
</tr>
</tbody>
</table>
</section>

</section>

<section id="informatiemodel_imibro_conceptueel_domein_kunstwerken_objecttype_vaste_dam" data-md-element="76e658a6-5e06-48b5-8491-b3a28bbd3732" data-md-kind="Objecttype">
<h3>VasteDam</h3>

<table style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#VasteDam</td>
</tr>
<tr data-md-field="naam">
<th>Naam</th>
<td>VasteDam</td>
</tr>
<tr data-md-field="alias">
<th>Alias</th>
<td>Vaste dam</td>
</tr>
<tr data-md-field="herkomst" data-md-detail>
<th>Herkomst</th>
<td>EMSO</td>
</tr>
<tr data-md-field="definitie" data-md-definition>
<th>Definitie</th>
<td>Dwars door een water gelegen afsluiting, bedoeld om water te keren of te beheersen.</td>
</tr>
<tr data-md-field="herkomstDefinitie" data-md-detail>
<th>Herkomst definitie</th>
<td>EMSO</td>
</tr>
<tr data-md-field="begrip">
<th>Begrip</th>
<td>
<a href="https://definities.geostandaarden.nl/ibro/id/begrip/vaste_dam">https://definities.geostandaarden.nl/ibro/id/begrip/vaste_dam</a></td>
</tr>
<tr data-md-field="datumOpname" data-md-detail>
<th>Datum opname</th>
<td>2025-06-30</td>
</tr>
<tbody>
</tbody>
</table>

<section class="notoc">
<h5>Details generalisaties van VasteDam</h5>
<table id="informatiemodel_imibro_conceptueel_domein_kunstwerken_objecttype_vaste_dam_generalisatie_waterstaatkundig_kunstwerk" data-md-element="9dd93319-9a34-430e-b020-1bd1c39aeeb8" data-md-kind="Generalisatie" style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#VasteDam.generalisatie-WaterstaatkundigKunstwerk</td>
</tr>
<tr data-md-field="subtype">
<th>Subtype</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_kunstwerken_objecttype_vaste_dam" data-md-ref="76e658a6-5e06-48b5-8491-b3a28bbd3732">VasteDam</a>
</td>
</tr>
<tr data-md-field="supertype">
<th>Supertype</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_kunstwerken_objecttype_waterstaatkundig_kunstwerk" data-md-ref="b91edd8f-4f0c-4405-8c4e-84e5eb573a5a">WaterstaatkundigKunstwerk</a>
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
<h5>Overzicht relaties van VasteDam</h5>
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
VasteDam <a class="link" href="#informatiemodel_imibro_conceptueel_domein_kunstwerken_objecttype_vaste_dam_generalisatie_waterstaatkundig_kunstwerk" data-md-ref="9dd93319-9a34-430e-b020-1bd1c39aeeb8">is specialisatie van</a>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_kunstwerken_objecttype_waterstaatkundig_kunstwerk" data-md-ref="b91edd8f-4f0c-4405-8c4e-84e5eb573a5a">WaterstaatkundigKunstwerk</a>
</td>
<td>
Kunstwerk voor de beheersing van het oppervlaktewater en alles wat daarin voorkomt.</td>
</tr>
</tbody>
</table>
</section>

</section>

<section id="informatiemodel_imibro_conceptueel_domein_kunstwerken_objecttype_vispassage" data-md-element="f2714967-24eb-4c25-b9df-619bcd856fde" data-md-kind="Objecttype">
<h3>Vispassage</h3>

<table style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#Vispassage</td>
</tr>
<tr data-md-field="naam">
<th>Naam</th>
<td>Vispassage</td>
</tr>
<tr data-md-field="herkomst" data-md-detail>
<th>Herkomst</th>
<td>EMSO</td>
</tr>
<tr data-md-field="definitie" data-md-definition>
<th>Definitie</th>
<td>Waterbouwkundig constructie dat tot doel heeft vissen toegang te bieden tot een door een kunstwerk onbereikbaar geworden achterland.</td>
</tr>
<tr data-md-field="herkomstDefinitie" data-md-detail>
<th>Herkomst definitie</th>
<td>EMSO</td>
</tr>
<tr data-md-field="begrip">
<th>Begrip</th>
<td>
<a href="https://definities.geostandaarden.nl/ibro/id/begrip/vispassage">https://definities.geostandaarden.nl/ibro/id/begrip/vispassage</a></td>
</tr>
<tr data-md-field="datumOpname" data-md-detail>
<th>Datum opname</th>
<td>2025-06-30</td>
</tr>
<tbody>
</tbody>
</table>

<section class="notoc">
<h5>Details generalisaties van Vispassage</h5>
<table id="informatiemodel_imibro_conceptueel_domein_kunstwerken_objecttype_vispassage_generalisatie_waterstaatkundig_kunstwerk" data-md-element="0724375a-4d2d-4d41-8f08-ca2520e07562" data-md-kind="Generalisatie" style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#Vispassage.generalisatie-WaterstaatkundigKunstwerk</td>
</tr>
<tr data-md-field="subtype">
<th>Subtype</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_kunstwerken_objecttype_vispassage" data-md-ref="f2714967-24eb-4c25-b9df-619bcd856fde">Vispassage</a>
</td>
</tr>
<tr data-md-field="supertype">
<th>Supertype</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_kunstwerken_objecttype_waterstaatkundig_kunstwerk" data-md-ref="b91edd8f-4f0c-4405-8c4e-84e5eb573a5a">WaterstaatkundigKunstwerk</a>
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
<h5>Overzicht relaties van Vispassage</h5>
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
Vispassage <a class="link" href="#informatiemodel_imibro_conceptueel_domein_kunstwerken_objecttype_vispassage_generalisatie_waterstaatkundig_kunstwerk" data-md-ref="0724375a-4d2d-4d41-8f08-ca2520e07562">is specialisatie van</a>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_kunstwerken_objecttype_waterstaatkundig_kunstwerk" data-md-ref="b91edd8f-4f0c-4405-8c4e-84e5eb573a5a">WaterstaatkundigKunstwerk</a>
</td>
<td>
Kunstwerk voor de beheersing van het oppervlaktewater en alles wat daarin voorkomt.</td>
</tr>
</tbody>
</table>
</section>

</section>

<section id="informatiemodel_imibro_conceptueel_domein_kunstwerken_objecttype_voorde" data-md-element="a5268595-c79e-4bc7-aca1-0c3d219bbdb3" data-md-kind="Objecttype">
<h3>Voorde</h3>

<table style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#Voorde</td>
</tr>
<tr data-md-field="naam">
<th>Naam</th>
<td>Voorde</td>
</tr>
<tr data-md-field="herkomst" data-md-detail>
<th>Herkomst</th>
<td>EMSO</td>
</tr>
<tr data-md-field="definitie" data-md-definition>
<th>Definitie</th>
<td>Doorwaadbare, doorgaans verharde, plaats in de watergang, die dient voor de oversteek van die watergang.</td>
</tr>
<tr data-md-field="herkomstDefinitie" data-md-detail>
<th>Herkomst definitie</th>
<td>EMSO</td>
</tr>
<tr data-md-field="begrip">
<th>Begrip</th>
<td>
<a href="https://definities.geostandaarden.nl/ibro/id/begrip/voorde">https://definities.geostandaarden.nl/ibro/id/begrip/voorde</a></td>
</tr>
<tr data-md-field="datumOpname" data-md-detail>
<th>Datum opname</th>
<td>2025-06-30</td>
</tr>
<tbody>
</tbody>
</table>

<section class="notoc">
<h5>Details generalisaties van Voorde</h5>
<table id="informatiemodel_imibro_conceptueel_domein_kunstwerken_objecttype_voorde_generalisatie_waterstaatkundig_kunstwerk" data-md-element="f298bf99-142e-4f7a-bf8c-8029925610bc" data-md-kind="Generalisatie" style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#Voorde.generalisatie-WaterstaatkundigKunstwerk</td>
</tr>
<tr data-md-field="subtype">
<th>Subtype</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_kunstwerken_objecttype_voorde" data-md-ref="a5268595-c79e-4bc7-aca1-0c3d219bbdb3">Voorde</a>
</td>
</tr>
<tr data-md-field="supertype">
<th>Supertype</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_kunstwerken_objecttype_waterstaatkundig_kunstwerk" data-md-ref="b91edd8f-4f0c-4405-8c4e-84e5eb573a5a">WaterstaatkundigKunstwerk</a>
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
<h5>Overzicht relaties van Voorde</h5>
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
Voorde <a class="link" href="#informatiemodel_imibro_conceptueel_domein_kunstwerken_objecttype_voorde_generalisatie_waterstaatkundig_kunstwerk" data-md-ref="f298bf99-142e-4f7a-bf8c-8029925610bc">is specialisatie van</a>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_kunstwerken_objecttype_waterstaatkundig_kunstwerk" data-md-ref="b91edd8f-4f0c-4405-8c4e-84e5eb573a5a">WaterstaatkundigKunstwerk</a>
</td>
<td>
Kunstwerk voor de beheersing van het oppervlaktewater en alles wat daarin voorkomt.</td>
</tr>
</tbody>
</table>
</section>

</section>

<section id="informatiemodel_imibro_conceptueel_domein_kunstwerken_objecttype_vuilvang" data-md-element="fadfffe8-ef07-47dd-8dda-8614cf41d7c9" data-md-kind="Objecttype">
<h3>Vuilvang</h3>

<table style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#Vuilvang</td>
</tr>
<tr data-md-field="naam">
<th>Naam</th>
<td>Vuilvang</td>
</tr>
<tr data-md-field="herkomst" data-md-detail>
<th>Herkomst</th>
<td>EMSO</td>
</tr>
<tr data-md-field="definitie" data-md-definition>
<th>Definitie</th>
<td>Voorziening om de watergang dan wel één of meerdere objecten benedenstrooms te vrijwaren van drijvend vuil en dergelijke.</td>
</tr>
<tr data-md-field="herkomstDefinitie" data-md-detail>
<th>Herkomst definitie</th>
<td>EMSO</td>
</tr>
<tr data-md-field="begrip">
<th>Begrip</th>
<td>
<a href="https://definities.geostandaarden.nl/ibro/id/begrip/vuilvang">https://definities.geostandaarden.nl/ibro/id/begrip/vuilvang</a></td>
</tr>
<tr data-md-field="datumOpname" data-md-detail>
<th>Datum opname</th>
<td>2025-06-30</td>
</tr>
<tbody>
</tbody>
</table>

<section class="notoc">
<h5>Details generalisaties van Vuilvang</h5>
<table id="informatiemodel_imibro_conceptueel_domein_kunstwerken_objecttype_vuilvang_generalisatie_waterstaatkundig_kunstwerk" data-md-element="4eedf31d-d3ba-4e56-a374-c2d56a35ef7d" data-md-kind="Generalisatie" style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#Vuilvang.generalisatie-WaterstaatkundigKunstwerk</td>
</tr>
<tr data-md-field="subtype">
<th>Subtype</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_kunstwerken_objecttype_vuilvang" data-md-ref="fadfffe8-ef07-47dd-8dda-8614cf41d7c9">Vuilvang</a>
</td>
</tr>
<tr data-md-field="supertype">
<th>Supertype</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_kunstwerken_objecttype_waterstaatkundig_kunstwerk" data-md-ref="b91edd8f-4f0c-4405-8c4e-84e5eb573a5a">WaterstaatkundigKunstwerk</a>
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
<h5>Overzicht relaties van Vuilvang</h5>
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
Vuilvang <a class="link" href="#informatiemodel_imibro_conceptueel_domein_kunstwerken_objecttype_vuilvang_generalisatie_waterstaatkundig_kunstwerk" data-md-ref="4eedf31d-d3ba-4e56-a374-c2d56a35ef7d">is specialisatie van</a>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_kunstwerken_objecttype_waterstaatkundig_kunstwerk" data-md-ref="b91edd8f-4f0c-4405-8c4e-84e5eb573a5a">WaterstaatkundigKunstwerk</a>
</td>
<td>
Kunstwerk voor de beheersing van het oppervlaktewater en alles wat daarin voorkomt.</td>
</tr>
</tbody>
</table>
</section>

</section>

<section id="informatiemodel_imibro_conceptueel_domein_kunstwerken_objecttype_walbescherming" data-md-element="0ddf1b0e-db31-410f-9d1e-737a3cc47c49" data-md-kind="Objecttype">
<h3>Walbescherming</h3>

<table style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#Walbescherming</td>
</tr>
<tr data-md-field="naam">
<th>Naam</th>
<td>Walbescherming</td>
</tr>
<tr data-md-field="herkomst" data-md-detail>
<th>Herkomst</th>
<td>EMSO</td>
</tr>
<tr data-md-field="definitie" data-md-definition>
<th>Definitie</th>
<td>Nagenoeg verticale wand tot kering van grond om afkalving van water te voorkomen, niet zijnde een kademuur of een damwand.</td>
</tr>
<tr data-md-field="herkomstDefinitie" data-md-detail>
<th>Herkomst definitie</th>
<td>EMSO</td>
</tr>
<tr data-md-field="begrip">
<th>Begrip</th>
<td>
<a href="https://definities.geostandaarden.nl/ibro/id/begrip/walbescherming">https://definities.geostandaarden.nl/ibro/id/begrip/walbescherming</a></td>
</tr>
<tr data-md-field="datumOpname" data-md-detail>
<th>Datum opname</th>
<td>2025-06-30</td>
</tr>
<tbody>
</tbody>
</table>

<section class="notoc">
<h5>Details generalisaties van Walbescherming</h5>
<table id="informatiemodel_imibro_conceptueel_domein_kunstwerken_objecttype_walbescherming_generalisatie_waterstaatkundig_kunstwerk" data-md-element="677f8bfe-3147-4c9e-930c-7be4f270b275" data-md-kind="Generalisatie" style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#Walbescherming.generalisatie-WaterstaatkundigKunstwerk</td>
</tr>
<tr data-md-field="subtype">
<th>Subtype</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_kunstwerken_objecttype_walbescherming" data-md-ref="0ddf1b0e-db31-410f-9d1e-737a3cc47c49">Walbescherming</a>
</td>
</tr>
<tr data-md-field="supertype">
<th>Supertype</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_kunstwerken_objecttype_waterstaatkundig_kunstwerk" data-md-ref="b91edd8f-4f0c-4405-8c4e-84e5eb573a5a">WaterstaatkundigKunstwerk</a>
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
<h5>Overzicht relaties van Walbescherming</h5>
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
Walbescherming <a class="link" href="#informatiemodel_imibro_conceptueel_domein_kunstwerken_objecttype_walbescherming_generalisatie_waterstaatkundig_kunstwerk" data-md-ref="677f8bfe-3147-4c9e-930c-7be4f270b275">is specialisatie van</a>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_kunstwerken_objecttype_waterstaatkundig_kunstwerk" data-md-ref="b91edd8f-4f0c-4405-8c4e-84e5eb573a5a">WaterstaatkundigKunstwerk</a>
</td>
<td>
Kunstwerk voor de beheersing van het oppervlaktewater en alles wat daarin voorkomt.</td>
</tr>
</tbody>
</table>
</section>

</section>
</section>
