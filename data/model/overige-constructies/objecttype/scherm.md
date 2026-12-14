<section id="informatiemodel_imibro_conceptueel_domein_overige_constructies_objecttype_scherm" data-md-element="e305859b-d479-4158-99bf-237bbc9359c9" data-md-kind="Objecttype">
<h2>Scherm</h2>

<table style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#Scherm</td>
</tr>
<tr data-md-field="naam">
<th>Naam</th>
<td>Scherm</td>
</tr>
<tr data-md-field="herkomst" data-md-detail>
<th>Herkomst</th>
<td>EMSO</td>
</tr>
<tr data-md-field="definitie" data-md-definition>
<th>Definitie</th>
<td>Lineaire constructie specifiek bedoeld om te reduceren.</td>
</tr>
<tr data-md-field="herkomstDefinitie" data-md-detail>
<th>Herkomst definitie</th>
<td>EMSO</td>
</tr>
<tr data-md-field="begrip">
<th>Begrip</th>
<td>
<a href="https://definities.geostandaarden.nl/ibro/id/begrip/scherm">https://definities.geostandaarden.nl/ibro/id/begrip/scherm</a></td>
</tr>
<tr data-md-field="populatie">
<th>Populatie</th>
<td>Het betreft hier grotendeels de bestaande populatie scheidingen, Type geluidscherm zoals deze is opgenomen in de basisregistratie grootschalige topografie.</td>
</tr>
<tr data-md-field="datumOpname" data-md-detail>
<th>Datum opname</th>
<td>2025-06-30</td>
</tr>
<tbody>
</tbody>
</table>

<section class="notoc">
<h5>Details generalisaties van Scherm</h5>
<table id="informatiemodel_imibro_conceptueel_domein_overige_constructies_objecttype_scherm_generalisatie_constructie" data-md-element="9629147c-f4db-403c-896b-a6b9f0c68d75" data-md-kind="Generalisatie" style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#Scherm.generalisatie-Constructie</td>
</tr>
<tr data-md-field="subtype">
<th>Subtype</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_overige_constructies_objecttype_scherm" data-md-ref="e305859b-d479-4158-99bf-237bbc9359c9">Scherm</a>
</td>
</tr>
<tr data-md-field="supertype">
<th>Supertype</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_kern_objecttype_constructie" data-md-ref="e7452541-acc2-4cf3-8663-7e7ec3c5a050">Constructie</a>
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
<h5>Overzicht relaties van Scherm</h5>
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
Scherm <a class="link" href="#informatiemodel_imibro_conceptueel_domein_overige_constructies_objecttype_scherm_relatiesoort_heeft_functie" data-md-ref="cc61881c-e3e9-44eb-8ab4-8232bfe80309">heeftFunctie</a>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_functionele_ruimten_objecttype_reducering" data-md-ref="e8b0c065-7d5f-48c3-8c4b-c472dd9db46e">Reducering</a>
[ 0..1 ]
</td>
<td>
Functie die dit object vervult.</td>
</tr>
<tr>
<td>
Scherm <a class="link" href="#informatiemodel_imibro_conceptueel_domein_overige_constructies_objecttype_scherm_generalisatie_constructie" data-md-ref="9629147c-f4db-403c-896b-a6b9f0c68d75">is specialisatie van</a>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_kern_objecttype_constructie" data-md-ref="e7452541-acc2-4cf3-8663-7e7ec3c5a050">Constructie</a>
</td>
<td>
Gebouwd object dat direct of indirect met de bodem is verbonden en bedoeld is om ter plaatse te functioneren.</td>
</tr>
</tbody>
</table>
</section>

<section class="notoc">
<h5>Details Relatiesoorten van Scherm</h5>
<section class="notoc" id="informatiemodel_imibro_conceptueel_domein_overige_constructies_objecttype_scherm_relatiesoort_heeft_functie" data-md-element="cc61881c-e3e9-44eb-8ab4-8232bfe80309" data-md-kind="Relatiesoort">
<h6>heeftFunctie</h6>
<p><strong>Relatiesoort heeftFunctie van <a class="link" href="#informatiemodel_imibro_conceptueel_domein_overige_constructies_objecttype_scherm" data-md-ref="e305859b-d479-4158-99bf-237bbc9359c9">Scherm</a></strong></p><table style="width: 100%">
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
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_overige_constructies_objecttype_scherm" data-md-ref="e305859b-d479-4158-99bf-237bbc9359c9">Scherm</a>
</td>
</tr>
<tr data-md-field="doel">
<th>Doel</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_functionele_ruimten_objecttype_reducering" data-md-ref="e8b0c065-7d5f-48c3-8c4b-c472dd9db46e">Reducering</a>
</td>
</tr>
<tbody>
</tbody>
</table>
</section>
</section>

</section>
