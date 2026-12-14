<section id="informatiemodel_imibro_conceptueel_domein_spoorwegennetwerk_objecttype_spoorwegknoop" data-md-element="a767af3c-170a-4927-9cdf-499cf69fabcb" data-md-kind="Objecttype">
<h2>Spoorwegknoop</h2>

<table style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#Spoorwegknoop</td>
</tr>
<tr data-md-field="naam">
<th>Naam</th>
<td>Spoorwegknoop</td>
</tr>
<tr data-md-field="herkomst" data-md-detail>
<th>Herkomst</th>
<td>Gebaseerd op conceptueel model netwerken.</td>
</tr>
<tr data-md-field="definitie" data-md-definition>
<th>Definitie</th>
<td>Spoorverkeerruimte die een begin-, eind- of keuzepunt voor de spoorgebruiker is.</td>
</tr>
<tr data-md-field="herkomstDefinitie" data-md-detail>
<th>Herkomst definitie</th>
<td>EMSO</td>
</tr>
<tr data-md-field="begrip">
<th>Begrip</th>
<td>
<a href="https://definities.geostandaarden.nl/ibro/id/begrip/spoorwegknoop">https://definities.geostandaarden.nl/ibro/id/begrip/spoorwegknoop</a></td>
</tr>
<tr data-md-field="datumOpname" data-md-detail>
<th>Datum opname</th>
<td>2025-06-30</td>
</tr>
<tbody>
</tbody>
</table>

<section class="notoc">
<h5>Details generalisaties van Spoorwegknoop</h5>
<table id="informatiemodel_imibro_conceptueel_domein_spoorwegennetwerk_objecttype_spoorwegknoop_generalisatie_spoorverkeerruimte" data-md-element="6ed674aa-3d39-4c0d-9779-1b8e45887714" data-md-kind="Generalisatie" style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#Spoorwegknoop.generalisatie-Spoorverkeerruimte</td>
</tr>
<tr data-md-field="subtype">
<th>Subtype</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_spoorwegennetwerk_objecttype_spoorwegknoop" data-md-ref="a767af3c-170a-4927-9cdf-499cf69fabcb">Spoorwegknoop</a>
</td>
</tr>
<tr data-md-field="supertype">
<th>Supertype</th>
<td>
<a class="link" href="#informatiemodel_nen3610_domein_semantisch_model_objecttype_spoorverkeerruimte" data-md-ref="808cf81d-efc1-4a9c-a88d-7e14c86d4f78">Spoorverkeerruimte (NEN 3610:2022 - Basismodel geo-informatie)</a>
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
<table id="informatiemodel_imibro_conceptueel_domein_spoorwegennetwerk_objecttype_spoorwegknoop_generalisatie_transportknoop" data-md-element="c477fe0f-ed57-4150-804d-fe3cb0ec8582" data-md-kind="Generalisatie" style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#Spoorwegknoop.generalisatie-Transportknoop</td>
</tr>
<tr data-md-field="subtype">
<th>Subtype</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_spoorwegennetwerk_objecttype_spoorwegknoop" data-md-ref="a767af3c-170a-4927-9cdf-499cf69fabcb">Spoorwegknoop</a>
</td>
</tr>
<tr data-md-field="supertype">
<th>Supertype</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_transportnetwerk_objecttype_transportknoop" data-md-ref="0c364a0c-75cb-435d-a7df-75ba2546dc65">Transportknoop</a>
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
<h5>Overzicht relaties van Spoorwegknoop</h5>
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
Spoorwegknoop <a class="link" href="#informatiemodel_imibro_conceptueel_domein_spoorwegennetwerk_objecttype_spoorwegknoop_generalisatie_spoorverkeerruimte" data-md-ref="6ed674aa-3d39-4c0d-9779-1b8e45887714">is specialisatie van</a>
<a class="link" href="#informatiemodel_nen3610_domein_semantisch_model_objecttype_spoorverkeerruimte" data-md-ref="808cf81d-efc1-4a9c-a88d-7e14c86d4f78">Spoorverkeerruimte (NEN 3610:2022 - Basismodel geo-informatie)</a>
</td>
<td>
Verkeerruimte voor voertuigen die zich over rails verplaatsen.</td>
</tr>
<tr>
<td>
Spoorwegknoop <a class="link" href="#informatiemodel_imibro_conceptueel_domein_spoorwegennetwerk_objecttype_spoorwegknoop_generalisatie_transportknoop" data-md-ref="c477fe0f-ed57-4150-804d-fe3cb0ec8582">is specialisatie van</a>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_transportnetwerk_objecttype_transportknoop" data-md-ref="0c364a0c-75cb-435d-a7df-75ba2546dc65">Transportknoop</a>
</td>
<td>
Transportruimte die een begin-, eind- of keuzepunt voor de gebruiker is.</td>
</tr>
</tbody>
</table>
</section>

</section>
