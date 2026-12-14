<section id="informatiemodel_imibro_conceptueel_domein_spoorwegennetwerk_objecttype_spoorverbinding" data-md-element="de6f9599-cd98-4b2a-af3d-5fb56ae9f8bf" data-md-kind="Objecttype">
<h2>Spoorverbinding</h2>

<table style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#Spoorverbinding</td>
</tr>
<tr data-md-field="naam">
<th>Naam</th>
<td>Spoorverbinding</td>
</tr>
<tr data-md-field="herkomst" data-md-detail>
<th>Herkomst</th>
<td>Gebaseerd op conceptueel model netwerken</td>
</tr>
<tr data-md-field="definitie" data-md-definition>
<th>Definitie</th>
<td>Spoorverkeerruimte die de verkeerskundige inrichting van een spoor tussen twee knopen betreft.</td>
</tr>
<tr data-md-field="herkomstDefinitie" data-md-detail>
<th>Herkomst definitie</th>
<td>EMSO</td>
</tr>
<tr data-md-field="begrip">
<th>Begrip</th>
<td>
<a href="https://definities.geostandaarden.nl/ibro/id/begrip/spoorverbinding">https://definities.geostandaarden.nl/ibro/id/begrip/spoorverbinding</a></td>
</tr>
<tr data-md-field="populatie">
<th>Populatie</th>
<td>Het betreft hier grotendeels de bestaande populatie spoor zoals deze is opgenomen in de basisregistratie grootschalige topografie.</td>
</tr>
<tr data-md-field="datumOpname" data-md-detail>
<th>Datum opname</th>
<td>2025-06-30</td>
</tr>
<tbody>
</tbody>
</table>

<section class="notoc">
<h5>Details generalisaties van Spoorverbinding</h5>
<table id="informatiemodel_imibro_conceptueel_domein_spoorwegennetwerk_objecttype_spoorverbinding_generalisatie_spoorverkeerruimte" data-md-element="46248871-e679-42ff-98b3-4f385142c314" data-md-kind="Generalisatie" style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#Spoorverbinding.generalisatie-Spoorverkeerruimte</td>
</tr>
<tr data-md-field="subtype">
<th>Subtype</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_spoorwegennetwerk_objecttype_spoorverbinding" data-md-ref="de6f9599-cd98-4b2a-af3d-5fb56ae9f8bf">Spoorverbinding</a>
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
<table id="informatiemodel_imibro_conceptueel_domein_spoorwegennetwerk_objecttype_spoorverbinding_generalisatie_transportverbinding" data-md-element="eac01381-93f6-4425-8594-115ba6cbf892" data-md-kind="Generalisatie" style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#Spoorverbinding.generalisatie-Transportverbinding</td>
</tr>
<tr data-md-field="subtype">
<th>Subtype</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_spoorwegennetwerk_objecttype_spoorverbinding" data-md-ref="de6f9599-cd98-4b2a-af3d-5fb56ae9f8bf">Spoorverbinding</a>
</td>
</tr>
<tr data-md-field="supertype">
<th>Supertype</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_transportnetwerk_objecttype_transportverbinding" data-md-ref="f6bcbdce-b71a-4c7e-9da6-c1ff5e63e401">Transportverbinding</a>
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
<h5>Overzicht relaties van Spoorverbinding</h5>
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
Spoorverbinding <a class="link" href="#informatiemodel_imibro_conceptueel_domein_spoorwegennetwerk_objecttype_spoorverbinding_generalisatie_spoorverkeerruimte" data-md-ref="46248871-e679-42ff-98b3-4f385142c314">is specialisatie van</a>
<a class="link" href="#informatiemodel_nen3610_domein_semantisch_model_objecttype_spoorverkeerruimte" data-md-ref="808cf81d-efc1-4a9c-a88d-7e14c86d4f78">Spoorverkeerruimte (NEN 3610:2022 - Basismodel geo-informatie)</a>
</td>
<td>
Verkeerruimte voor voertuigen die zich over rails verplaatsen.</td>
</tr>
<tr>
<td>
Spoorverbinding <a class="link" href="#informatiemodel_imibro_conceptueel_domein_spoorwegennetwerk_objecttype_spoorverbinding_generalisatie_transportverbinding" data-md-ref="eac01381-93f6-4425-8594-115ba6cbf892">is specialisatie van</a>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_transportnetwerk_objecttype_transportverbinding" data-md-ref="f6bcbdce-b71a-4c7e-9da6-c1ff5e63e401">Transportverbinding</a>
</td>
<td>
Transportruimte die twee knopen met elkaar verbindt.</td>
</tr>
</tbody>
</table>
</section>

<section id="informatiemodel_imibro_conceptueel_domein_spoorwegennetwerk_objecttype_lokale_spoorverbinding" data-md-element="0533948c-41f3-42d5-a3e4-1e28c5738c2f" data-md-kind="Objecttype">
<h3>LokaleSpoorverbinding</h3>

<table style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#LokaleSpoorverbinding</td>
</tr>
<tr data-md-field="naam">
<th>Naam</th>
<td>LokaleSpoorverbinding</td>
</tr>
<tr data-md-field="alias">
<th>Alias</th>
<td>Lokale spoorverbinding</td>
</tr>
<tr data-md-field="herkomst" data-md-detail>
<th>Herkomst</th>
<td>EMSO</td>
</tr>
<tr data-md-field="definitie" data-md-definition>
<th>Definitie</th>
<td>Spoorverbinding in gesloten spoornetwerk bedoeld voor en beperkt tot stedelijk/regionaal vervoer van personen.</td>
</tr>
<tr data-md-field="herkomstDefinitie" data-md-detail>
<th>Herkomst definitie</th>
<td>EMSO</td>
</tr>
<tr data-md-field="toelichting">
<th>Toelichting</th>
<td>Het gaat hier om spoor voor een boven- danwel ondergrondse interlokale tram met een vrije baan, en spoor voor een railvoertuig voor personenvervoer voor de korte afstand. </td>
</tr>
<tr data-md-field="begrip">
<th>Begrip</th>
<td>
<a href="https://definities.geostandaarden.nl/ibro/id/begrip/lokale_spoorverbinding">https://definities.geostandaarden.nl/ibro/id/begrip/lokale_spoorverbinding</a></td>
</tr>
<tr data-md-field="datumOpname" data-md-detail>
<th>Datum opname</th>
<td>2025-06-30</td>
</tr>
<tbody>
</tbody>
</table>

<section class="notoc">
<h5>Details generalisaties van LokaleSpoorverbinding</h5>
<table id="informatiemodel_imibro_conceptueel_domein_spoorwegennetwerk_objecttype_lokale_spoorverbinding_generalisatie_spoorverbinding" data-md-element="666261b4-73f5-4457-b7d0-8773bcaa9893" data-md-kind="Generalisatie" style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#LokaleSpoorverbinding.generalisatie-Spoorverbinding</td>
</tr>
<tr data-md-field="subtype">
<th>Subtype</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_spoorwegennetwerk_objecttype_lokale_spoorverbinding" data-md-ref="0533948c-41f3-42d5-a3e4-1e28c5738c2f">LokaleSpoorverbinding</a>
</td>
</tr>
<tr data-md-field="supertype">
<th>Supertype</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_spoorwegennetwerk_objecttype_spoorverbinding" data-md-ref="de6f9599-cd98-4b2a-af3d-5fb56ae9f8bf">Spoorverbinding</a>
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
<h5>Overzicht relaties van LokaleSpoorverbinding</h5>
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
LokaleSpoorverbinding <a class="link" href="#informatiemodel_imibro_conceptueel_domein_spoorwegennetwerk_objecttype_lokale_spoorverbinding_generalisatie_spoorverbinding" data-md-ref="666261b4-73f5-4457-b7d0-8773bcaa9893">is specialisatie van</a>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_spoorwegennetwerk_objecttype_spoorverbinding" data-md-ref="de6f9599-cd98-4b2a-af3d-5fb56ae9f8bf">Spoorverbinding</a>
</td>
<td>
Spoorverkeerruimte die de verkeerskundige inrichting van een spoor tussen twee knopen betreft.</td>
</tr>
</tbody>
</table>
</section>

</section>

<section id="informatiemodel_imibro_conceptueel_domein_spoorwegennetwerk_objecttype_nationale_spoorverbinding" data-md-element="745c1ed3-58a7-4a07-8999-1fb78398f54e" data-md-kind="Objecttype">
<h3>NationaleSpoorverbinding</h3>

<table style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#NationaleSpoorverbinding</td>
</tr>
<tr data-md-field="naam">
<th>Naam</th>
<td>NationaleSpoorverbinding</td>
</tr>
<tr data-md-field="alias">
<th>Alias</th>
<td>Nationale spoorverbinding</td>
</tr>
<tr data-md-field="herkomst" data-md-detail>
<th>Herkomst</th>
<td>EMSO</td>
</tr>
<tr data-md-field="definitie" data-md-definition>
<th>Definitie</th>
<td>Spoorverbinding in het landelijk spoornetwerk waarmee (inter-)nationaal vervoer van personen en goederen mogelijk is.</td>
</tr>
<tr data-md-field="herkomstDefinitie" data-md-detail>
<th>Herkomst definitie</th>
<td>EMSO</td>
</tr>
<tr data-md-field="begrip">
<th>Begrip</th>
<td>
<a href="https://definities.geostandaarden.nl/ibro/id/begrip/nationale_spoorverbinding">https://definities.geostandaarden.nl/ibro/id/begrip/nationale_spoorverbinding</a></td>
</tr>
<tr data-md-field="datumOpname" data-md-detail>
<th>Datum opname</th>
<td>2025-06-30</td>
</tr>
<tbody>
</tbody>
</table>

<section class="notoc">
<h5>Details generalisaties van NationaleSpoorverbinding</h5>
<table id="informatiemodel_imibro_conceptueel_domein_spoorwegennetwerk_objecttype_nationale_spoorverbinding_generalisatie_spoorverbinding" data-md-element="2880752a-3896-46f1-98ac-918a7a7a344b" data-md-kind="Generalisatie" style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#NationaleSpoorverbinding.generalisatie-Spoorverbinding</td>
</tr>
<tr data-md-field="subtype">
<th>Subtype</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_spoorwegennetwerk_objecttype_nationale_spoorverbinding" data-md-ref="745c1ed3-58a7-4a07-8999-1fb78398f54e">NationaleSpoorverbinding</a>
</td>
</tr>
<tr data-md-field="supertype">
<th>Supertype</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_spoorwegennetwerk_objecttype_spoorverbinding" data-md-ref="de6f9599-cd98-4b2a-af3d-5fb56ae9f8bf">Spoorverbinding</a>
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
<h5>Overzicht relaties van NationaleSpoorverbinding</h5>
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
NationaleSpoorverbinding <a class="link" href="#informatiemodel_imibro_conceptueel_domein_spoorwegennetwerk_objecttype_nationale_spoorverbinding_generalisatie_spoorverbinding" data-md-ref="2880752a-3896-46f1-98ac-918a7a7a344b">is specialisatie van</a>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_spoorwegennetwerk_objecttype_spoorverbinding" data-md-ref="de6f9599-cd98-4b2a-af3d-5fb56ae9f8bf">Spoorverbinding</a>
</td>
<td>
Spoorverkeerruimte die de verkeerskundige inrichting van een spoor tussen twee knopen betreft.</td>
</tr>
</tbody>
</table>
</section>

</section>
</section>
