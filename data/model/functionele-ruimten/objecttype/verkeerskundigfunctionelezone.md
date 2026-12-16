<section id="informatiemodel_imibro_conceptueel_domein_functionele_ruimten_objecttype_verkeerskundig_functionele_zone" data-md-element="d355d5c2-9cd5-41e1-8c11-24fe184cd783" data-md-kind="Objecttype">
<h2>VerkeerskundigFunctioneleZone</h2>

<table style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#VerkeerskundigFunctioneleZone</td>
</tr>
<tr data-md-field="naam">
<th>Naam</th>
<td>VerkeerskundigFunctioneleZone</td>
</tr>
<tr data-md-field="alias">
<th>Alias</th>
<td>Verkeerskundig functionele zone</td>
</tr>
<tr data-md-field="herkomst" data-md-detail>
<th>Herkomst</th>
<td>EMSO</td>
</tr>
<tr data-md-field="definitie" data-md-definition>
<th>Definitie</th>
<td>Functionele ruimte die een verkeerskundige functie kent.</td>
</tr>
<tr data-md-field="herkomstDefinitie" data-md-detail>
<th>Herkomst definitie</th>
<td>EMSO</td>
</tr>
<tr data-md-field="begrip">
<th>Begrip</th>
<td>
<a href="https://definities.geostandaarden.nl/ibro/id/begrip/verkeerskundige_functionele_zone">https://definities.geostandaarden.nl/ibro/id/begrip/verkeerskundige_functionele_zone</a></td>
</tr>
<tr data-md-field="populatie">
<th>Populatie</th>
<td>Het betreft hier deels de bestaande populaties van de verschillende typeringen zoals deze zijn opgenomen in de basisregistratie grootschalige topografie.</td>
</tr>
<tr data-md-field="datumOpname" data-md-detail>
<th>Datum opname</th>
<td>2025-06-30</td>
</tr>
<tbody>
</tbody>
</table>

<section class="notoc">
<h5>Details generalisaties van VerkeerskundigFunctioneleZone</h5>
<table id="informatiemodel_imibro_conceptueel_domein_functionele_ruimten_objecttype_verkeerskundig_functionele_zone_generalisatie_functionele_ruimte" data-md-element="95b3f65e-074a-4134-b759-f0afccccbb65" data-md-kind="Generalisatie" style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#VerkeerskundigFunctioneleZone.generalisatie-FunctioneleRuimte</td>
</tr>
<tr data-md-field="subtype">
<th>Subtype</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_functionele_ruimten_objecttype_verkeerskundig_functionele_zone" data-md-ref="d355d5c2-9cd5-41e1-8c11-24fe184cd783">VerkeerskundigFunctioneleZone</a>
</td>
</tr>
<tr data-md-field="supertype">
<th>Supertype</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_kern_objecttype_functionele_ruimte" data-md-ref="ce0b2b12-0d4b-42d7-9301-26d771e0620d">FunctioneleRuimte</a>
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
<h5>Overzicht attribuutsoorten van VerkeerskundigFunctioneleZone</h5>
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
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_functionele_ruimten_objecttype_verkeerskundig_functionele_zone_attribuutsoort_geometrie" data-md-ref="8f3b9e2f-9c26-40ad-9fce-04d2591260c4">geometrie</a>
</td>
<td>
Geometrische representatie van een object.</td>
<td>
<a class="external-link" href="https://geonovum.github.io/iso-19107-datatypen/#global_class_ISO191072003Spatialschema_GM_Surface"> GM_Surface</a>
</td>
<td>
1</td>
</tr>
<tr>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_functionele_ruimten_objecttype_verkeerskundig_functionele_zone_attribuutsoort_naam" data-md-ref="22f5fbca-4ff8-4fb3-ab1e-7f0603b37ba0">naam</a>
</td>
<td>
Naam van een object.</td>
<td>
<a class="external-link" href="https://docs.geostandaarden.nl/mim/mim/#primitief-datatype-1"> CharacterString</a>
</td>
<td>
0..1</td>
</tr>
</tbody>
</table>
</section>

<section class="notoc">
<h5>Overzicht relaties van VerkeerskundigFunctioneleZone</h5>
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
VerkeerskundigFunctioneleZone <a class="link" href="#informatiemodel_imibro_conceptueel_domein_functionele_ruimten_objecttype_verkeerskundig_functionele_zone_generalisatie_functionele_ruimte" data-md-ref="95b3f65e-074a-4134-b759-f0afccccbb65">is specialisatie van</a>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_kern_objecttype_functionele_ruimte" data-md-ref="ce0b2b12-0d4b-42d7-9301-26d771e0620d">FunctioneleRuimte</a>
</td>
<td>
Ruimte met een specifieke functie.</td>
</tr>
</tbody>
</table>
</section>

<section class="notoc">
<h5>Details attribuutsoorten van VerkeerskundigFunctioneleZone</h5>
<section class="notoc" id="informatiemodel_imibro_conceptueel_domein_functionele_ruimten_objecttype_verkeerskundig_functionele_zone_attribuutsoort_geometrie" data-md-element="8f3b9e2f-9c26-40ad-9fce-04d2591260c4" data-md-kind="Attribuutsoort">
<h6>geometrie</h6>
<p><strong>Attribuutsoort geometrie van <a class="link" href="#informatiemodel_imibro_conceptueel_domein_functionele_ruimten_objecttype_verkeerskundig_functionele_zone" data-md-ref="d355d5c2-9cd5-41e1-8c11-24fe184cd783">VerkeerskundigFunctioneleZone</a></strong></p><table style="width: 100%">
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
<section class="notoc" id="informatiemodel_imibro_conceptueel_domein_functionele_ruimten_objecttype_verkeerskundig_functionele_zone_attribuutsoort_naam" data-md-element="22f5fbca-4ff8-4fb3-ab1e-7f0603b37ba0" data-md-kind="Attribuutsoort">
<h6>naam</h6>
<p><strong>Attribuutsoort naam van <a class="link" href="#informatiemodel_imibro_conceptueel_domein_functionele_ruimten_objecttype_verkeerskundig_functionele_zone" data-md-ref="d355d5c2-9cd5-41e1-8c11-24fe184cd783">VerkeerskundigFunctioneleZone</a></strong></p><table style="width: 100%">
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
<td>Breed geaccepteerde benaming van een zone zoals deze door de eigenaar is toegekend of zoals deze in de volksmond bekend staat.</td>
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
</section>

<section id="informatiemodel_imibro_conceptueel_domein_functionele_ruimten_objecttype_halteplaats" data-md-element="ba8a5246-4901-4a83-a76c-e1d504af4194" data-md-kind="Objecttype">
<h3>Halteplaats</h3>

<table style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#Halteplaats</td>
</tr>
<tr data-md-field="naam">
<th>Naam</th>
<td>Halteplaats</td>
</tr>
<tr data-md-field="herkomst" data-md-detail>
<th>Herkomst</th>
<td>EMSO</td>
</tr>
<tr data-md-field="definitie" data-md-definition>
<th>Definitie</th>
<td>Het geheel van voorzieningen bedoeld als stopplaats voor voertuigen van het openbaar vervoer.</td>
</tr>
<tr data-md-field="herkomstDefinitie" data-md-detail>
<th>Herkomst definitie</th>
<td>EMSO</td>
</tr>
<tr data-md-field="begrip">
<th>Begrip</th>
<td>
<a href="https://definities.geostandaarden.nl/ibro/id/begrip/halteplaats">https://definities.geostandaarden.nl/ibro/id/begrip/halteplaats</a></td>
</tr>
<tr data-md-field="datumOpname" data-md-detail>
<th>Datum opname</th>
<td>2025-06-30</td>
</tr>
<tbody>
</tbody>
</table>

<section class="notoc">
<h5>Details generalisaties van Halteplaats</h5>
<table id="informatiemodel_imibro_conceptueel_domein_functionele_ruimten_objecttype_halteplaats_generalisatie_verkeerskundig_functionele_zone" data-md-element="e9b4ce8a-d9e3-4694-a455-3ac4d6a6571c" data-md-kind="Generalisatie" style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#Halteplaats.generalisatie-VerkeerskundigFunctioneleZone</td>
</tr>
<tr data-md-field="subtype">
<th>Subtype</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_functionele_ruimten_objecttype_halteplaats" data-md-ref="ba8a5246-4901-4a83-a76c-e1d504af4194">Halteplaats</a>
</td>
</tr>
<tr data-md-field="supertype">
<th>Supertype</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_functionele_ruimten_objecttype_verkeerskundig_functionele_zone" data-md-ref="d355d5c2-9cd5-41e1-8c11-24fe184cd783">VerkeerskundigFunctioneleZone</a>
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
<h5>Overzicht relaties van Halteplaats</h5>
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
Halteplaats <a class="link" href="#informatiemodel_imibro_conceptueel_domein_functionele_ruimten_objecttype_halteplaats_generalisatie_verkeerskundig_functionele_zone" data-md-ref="e9b4ce8a-d9e3-4694-a455-3ac4d6a6571c">is specialisatie van</a>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_functionele_ruimten_objecttype_verkeerskundig_functionele_zone" data-md-ref="d355d5c2-9cd5-41e1-8c11-24fe184cd783">VerkeerskundigFunctioneleZone</a>
</td>
<td>
Functionele ruimte die een verkeerskundige functie kent.</td>
</tr>
</tbody>
</table>
</section>

</section>

<section id="informatiemodel_imibro_conceptueel_domein_functionele_ruimten_objecttype_inrit" data-md-element="f3409051-9977-48fc-acff-b5ce869d95e3" data-md-kind="Objecttype">
<h3>Inrit</h3>

<table style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#Inrit</td>
</tr>
<tr data-md-field="naam">
<th>Naam</th>
<td>Inrit</td>
</tr>
<tr data-md-field="herkomst" data-md-detail>
<th>Herkomst</th>
<td>EMSO</td>
</tr>
<tr data-md-field="definitie" data-md-definition>
<th>Definitie</th>
<td>Geeft toegang tot een bestemmingsdoel.</td>
</tr>
<tr data-md-field="herkomstDefinitie" data-md-detail>
<th>Herkomst definitie</th>
<td>EMSO</td>
</tr>
<tr data-md-field="begrip">
<th>Begrip</th>
<td>
<a href="https://definities.geostandaarden.nl/ibro/id/begrip/inrit">https://definities.geostandaarden.nl/ibro/id/begrip/inrit</a></td>
</tr>
<tr data-md-field="datumOpname" data-md-detail>
<th>Datum opname</th>
<td>2025-06-30</td>
</tr>
<tbody>
</tbody>
</table>

<section class="notoc">
<h5>Details generalisaties van Inrit</h5>
<table id="informatiemodel_imibro_conceptueel_domein_functionele_ruimten_objecttype_inrit_generalisatie_verkeerskundig_functionele_zone" data-md-element="8e9f80f7-63d0-4c79-8c99-aec0c55fae2d" data-md-kind="Generalisatie" style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#Inrit.generalisatie-VerkeerskundigFunctioneleZone</td>
</tr>
<tr data-md-field="subtype">
<th>Subtype</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_functionele_ruimten_objecttype_inrit" data-md-ref="f3409051-9977-48fc-acff-b5ce869d95e3">Inrit</a>
</td>
</tr>
<tr data-md-field="supertype">
<th>Supertype</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_functionele_ruimten_objecttype_verkeerskundig_functionele_zone" data-md-ref="d355d5c2-9cd5-41e1-8c11-24fe184cd783">VerkeerskundigFunctioneleZone</a>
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
<h5>Overzicht relaties van Inrit</h5>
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
Inrit <a class="link" href="#informatiemodel_imibro_conceptueel_domein_functionele_ruimten_objecttype_inrit_generalisatie_verkeerskundig_functionele_zone" data-md-ref="8e9f80f7-63d0-4c79-8c99-aec0c55fae2d">is specialisatie van</a>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_functionele_ruimten_objecttype_verkeerskundig_functionele_zone" data-md-ref="d355d5c2-9cd5-41e1-8c11-24fe184cd783">VerkeerskundigFunctioneleZone</a>
</td>
<td>
Functionele ruimte die een verkeerskundige functie kent.</td>
</tr>
</tbody>
</table>
</section>

</section>

<section id="informatiemodel_imibro_conceptueel_domein_functionele_ruimten_objecttype_knooppunt" data-md-element="32fe5139-22f4-4bea-be7d-63c17d1b278c" data-md-kind="Objecttype">
<h3>Knooppunt</h3>

<table style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#Knooppunt</td>
</tr>
<tr data-md-field="naam">
<th>Naam</th>
<td>Knooppunt</td>
</tr>
<tr data-md-field="herkomst" data-md-detail>
<th>Herkomst</th>
<td>EMSO</td>
</tr>
<tr data-md-field="definitie" data-md-definition>
<th>Definitie</th>
<td>Wegknoop van twee stroomwegen waartussen ongelijkvloerse uitwisseling mogelijk is.</td>
</tr>
<tr data-md-field="herkomstDefinitie" data-md-detail>
<th>Herkomst definitie</th>
<td>EMSO</td>
</tr>
<tr data-md-field="begrip">
<th>Begrip</th>
<td>
<a href="https://definities.geostandaarden.nl/ibro/id/begrip/knooppunt">https://definities.geostandaarden.nl/ibro/id/begrip/knooppunt</a></td>
</tr>
<tr data-md-field="datumOpname" data-md-detail>
<th>Datum opname</th>
<td>2025-06-30</td>
</tr>
<tbody>
</tbody>
</table>

<section class="notoc">
<h5>Details generalisaties van Knooppunt</h5>
<table id="informatiemodel_imibro_conceptueel_domein_functionele_ruimten_objecttype_knooppunt_generalisatie_verkeerskundig_functionele_zone" data-md-element="e8580e57-71c7-4769-9bf1-af27acb28d1a" data-md-kind="Generalisatie" style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#Knooppunt.generalisatie-VerkeerskundigFunctioneleZone</td>
</tr>
<tr data-md-field="subtype">
<th>Subtype</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_functionele_ruimten_objecttype_knooppunt" data-md-ref="32fe5139-22f4-4bea-be7d-63c17d1b278c">Knooppunt</a>
</td>
</tr>
<tr data-md-field="supertype">
<th>Supertype</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_functionele_ruimten_objecttype_verkeerskundig_functionele_zone" data-md-ref="d355d5c2-9cd5-41e1-8c11-24fe184cd783">VerkeerskundigFunctioneleZone</a>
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
<h5>Overzicht relaties van Knooppunt</h5>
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
Knooppunt <a class="link" href="#informatiemodel_imibro_conceptueel_domein_functionele_ruimten_objecttype_knooppunt_generalisatie_verkeerskundig_functionele_zone" data-md-ref="e8580e57-71c7-4769-9bf1-af27acb28d1a">is specialisatie van</a>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_functionele_ruimten_objecttype_verkeerskundig_functionele_zone" data-md-ref="d355d5c2-9cd5-41e1-8c11-24fe184cd783">VerkeerskundigFunctioneleZone</a>
</td>
<td>
Functionele ruimte die een verkeerskundige functie kent.</td>
</tr>
</tbody>
</table>
</section>

</section>

<section id="informatiemodel_imibro_conceptueel_domein_functionele_ruimten_objecttype_overstapplaats" data-md-element="d0923048-fde8-4a87-8b9b-eab03d44606e" data-md-kind="Objecttype">
<h3>Overstapplaats</h3>

<table style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#Overstapplaats</td>
</tr>
<tr data-md-field="naam">
<th>Naam</th>
<td>Overstapplaats</td>
</tr>
<tr data-md-field="herkomst" data-md-detail>
<th>Herkomst</th>
<td>EMSO</td>
</tr>
<tr data-md-field="definitie" data-md-definition>
<th>Definitie</th>
<td>Voorziening waar men kan overstappen tussen modaliteiten of netwerken.</td>
</tr>
<tr data-md-field="herkomstDefinitie" data-md-detail>
<th>Herkomst definitie</th>
<td>EMSO</td>
</tr>
<tr data-md-field="begrip">
<th>Begrip</th>
<td>
<a href="https://definities.geostandaarden.nl/ibro/id/begrip/overstapplaats">https://definities.geostandaarden.nl/ibro/id/begrip/overstapplaats</a></td>
</tr>
<tr data-md-field="datumOpname" data-md-detail>
<th>Datum opname</th>
<td>2025-06-30</td>
</tr>
<tbody>
</tbody>
</table>

<section class="notoc">
<h5>Details generalisaties van Overstapplaats</h5>
<table id="informatiemodel_imibro_conceptueel_domein_functionele_ruimten_objecttype_overstapplaats_generalisatie_verkeerskundig_functionele_zone" data-md-element="27d3506f-d37d-4244-9c72-9884f14f949d" data-md-kind="Generalisatie" style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#Overstapplaats.generalisatie-VerkeerskundigFunctioneleZone</td>
</tr>
<tr data-md-field="subtype">
<th>Subtype</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_functionele_ruimten_objecttype_overstapplaats" data-md-ref="d0923048-fde8-4a87-8b9b-eab03d44606e">Overstapplaats</a>
</td>
</tr>
<tr data-md-field="supertype">
<th>Supertype</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_functionele_ruimten_objecttype_verkeerskundig_functionele_zone" data-md-ref="d355d5c2-9cd5-41e1-8c11-24fe184cd783">VerkeerskundigFunctioneleZone</a>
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
<h5>Overzicht relaties van Overstapplaats</h5>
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
Overstapplaats <a class="link" href="#informatiemodel_imibro_conceptueel_domein_functionele_ruimten_objecttype_overstapplaats_generalisatie_verkeerskundig_functionele_zone" data-md-ref="27d3506f-d37d-4244-9c72-9884f14f949d">is specialisatie van</a>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_functionele_ruimten_objecttype_verkeerskundig_functionele_zone" data-md-ref="d355d5c2-9cd5-41e1-8c11-24fe184cd783">VerkeerskundigFunctioneleZone</a>
</td>
<td>
Functionele ruimte die een verkeerskundige functie kent.</td>
</tr>
</tbody>
</table>
</section>

</section>

<section id="informatiemodel_imibro_conceptueel_domein_functionele_ruimten_objecttype_parkeerplaats" data-md-element="ddc27238-5446-4ff9-ba23-f40af6241589" data-md-kind="Objecttype">
<h3>Parkeerplaats</h3>

<table style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#Parkeerplaats</td>
</tr>
<tr data-md-field="naam">
<th>Naam</th>
<td>Parkeerplaats</td>
</tr>
<tr data-md-field="herkomst" data-md-detail>
<th>Herkomst</th>
<td>EMSO</td>
</tr>
<tr data-md-field="definitie" data-md-definition>
<th>Definitie</th>
<td>Parkeergelegenheid voor het parkeren van meerdere voertuigen in de openlucht met een aparte toegang vanaf de doorgaande weg.</td>
</tr>
<tr data-md-field="herkomstDefinitie" data-md-detail>
<th>Herkomst definitie</th>
<td>EMSO</td>
</tr>
<tr data-md-field="begrip">
<th>Begrip</th>
<td>
<a href="https://definities.geostandaarden.nl/ibro/id/begrip/parkeerplaats">https://definities.geostandaarden.nl/ibro/id/begrip/parkeerplaats</a></td>
</tr>
<tr data-md-field="datumOpname" data-md-detail>
<th>Datum opname</th>
<td>2025-06-30</td>
</tr>
<tbody>
</tbody>
</table>

<section class="notoc">
<h5>Details generalisaties van Parkeerplaats</h5>
<table id="informatiemodel_imibro_conceptueel_domein_functionele_ruimten_objecttype_parkeerplaats_generalisatie_verkeerskundig_functionele_zone" data-md-element="895a4699-b51d-4613-94f2-44b62d48285f" data-md-kind="Generalisatie" style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#Parkeerplaats.generalisatie-VerkeerskundigFunctioneleZone</td>
</tr>
<tr data-md-field="subtype">
<th>Subtype</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_functionele_ruimten_objecttype_parkeerplaats" data-md-ref="ddc27238-5446-4ff9-ba23-f40af6241589">Parkeerplaats</a>
</td>
</tr>
<tr data-md-field="supertype">
<th>Supertype</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_functionele_ruimten_objecttype_verkeerskundig_functionele_zone" data-md-ref="d355d5c2-9cd5-41e1-8c11-24fe184cd783">VerkeerskundigFunctioneleZone</a>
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
<h5>Overzicht relaties van Parkeerplaats</h5>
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
Parkeerplaats <a class="link" href="#informatiemodel_imibro_conceptueel_domein_functionele_ruimten_objecttype_parkeerplaats_generalisatie_verkeerskundig_functionele_zone" data-md-ref="895a4699-b51d-4613-94f2-44b62d48285f">is specialisatie van</a>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_functionele_ruimten_objecttype_verkeerskundig_functionele_zone" data-md-ref="d355d5c2-9cd5-41e1-8c11-24fe184cd783">VerkeerskundigFunctioneleZone</a>
</td>
<td>
Functionele ruimte die een verkeerskundige functie kent.</td>
</tr>
</tbody>
</table>
</section>

</section>

<section id="informatiemodel_imibro_conceptueel_domein_functionele_ruimten_objecttype_parkeervlak" data-md-element="6ed1a20c-562f-4beb-8b08-d51b3316b6be" data-md-kind="Objecttype">
<h3>Parkeervlak</h3>

<table style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#Parkeervlak</td>
</tr>
<tr data-md-field="naam">
<th>Naam</th>
<td>Parkeervlak</td>
</tr>
<tr data-md-field="herkomst" data-md-detail>
<th>Herkomst</th>
<td>EMSO</td>
</tr>
<tr data-md-field="definitie" data-md-definition>
<th>Definitie</th>
<td>Parkeergelegenheid bestemd voor het parkeren van één of meerdere voertuigen direct langs de doorgaande weg gelegen.</td>
</tr>
<tr data-md-field="herkomstDefinitie" data-md-detail>
<th>Herkomst definitie</th>
<td>EMSO</td>
</tr>
<tr data-md-field="begrip">
<th>Begrip</th>
<td>
<a href="https://definities.geostandaarden.nl/ibro/id/begrip/parkeervlak">https://definities.geostandaarden.nl/ibro/id/begrip/parkeervlak</a></td>
</tr>
<tr data-md-field="datumOpname" data-md-detail>
<th>Datum opname</th>
<td>2025-06-30</td>
</tr>
<tbody>
</tbody>
</table>

<section class="notoc">
<h5>Details generalisaties van Parkeervlak</h5>
<table id="informatiemodel_imibro_conceptueel_domein_functionele_ruimten_objecttype_parkeervlak_generalisatie_verkeerskundig_functionele_zone" data-md-element="22548786-b02c-4771-b8a6-a8d987947d37" data-md-kind="Generalisatie" style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#Parkeervlak.generalisatie-VerkeerskundigFunctioneleZone</td>
</tr>
<tr data-md-field="subtype">
<th>Subtype</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_functionele_ruimten_objecttype_parkeervlak" data-md-ref="6ed1a20c-562f-4beb-8b08-d51b3316b6be">Parkeervlak</a>
</td>
</tr>
<tr data-md-field="supertype">
<th>Supertype</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_functionele_ruimten_objecttype_verkeerskundig_functionele_zone" data-md-ref="d355d5c2-9cd5-41e1-8c11-24fe184cd783">VerkeerskundigFunctioneleZone</a>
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
<h5>Overzicht relaties van Parkeervlak</h5>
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
Parkeervlak <a class="link" href="#informatiemodel_imibro_conceptueel_domein_functionele_ruimten_objecttype_parkeervlak_generalisatie_verkeerskundig_functionele_zone" data-md-ref="22548786-b02c-4771-b8a6-a8d987947d37">is specialisatie van</a>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_functionele_ruimten_objecttype_verkeerskundig_functionele_zone" data-md-ref="d355d5c2-9cd5-41e1-8c11-24fe184cd783">VerkeerskundigFunctioneleZone</a>
</td>
<td>
Functionele ruimte die een verkeerskundige functie kent.</td>
</tr>
</tbody>
</table>
</section>

</section>

<section id="informatiemodel_imibro_conceptueel_domein_functionele_ruimten_objecttype_snellaadstation" data-md-element="df782562-fbba-4046-8fe3-a95a83f87850" data-md-kind="Objecttype">
<h3>Snellaadstation</h3>

<table style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#Snellaadstation</td>
</tr>
<tr data-md-field="naam">
<th>Naam</th>
<td>Snellaadstation</td>
</tr>
<tr data-md-field="herkomst" data-md-detail>
<th>Herkomst</th>
<td>EMSO</td>
</tr>
<tr data-md-field="definitie" data-md-definition>
<th>Definitie</th>
<td>Infrastructuurelement, doorgaans langs autosnelwegen, dat in elektrische energie voorziet om elektrische plug-invoertuigen op te laden in een relatief korte tijd.</td>
</tr>
<tr data-md-field="herkomstDefinitie" data-md-detail>
<th>Herkomst definitie</th>
<td>EMSO</td>
</tr>
<tr data-md-field="begrip">
<th>Begrip</th>
<td>
<a href="https://definities.geostandaarden.nl/ibro/id/begrip/snellaadstation">https://definities.geostandaarden.nl/ibro/id/begrip/snellaadstation</a></td>
</tr>
<tr data-md-field="datumOpname" data-md-detail>
<th>Datum opname</th>
<td>2025-06-30</td>
</tr>
<tbody>
</tbody>
</table>

<section class="notoc">
<h5>Details generalisaties van Snellaadstation</h5>
<table id="informatiemodel_imibro_conceptueel_domein_functionele_ruimten_objecttype_snellaadstation_generalisatie_verkeerskundig_functionele_zone" data-md-element="36617d17-907a-4df2-a104-84ac905dde40" data-md-kind="Generalisatie" style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#Snellaadstation.generalisatie-VerkeerskundigFunctioneleZone</td>
</tr>
<tr data-md-field="subtype">
<th>Subtype</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_functionele_ruimten_objecttype_snellaadstation" data-md-ref="df782562-fbba-4046-8fe3-a95a83f87850">Snellaadstation</a>
</td>
</tr>
<tr data-md-field="supertype">
<th>Supertype</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_functionele_ruimten_objecttype_verkeerskundig_functionele_zone" data-md-ref="d355d5c2-9cd5-41e1-8c11-24fe184cd783">VerkeerskundigFunctioneleZone</a>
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
<h5>Overzicht relaties van Snellaadstation</h5>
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
Snellaadstation <a class="link" href="#informatiemodel_imibro_conceptueel_domein_functionele_ruimten_objecttype_snellaadstation_generalisatie_verkeerskundig_functionele_zone" data-md-ref="36617d17-907a-4df2-a104-84ac905dde40">is specialisatie van</a>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_functionele_ruimten_objecttype_verkeerskundig_functionele_zone" data-md-ref="d355d5c2-9cd5-41e1-8c11-24fe184cd783">VerkeerskundigFunctioneleZone</a>
</td>
<td>
Functionele ruimte die een verkeerskundige functie kent.</td>
</tr>
</tbody>
</table>
</section>

</section>

<section id="informatiemodel_imibro_conceptueel_domein_functionele_ruimten_objecttype_tankstation" data-md-element="fa54323a-11d7-4605-b435-30730eb82466" data-md-kind="Objecttype">
<h3>Tankstation</h3>

<table style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#Tankstation</td>
</tr>
<tr data-md-field="naam">
<th>Naam</th>
<td>Tankstation</td>
</tr>
<tr data-md-field="herkomst" data-md-detail>
<th>Herkomst</th>
<td>EMSO</td>
</tr>
<tr data-md-field="definitie" data-md-definition>
<th>Definitie</th>
<td>Geheel van installaties, verharding en gebouwen bedoeld voor de verkoop van brandstoffen of energie voor voertuigen.</td>
</tr>
<tr data-md-field="herkomstDefinitie" data-md-detail>
<th>Herkomst definitie</th>
<td>EMSO</td>
</tr>
<tr data-md-field="begrip">
<th>Begrip</th>
<td>
<a href="https://definities.geostandaarden.nl/ibro/id/begrip/tankstation">https://definities.geostandaarden.nl/ibro/id/begrip/tankstation</a></td>
</tr>
<tr data-md-field="datumOpname" data-md-detail>
<th>Datum opname</th>
<td>2025-06-30</td>
</tr>
<tbody>
</tbody>
</table>

<section class="notoc">
<h5>Details generalisaties van Tankstation</h5>
<table id="informatiemodel_imibro_conceptueel_domein_functionele_ruimten_objecttype_tankstation_generalisatie_verkeerskundig_functionele_zone" data-md-element="a621b4b4-c5c0-4dd2-9cfc-eee8831e9fc8" data-md-kind="Generalisatie" style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#Tankstation.generalisatie-VerkeerskundigFunctioneleZone</td>
</tr>
<tr data-md-field="subtype">
<th>Subtype</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_functionele_ruimten_objecttype_tankstation" data-md-ref="fa54323a-11d7-4605-b435-30730eb82466">Tankstation</a>
</td>
</tr>
<tr data-md-field="supertype">
<th>Supertype</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_functionele_ruimten_objecttype_verkeerskundig_functionele_zone" data-md-ref="d355d5c2-9cd5-41e1-8c11-24fe184cd783">VerkeerskundigFunctioneleZone</a>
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
<h5>Overzicht relaties van Tankstation</h5>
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
Tankstation <a class="link" href="#informatiemodel_imibro_conceptueel_domein_functionele_ruimten_objecttype_tankstation_generalisatie_verkeerskundig_functionele_zone" data-md-ref="a621b4b4-c5c0-4dd2-9cfc-eee8831e9fc8">is specialisatie van</a>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_functionele_ruimten_objecttype_verkeerskundig_functionele_zone" data-md-ref="d355d5c2-9cd5-41e1-8c11-24fe184cd783">VerkeerskundigFunctioneleZone</a>
</td>
<td>
Functionele ruimte die een verkeerskundige functie kent.</td>
</tr>
</tbody>
</table>
</section>

</section>

<section id="informatiemodel_imibro_conceptueel_domein_functionele_ruimten_objecttype_tolplaats" data-md-element="7d441cc6-9936-4cef-9507-8215997c5173" data-md-kind="Objecttype">
<h3>Tolplaats</h3>

<table style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#Tolplaats</td>
</tr>
<tr data-md-field="naam">
<th>Naam</th>
<td>Tolplaats</td>
</tr>
<tr data-md-field="herkomst" data-md-detail>
<th>Herkomst</th>
<td>EMSO</td>
</tr>
<tr data-md-field="definitie" data-md-definition>
<th>Definitie</th>
<td>Geheel van installaties, verharding en gebouwen waar betaald moet worden voor toegang tot de weg.</td>
</tr>
<tr data-md-field="herkomstDefinitie" data-md-detail>
<th>Herkomst definitie</th>
<td>EMSO</td>
</tr>
<tr data-md-field="begrip">
<th>Begrip</th>
<td>
<a href="https://definities.geostandaarden.nl/ibro/id/begrip/tolplaats">https://definities.geostandaarden.nl/ibro/id/begrip/tolplaats</a></td>
</tr>
<tr data-md-field="datumOpname" data-md-detail>
<th>Datum opname</th>
<td>2025-06-30</td>
</tr>
<tbody>
</tbody>
</table>

<section class="notoc">
<h5>Details generalisaties van Tolplaats</h5>
<table id="informatiemodel_imibro_conceptueel_domein_functionele_ruimten_objecttype_tolplaats_generalisatie_verkeerskundig_functionele_zone" data-md-element="cbb2ade3-934e-416c-a0b0-422bd90811fc" data-md-kind="Generalisatie" style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#Tolplaats.generalisatie-VerkeerskundigFunctioneleZone</td>
</tr>
<tr data-md-field="subtype">
<th>Subtype</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_functionele_ruimten_objecttype_tolplaats" data-md-ref="7d441cc6-9936-4cef-9507-8215997c5173">Tolplaats</a>
</td>
</tr>
<tr data-md-field="supertype">
<th>Supertype</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_functionele_ruimten_objecttype_verkeerskundig_functionele_zone" data-md-ref="d355d5c2-9cd5-41e1-8c11-24fe184cd783">VerkeerskundigFunctioneleZone</a>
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
<h5>Overzicht relaties van Tolplaats</h5>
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
Tolplaats <a class="link" href="#informatiemodel_imibro_conceptueel_domein_functionele_ruimten_objecttype_tolplaats_generalisatie_verkeerskundig_functionele_zone" data-md-ref="cbb2ade3-934e-416c-a0b0-422bd90811fc">is specialisatie van</a>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_functionele_ruimten_objecttype_verkeerskundig_functionele_zone" data-md-ref="d355d5c2-9cd5-41e1-8c11-24fe184cd783">VerkeerskundigFunctioneleZone</a>
</td>
<td>
Functionele ruimte die een verkeerskundige functie kent.</td>
</tr>
</tbody>
</table>
</section>

</section>

<section id="informatiemodel_imibro_conceptueel_domein_functionele_ruimten_objecttype_verzorgingsplaats" data-md-element="287d9063-f769-4e54-a5c6-fec9789e0f5f" data-md-kind="Objecttype">
<h3>Verzorgingsplaats</h3>

<table style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#Verzorgingsplaats</td>
</tr>
<tr data-md-field="naam">
<th>Naam</th>
<td>Verzorgingsplaats</td>
</tr>
<tr data-md-field="herkomst" data-md-detail>
<th>Herkomst</th>
<td>EMSO</td>
</tr>
<tr data-md-field="definitie" data-md-definition>
<th>Definitie</th>
<td>Langs de weg gelegen parkeergelegenheid, met inbegrip van de daarbij behorende verharde en onverharde banen en een of meer voorzieningen ten behoeve van reizigers en/of voertuigen.</td>
</tr>
<tr data-md-field="herkomstDefinitie" data-md-detail>
<th>Herkomst definitie</th>
<td>EMSO</td>
</tr>
<tr data-md-field="begrip">
<th>Begrip</th>
<td>
<a href="https://definities.geostandaarden.nl/ibro/id/begrip/verzorgingsplaats">https://definities.geostandaarden.nl/ibro/id/begrip/verzorgingsplaats</a></td>
</tr>
<tr data-md-field="datumOpname" data-md-detail>
<th>Datum opname</th>
<td>2025-06-30</td>
</tr>
<tbody>
</tbody>
</table>

<section class="notoc">
<h5>Details generalisaties van Verzorgingsplaats</h5>
<table id="informatiemodel_imibro_conceptueel_domein_functionele_ruimten_objecttype_verzorgingsplaats_generalisatie_verkeerskundig_functionele_zone" data-md-element="d588c2e6-573e-4fc5-84fc-f873db31b9b7" data-md-kind="Generalisatie" style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#Verzorgingsplaats.generalisatie-VerkeerskundigFunctioneleZone</td>
</tr>
<tr data-md-field="subtype">
<th>Subtype</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_functionele_ruimten_objecttype_verzorgingsplaats" data-md-ref="287d9063-f769-4e54-a5c6-fec9789e0f5f">Verzorgingsplaats</a>
</td>
</tr>
<tr data-md-field="supertype">
<th>Supertype</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_functionele_ruimten_objecttype_verkeerskundig_functionele_zone" data-md-ref="d355d5c2-9cd5-41e1-8c11-24fe184cd783">VerkeerskundigFunctioneleZone</a>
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
<h5>Overzicht relaties van Verzorgingsplaats</h5>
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
Verzorgingsplaats <a class="link" href="#informatiemodel_imibro_conceptueel_domein_functionele_ruimten_objecttype_verzorgingsplaats_generalisatie_verkeerskundig_functionele_zone" data-md-ref="d588c2e6-573e-4fc5-84fc-f873db31b9b7">is specialisatie van</a>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_functionele_ruimten_objecttype_verkeerskundig_functionele_zone" data-md-ref="d355d5c2-9cd5-41e1-8c11-24fe184cd783">VerkeerskundigFunctioneleZone</a>
</td>
<td>
Functionele ruimte die een verkeerskundige functie kent.</td>
</tr>
</tbody>
</table>
</section>

</section>

<section id="informatiemodel_imibro_conceptueel_domein_functionele_ruimten_objecttype_woonerf" data-md-element="69d58646-e9bf-4677-bc1f-9b48d7a042e5" data-md-kind="Objecttype">
<h3>Woonerf</h3>

<table style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#Woonerf</td>
</tr>
<tr data-md-field="naam">
<th>Naam</th>
<td>Woonerf</td>
</tr>
<tr data-md-field="herkomst" data-md-detail>
<th>Herkomst</th>
<td>EMSO</td>
</tr>
<tr data-md-field="definitie" data-md-definition>
<th>Definitie</th>
<td>Wegdeel waar de verblijfsfunctie (lopen, spelen, ontmoeten enzovoorts) prioriteit heeft boven de verkeersfunctie.</td>
</tr>
<tr data-md-field="herkomstDefinitie" data-md-detail>
<th>Herkomst definitie</th>
<td>EMSO</td>
</tr>
<tr data-md-field="begrip">
<th>Begrip</th>
<td>
<a href="https://definities.geostandaarden.nl/ibro/id/begrip/woonerf">https://definities.geostandaarden.nl/ibro/id/begrip/woonerf</a></td>
</tr>
<tr data-md-field="datumOpname" data-md-detail>
<th>Datum opname</th>
<td>2025-06-30</td>
</tr>
<tbody>
</tbody>
</table>

<section class="notoc">
<h5>Details generalisaties van Woonerf</h5>
<table id="informatiemodel_imibro_conceptueel_domein_functionele_ruimten_objecttype_woonerf_generalisatie_verkeerskundig_functionele_zone" data-md-element="50955aeb-9fd7-45b0-b5df-b64409a5f92e" data-md-kind="Generalisatie" style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#Woonerf.generalisatie-VerkeerskundigFunctioneleZone</td>
</tr>
<tr data-md-field="subtype">
<th>Subtype</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_functionele_ruimten_objecttype_woonerf" data-md-ref="69d58646-e9bf-4677-bc1f-9b48d7a042e5">Woonerf</a>
</td>
</tr>
<tr data-md-field="supertype">
<th>Supertype</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_functionele_ruimten_objecttype_verkeerskundig_functionele_zone" data-md-ref="d355d5c2-9cd5-41e1-8c11-24fe184cd783">VerkeerskundigFunctioneleZone</a>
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
<h5>Overzicht relaties van Woonerf</h5>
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
Woonerf <a class="link" href="#informatiemodel_imibro_conceptueel_domein_functionele_ruimten_objecttype_woonerf_generalisatie_verkeerskundig_functionele_zone" data-md-ref="50955aeb-9fd7-45b0-b5df-b64409a5f92e">is specialisatie van</a>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_functionele_ruimten_objecttype_verkeerskundig_functionele_zone" data-md-ref="d355d5c2-9cd5-41e1-8c11-24fe184cd783">VerkeerskundigFunctioneleZone</a>
</td>
<td>
Functionele ruimte die een verkeerskundige functie kent.</td>
</tr>
</tbody>
</table>
</section>

</section>
</section>
