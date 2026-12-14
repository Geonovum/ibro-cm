<h2 id="informatiemodel_imibro_conceptueel_domein_spoorwegennetwerk" data-md-element="eb32f6bd-0a63-477f-a035-c715e056eeac" data-md-kind="Domein">Domein Spoorwegennetwerk</h2>

<figure data-md-diagram="aa1fc41e-d1f8-3618-8c45-7922e8afecea">
<div data-include="data/model/spoorwegennetwerk/package-view.svg" data-include-format="html"><img src="data/model/spoorwegennetwerk/package-view.png" alt="Domein Spoorwegennetwerk" loading="lazy"></div>
<figcaption>Domein Spoorwegennetwerk</figcaption>
</figure>

### Objecttypen

<section id="informatiemodel_imibro_conceptueel_domein_spoorwegennetwerk_objecttype_spoorwegknoop" data-md-element="a767af3c-170a-4927-9cdf-499cf69fabcb" data-md-kind="Objecttype">
<h4>Spoorwegknoop</h4>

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

<section id="informatiemodel_imibro_conceptueel_domein_spoorwegennetwerk_objecttype_spoorverbinding" data-md-element="de6f9599-cd98-4b2a-af3d-5fb56ae9f8bf" data-md-kind="Objecttype">
<h4>Spoorverbinding</h4>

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
<h5>LokaleSpoorverbinding</h5>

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
<h5>NationaleSpoorverbinding</h5>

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
