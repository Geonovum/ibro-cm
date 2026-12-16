<section id="informatiemodel_imibro_conceptueel_domein_geografische_ruimten_objecttype_landschappelijk_gebied" data-md-element="75620803-0457-466e-a42d-271906444207" data-md-kind="Objecttype">
<h2>LandschappelijkGebied</h2>

<table style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#LandschappelijkGebied</td>
</tr>
<tr data-md-field="naam">
<th>Naam</th>
<td>LandschappelijkGebied</td>
</tr>
<tr data-md-field="alias">
<th>Alias</th>
<td>Landschappelijk gebied</td>
</tr>
<tr data-md-field="herkomst" data-md-detail>
<th>Herkomst</th>
<td>EMSO</td>
</tr>
<tr data-md-field="definitie" data-md-definition>
<th>Definitie</th>
<td>Geografische ruimte die een fysisch-geografische samenhang vertoont.</td>
</tr>
<tr data-md-field="herkomstDefinitie" data-md-detail>
<th>Herkomst definitie</th>
<td>Gebaseerd op Basisregistratie Topografie: Catalogus en Productspecificaties (versie 1.2.0.1)</td>
</tr>
<tr data-md-field="toelichting">
<th>Toelichting</th>
<td>Het landschappelijk gebied is al dan niet begroeid, bebouwd of bedekt door water of wegen, waarbij de typering leidend is.</td>
</tr>
<tr data-md-field="begrip">
<th>Begrip</th>
<td>
<a href="https://definities.geostandaarden.nl/ibro/id/begrip/landschappelijk_gebied">https://definities.geostandaarden.nl/ibro/id/begrip/landschappelijk_gebied</a></td>
</tr>
<tr data-md-field="populatie">
<th>Populatie</th>
<td>Het betreft hier grotendeels de bestaande populatie geografische gebieden zoals deze is opgenomen in de basisregistratie topografie.</td>
</tr>
<tr data-md-field="datumOpname" data-md-detail>
<th>Datum opname</th>
<td>2025-06-30</td>
</tr>
<tbody>
</tbody>
</table>

<section class="notoc">
<h5>Details generalisaties van LandschappelijkGebied</h5>
<table id="informatiemodel_imibro_conceptueel_domein_geografische_ruimten_objecttype_landschappelijk_gebied_generalisatie_geografische_ruimte" data-md-element="d40b3a5d-a199-4567-b8f6-3e8cbf8e8d5e" data-md-kind="Generalisatie" style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#LandschappelijkGebied.generalisatie-GeografischeRuimte</td>
</tr>
<tr data-md-field="subtype">
<th>Subtype</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_geografische_ruimten_objecttype_landschappelijk_gebied" data-md-ref="75620803-0457-466e-a42d-271906444207">LandschappelijkGebied</a>
</td>
</tr>
<tr data-md-field="supertype">
<th>Supertype</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_kern_objecttype_geografische_ruimte" data-md-ref="4cea2010-452f-4244-be39-d05a440287de">GeografischeRuimte</a>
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
<h5>Overzicht attribuutsoorten van LandschappelijkGebied</h5>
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
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_geografische_ruimten_objecttype_landschappelijk_gebied_attribuutsoort_naam" data-md-ref="545acbe8-9a34-4011-8e68-0bfda085e1fa">naam</a>
</td>
<td>
Naam van een object.</td>
<td>
<a class="external-link" href="https://docs.geostandaarden.nl/mim/mim/#primitief-datatype-1"> CharacterString</a>
</td>
<td>
1</td>
</tr>
<tr>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_geografische_ruimten_objecttype_landschappelijk_gebied_attribuutsoort_alternatieve_naam" data-md-ref="e753de6d-876f-4aab-9bb4-8c3bd32415b8">alternatieveNaam</a>
</td>
<td>
Alternatieve benaming van een object.</td>
<td>
<a class="external-link" href="https://docs.geostandaarden.nl/mim/mim/#primitief-datatype-1"> CharacterString</a>
</td>
<td>
0..1</td>
</tr>
<tr>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_geografische_ruimten_objecttype_landschappelijk_gebied_attribuutsoort_geometrie" data-md-ref="a187040e-d840-4798-9ecb-9374d61abc6a">geometrie</a>
</td>
<td>
Geometrische representatie van een object.</td>
<td>
<a class="external-link" href="https://geonovum.github.io/iso-19107-datatypen/#global_class_ISO191072003Spatialschema_GM_Surface"> GM_Surface</a>
</td>
<td>
1</td>
</tr>
</tbody>
</table>
</section>

<section class="notoc">
<h5>Overzicht relaties van LandschappelijkGebied</h5>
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
LandschappelijkGebied <a class="link" href="#informatiemodel_imibro_conceptueel_domein_geografische_ruimten_objecttype_landschappelijk_gebied_generalisatie_geografische_ruimte" data-md-ref="d40b3a5d-a199-4567-b8f6-3e8cbf8e8d5e">is specialisatie van</a>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_kern_objecttype_geografische_ruimte" data-md-ref="4cea2010-452f-4244-be39-d05a440287de">GeografischeRuimte</a>
</td>
<td>
Ruimte die bekendstaat onder een vanuit de historie of het gebruik bekende benaming of een fysisch-geografische samenhang, al dan niet met zijn omgeving, kent.</td>
</tr>
</tbody>
</table>
</section>

<section class="notoc">
<h5>Details attribuutsoorten van LandschappelijkGebied</h5>
<section class="notoc" id="informatiemodel_imibro_conceptueel_domein_geografische_ruimten_objecttype_landschappelijk_gebied_attribuutsoort_naam" data-md-element="545acbe8-9a34-4011-8e68-0bfda085e1fa" data-md-kind="Attribuutsoort">
<h6>naam</h6>
<p><strong>Attribuutsoort naam van <a class="link" href="#informatiemodel_imibro_conceptueel_domein_geografische_ruimten_objecttype_landschappelijk_gebied" data-md-ref="75620803-0457-466e-a42d-271906444207">LandschappelijkGebied</a></strong></p><table style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#naam</td>
</tr>
<tr data-md-field="naam">
<th>Naam</th>
<td>naam</td>
</tr>
<tr data-md-field="herkomst" data-md-detail>
<th>Herkomst</th>
<td>EMSO</td>
</tr>
<tr data-md-field="definitie" data-md-definition>
<th>Definitie</th>
<td>Naam van een object.</td>
</tr>
<tr data-md-field="herkomstDefinitie" data-md-detail>
<th>Herkomst definitie</th>
<td>EMSO</td>
</tr>
<tr data-md-field="toelichting">
<th>Toelichting</th>
<td>Plaatselijke naam van een landschappelijk gebied zoals deze is vastgesteld of in het plaatselijk gebruik bekend staat.</td>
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
<a class="external-link" href="https://docs.geostandaarden.nl/mim/mim/#primitief-datatype-1"> CharacterString</a>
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
<section class="notoc" id="informatiemodel_imibro_conceptueel_domein_geografische_ruimten_objecttype_landschappelijk_gebied_attribuutsoort_alternatieve_naam" data-md-element="e753de6d-876f-4aab-9bb4-8c3bd32415b8" data-md-kind="Attribuutsoort">
<h6>alternatieveNaam</h6>
<p><strong>Attribuutsoort alternatieveNaam van <a class="link" href="#informatiemodel_imibro_conceptueel_domein_geografische_ruimten_objecttype_landschappelijk_gebied" data-md-ref="75620803-0457-466e-a42d-271906444207">LandschappelijkGebied</a></strong></p><table style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#alternatieveNaam</td>
</tr>
<tr data-md-field="naam">
<th>Naam</th>
<td>alternatieveNaam</td>
</tr>
<tr data-md-field="alias">
<th>Alias</th>
<td>alternatieve naam</td>
</tr>
<tr data-md-field="herkomst" data-md-detail>
<th>Herkomst</th>
<td>EMSO</td>
</tr>
<tr data-md-field="definitie" data-md-definition>
<th>Definitie</th>
<td>Alternatieve benaming van een object.</td>
</tr>
<tr data-md-field="herkomstDefinitie" data-md-detail>
<th>Herkomst definitie</th>
<td>EMSO</td>
</tr>
<tr data-md-field="toelichting">
<th>Toelichting</th>
<td>Alternatieve benaming van een landschappelijk gebied zoals deze breed is geaccepteerd in de volksmond of zoals deze bekend staat in het Fries (bij een benaming in het Nederlands) of in het Nederlands (bij een benaming in het Fries).</td>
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
<a class="external-link" href="https://docs.geostandaarden.nl/mim/mim/#primitief-datatype-1"> CharacterString</a>
</td>
</tr>
<tr data-md-field="kardinaliteit">
<th>Kardinaliteit</th>
<td>0..1</td>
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
<section class="notoc" id="informatiemodel_imibro_conceptueel_domein_geografische_ruimten_objecttype_landschappelijk_gebied_attribuutsoort_geometrie" data-md-element="a187040e-d840-4798-9ecb-9374d61abc6a" data-md-kind="Attribuutsoort">
<h6>geometrie</h6>
<p><strong>Attribuutsoort geometrie van <a class="link" href="#informatiemodel_imibro_conceptueel_domein_geografische_ruimten_objecttype_landschappelijk_gebied" data-md-ref="75620803-0457-466e-a42d-271906444207">LandschappelijkGebied</a></strong></p><table style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#geometrie</td>
</tr>
<tr data-md-field="naam">
<th>Naam</th>
<td>geometrie</td>
</tr>
<tr data-md-field="herkomst" data-md-detail>
<th>Herkomst</th>
<td>EMSO</td>
</tr>
<tr data-md-field="definitie" data-md-definition>
<th>Definitie</th>
<td>Geometrische representatie van een object.</td>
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
<a class="external-link" href="https://geonovum.github.io/iso-19107-datatypen/#global_class_ISO191072003Spatialschema_GM_Surface"> GM_Surface</a>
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

<section id="informatiemodel_imibro_conceptueel_domein_geografische_ruimten_objecttype_bosgebied" data-md-element="3b25858a-3ffc-4d36-a9af-e97db685e381" data-md-kind="Objecttype">
<h3>Bosgebied</h3>

<table style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#Bosgebied</td>
</tr>
<tr data-md-field="naam">
<th>Naam</th>
<td>Bosgebied</td>
</tr>
<tr data-md-field="herkomst" data-md-detail>
<th>Herkomst</th>
<td>EMSO</td>
</tr>
<tr data-md-field="definitie" data-md-definition>
<th>Definitie</th>
<td>Gebied dat overwegend met bos begroeid is.</td>
</tr>
<tr data-md-field="herkomstDefinitie" data-md-detail>
<th>Herkomst definitie</th>
<td>EMSO</td>
</tr>
<tr data-md-field="begrip">
<th>Begrip</th>
<td>
<a href="https://definities.geostandaarden.nl/ibro/id/begrip/bosgebied">https://definities.geostandaarden.nl/ibro/id/begrip/bosgebied</a></td>
</tr>
<tr data-md-field="datumOpname" data-md-detail>
<th>Datum opname</th>
<td>2025-06-30</td>
</tr>
<tbody>
</tbody>
</table>

<section class="notoc">
<h5>Details generalisaties van Bosgebied</h5>
<table id="informatiemodel_imibro_conceptueel_domein_geografische_ruimten_objecttype_bosgebied_generalisatie_landschappelijk_gebied" data-md-element="666a3863-29f6-4493-bd07-5fa400785aac" data-md-kind="Generalisatie" style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#Bosgebied.generalisatie-LandschappelijkGebied</td>
</tr>
<tr data-md-field="subtype">
<th>Subtype</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_geografische_ruimten_objecttype_bosgebied" data-md-ref="3b25858a-3ffc-4d36-a9af-e97db685e381">Bosgebied</a>
</td>
</tr>
<tr data-md-field="supertype">
<th>Supertype</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_geografische_ruimten_objecttype_landschappelijk_gebied" data-md-ref="75620803-0457-466e-a42d-271906444207">LandschappelijkGebied</a>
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
<h5>Overzicht relaties van Bosgebied</h5>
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
Bosgebied <a class="link" href="#informatiemodel_imibro_conceptueel_domein_geografische_ruimten_objecttype_bosgebied_generalisatie_landschappelijk_gebied" data-md-ref="666a3863-29f6-4493-bd07-5fa400785aac">is specialisatie van</a>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_geografische_ruimten_objecttype_landschappelijk_gebied" data-md-ref="75620803-0457-466e-a42d-271906444207">LandschappelijkGebied</a>
</td>
<td>
Geografische ruimte die een fysisch-geografische samenhang vertoont.</td>
</tr>
</tbody>
</table>
</section>

</section>

<section id="informatiemodel_imibro_conceptueel_domein_geografische_ruimten_objecttype_cultuurlandschap" data-md-element="dea83f5b-5f0c-4ade-acce-97ff39315e0e" data-md-kind="Objecttype">
<h3>Cultuurlandschap</h3>

<table style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#Cultuurlandschap</td>
</tr>
<tr data-md-field="naam">
<th>Naam</th>
<td>Cultuurlandschap</td>
</tr>
<tr data-md-field="herkomst" data-md-detail>
<th>Herkomst</th>
<td>EMSO</td>
</tr>
<tr data-md-field="definitie" data-md-definition>
<th>Definitie</th>
<td>Gebied dat overwegend een agrarisch gebruik kent.</td>
</tr>
<tr data-md-field="herkomstDefinitie" data-md-detail>
<th>Herkomst definitie</th>
<td>EMSO</td>
</tr>
<tr data-md-field="begrip">
<th>Begrip</th>
<td>
<a href="https://definities.geostandaarden.nl/ibro/id/begrip/cultuurlandschap">https://definities.geostandaarden.nl/ibro/id/begrip/cultuurlandschap</a></td>
</tr>
<tr data-md-field="datumOpname" data-md-detail>
<th>Datum opname</th>
<td>2025-06-30</td>
</tr>
<tbody>
</tbody>
</table>

<section class="notoc">
<h5>Details generalisaties van Cultuurlandschap</h5>
<table id="informatiemodel_imibro_conceptueel_domein_geografische_ruimten_objecttype_cultuurlandschap_generalisatie_landschappelijk_gebied" data-md-element="5a62df21-598a-4da5-9a20-581bbe02a0bd" data-md-kind="Generalisatie" style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#Cultuurlandschap.generalisatie-LandschappelijkGebied</td>
</tr>
<tr data-md-field="subtype">
<th>Subtype</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_geografische_ruimten_objecttype_cultuurlandschap" data-md-ref="dea83f5b-5f0c-4ade-acce-97ff39315e0e">Cultuurlandschap</a>
</td>
</tr>
<tr data-md-field="supertype">
<th>Supertype</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_geografische_ruimten_objecttype_landschappelijk_gebied" data-md-ref="75620803-0457-466e-a42d-271906444207">LandschappelijkGebied</a>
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
<h5>Overzicht relaties van Cultuurlandschap</h5>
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
Cultuurlandschap <a class="link" href="#informatiemodel_imibro_conceptueel_domein_geografische_ruimten_objecttype_cultuurlandschap_generalisatie_landschappelijk_gebied" data-md-ref="5a62df21-598a-4da5-9a20-581bbe02a0bd">is specialisatie van</a>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_geografische_ruimten_objecttype_landschappelijk_gebied" data-md-ref="75620803-0457-466e-a42d-271906444207">LandschappelijkGebied</a>
</td>
<td>
Geografische ruimte die een fysisch-geografische samenhang vertoont.</td>
</tr>
</tbody>
</table>
</section>

</section>

<section id="informatiemodel_imibro_conceptueel_domein_geografische_ruimten_objecttype_duingebied" data-md-element="9faf7f1e-7291-482b-8c05-a008dca56f89" data-md-kind="Objecttype">
<h3>Duingebied</h3>

<table style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#Duingebied</td>
</tr>
<tr data-md-field="naam">
<th>Naam</th>
<td>Duingebied</td>
</tr>
<tr data-md-field="herkomst" data-md-detail>
<th>Herkomst</th>
<td>EMSO</td>
</tr>
<tr data-md-field="definitie" data-md-definition>
<th>Definitie</th>
<td>Gebied bestaande uit verhogingen of heuvels van zand of fijne losse aarde opgeworpen door wind. Duingebieden grenzen aan zeestranden.</td>
</tr>
<tr data-md-field="herkomstDefinitie" data-md-detail>
<th>Herkomst definitie</th>
<td>EMSO</td>
</tr>
<tr data-md-field="begrip">
<th>Begrip</th>
<td>
<a href="https://definities.geostandaarden.nl/ibro/id/begrip/duingebied">https://definities.geostandaarden.nl/ibro/id/begrip/duingebied</a></td>
</tr>
<tr data-md-field="datumOpname" data-md-detail>
<th>Datum opname</th>
<td>2025-06-30</td>
</tr>
<tbody>
</tbody>
</table>

<section class="notoc">
<h5>Details generalisaties van Duingebied</h5>
<table id="informatiemodel_imibro_conceptueel_domein_geografische_ruimten_objecttype_duingebied_generalisatie_landschappelijk_gebied" data-md-element="c4470492-a81b-4646-8c6f-6188785b31d6" data-md-kind="Generalisatie" style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#Duingebied.generalisatie-LandschappelijkGebied</td>
</tr>
<tr data-md-field="subtype">
<th>Subtype</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_geografische_ruimten_objecttype_duingebied" data-md-ref="9faf7f1e-7291-482b-8c05-a008dca56f89">Duingebied</a>
</td>
</tr>
<tr data-md-field="supertype">
<th>Supertype</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_geografische_ruimten_objecttype_landschappelijk_gebied" data-md-ref="75620803-0457-466e-a42d-271906444207">LandschappelijkGebied</a>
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
<h5>Overzicht relaties van Duingebied</h5>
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
Duingebied <a class="link" href="#informatiemodel_imibro_conceptueel_domein_geografische_ruimten_objecttype_duingebied_generalisatie_landschappelijk_gebied" data-md-ref="c4470492-a81b-4646-8c6f-6188785b31d6">is specialisatie van</a>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_geografische_ruimten_objecttype_landschappelijk_gebied" data-md-ref="75620803-0457-466e-a42d-271906444207">LandschappelijkGebied</a>
</td>
<td>
Geografische ruimte die een fysisch-geografische samenhang vertoont.</td>
</tr>
</tbody>
</table>
</section>

</section>

<section id="informatiemodel_imibro_conceptueel_domein_geografische_ruimten_objecttype_eiland" data-md-element="9ad72b6f-bdef-4ef9-90e6-746adae63fdb" data-md-kind="Objecttype">
<h3>Eiland</h3>

<table style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#Eiland</td>
</tr>
<tr data-md-field="naam">
<th>Naam</th>
<td>Eiland</td>
</tr>
<tr data-md-field="herkomst" data-md-detail>
<th>Herkomst</th>
<td>EMSO</td>
</tr>
<tr data-md-field="definitie" data-md-definition>
<th>Definitie</th>
<td>Landoppervlak dat aan alle kanten omringd is door water.</td>
</tr>
<tr data-md-field="herkomstDefinitie" data-md-detail>
<th>Herkomst definitie</th>
<td>EMSO</td>
</tr>
<tr data-md-field="begrip">
<th>Begrip</th>
<td>
<a href="https://definities.geostandaarden.nl/ibro/id/begrip/eiland">https://definities.geostandaarden.nl/ibro/id/begrip/eiland</a></td>
</tr>
<tr data-md-field="datumOpname" data-md-detail>
<th>Datum opname</th>
<td>2025-06-30</td>
</tr>
<tbody>
</tbody>
</table>

<section class="notoc">
<h5>Details generalisaties van Eiland</h5>
<table id="informatiemodel_imibro_conceptueel_domein_geografische_ruimten_objecttype_eiland_generalisatie_landschappelijk_gebied" data-md-element="4076483c-e814-4beb-944d-bcf9a6a62f21" data-md-kind="Generalisatie" style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#Eiland.generalisatie-LandschappelijkGebied</td>
</tr>
<tr data-md-field="subtype">
<th>Subtype</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_geografische_ruimten_objecttype_eiland" data-md-ref="9ad72b6f-bdef-4ef9-90e6-746adae63fdb">Eiland</a>
</td>
</tr>
<tr data-md-field="supertype">
<th>Supertype</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_geografische_ruimten_objecttype_landschappelijk_gebied" data-md-ref="75620803-0457-466e-a42d-271906444207">LandschappelijkGebied</a>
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
<h5>Overzicht relaties van Eiland</h5>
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
Eiland <a class="link" href="#informatiemodel_imibro_conceptueel_domein_geografische_ruimten_objecttype_eiland_generalisatie_landschappelijk_gebied" data-md-ref="4076483c-e814-4beb-944d-bcf9a6a62f21">is specialisatie van</a>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_geografische_ruimten_objecttype_landschappelijk_gebied" data-md-ref="75620803-0457-466e-a42d-271906444207">LandschappelijkGebied</a>
</td>
<td>
Geografische ruimte die een fysisch-geografische samenhang vertoont.</td>
</tr>
</tbody>
</table>
</section>

</section>

<section id="informatiemodel_imibro_conceptueel_domein_geografische_ruimten_objecttype_heidegebied" data-md-element="106a33de-4805-457c-8525-e20aa09b5f0a" data-md-kind="Objecttype">
<h3>Heidegebied</h3>

<table style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#Heidegebied</td>
</tr>
<tr data-md-field="naam">
<th>Naam</th>
<td>Heidegebied</td>
</tr>
<tr data-md-field="herkomst" data-md-detail>
<th>Herkomst</th>
<td>EMSO</td>
</tr>
<tr data-md-field="definitie" data-md-definition>
<th>Definitie</th>
<td>Gebied dat overwegend met heide begroeid is.</td>
</tr>
<tr data-md-field="herkomstDefinitie" data-md-detail>
<th>Herkomst definitie</th>
<td>EMSO</td>
</tr>
<tr data-md-field="begrip">
<th>Begrip</th>
<td>
<a href="https://definities.geostandaarden.nl/ibro/id/begrip/heidegebied">https://definities.geostandaarden.nl/ibro/id/begrip/heidegebied</a></td>
</tr>
<tr data-md-field="datumOpname" data-md-detail>
<th>Datum opname</th>
<td>2025-06-30</td>
</tr>
<tbody>
</tbody>
</table>

<section class="notoc">
<h5>Details generalisaties van Heidegebied</h5>
<table id="informatiemodel_imibro_conceptueel_domein_geografische_ruimten_objecttype_heidegebied_generalisatie_landschappelijk_gebied" data-md-element="5ed8af49-ae9f-4346-8dc8-d3a44a017759" data-md-kind="Generalisatie" style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#Heidegebied.generalisatie-LandschappelijkGebied</td>
</tr>
<tr data-md-field="subtype">
<th>Subtype</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_geografische_ruimten_objecttype_heidegebied" data-md-ref="106a33de-4805-457c-8525-e20aa09b5f0a">Heidegebied</a>
</td>
</tr>
<tr data-md-field="supertype">
<th>Supertype</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_geografische_ruimten_objecttype_landschappelijk_gebied" data-md-ref="75620803-0457-466e-a42d-271906444207">LandschappelijkGebied</a>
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
<h5>Overzicht relaties van Heidegebied</h5>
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
Heidegebied <a class="link" href="#informatiemodel_imibro_conceptueel_domein_geografische_ruimten_objecttype_heidegebied_generalisatie_landschappelijk_gebied" data-md-ref="5ed8af49-ae9f-4346-8dc8-d3a44a017759">is specialisatie van</a>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_geografische_ruimten_objecttype_landschappelijk_gebied" data-md-ref="75620803-0457-466e-a42d-271906444207">LandschappelijkGebied</a>
</td>
<td>
Geografische ruimte die een fysisch-geografische samenhang vertoont.</td>
</tr>
</tbody>
</table>
</section>

</section>

<section id="informatiemodel_imibro_conceptueel_domein_geografische_ruimten_objecttype_landgoed" data-md-element="b07f4cdc-135d-4b88-9803-5b0c250dfad3" data-md-kind="Objecttype">
<h3>Landgoed</h3>

<table style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#Landgoed</td>
</tr>
<tr data-md-field="naam">
<th>Naam</th>
<td>Landgoed</td>
</tr>
<tr data-md-field="herkomst" data-md-detail>
<th>Herkomst</th>
<td>EMSO</td>
</tr>
<tr data-md-field="definitie" data-md-definition>
<th>Definitie</th>
<td>Aaneengesloten en samenhangend gebied met akkerlanden, graslanden, bossen en of tuinen en gebouwen.</td>
</tr>
<tr data-md-field="herkomstDefinitie" data-md-detail>
<th>Herkomst definitie</th>
<td>EMSO</td>
</tr>
<tr data-md-field="begrip">
<th>Begrip</th>
<td>
<a href="https://definities.geostandaarden.nl/ibro/id/begrip/landgoed">https://definities.geostandaarden.nl/ibro/id/begrip/landgoed</a></td>
</tr>
<tr data-md-field="datumOpname" data-md-detail>
<th>Datum opname</th>
<td>2025-06-30</td>
</tr>
<tbody>
</tbody>
</table>

<section class="notoc">
<h5>Details generalisaties van Landgoed</h5>
<table id="informatiemodel_imibro_conceptueel_domein_geografische_ruimten_objecttype_landgoed_generalisatie_landschappelijk_gebied" data-md-element="9a2b5525-bdc8-40f6-94dc-5fe942ea75c6" data-md-kind="Generalisatie" style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#Landgoed.generalisatie-LandschappelijkGebied</td>
</tr>
<tr data-md-field="subtype">
<th>Subtype</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_geografische_ruimten_objecttype_landgoed" data-md-ref="b07f4cdc-135d-4b88-9803-5b0c250dfad3">Landgoed</a>
</td>
</tr>
<tr data-md-field="supertype">
<th>Supertype</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_geografische_ruimten_objecttype_landschappelijk_gebied" data-md-ref="75620803-0457-466e-a42d-271906444207">LandschappelijkGebied</a>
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
<h5>Overzicht relaties van Landgoed</h5>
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
Landgoed <a class="link" href="#informatiemodel_imibro_conceptueel_domein_geografische_ruimten_objecttype_landgoed_generalisatie_landschappelijk_gebied" data-md-ref="9a2b5525-bdc8-40f6-94dc-5fe942ea75c6">is specialisatie van</a>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_geografische_ruimten_objecttype_landschappelijk_gebied" data-md-ref="75620803-0457-466e-a42d-271906444207">LandschappelijkGebied</a>
</td>
<td>
Geografische ruimte die een fysisch-geografische samenhang vertoont.</td>
</tr>
</tbody>
</table>
</section>

</section>

<section id="informatiemodel_imibro_conceptueel_domein_geografische_ruimten_objecttype_polder" data-md-element="58fadcc8-5d23-48ab-8839-5a20283cb7cd" data-md-kind="Objecttype">
<h3>Polder</h3>

<table style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#Polder</td>
</tr>
<tr data-md-field="naam">
<th>Naam</th>
<td>Polder</td>
</tr>
<tr data-md-field="herkomst" data-md-detail>
<th>Herkomst</th>
<td>EMSO</td>
</tr>
<tr data-md-field="definitie" data-md-definition>
<th>Definitie</th>
<td>Gebied dat door één of meerdere waterkeringen is omgeven en waarvan de waterstand kunstmatig geregeld kan worden.</td>
</tr>
<tr data-md-field="herkomstDefinitie" data-md-detail>
<th>Herkomst definitie</th>
<td>EMSO</td>
</tr>
<tr data-md-field="begrip">
<th>Begrip</th>
<td>
<a href="https://definities.geostandaarden.nl/ibro/id/begrip/polder">https://definities.geostandaarden.nl/ibro/id/begrip/polder</a></td>
</tr>
<tr data-md-field="datumOpname" data-md-detail>
<th>Datum opname</th>
<td>2025-06-30</td>
</tr>
<tbody>
</tbody>
</table>

<section class="notoc">
<h5>Details generalisaties van Polder</h5>
<table id="informatiemodel_imibro_conceptueel_domein_geografische_ruimten_objecttype_polder_generalisatie_landschappelijk_gebied" data-md-element="28c97132-08f7-480e-b1e0-ab751669438e" data-md-kind="Generalisatie" style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#Polder.generalisatie-LandschappelijkGebied</td>
</tr>
<tr data-md-field="subtype">
<th>Subtype</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_geografische_ruimten_objecttype_polder" data-md-ref="58fadcc8-5d23-48ab-8839-5a20283cb7cd">Polder</a>
</td>
</tr>
<tr data-md-field="supertype">
<th>Supertype</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_geografische_ruimten_objecttype_landschappelijk_gebied" data-md-ref="75620803-0457-466e-a42d-271906444207">LandschappelijkGebied</a>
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
<h5>Overzicht relaties van Polder</h5>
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
Polder <a class="link" href="#informatiemodel_imibro_conceptueel_domein_geografische_ruimten_objecttype_polder_generalisatie_landschappelijk_gebied" data-md-ref="28c97132-08f7-480e-b1e0-ab751669438e">is specialisatie van</a>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_geografische_ruimten_objecttype_landschappelijk_gebied" data-md-ref="75620803-0457-466e-a42d-271906444207">LandschappelijkGebied</a>
</td>
<td>
Geografische ruimte die een fysisch-geografische samenhang vertoont.</td>
</tr>
</tbody>
</table>
</section>

</section>

<section id="informatiemodel_imibro_conceptueel_domein_geografische_ruimten_objecttype_strand" data-md-element="4c8ecc4e-c6ea-4d94-9f07-39539395ebfb" data-md-kind="Objecttype">
<h3>Strand</h3>

<table style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#Strand</td>
</tr>
<tr data-md-field="naam">
<th>Naam</th>
<td>Strand</td>
</tr>
<tr data-md-field="herkomst" data-md-detail>
<th>Herkomst</th>
<td>EMSO</td>
</tr>
<tr data-md-field="definitie" data-md-definition>
<th>Definitie</th>
<td>Onbegroeide zandige kustvlakte op de overgang van zee met land en welke onder invloed staat van het zeewater en de wind.</td>
</tr>
<tr data-md-field="herkomstDefinitie" data-md-detail>
<th>Herkomst definitie</th>
<td>EMSO</td>
</tr>
<tr data-md-field="begrip">
<th>Begrip</th>
<td>
<a href="https://definities.geostandaarden.nl/ibro/id/begrip/strand">https://definities.geostandaarden.nl/ibro/id/begrip/strand</a></td>
</tr>
<tr data-md-field="datumOpname" data-md-detail>
<th>Datum opname</th>
<td>2025-06-30</td>
</tr>
<tbody>
</tbody>
</table>

<section class="notoc">
<h5>Details generalisaties van Strand</h5>
<table id="informatiemodel_imibro_conceptueel_domein_geografische_ruimten_objecttype_strand_generalisatie_landschappelijk_gebied" data-md-element="a9aacc36-9ddd-43e4-8161-41ca3cb898f6" data-md-kind="Generalisatie" style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#Strand.generalisatie-LandschappelijkGebied</td>
</tr>
<tr data-md-field="subtype">
<th>Subtype</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_geografische_ruimten_objecttype_strand" data-md-ref="4c8ecc4e-c6ea-4d94-9f07-39539395ebfb">Strand</a>
</td>
</tr>
<tr data-md-field="supertype">
<th>Supertype</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_geografische_ruimten_objecttype_landschappelijk_gebied" data-md-ref="75620803-0457-466e-a42d-271906444207">LandschappelijkGebied</a>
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
<h5>Overzicht relaties van Strand</h5>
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
Strand <a class="link" href="#informatiemodel_imibro_conceptueel_domein_geografische_ruimten_objecttype_strand_generalisatie_landschappelijk_gebied" data-md-ref="a9aacc36-9ddd-43e4-8161-41ca3cb898f6">is specialisatie van</a>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_geografische_ruimten_objecttype_landschappelijk_gebied" data-md-ref="75620803-0457-466e-a42d-271906444207">LandschappelijkGebied</a>
</td>
<td>
Geografische ruimte die een fysisch-geografische samenhang vertoont.</td>
</tr>
</tbody>
</table>
</section>

</section>

<section id="informatiemodel_imibro_conceptueel_domein_geografische_ruimten_objecttype_watergebied" data-md-element="f98a758f-554e-48e4-adc1-e2c5209815c6" data-md-kind="Objecttype">
<h3>Watergebied</h3>

<table style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#Watergebied</td>
</tr>
<tr data-md-field="naam">
<th>Naam</th>
<td>Watergebied</td>
</tr>
<tr data-md-field="herkomst" data-md-detail>
<th>Herkomst</th>
<td>EMSO</td>
</tr>
<tr data-md-field="definitie" data-md-definition>
<th>Definitie</th>
<td>Gebied dat overwegend met water bedekt is.</td>
</tr>
<tr data-md-field="herkomstDefinitie" data-md-detail>
<th>Herkomst definitie</th>
<td>EMSO</td>
</tr>
<tr data-md-field="begrip">
<th>Begrip</th>
<td>
<a href="https://definities.geostandaarden.nl/ibro/id/begrip/watergebied">https://definities.geostandaarden.nl/ibro/id/begrip/watergebied</a></td>
</tr>
<tr data-md-field="datumOpname" data-md-detail>
<th>Datum opname</th>
<td>2025-06-30</td>
</tr>
<tbody>
</tbody>
</table>

<section class="notoc">
<h5>Details generalisaties van Watergebied</h5>
<table id="informatiemodel_imibro_conceptueel_domein_geografische_ruimten_objecttype_watergebied_generalisatie_landschappelijk_gebied" data-md-element="fcd6c095-c808-4021-98e6-9fc0e0187664" data-md-kind="Generalisatie" style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#Watergebied.generalisatie-LandschappelijkGebied</td>
</tr>
<tr data-md-field="subtype">
<th>Subtype</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_geografische_ruimten_objecttype_watergebied" data-md-ref="f98a758f-554e-48e4-adc1-e2c5209815c6">Watergebied</a>
</td>
</tr>
<tr data-md-field="supertype">
<th>Supertype</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_geografische_ruimten_objecttype_landschappelijk_gebied" data-md-ref="75620803-0457-466e-a42d-271906444207">LandschappelijkGebied</a>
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
<h5>Overzicht relaties van Watergebied</h5>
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
Watergebied <a class="link" href="#informatiemodel_imibro_conceptueel_domein_geografische_ruimten_objecttype_watergebied_generalisatie_landschappelijk_gebied" data-md-ref="fcd6c095-c808-4021-98e6-9fc0e0187664">is specialisatie van</a>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_geografische_ruimten_objecttype_landschappelijk_gebied" data-md-ref="75620803-0457-466e-a42d-271906444207">LandschappelijkGebied</a>
</td>
<td>
Geografische ruimte die een fysisch-geografische samenhang vertoont.</td>
</tr>
</tbody>
</table>
</section>

</section>

<section id="informatiemodel_imibro_conceptueel_domein_geografische_ruimten_objecttype_zandverstuiving" data-md-element="d7b2ae6b-2b79-4aeb-b99f-c7e76ec3877c" data-md-kind="Objecttype">
<h3>Zandverstuiving</h3>

<table style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#Zandverstuiving</td>
</tr>
<tr data-md-field="naam">
<th>Naam</th>
<td>Zandverstuiving</td>
</tr>
<tr data-md-field="herkomst" data-md-detail>
<th>Herkomst</th>
<td>EMSO</td>
</tr>
<tr data-md-field="definitie" data-md-definition>
<th>Definitie</th>
<td>Gebied met overwegend levend stuifzand, dus met zo weinig begroeiing dat het zand door de wind en het water verstoven wordt.</td>
</tr>
<tr data-md-field="herkomstDefinitie" data-md-detail>
<th>Herkomst definitie</th>
<td>EMSO</td>
</tr>
<tr data-md-field="begrip">
<th>Begrip</th>
<td>
<a href="https://definities.geostandaarden.nl/ibro/id/begrip/zandverstuiving">https://definities.geostandaarden.nl/ibro/id/begrip/zandverstuiving</a></td>
</tr>
<tr data-md-field="datumOpname" data-md-detail>
<th>Datum opname</th>
<td>2025-06-30</td>
</tr>
<tbody>
</tbody>
</table>

<section class="notoc">
<h5>Details generalisaties van Zandverstuiving</h5>
<table id="informatiemodel_imibro_conceptueel_domein_geografische_ruimten_objecttype_zandverstuiving_generalisatie_landschappelijk_gebied" data-md-element="a4e7e4e5-7def-4b07-bbc9-1d440fc58be7" data-md-kind="Generalisatie" style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#Zandverstuiving.generalisatie-LandschappelijkGebied</td>
</tr>
<tr data-md-field="subtype">
<th>Subtype</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_geografische_ruimten_objecttype_zandverstuiving" data-md-ref="d7b2ae6b-2b79-4aeb-b99f-c7e76ec3877c">Zandverstuiving</a>
</td>
</tr>
<tr data-md-field="supertype">
<th>Supertype</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_geografische_ruimten_objecttype_landschappelijk_gebied" data-md-ref="75620803-0457-466e-a42d-271906444207">LandschappelijkGebied</a>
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
<h5>Overzicht relaties van Zandverstuiving</h5>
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
Zandverstuiving <a class="link" href="#informatiemodel_imibro_conceptueel_domein_geografische_ruimten_objecttype_zandverstuiving_generalisatie_landschappelijk_gebied" data-md-ref="a4e7e4e5-7def-4b07-bbc9-1d440fc58be7">is specialisatie van</a>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_geografische_ruimten_objecttype_landschappelijk_gebied" data-md-ref="75620803-0457-466e-a42d-271906444207">LandschappelijkGebied</a>
</td>
<td>
Geografische ruimte die een fysisch-geografische samenhang vertoont.</td>
</tr>
</tbody>
</table>
</section>

</section>
</section>
