<h2 id="informatiemodel_imibro_conceptueel_domein_functionele_ruimten" data-md-element="449e9046-7e6d-44ec-b681-3e7f95bab2a2" data-md-kind="Domein">Domein Functionele ruimten</h2>

<figure data-md-diagram="093d3aae-359b-4785-9ec3-a7e1e5055290">
<div data-include="data/model/functionele-ruimten/package-view.svg" data-include-format="html"><img src="data/model/functionele-ruimten/package-view.png" alt="Domein Functionele ruimten" loading="lazy"></div>
<figcaption>Domein Functionele ruimten</figcaption>
</figure>

### Objecttypen

<section id="informatiemodel_imibro_conceptueel_domein_functionele_ruimten_objecttype_afscheiding" data-md-element="435b1ff2-6865-4bec-aaab-c3d7fb178311" data-md-kind="Objecttype">
<h4>Afscheiding</h4>

<table style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#Afscheiding</td>
</tr>
<tr data-md-field="naam">
<th>Naam</th>
<td>Afscheiding</td>
</tr>
<tr data-md-field="herkomst" data-md-detail>
<th>Herkomst</th>
<td>EMSO</td>
</tr>
<tr data-md-field="definitie" data-md-definition>
<th>Definitie</th>
<td>Functionele ruimte die een voorziening betreft om terrein af te scheiden.</td>
</tr>
<tr data-md-field="herkomstDefinitie" data-md-detail>
<th>Herkomst definitie</th>
<td>EMSO</td>
</tr>
<tr data-md-field="begrip">
<th>Begrip</th>
<td>
<a href="https://definities.geostandaarden.nl/ibro/id/begrip/afscheiding">https://definities.geostandaarden.nl/ibro/id/begrip/afscheiding</a></td>
</tr>
<tr data-md-field="populatie">
<th>Populatie</th>
<td>Het betreft hier de functionele vertaling van de bestaande populatie scheiding van het type muur en hek zoals deze is opgenomen in de basisregistratie grootschalige topografie, en van de IMGeo-plustypen draadraster en faunaraster.</td>
</tr>
<tr data-md-field="datumOpname" data-md-detail>
<th>Datum opname</th>
<td>2025-06-30</td>
</tr>
<tbody>
</tbody>
</table>

<section class="notoc">
<h5>Details generalisaties van Afscheiding</h5>
<table id="informatiemodel_imibro_conceptueel_domein_functionele_ruimten_objecttype_afscheiding_generalisatie_functionele_ruimte" data-md-element="52cceb6d-55f8-439b-b4be-03b6896daa19" data-md-kind="Generalisatie" style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#Afscheiding.generalisatie-FunctioneleRuimte</td>
</tr>
<tr data-md-field="subtype">
<th>Subtype</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_functionele_ruimten_objecttype_afscheiding" data-md-ref="435b1ff2-6865-4bec-aaab-c3d7fb178311">Afscheiding</a>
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
<h5>Overzicht attribuutsoorten van Afscheiding</h5>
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
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_functionele_ruimten_objecttype_afscheiding_attribuutsoort_geometrie" data-md-ref="8b82e3f2-b601-47c8-a4a3-0122ac5de61f">geometrie</a>
</td>
<td>
Geometrische representatie van een object.</td>
<td>
<a class="external-link" href="https://geonovum.github.io/iso-19107-datatypen/#global_class_ISO191072003Spatialschema_GM_LineString"> GM_LineString</a>
</td>
<td>
1</td>
</tr>
</tbody>
</table>
</section>

<section class="notoc">
<h5>Overzicht relaties van Afscheiding</h5>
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
Afscheiding <a class="link" href="#informatiemodel_imibro_conceptueel_domein_functionele_ruimten_objecttype_afscheiding_generalisatie_functionele_ruimte" data-md-ref="52cceb6d-55f8-439b-b4be-03b6896daa19">is specialisatie van</a>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_kern_objecttype_functionele_ruimte" data-md-ref="ce0b2b12-0d4b-42d7-9301-26d771e0620d">FunctioneleRuimte</a>
</td>
<td>
Ruimte met een specifieke functie.</td>
</tr>
</tbody>
</table>
</section>

<section class="notoc">
<h5>Details attribuutsoorten van Afscheiding</h5>
<section class="notoc" id="informatiemodel_imibro_conceptueel_domein_functionele_ruimten_objecttype_afscheiding_attribuutsoort_geometrie" data-md-element="8b82e3f2-b601-47c8-a4a3-0122ac5de61f" data-md-kind="Attribuutsoort">
<h6>geometrie</h6>
<p><strong>Attribuutsoort geometrie van <a class="link" href="#informatiemodel_imibro_conceptueel_domein_functionele_ruimten_objecttype_afscheiding" data-md-ref="435b1ff2-6865-4bec-aaab-c3d7fb178311">Afscheiding</a></strong></p><table style="width: 100%">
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
<a class="external-link" href="https://geonovum.github.io/iso-19107-datatypen/#global_class_ISO191072003Spatialschema_GM_LineString"> GM_LineString</a>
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

</section>

<section id="informatiemodel_imibro_conceptueel_domein_functionele_ruimten_objecttype_complex" data-md-element="52f7e6fc-f0bf-40d3-aed4-cf229d190c7e" data-md-kind="Objecttype">
<h4>Complex</h4>

<table style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#Complex</td>
</tr>
<tr data-md-field="naam">
<th>Naam</th>
<td>Complex</td>
</tr>
<tr data-md-field="herkomst" data-md-detail>
<th>Herkomst</th>
<td>EMSO</td>
</tr>
<tr data-md-field="definitie" data-md-definition>
<th>Definitie</th>
<td>Functionele ruimte die een verzameling van één of meer gebouwen, constructies, verharding, water en begroeiing betreft die samen een eenheid vormen.</td>
</tr>
<tr data-md-field="herkomstDefinitie" data-md-detail>
<th>Herkomst definitie</th>
<td>EMSO</td>
</tr>
<tr data-md-field="begrip">
<th>Begrip</th>
<td>
<a href="https://definities.geostandaarden.nl/ibro/id/begrip/complex">https://definities.geostandaarden.nl/ibro/id/begrip/complex</a></td>
</tr>
<tr data-md-field="datumOpname" data-md-detail>
<th>Datum opname</th>
<td>2025-06-30</td>
</tr>
<tbody>
</tbody>
</table>

<section class="notoc">
<h5>Details generalisaties van Complex</h5>
<table id="informatiemodel_imibro_conceptueel_domein_functionele_ruimten_objecttype_complex_generalisatie_functionele_ruimte" data-md-element="2732040e-92b8-41a9-b9d0-0486046f9360" data-md-kind="Generalisatie" style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#Complex.generalisatie-FunctioneleRuimte</td>
</tr>
<tr data-md-field="subtype">
<th>Subtype</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_functionele_ruimten_objecttype_complex" data-md-ref="52f7e6fc-f0bf-40d3-aed4-cf229d190c7e">Complex</a>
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
<h5>Overzicht attribuutsoorten van Complex</h5>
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
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_functionele_ruimten_objecttype_complex_attribuutsoort_geometrie" data-md-ref="eefdc5cd-9943-4aff-b287-ebe0fc0339cd">geometrie</a>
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
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_functionele_ruimten_objecttype_complex_attribuutsoort_naam" data-md-ref="60c07420-2951-4882-89d6-8b2a66f1e97d">naam</a>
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
<h5>Overzicht relaties van Complex</h5>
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
Complex <a class="link" href="#informatiemodel_imibro_conceptueel_domein_functionele_ruimten_objecttype_complex_generalisatie_functionele_ruimte" data-md-ref="2732040e-92b8-41a9-b9d0-0486046f9360">is specialisatie van</a>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_kern_objecttype_functionele_ruimte" data-md-ref="ce0b2b12-0d4b-42d7-9301-26d771e0620d">FunctioneleRuimte</a>
</td>
<td>
Ruimte met een specifieke functie.</td>
</tr>
</tbody>
</table>
</section>

<section class="notoc">
<h5>Details attribuutsoorten van Complex</h5>
<section class="notoc" id="informatiemodel_imibro_conceptueel_domein_functionele_ruimten_objecttype_complex_attribuutsoort_geometrie" data-md-element="eefdc5cd-9943-4aff-b287-ebe0fc0339cd" data-md-kind="Attribuutsoort">
<h6>geometrie</h6>
<p><strong>Attribuutsoort geometrie van <a class="link" href="#informatiemodel_imibro_conceptueel_domein_functionele_ruimten_objecttype_complex" data-md-ref="52f7e6fc-f0bf-40d3-aed4-cf229d190c7e">Complex</a></strong></p><table style="width: 100%">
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
<section class="notoc" id="informatiemodel_imibro_conceptueel_domein_functionele_ruimten_objecttype_complex_attribuutsoort_naam" data-md-element="60c07420-2951-4882-89d6-8b2a66f1e97d" data-md-kind="Attribuutsoort">
<h6>naam</h6>
<p><strong>Attribuutsoort naam van <a class="link" href="#informatiemodel_imibro_conceptueel_domein_functionele_ruimten_objecttype_complex" data-md-ref="52f7e6fc-f0bf-40d3-aed4-cf229d190c7e">Complex</a></strong></p><table style="width: 100%">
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
<td>Breed geaccepteerde benaming van een complex zoals deze door de eigenaar is toegekend of zoals deze in de volksmond bekend staat.</td>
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

<section id="informatiemodel_imibro_conceptueel_domein_functionele_ruimten_objecttype_begraafplaats" data-md-element="7cc5cc4e-fb21-46c3-b046-6b51ce3b6b75" data-md-kind="Objecttype">
<h5>Begraafplaats</h5>

<table style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#Begraafplaats</td>
</tr>
<tr data-md-field="naam">
<th>Naam</th>
<td>Begraafplaats</td>
</tr>
<tr data-md-field="herkomst" data-md-detail>
<th>Herkomst</th>
<td>EMSO</td>
</tr>
<tr data-md-field="definitie" data-md-definition>
<th>Definitie</th>
<td>Besloten gebied waar lichamen van overleden personen worden begraven. Ook worden op begraafplaatsen urnen met as van gecremeerde lichamen bewaard.</td>
</tr>
<tr data-md-field="herkomstDefinitie" data-md-detail>
<th>Herkomst definitie</th>
<td>IMGeo 2.2</td>
</tr>
<tr data-md-field="toelichting">
<th>Toelichting</th>
<td>Het betreft hier deels de bestaande populatie begraafplaats zoals deze is opgenomen in de basisregistratie grootschalige topografie.</td>
</tr>
<tr data-md-field="begrip">
<th>Begrip</th>
<td>
<a href="https://definities.geostandaarden.nl/ibro/id/begrip/begraafplaats">https://definities.geostandaarden.nl/ibro/id/begrip/begraafplaats</a></td>
</tr>
<tr data-md-field="datumOpname" data-md-detail>
<th>Datum opname</th>
<td>2025-06-30</td>
</tr>
<tbody>
</tbody>
</table>

<section class="notoc">
<h5>Details generalisaties van Begraafplaats</h5>
<table id="informatiemodel_imibro_conceptueel_domein_functionele_ruimten_objecttype_begraafplaats_generalisatie_complex" data-md-element="8d4f9558-9478-4a68-bf30-36e592cbcc3f" data-md-kind="Generalisatie" style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#Begraafplaats.generalisatie-Complex</td>
</tr>
<tr data-md-field="subtype">
<th>Subtype</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_functionele_ruimten_objecttype_begraafplaats" data-md-ref="7cc5cc4e-fb21-46c3-b046-6b51ce3b6b75">Begraafplaats</a>
</td>
</tr>
<tr data-md-field="supertype">
<th>Supertype</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_functionele_ruimten_objecttype_complex" data-md-ref="52f7e6fc-f0bf-40d3-aed4-cf229d190c7e">Complex</a>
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
<h5>Overzicht relaties van Begraafplaats</h5>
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
Begraafplaats <a class="link" href="#informatiemodel_imibro_conceptueel_domein_functionele_ruimten_objecttype_begraafplaats_generalisatie_complex" data-md-ref="8d4f9558-9478-4a68-bf30-36e592cbcc3f">is specialisatie van</a>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_functionele_ruimten_objecttype_complex" data-md-ref="52f7e6fc-f0bf-40d3-aed4-cf229d190c7e">Complex</a>
</td>
<td>
Functionele ruimte die een verzameling van één of meer gebouwen, constructies, verharding, water en begroeiing betreft die samen een eenheid vormen.</td>
</tr>
</tbody>
</table>
</section>

</section>

<section id="informatiemodel_imibro_conceptueel_domein_functionele_ruimten_objecttype_coupurecomplex" data-md-element="69fe2488-d77c-43fd-962f-e5326bc52e37" data-md-kind="Objecttype">
<h5>Coupurecomplex</h5>

<table style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#Coupurecomplex</td>
</tr>
<tr data-md-field="naam">
<th>Naam</th>
<td>Coupurecomplex</td>
</tr>
<tr data-md-field="herkomst" data-md-detail>
<th>Herkomst</th>
<td>EMSO</td>
</tr>
<tr data-md-field="definitie" data-md-definition>
<th>Definitie</th>
<td>Alle bij een coupure behorende begroeiing, verharding en gebouwen.</td>
</tr>
<tr data-md-field="herkomstDefinitie" data-md-detail>
<th>Herkomst definitie</th>
<td>EMSO</td>
</tr>
<tr data-md-field="begrip">
<th>Begrip</th>
<td>
<a href="https://definities.geostandaarden.nl/ibro/id/begrip/coupurecomplex">https://definities.geostandaarden.nl/ibro/id/begrip/coupurecomplex</a></td>
</tr>
<tr data-md-field="datumOpname" data-md-detail>
<th>Datum opname</th>
<td>2025-06-30</td>
</tr>
<tbody>
</tbody>
</table>

<section class="notoc">
<h5>Details generalisaties van Coupurecomplex</h5>
<table id="informatiemodel_imibro_conceptueel_domein_functionele_ruimten_objecttype_coupurecomplex_generalisatie_complex" data-md-element="8dc6e006-2ee1-4d67-a992-b5971ed6cb2d" data-md-kind="Generalisatie" style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#Coupurecomplex.generalisatie-Complex</td>
</tr>
<tr data-md-field="subtype">
<th>Subtype</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_functionele_ruimten_objecttype_coupurecomplex" data-md-ref="69fe2488-d77c-43fd-962f-e5326bc52e37">Coupurecomplex</a>
</td>
</tr>
<tr data-md-field="supertype">
<th>Supertype</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_functionele_ruimten_objecttype_complex" data-md-ref="52f7e6fc-f0bf-40d3-aed4-cf229d190c7e">Complex</a>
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
<h5>Overzicht relaties van Coupurecomplex</h5>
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
Coupurecomplex <a class="link" href="#informatiemodel_imibro_conceptueel_domein_functionele_ruimten_objecttype_coupurecomplex_generalisatie_complex" data-md-ref="8dc6e006-2ee1-4d67-a992-b5971ed6cb2d">is specialisatie van</a>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_functionele_ruimten_objecttype_complex" data-md-ref="52f7e6fc-f0bf-40d3-aed4-cf229d190c7e">Complex</a>
</td>
<td>
Functionele ruimte die een verzameling van één of meer gebouwen, constructies, verharding, water en begroeiing betreft die samen een eenheid vormen.</td>
</tr>
</tbody>
</table>
</section>

</section>

<section id="informatiemodel_imibro_conceptueel_domein_functionele_ruimten_objecttype_gemaalcomplex" data-md-element="3feaa5e1-efed-40bc-9932-5d6bf7313959" data-md-kind="Objecttype">
<h5>Gemaalcomplex</h5>

<table style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#Gemaalcomplex</td>
</tr>
<tr data-md-field="naam">
<th>Naam</th>
<td>Gemaalcomplex</td>
</tr>
<tr data-md-field="herkomst" data-md-detail>
<th>Herkomst</th>
<td>EMSO</td>
</tr>
<tr data-md-field="definitie" data-md-definition>
<th>Definitie</th>
<td>Alle bij een gemaal behorend water, begroeiing, verharding en gebouwen.</td>
</tr>
<tr data-md-field="herkomstDefinitie" data-md-detail>
<th>Herkomst definitie</th>
<td>EMSO</td>
</tr>
<tr data-md-field="begrip">
<th>Begrip</th>
<td>
<a href="https://definities.geostandaarden.nl/ibro/id/begrip/gemaalcomplex">https://definities.geostandaarden.nl/ibro/id/begrip/gemaalcomplex</a></td>
</tr>
<tr data-md-field="datumOpname" data-md-detail>
<th>Datum opname</th>
<td>2025-06-30</td>
</tr>
<tbody>
</tbody>
</table>

<section class="notoc">
<h5>Details generalisaties van Gemaalcomplex</h5>
<table id="informatiemodel_imibro_conceptueel_domein_functionele_ruimten_objecttype_gemaalcomplex_generalisatie_complex" data-md-element="e3b11afe-2545-4e45-918a-859feb977ddf" data-md-kind="Generalisatie" style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#Gemaalcomplex.generalisatie-Complex</td>
</tr>
<tr data-md-field="subtype">
<th>Subtype</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_functionele_ruimten_objecttype_gemaalcomplex" data-md-ref="3feaa5e1-efed-40bc-9932-5d6bf7313959">Gemaalcomplex</a>
</td>
</tr>
<tr data-md-field="supertype">
<th>Supertype</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_functionele_ruimten_objecttype_complex" data-md-ref="52f7e6fc-f0bf-40d3-aed4-cf229d190c7e">Complex</a>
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
<h5>Overzicht relaties van Gemaalcomplex</h5>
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
Gemaalcomplex <a class="link" href="#informatiemodel_imibro_conceptueel_domein_functionele_ruimten_objecttype_gemaalcomplex_generalisatie_complex" data-md-ref="e3b11afe-2545-4e45-918a-859feb977ddf">is specialisatie van</a>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_functionele_ruimten_objecttype_complex" data-md-ref="52f7e6fc-f0bf-40d3-aed4-cf229d190c7e">Complex</a>
</td>
<td>
Functionele ruimte die een verzameling van één of meer gebouwen, constructies, verharding, water en begroeiing betreft die samen een eenheid vormen.</td>
</tr>
</tbody>
</table>
</section>

</section>

<section id="informatiemodel_imibro_conceptueel_domein_functionele_ruimten_objecttype_havencomplex" data-md-element="a04feebc-cfe1-4588-aa5f-e0ff82a3e79d" data-md-kind="Objecttype">
<h5>Havencomplex</h5>

<table style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#Havencomplex</td>
</tr>
<tr data-md-field="naam">
<th>Naam</th>
<td>Havencomplex</td>
</tr>
<tr data-md-field="herkomst" data-md-detail>
<th>Herkomst</th>
<td>EMSO</td>
</tr>
<tr data-md-field="definitie" data-md-definition>
<th>Definitie</th>
<td>Alle bij een haven behorend water, begroeiing, verharding en gebouwen.</td>
</tr>
<tr data-md-field="herkomstDefinitie" data-md-detail>
<th>Herkomst definitie</th>
<td>EMSO</td>
</tr>
<tr data-md-field="begrip">
<th>Begrip</th>
<td>
<a href="https://definities.geostandaarden.nl/ibro/id/begrip/havencomplex">https://definities.geostandaarden.nl/ibro/id/begrip/havencomplex</a></td>
</tr>
<tr data-md-field="datumOpname" data-md-detail>
<th>Datum opname</th>
<td>2025-06-30</td>
</tr>
<tbody>
</tbody>
</table>

<section class="notoc">
<h5>Details generalisaties van Havencomplex</h5>
<table id="informatiemodel_imibro_conceptueel_domein_functionele_ruimten_objecttype_havencomplex_generalisatie_complex" data-md-element="0fa5d84f-c1d9-4459-81d8-f3ca29f5565c" data-md-kind="Generalisatie" style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#Havencomplex.generalisatie-Complex</td>
</tr>
<tr data-md-field="subtype">
<th>Subtype</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_functionele_ruimten_objecttype_havencomplex" data-md-ref="a04feebc-cfe1-4588-aa5f-e0ff82a3e79d">Havencomplex</a>
</td>
</tr>
<tr data-md-field="supertype">
<th>Supertype</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_functionele_ruimten_objecttype_complex" data-md-ref="52f7e6fc-f0bf-40d3-aed4-cf229d190c7e">Complex</a>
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
<h5>Overzicht relaties van Havencomplex</h5>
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
Havencomplex <a class="link" href="#informatiemodel_imibro_conceptueel_domein_functionele_ruimten_objecttype_havencomplex_generalisatie_complex" data-md-ref="0fa5d84f-c1d9-4459-81d8-f3ca29f5565c">is specialisatie van</a>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_functionele_ruimten_objecttype_complex" data-md-ref="52f7e6fc-f0bf-40d3-aed4-cf229d190c7e">Complex</a>
</td>
<td>
Functionele ruimte die een verzameling van één of meer gebouwen, constructies, verharding, water en begroeiing betreft die samen een eenheid vormen.</td>
</tr>
</tbody>
</table>
</section>

</section>

<section id="informatiemodel_imibro_conceptueel_domein_functionele_ruimten_objecttype_industrieel_complex" data-md-element="54dbce11-57d9-4b54-8906-47f995b262a0" data-md-kind="Objecttype">
<h5>IndustrieelComplex</h5>

<table style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#IndustrieelComplex</td>
</tr>
<tr data-md-field="naam">
<th>Naam</th>
<td>IndustrieelComplex</td>
</tr>
<tr data-md-field="alias">
<th>Alias</th>
<td>Industrieel complex</td>
</tr>
<tr data-md-field="herkomst" data-md-detail>
<th>Herkomst</th>
<td>IBRO</td>
</tr>
<tr data-md-field="definitie" data-md-definition>
<th>Definitie</th>
<td>Alle bij een industriële locatie behorende begroeiing, verharding en gebouwen.</td>
</tr>
<tr data-md-field="herkomstDefinitie" data-md-detail>
<th>Herkomst definitie</th>
<td>IMIBRO</td>
</tr>
<tr data-md-field="begrip">
<th>Begrip</th>
<td>
<a href="https://definities.geostandaarden.nl/ibro/id/begrip/industrieel_complex">https://definities.geostandaarden.nl/ibro/id/begrip/industrieel_complex</a></td>
</tr>
<tr data-md-field="datumOpname" data-md-detail>
<th>Datum opname</th>
<td>2025-06-30</td>
</tr>
<tbody>
</tbody>
</table>

<section class="notoc">
<h5>Details generalisaties van IndustrieelComplex</h5>
<table id="informatiemodel_imibro_conceptueel_domein_functionele_ruimten_objecttype_industrieel_complex_generalisatie_complex" data-md-element="ab5561ca-5f46-4352-b216-099b22d30e55" data-md-kind="Generalisatie" style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#IndustrieelComplex.generalisatie-Complex</td>
</tr>
<tr data-md-field="subtype">
<th>Subtype</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_functionele_ruimten_objecttype_industrieel_complex" data-md-ref="54dbce11-57d9-4b54-8906-47f995b262a0">IndustrieelComplex</a>
</td>
</tr>
<tr data-md-field="supertype">
<th>Supertype</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_functionele_ruimten_objecttype_complex" data-md-ref="52f7e6fc-f0bf-40d3-aed4-cf229d190c7e">Complex</a>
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
<h5>Overzicht relaties van IndustrieelComplex</h5>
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
IndustrieelComplex <a class="link" href="#informatiemodel_imibro_conceptueel_domein_functionele_ruimten_objecttype_industrieel_complex_generalisatie_complex" data-md-ref="ab5561ca-5f46-4352-b216-099b22d30e55">is specialisatie van</a>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_functionele_ruimten_objecttype_complex" data-md-ref="52f7e6fc-f0bf-40d3-aed4-cf229d190c7e">Complex</a>
</td>
<td>
Functionele ruimte die een verzameling van één of meer gebouwen, constructies, verharding, water en begroeiing betreft die samen een eenheid vormen.</td>
</tr>
</tbody>
</table>
</section>

</section>

<section id="informatiemodel_imibro_conceptueel_domein_functionele_ruimten_objecttype_schoolterrein" data-md-element="7cc5886e-edfa-41c3-9ea3-3d4a35aa0bce" data-md-kind="Objecttype">
<h5>Schoolterrein</h5>

<table style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#Schoolterrein</td>
</tr>
<tr data-md-field="naam">
<th>Naam</th>
<td>Schoolterrein</td>
</tr>
<tr data-md-field="herkomst" data-md-detail>
<th>Herkomst</th>
<td>IMBOR 2025</td>
</tr>
<tr data-md-field="definitie" data-md-definition>
<th>Definitie</th>
<td>Een beheervak dat het gebied dat aan een school toebehoort begrenst, bijvoorbeeld niet alleen het schoolgebouw, maar ook het omliggende schoolplein.</td>
</tr>
<tr data-md-field="herkomstDefinitie" data-md-detail>
<th>Herkomst definitie</th>
<td>IMBOR 2025</td>
</tr>
<tr data-md-field="begrip">
<th>Begrip</th>
<td>
<a href="https://definities.geostandaarden.nl/ibro/id/begrip/schoolterrein">https://definities.geostandaarden.nl/ibro/id/begrip/schoolterrein</a></td>
</tr>
<tr data-md-field="datumOpname" data-md-detail>
<th>Datum opname</th>
<td>2025-06-30</td>
</tr>
<tbody>
</tbody>
</table>

<section class="notoc">
<h5>Details generalisaties van Schoolterrein</h5>
<table id="informatiemodel_imibro_conceptueel_domein_functionele_ruimten_objecttype_schoolterrein_generalisatie_complex" data-md-element="1a1e15a3-1ba7-453a-892b-7a15ed1f3b72" data-md-kind="Generalisatie" style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#Schoolterrein.generalisatie-Complex</td>
</tr>
<tr data-md-field="subtype">
<th>Subtype</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_functionele_ruimten_objecttype_schoolterrein" data-md-ref="7cc5886e-edfa-41c3-9ea3-3d4a35aa0bce">Schoolterrein</a>
</td>
</tr>
<tr data-md-field="supertype">
<th>Supertype</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_functionele_ruimten_objecttype_complex" data-md-ref="52f7e6fc-f0bf-40d3-aed4-cf229d190c7e">Complex</a>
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
<h5>Overzicht relaties van Schoolterrein</h5>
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
Schoolterrein <a class="link" href="#informatiemodel_imibro_conceptueel_domein_functionele_ruimten_objecttype_schoolterrein_generalisatie_complex" data-md-ref="1a1e15a3-1ba7-453a-892b-7a15ed1f3b72">is specialisatie van</a>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_functionele_ruimten_objecttype_complex" data-md-ref="52f7e6fc-f0bf-40d3-aed4-cf229d190c7e">Complex</a>
</td>
<td>
Functionele ruimte die een verzameling van één of meer gebouwen, constructies, verharding, water en begroeiing betreft die samen een eenheid vormen.</td>
</tr>
</tbody>
</table>
</section>

</section>

<section id="informatiemodel_imibro_conceptueel_domein_functionele_ruimten_objecttype_sluiscomplex" data-md-element="2838b01d-6422-4d17-98de-637a3e7cdf5d" data-md-kind="Objecttype">
<h5>Sluiscomplex</h5>

<table style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#Sluiscomplex</td>
</tr>
<tr data-md-field="naam">
<th>Naam</th>
<td>Sluiscomplex</td>
</tr>
<tr data-md-field="herkomst" data-md-detail>
<th>Herkomst</th>
<td>EMSO</td>
</tr>
<tr data-md-field="definitie" data-md-definition>
<th>Definitie</th>
<td>Alle bij een sluis behorend water, begroeiing, verharding en gebouwen.</td>
</tr>
<tr data-md-field="herkomstDefinitie" data-md-detail>
<th>Herkomst definitie</th>
<td>EMSO</td>
</tr>
<tr data-md-field="begrip">
<th>Begrip</th>
<td>
<a href="https://definities.geostandaarden.nl/ibro/id/begrip/sluiscomplex">https://definities.geostandaarden.nl/ibro/id/begrip/sluiscomplex</a></td>
</tr>
<tr data-md-field="datumOpname" data-md-detail>
<th>Datum opname</th>
<td>2025-06-30</td>
</tr>
<tbody>
</tbody>
</table>

<section class="notoc">
<h5>Details generalisaties van Sluiscomplex</h5>
<table id="informatiemodel_imibro_conceptueel_domein_functionele_ruimten_objecttype_sluiscomplex_generalisatie_complex" data-md-element="1557af9b-3713-4a1e-aa1f-1751a98b9338" data-md-kind="Generalisatie" style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#Sluiscomplex.generalisatie-Complex</td>
</tr>
<tr data-md-field="subtype">
<th>Subtype</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_functionele_ruimten_objecttype_sluiscomplex" data-md-ref="2838b01d-6422-4d17-98de-637a3e7cdf5d">Sluiscomplex</a>
</td>
</tr>
<tr data-md-field="supertype">
<th>Supertype</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_functionele_ruimten_objecttype_complex" data-md-ref="52f7e6fc-f0bf-40d3-aed4-cf229d190c7e">Complex</a>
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
<h5>Overzicht relaties van Sluiscomplex</h5>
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
Sluiscomplex <a class="link" href="#informatiemodel_imibro_conceptueel_domein_functionele_ruimten_objecttype_sluiscomplex_generalisatie_complex" data-md-ref="1557af9b-3713-4a1e-aa1f-1751a98b9338">is specialisatie van</a>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_functionele_ruimten_objecttype_complex" data-md-ref="52f7e6fc-f0bf-40d3-aed4-cf229d190c7e">Complex</a>
</td>
<td>
Functionele ruimte die een verzameling van één of meer gebouwen, constructies, verharding, water en begroeiing betreft die samen een eenheid vormen.</td>
</tr>
</tbody>
</table>
</section>

</section>

<section id="informatiemodel_imibro_conceptueel_domein_functionele_ruimten_objecttype_stuwcomplex" data-md-element="a52d16d4-75ed-4b91-8d6a-df12ba9271fa" data-md-kind="Objecttype">
<h5>Stuwcomplex</h5>

<table style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#Stuwcomplex</td>
</tr>
<tr data-md-field="naam">
<th>Naam</th>
<td>Stuwcomplex</td>
</tr>
<tr data-md-field="herkomst" data-md-detail>
<th>Herkomst</th>
<td>EMSO</td>
</tr>
<tr data-md-field="definitie" data-md-definition>
<th>Definitie</th>
<td>Alle bij een stuw behorend water, begroeiing, verharding en gebouwen.</td>
</tr>
<tr data-md-field="herkomstDefinitie" data-md-detail>
<th>Herkomst definitie</th>
<td>EMSO</td>
</tr>
<tr data-md-field="begrip">
<th>Begrip</th>
<td>
<a href="https://definities.geostandaarden.nl/ibro/id/begrip/stuwcomplex">https://definities.geostandaarden.nl/ibro/id/begrip/stuwcomplex</a></td>
</tr>
<tr data-md-field="datumOpname" data-md-detail>
<th>Datum opname</th>
<td>2025-06-30</td>
</tr>
<tbody>
</tbody>
</table>

<section class="notoc">
<h5>Details generalisaties van Stuwcomplex</h5>
<table id="informatiemodel_imibro_conceptueel_domein_functionele_ruimten_objecttype_stuwcomplex_generalisatie_complex" data-md-element="2b237a69-986b-4057-bf35-107ec03e8a03" data-md-kind="Generalisatie" style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#Stuwcomplex.generalisatie-Complex</td>
</tr>
<tr data-md-field="subtype">
<th>Subtype</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_functionele_ruimten_objecttype_stuwcomplex" data-md-ref="a52d16d4-75ed-4b91-8d6a-df12ba9271fa">Stuwcomplex</a>
</td>
</tr>
<tr data-md-field="supertype">
<th>Supertype</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_functionele_ruimten_objecttype_complex" data-md-ref="52f7e6fc-f0bf-40d3-aed4-cf229d190c7e">Complex</a>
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
<h5>Overzicht relaties van Stuwcomplex</h5>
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
Stuwcomplex <a class="link" href="#informatiemodel_imibro_conceptueel_domein_functionele_ruimten_objecttype_stuwcomplex_generalisatie_complex" data-md-ref="2b237a69-986b-4057-bf35-107ec03e8a03">is specialisatie van</a>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_functionele_ruimten_objecttype_complex" data-md-ref="52f7e6fc-f0bf-40d3-aed4-cf229d190c7e">Complex</a>
</td>
<td>
Functionele ruimte die een verzameling van één of meer gebouwen, constructies, verharding, water en begroeiing betreft die samen een eenheid vormen.</td>
</tr>
</tbody>
</table>
</section>

</section>

<section id="informatiemodel_imibro_conceptueel_domein_functionele_ruimten_objecttype_zorgcomplex" data-md-element="fbd8b268-1617-43e6-92a6-f95c9adef0df" data-md-kind="Objecttype">
<h5>Zorgcomplex</h5>

<table style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#Zorgcomplex</td>
</tr>
<tr data-md-field="naam">
<th>Naam</th>
<td>Zorgcomplex</td>
</tr>
<tr data-md-field="herkomst" data-md-detail>
<th>Herkomst</th>
<td>IBRO</td>
</tr>
<tr data-md-field="definitie" data-md-definition>
<th>Definitie</th>
<td>Alle bij een ziekenhuis / zorginstellingslocatie behorende begroeiing, verharding en gebouwen.</td>
</tr>
<tr data-md-field="herkomstDefinitie" data-md-detail>
<th>Herkomst definitie</th>
<td>IMIBRO</td>
</tr>
<tr data-md-field="begrip">
<th>Begrip</th>
<td>
<a href="https://definities.geostandaarden.nl/ibro/id/begrip/zorgcomplex">https://definities.geostandaarden.nl/ibro/id/begrip/zorgcomplex</a></td>
</tr>
<tr data-md-field="datumOpname" data-md-detail>
<th>Datum opname</th>
<td>2025-06-30</td>
</tr>
<tbody>
</tbody>
</table>

<section class="notoc">
<h5>Details generalisaties van Zorgcomplex</h5>
<table id="informatiemodel_imibro_conceptueel_domein_functionele_ruimten_objecttype_zorgcomplex_generalisatie_complex" data-md-element="7c513f13-7e64-47a4-8d2a-553efb45194b" data-md-kind="Generalisatie" style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#Zorgcomplex.generalisatie-Complex</td>
</tr>
<tr data-md-field="subtype">
<th>Subtype</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_functionele_ruimten_objecttype_zorgcomplex" data-md-ref="fbd8b268-1617-43e6-92a6-f95c9adef0df">Zorgcomplex</a>
</td>
</tr>
<tr data-md-field="supertype">
<th>Supertype</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_functionele_ruimten_objecttype_complex" data-md-ref="52f7e6fc-f0bf-40d3-aed4-cf229d190c7e">Complex</a>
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
<h5>Overzicht relaties van Zorgcomplex</h5>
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
Zorgcomplex <a class="link" href="#informatiemodel_imibro_conceptueel_domein_functionele_ruimten_objecttype_zorgcomplex_generalisatie_complex" data-md-ref="7c513f13-7e64-47a4-8d2a-553efb45194b">is specialisatie van</a>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_functionele_ruimten_objecttype_complex" data-md-ref="52f7e6fc-f0bf-40d3-aed4-cf229d190c7e">Complex</a>
</td>
<td>
Functionele ruimte die een verzameling van één of meer gebouwen, constructies, verharding, water en begroeiing betreft die samen een eenheid vormen.</td>
</tr>
</tbody>
</table>
</section>

</section>

<section id="informatiemodel_imibro_conceptueel_domein_functionele_ruimten_objecttype_zuiveringscomplex" data-md-element="f8844bee-68b2-49b1-b7f8-6cc8f6225572" data-md-kind="Objecttype">
<h5>Zuiveringscomplex</h5>

<table style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#Zuiveringscomplex</td>
</tr>
<tr data-md-field="naam">
<th>Naam</th>
<td>Zuiveringscomplex</td>
</tr>
<tr data-md-field="herkomst" data-md-detail>
<th>Herkomst</th>
<td>EMSO</td>
</tr>
<tr data-md-field="definitie" data-md-definition>
<th>Definitie</th>
<td>Geheel van gebouwen, constructies, verharding en begroeiing dat ervoor zorgt dat water gezuiverd wordt.</td>
</tr>
<tr data-md-field="herkomstDefinitie" data-md-detail>
<th>Herkomst definitie</th>
<td>EMSO</td>
</tr>
<tr data-md-field="begrip">
<th>Begrip</th>
<td>
<a href="https://definities.geostandaarden.nl/ibro/id/begrip/zuiveringscomplex">https://definities.geostandaarden.nl/ibro/id/begrip/zuiveringscomplex</a></td>
</tr>
<tr data-md-field="datumOpname" data-md-detail>
<th>Datum opname</th>
<td>2025-06-30</td>
</tr>
<tbody>
</tbody>
</table>

<section class="notoc">
<h5>Details generalisaties van Zuiveringscomplex</h5>
<table id="informatiemodel_imibro_conceptueel_domein_functionele_ruimten_objecttype_zuiveringscomplex_generalisatie_complex" data-md-element="ba7bd1a6-f340-4078-85c7-1673e7d4a8d9" data-md-kind="Generalisatie" style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#Zuiveringscomplex.generalisatie-Complex</td>
</tr>
<tr data-md-field="subtype">
<th>Subtype</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_functionele_ruimten_objecttype_zuiveringscomplex" data-md-ref="f8844bee-68b2-49b1-b7f8-6cc8f6225572">Zuiveringscomplex</a>
</td>
</tr>
<tr data-md-field="supertype">
<th>Supertype</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_functionele_ruimten_objecttype_complex" data-md-ref="52f7e6fc-f0bf-40d3-aed4-cf229d190c7e">Complex</a>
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
<h5>Overzicht relaties van Zuiveringscomplex</h5>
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
Zuiveringscomplex <a class="link" href="#informatiemodel_imibro_conceptueel_domein_functionele_ruimten_objecttype_zuiveringscomplex_generalisatie_complex" data-md-ref="ba7bd1a6-f340-4078-85c7-1673e7d4a8d9">is specialisatie van</a>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_functionele_ruimten_objecttype_complex" data-md-ref="52f7e6fc-f0bf-40d3-aed4-cf229d190c7e">Complex</a>
</td>
<td>
Functionele ruimte die een verzameling van één of meer gebouwen, constructies, verharding, water en begroeiing betreft die samen een eenheid vormen.</td>
</tr>
</tbody>
</table>
</section>

</section>
</section>

<section id="informatiemodel_imibro_conceptueel_domein_functionele_ruimten_objecttype_gebruikszone_oppervlaktewater" data-md-element="2197d1db-7a5e-474b-8f2f-63e1849f4d0d" data-md-kind="Objecttype">
<h4>GebruikszoneOppervlaktewater</h4>

<table style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#GebruikszoneOppervlaktewater</td>
</tr>
<tr data-md-field="naam">
<th>Naam</th>
<td>GebruikszoneOppervlaktewater</td>
</tr>
<tr data-md-field="alias">
<th>Alias</th>
<td>Gebruikszone oppervlaktewater</td>
</tr>
<tr data-md-field="herkomst" data-md-detail>
<th>Herkomst</th>
<td>EMSO</td>
</tr>
<tr data-md-field="definitie" data-md-definition>
<th>Definitie</th>
<td>Begrensd oppervlaktewatergebied dat een bepaald gebruik kent.</td>
</tr>
<tr data-md-field="herkomstDefinitie" data-md-detail>
<th>Herkomst definitie</th>
<td>EMSO</td>
</tr>
<tr data-md-field="begrip">
<th>Begrip</th>
<td>
<a href="https://definities.geostandaarden.nl/ibro/id/begrip/gebruikszone_oppervlaktewater">https://definities.geostandaarden.nl/ibro/id/begrip/gebruikszone_oppervlaktewater</a></td>
</tr>
<tr data-md-field="datumOpname" data-md-detail>
<th>Datum opname</th>
<td>2025-06-30</td>
</tr>
<tbody>
</tbody>
</table>

<section class="notoc">
<h5>Details generalisaties van GebruikszoneOppervlaktewater</h5>
<table id="informatiemodel_imibro_conceptueel_domein_functionele_ruimten_objecttype_gebruikszone_oppervlaktewater_generalisatie_functionele_ruimte" data-md-element="d29404cb-e17a-4c16-a2e2-fddd4ef9d19e" data-md-kind="Generalisatie" style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#GebruikszoneOppervlaktewater.generalisatie-FunctioneleRuimte</td>
</tr>
<tr data-md-field="subtype">
<th>Subtype</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_functionele_ruimten_objecttype_gebruikszone_oppervlaktewater" data-md-ref="2197d1db-7a5e-474b-8f2f-63e1849f4d0d">GebruikszoneOppervlaktewater</a>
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
<h5>Overzicht attribuutsoorten van GebruikszoneOppervlaktewater</h5>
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
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_functionele_ruimten_objecttype_gebruikszone_oppervlaktewater_attribuutsoort_geometrie" data-md-ref="c15e34da-7769-4034-b0da-9d7c385a1f4d">geometrie</a>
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
<h5>Overzicht relaties van GebruikszoneOppervlaktewater</h5>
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
GebruikszoneOppervlaktewater <a class="link" href="#informatiemodel_imibro_conceptueel_domein_functionele_ruimten_objecttype_gebruikszone_oppervlaktewater_generalisatie_functionele_ruimte" data-md-ref="d29404cb-e17a-4c16-a2e2-fddd4ef9d19e">is specialisatie van</a>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_kern_objecttype_functionele_ruimte" data-md-ref="ce0b2b12-0d4b-42d7-9301-26d771e0620d">FunctioneleRuimte</a>
</td>
<td>
Ruimte met een specifieke functie.</td>
</tr>
</tbody>
</table>
</section>

<section class="notoc">
<h5>Details attribuutsoorten van GebruikszoneOppervlaktewater</h5>
<section class="notoc" id="informatiemodel_imibro_conceptueel_domein_functionele_ruimten_objecttype_gebruikszone_oppervlaktewater_attribuutsoort_geometrie" data-md-element="c15e34da-7769-4034-b0da-9d7c385a1f4d" data-md-kind="Attribuutsoort">
<h6>geometrie</h6>
<p><strong>Attribuutsoort geometrie van <a class="link" href="#informatiemodel_imibro_conceptueel_domein_functionele_ruimten_objecttype_gebruikszone_oppervlaktewater" data-md-ref="2197d1db-7a5e-474b-8f2f-63e1849f4d0d">GebruikszoneOppervlaktewater</a></strong></p><table style="width: 100%">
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

<section id="informatiemodel_imibro_conceptueel_domein_functionele_ruimten_objecttype_vaarwegzone" data-md-element="0a1f0778-d262-4771-be6b-0ffa5841a39c" data-md-kind="Objecttype">
<h5>Vaarwegzone</h5>

<table style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#Vaarwegzone</td>
</tr>
<tr data-md-field="naam">
<th>Naam</th>
<td>Vaarwegzone</td>
</tr>
<tr data-md-field="herkomst" data-md-detail>
<th>Herkomst</th>
<td>EMSO</td>
</tr>
<tr data-md-field="definitie" data-md-definition>
<th>Definitie</th>
<td>Begrensd oppervlaktewatergebied dat gebruikt wordt voor transport middels scheepvaart.</td>
</tr>
<tr data-md-field="herkomstDefinitie" data-md-detail>
<th>Herkomst definitie</th>
<td>EMSO</td>
</tr>
<tr data-md-field="begrip">
<th>Begrip</th>
<td>
<a href="https://definities.geostandaarden.nl/ibro/id/begrip/vaarwegzone">https://definities.geostandaarden.nl/ibro/id/begrip/vaarwegzone</a></td>
</tr>
<tr data-md-field="datumOpname" data-md-detail>
<th>Datum opname</th>
<td>2025-06-30</td>
</tr>
<tbody>
</tbody>
</table>

<section class="notoc">
<h5>Details generalisaties van Vaarwegzone</h5>
<table id="informatiemodel_imibro_conceptueel_domein_functionele_ruimten_objecttype_vaarwegzone_generalisatie_gebruikszone_oppervlaktewater" data-md-element="8bcc00ee-56a0-442c-85fa-f637a66a798b" data-md-kind="Generalisatie" style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#Vaarwegzone.generalisatie-GebruikszoneOppervlaktewater</td>
</tr>
<tr data-md-field="subtype">
<th>Subtype</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_functionele_ruimten_objecttype_vaarwegzone" data-md-ref="0a1f0778-d262-4771-be6b-0ffa5841a39c">Vaarwegzone</a>
</td>
</tr>
<tr data-md-field="supertype">
<th>Supertype</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_functionele_ruimten_objecttype_gebruikszone_oppervlaktewater" data-md-ref="2197d1db-7a5e-474b-8f2f-63e1849f4d0d">GebruikszoneOppervlaktewater</a>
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
<h5>Overzicht relaties van Vaarwegzone</h5>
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
Vaarwegzone <a class="link" href="#informatiemodel_imibro_conceptueel_domein_functionele_ruimten_objecttype_vaarwegzone_generalisatie_gebruikszone_oppervlaktewater" data-md-ref="8bcc00ee-56a0-442c-85fa-f637a66a798b">is specialisatie van</a>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_functionele_ruimten_objecttype_gebruikszone_oppervlaktewater" data-md-ref="2197d1db-7a5e-474b-8f2f-63e1849f4d0d">GebruikszoneOppervlaktewater</a>
</td>
<td>
Begrensd oppervlaktewatergebied dat een bepaald gebruik kent.</td>
</tr>
</tbody>
</table>
</section>

</section>

<section id="informatiemodel_imibro_conceptueel_domein_functionele_ruimten_objecttype_visserijzone" data-md-element="f030d989-9c9c-4f27-bf78-2f73c39cf092" data-md-kind="Objecttype">
<h5>Visserijzone</h5>

<table style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#Visserijzone</td>
</tr>
<tr data-md-field="naam">
<th>Naam</th>
<td>Visserijzone</td>
</tr>
<tr data-md-field="herkomst" data-md-detail>
<th>Herkomst</th>
<td>EMSO</td>
</tr>
<tr data-md-field="definitie" data-md-definition>
<th>Definitie</th>
<td>Begrensd oppervlaktewatergebied dat gebruikt wordt voor professionele visserij.</td>
</tr>
<tr data-md-field="herkomstDefinitie" data-md-detail>
<th>Herkomst definitie</th>
<td>EMSO</td>
</tr>
<tr data-md-field="begrip">
<th>Begrip</th>
<td>
<a href="https://definities.geostandaarden.nl/ibro/id/begrip/visserij_zone">https://definities.geostandaarden.nl/ibro/id/begrip/visserij_zone</a></td>
</tr>
<tr data-md-field="datumOpname" data-md-detail>
<th>Datum opname</th>
<td>2025-06-30</td>
</tr>
<tbody>
</tbody>
</table>

<section class="notoc">
<h5>Details generalisaties van Visserijzone</h5>
<table id="informatiemodel_imibro_conceptueel_domein_functionele_ruimten_objecttype_visserijzone_generalisatie_gebruikszone_oppervlaktewater" data-md-element="4b558436-f853-43a3-bb40-33bd5fbcefe0" data-md-kind="Generalisatie" style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#Visserijzone.generalisatie-GebruikszoneOppervlaktewater</td>
</tr>
<tr data-md-field="subtype">
<th>Subtype</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_functionele_ruimten_objecttype_visserijzone" data-md-ref="f030d989-9c9c-4f27-bf78-2f73c39cf092">Visserijzone</a>
</td>
</tr>
<tr data-md-field="supertype">
<th>Supertype</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_functionele_ruimten_objecttype_gebruikszone_oppervlaktewater" data-md-ref="2197d1db-7a5e-474b-8f2f-63e1849f4d0d">GebruikszoneOppervlaktewater</a>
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
<h5>Overzicht relaties van Visserijzone</h5>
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
Visserijzone <a class="link" href="#informatiemodel_imibro_conceptueel_domein_functionele_ruimten_objecttype_visserijzone_generalisatie_gebruikszone_oppervlaktewater" data-md-ref="4b558436-f853-43a3-bb40-33bd5fbcefe0">is specialisatie van</a>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_functionele_ruimten_objecttype_gebruikszone_oppervlaktewater" data-md-ref="2197d1db-7a5e-474b-8f2f-63e1849f4d0d">GebruikszoneOppervlaktewater</a>
</td>
<td>
Begrensd oppervlaktewatergebied dat een bepaald gebruik kent.</td>
</tr>
</tbody>
</table>
</section>

</section>

<section id="informatiemodel_imibro_conceptueel_domein_functionele_ruimten_objecttype_watersportzone" data-md-element="418e79a5-b2f5-4043-9b2f-4eaa33423136" data-md-kind="Objecttype">
<h5>Watersportzone</h5>

<table style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#Watersportzone</td>
</tr>
<tr data-md-field="naam">
<th>Naam</th>
<td>Watersportzone</td>
</tr>
<tr data-md-field="herkomst" data-md-detail>
<th>Herkomst</th>
<td>EMSO</td>
</tr>
<tr data-md-field="definitie" data-md-definition>
<th>Definitie</th>
<td>Begrensd oppervlaktewatergebied dat gebruikt wordt voor recreatieve watersport.</td>
</tr>
<tr data-md-field="herkomstDefinitie" data-md-detail>
<th>Herkomst definitie</th>
<td>EMSO</td>
</tr>
<tr data-md-field="begrip">
<th>Begrip</th>
<td>
<a href="https://definities.geostandaarden.nl/ibro/id/begrip/watersport_zone">https://definities.geostandaarden.nl/ibro/id/begrip/watersport_zone</a></td>
</tr>
<tr data-md-field="datumOpname" data-md-detail>
<th>Datum opname</th>
<td>2025-06-30</td>
</tr>
<tbody>
</tbody>
</table>

<section class="notoc">
<h5>Details generalisaties van Watersportzone</h5>
<table id="informatiemodel_imibro_conceptueel_domein_functionele_ruimten_objecttype_watersportzone_generalisatie_gebruikszone_oppervlaktewater" data-md-element="0813641e-1d92-4ede-8c40-3405ad6ca727" data-md-kind="Generalisatie" style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#Watersportzone.generalisatie-GebruikszoneOppervlaktewater</td>
</tr>
<tr data-md-field="subtype">
<th>Subtype</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_functionele_ruimten_objecttype_watersportzone" data-md-ref="418e79a5-b2f5-4043-9b2f-4eaa33423136">Watersportzone</a>
</td>
</tr>
<tr data-md-field="supertype">
<th>Supertype</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_functionele_ruimten_objecttype_gebruikszone_oppervlaktewater" data-md-ref="2197d1db-7a5e-474b-8f2f-63e1849f4d0d">GebruikszoneOppervlaktewater</a>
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
<h5>Overzicht relaties van Watersportzone</h5>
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
Watersportzone <a class="link" href="#informatiemodel_imibro_conceptueel_domein_functionele_ruimten_objecttype_watersportzone_generalisatie_gebruikszone_oppervlaktewater" data-md-ref="0813641e-1d92-4ede-8c40-3405ad6ca727">is specialisatie van</a>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_functionele_ruimten_objecttype_gebruikszone_oppervlaktewater" data-md-ref="2197d1db-7a5e-474b-8f2f-63e1849f4d0d">GebruikszoneOppervlaktewater</a>
</td>
<td>
Begrensd oppervlaktewatergebied dat een bepaald gebruik kent.</td>
</tr>
</tbody>
</table>
</section>

</section>
</section>

<section id="informatiemodel_imibro_conceptueel_domein_functionele_ruimten_objecttype_kering" data-md-element="c7b7b36a-f176-4a70-be4d-dadf752ea442" data-md-kind="Objecttype">
<h4>Kering</h4>

<table style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#Kering</td>
</tr>
<tr data-md-field="naam">
<th>Naam</th>
<td>Kering</td>
</tr>
<tr data-md-field="herkomst" data-md-detail>
<th>Herkomst</th>
<td>EMSO</td>
</tr>
<tr data-md-field="definitie" data-md-definition>
<th>Definitie</th>
<td>Voorziening met een kerende functie.</td>
</tr>
<tr data-md-field="herkomstDefinitie" data-md-detail>
<th>Herkomst definitie</th>
<td>EMSO</td>
</tr>
<tr data-md-field="toelichting">
<th>Toelichting</th>
<td>Een waterkerende en/of scheidende, kunstmatige of natuurlijke hoogte of hooggelegen gronden inclusief de daarin aanwezige waterkerende elementen.</td>
</tr>
<tr data-md-field="begrip">
<th>Begrip</th>
<td>
<a href="https://definities.geostandaarden.nl/ibro/id/begrip/kering">https://definities.geostandaarden.nl/ibro/id/begrip/kering</a></td>
</tr>
<tr data-md-field="populatie">
<th>Populatie</th>
<td>Het betreft hier de bestaande populatie functioneel gebied type kering zoals deze is opgenomen in de basisregistratie grootschalige topografie.</td>
</tr>
<tr data-md-field="datumOpname" data-md-detail>
<th>Datum opname</th>
<td>2025-06-30</td>
</tr>
<tbody>
</tbody>
</table>

<section class="notoc">
<h5>Details generalisaties van Kering</h5>
<table id="informatiemodel_imibro_conceptueel_domein_functionele_ruimten_objecttype_kering_generalisatie_functionele_ruimte" data-md-element="4edf5e3d-8ff0-4039-b847-abf0f3333732" data-md-kind="Generalisatie" style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#Kering.generalisatie-FunctioneleRuimte</td>
</tr>
<tr data-md-field="subtype">
<th>Subtype</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_functionele_ruimten_objecttype_kering" data-md-ref="c7b7b36a-f176-4a70-be4d-dadf752ea442">Kering</a>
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
<h5>Overzicht attribuutsoorten van Kering</h5>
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
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_functionele_ruimten_objecttype_kering_attribuutsoort_geometrie" data-md-ref="65e2de85-2a52-4dd7-a41c-cbb594504b03">geometrie</a>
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
<h5>Overzicht relaties van Kering</h5>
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
Kering <a class="link" href="#informatiemodel_imibro_conceptueel_domein_functionele_ruimten_objecttype_kering_generalisatie_functionele_ruimte" data-md-ref="4edf5e3d-8ff0-4039-b847-abf0f3333732">is specialisatie van</a>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_kern_objecttype_functionele_ruimte" data-md-ref="ce0b2b12-0d4b-42d7-9301-26d771e0620d">FunctioneleRuimte</a>
</td>
<td>
Ruimte met een specifieke functie.</td>
</tr>
</tbody>
</table>
</section>

<section class="notoc">
<h5>Details attribuutsoorten van Kering</h5>
<section class="notoc" id="informatiemodel_imibro_conceptueel_domein_functionele_ruimten_objecttype_kering_attribuutsoort_geometrie" data-md-element="65e2de85-2a52-4dd7-a41c-cbb594504b03" data-md-kind="Attribuutsoort">
<h6>geometrie</h6>
<p><strong>Attribuutsoort geometrie van <a class="link" href="#informatiemodel_imibro_conceptueel_domein_functionele_ruimten_objecttype_kering" data-md-ref="c7b7b36a-f176-4a70-be4d-dadf752ea442">Kering</a></strong></p><table style="width: 100%">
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

<section id="informatiemodel_imibro_conceptueel_domein_functionele_ruimten_objecttype_grondkering" data-md-element="8d4b9670-ecee-44ab-898c-44c8223ecb2f" data-md-kind="Objecttype">
<h5>Grondkering</h5>

<table style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#Grondkering</td>
</tr>
<tr data-md-field="naam">
<th>Naam</th>
<td>Grondkering</td>
</tr>
<tr data-md-field="herkomst" data-md-detail>
<th>Herkomst</th>
<td>EMSO</td>
</tr>
<tr data-md-field="definitie" data-md-definition>
<th>Definitie</th>
<td>Voorziening bedoeld om grond te keren.</td>
</tr>
<tr data-md-field="herkomstDefinitie" data-md-detail>
<th>Herkomst definitie</th>
<td>EMSO</td>
</tr>
<tr data-md-field="begrip">
<th>Begrip</th>
<td>
<a href="https://definities.geostandaarden.nl/ibro/id/begrip/grondkering">https://definities.geostandaarden.nl/ibro/id/begrip/grondkering</a></td>
</tr>
<tr data-md-field="datumOpname" data-md-detail>
<th>Datum opname</th>
<td>2025-06-30</td>
</tr>
<tbody>
</tbody>
</table>

<section class="notoc">
<h5>Details generalisaties van Grondkering</h5>
<table id="informatiemodel_imibro_conceptueel_domein_functionele_ruimten_objecttype_grondkering_generalisatie_kering" data-md-element="8b5cf337-f0a3-4988-bcbd-e661e72101b9" data-md-kind="Generalisatie" style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#Grondkering.generalisatie-Kering</td>
</tr>
<tr data-md-field="subtype">
<th>Subtype</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_functionele_ruimten_objecttype_grondkering" data-md-ref="8d4b9670-ecee-44ab-898c-44c8223ecb2f">Grondkering</a>
</td>
</tr>
<tr data-md-field="supertype">
<th>Supertype</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_functionele_ruimten_objecttype_kering" data-md-ref="c7b7b36a-f176-4a70-be4d-dadf752ea442">Kering</a>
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
<h5>Overzicht attribuutsoorten van Grondkering</h5>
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
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_functionele_ruimten_objecttype_grondkering_attribuutsoort_geometrie" data-md-ref="dd7c9cc1-b9a3-4732-b7e8-153c47c6bae5">geometrie</a>
</td>
<td>
Geometrische representatie van een object.</td>
<td>
<a class="external-link" href="https://geonovum.github.io/iso-19107-datatypen/#global_class_ISO191072003Spatialschema_GM_LineString"> GM_LineString</a>
</td>
<td>
1</td>
</tr>
</tbody>
</table>
</section>

<section class="notoc">
<h5>Overzicht relaties van Grondkering</h5>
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
Grondkering <a class="link" href="#informatiemodel_imibro_conceptueel_domein_functionele_ruimten_objecttype_grondkering_generalisatie_kering" data-md-ref="8b5cf337-f0a3-4988-bcbd-e661e72101b9">is specialisatie van</a>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_functionele_ruimten_objecttype_kering" data-md-ref="c7b7b36a-f176-4a70-be4d-dadf752ea442">Kering</a>
</td>
<td>
Voorziening met een kerende functie.</td>
</tr>
</tbody>
</table>
</section>

<section class="notoc">
<h5>Details attribuutsoorten van Grondkering</h5>
<section class="notoc" id="informatiemodel_imibro_conceptueel_domein_functionele_ruimten_objecttype_grondkering_attribuutsoort_geometrie" data-md-element="dd7c9cc1-b9a3-4732-b7e8-153c47c6bae5" data-md-kind="Attribuutsoort">
<h6>geometrie</h6>
<p><strong>Attribuutsoort geometrie van <a class="link" href="#informatiemodel_imibro_conceptueel_domein_functionele_ruimten_objecttype_grondkering" data-md-ref="8d4b9670-ecee-44ab-898c-44c8223ecb2f">Grondkering</a></strong></p><table style="width: 100%">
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
<a class="external-link" href="https://geonovum.github.io/iso-19107-datatypen/#global_class_ISO191072003Spatialschema_GM_LineString"> GM_LineString</a>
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

</section>

<section id="informatiemodel_imibro_conceptueel_domein_functionele_ruimten_objecttype_waterkering" data-md-element="75d2d850-b54d-4619-a568-5e79eda3adf8" data-md-kind="Objecttype">
<h5>Waterkering</h5>

<table style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#Waterkering</td>
</tr>
<tr data-md-field="naam">
<th>Naam</th>
<td>Waterkering</td>
</tr>
<tr data-md-field="herkomst" data-md-detail>
<th>Herkomst</th>
<td>EMSO</td>
</tr>
<tr data-md-field="definitie" data-md-definition>
<th>Definitie</th>
<td>Voorziening bedoeld om water te keren.</td>
</tr>
<tr data-md-field="herkomstDefinitie" data-md-detail>
<th>Herkomst definitie</th>
<td>EMSO</td>
</tr>
<tr data-md-field="begrip">
<th>Begrip</th>
<td>
<a href="https://definities.geostandaarden.nl/ibro/id/begrip/waterkering">https://definities.geostandaarden.nl/ibro/id/begrip/waterkering</a></td>
</tr>
<tr data-md-field="datumOpname" data-md-detail>
<th>Datum opname</th>
<td>2025-06-30</td>
</tr>
<tbody>
</tbody>
</table>

<section class="notoc">
<h5>Details generalisaties van Waterkering</h5>
<table id="informatiemodel_imibro_conceptueel_domein_functionele_ruimten_objecttype_waterkering_generalisatie_kering" data-md-element="c4cd6bac-6df0-49a3-bc77-ac1576e07d21" data-md-kind="Generalisatie" style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#Waterkering.generalisatie-Kering</td>
</tr>
<tr data-md-field="subtype">
<th>Subtype</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_functionele_ruimten_objecttype_waterkering" data-md-ref="75d2d850-b54d-4619-a568-5e79eda3adf8">Waterkering</a>
</td>
</tr>
<tr data-md-field="supertype">
<th>Supertype</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_functionele_ruimten_objecttype_kering" data-md-ref="c7b7b36a-f176-4a70-be4d-dadf752ea442">Kering</a>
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
<h5>Overzicht attribuutsoorten van Waterkering</h5>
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
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_functionele_ruimten_objecttype_waterkering_attribuutsoort_geometrie" data-md-ref="0bc0f612-b55c-48bb-a8d0-2fc4675ef8ca">geometrie</a>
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
<h5>Overzicht relaties van Waterkering</h5>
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
Waterkering <a class="link" href="#informatiemodel_imibro_conceptueel_domein_functionele_ruimten_objecttype_waterkering_generalisatie_kering" data-md-ref="c4cd6bac-6df0-49a3-bc77-ac1576e07d21">is specialisatie van</a>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_functionele_ruimten_objecttype_kering" data-md-ref="c7b7b36a-f176-4a70-be4d-dadf752ea442">Kering</a>
</td>
<td>
Voorziening met een kerende functie.</td>
</tr>
</tbody>
</table>
</section>

<section class="notoc">
<h5>Details attribuutsoorten van Waterkering</h5>
<section class="notoc" id="informatiemodel_imibro_conceptueel_domein_functionele_ruimten_objecttype_waterkering_attribuutsoort_geometrie" data-md-element="0bc0f612-b55c-48bb-a8d0-2fc4675ef8ca" data-md-kind="Attribuutsoort">
<h6>geometrie</h6>
<p><strong>Attribuutsoort geometrie van <a class="link" href="#informatiemodel_imibro_conceptueel_domein_functionele_ruimten_objecttype_waterkering" data-md-ref="75d2d850-b54d-4619-a568-5e79eda3adf8">Waterkering</a></strong></p><table style="width: 100%">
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

</section>
</section>

<section id="informatiemodel_imibro_conceptueel_domein_functionele_ruimten_objecttype_luchtvaartzone" data-md-element="056a8cf6-1c45-43e2-8324-8d891c258cb4" data-md-kind="Objecttype">
<h4>Luchtvaartzone</h4>

<table style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#Luchtvaartzone</td>
</tr>
<tr data-md-field="naam">
<th>Naam</th>
<td>Luchtvaartzone</td>
</tr>
<tr data-md-field="herkomst" data-md-detail>
<th>Herkomst</th>
<td>EMSO</td>
</tr>
<tr data-md-field="definitie" data-md-definition>
<th>Definitie</th>
<td>Functionele ruimte die in gebruik is voor luchtvaart.</td>
</tr>
<tr data-md-field="herkomstDefinitie" data-md-detail>
<th>Herkomst definitie</th>
<td>EMSO</td>
</tr>
<tr data-md-field="begrip">
<th>Begrip</th>
<td>
<a href="https://definities.geostandaarden.nl/ibro/id/begrip/luchtvaartzone">https://definities.geostandaarden.nl/ibro/id/begrip/luchtvaartzone</a></td>
</tr>
<tr data-md-field="populatie">
<th>Populatie</th>
<td>Het betreft hier de bestaande populaties van de verschillende type luchtvaartzones zoals deze zijn opgenomen in de basisregistratie (grootschalige) topografie.</td>
</tr>
<tr data-md-field="datumOpname" data-md-detail>
<th>Datum opname</th>
<td>2025-06-30</td>
</tr>
<tbody>
</tbody>
</table>

<section class="notoc">
<h5>Details generalisaties van Luchtvaartzone</h5>
<table id="informatiemodel_imibro_conceptueel_domein_functionele_ruimten_objecttype_luchtvaartzone_generalisatie_functionele_ruimte" data-md-element="9cb8db88-aec2-43bb-bbab-a941b04f8ab0" data-md-kind="Generalisatie" style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#Luchtvaartzone.generalisatie-FunctioneleRuimte</td>
</tr>
<tr data-md-field="subtype">
<th>Subtype</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_functionele_ruimten_objecttype_luchtvaartzone" data-md-ref="056a8cf6-1c45-43e2-8324-8d891c258cb4">Luchtvaartzone</a>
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
<h5>Overzicht attribuutsoorten van Luchtvaartzone</h5>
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
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_functionele_ruimten_objecttype_luchtvaartzone_attribuutsoort_geometrie" data-md-ref="62098b9e-8290-4727-9ce7-4821354d3ce0">geometrie</a>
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
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_functionele_ruimten_objecttype_luchtvaartzone_attribuutsoort_naam" data-md-ref="e08bef40-9222-4274-905e-2cbf47f9e180">naam</a>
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
<h5>Overzicht relaties van Luchtvaartzone</h5>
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
Luchtvaartzone <a class="link" href="#informatiemodel_imibro_conceptueel_domein_functionele_ruimten_objecttype_luchtvaartzone_generalisatie_functionele_ruimte" data-md-ref="9cb8db88-aec2-43bb-bbab-a941b04f8ab0">is specialisatie van</a>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_kern_objecttype_functionele_ruimte" data-md-ref="ce0b2b12-0d4b-42d7-9301-26d771e0620d">FunctioneleRuimte</a>
</td>
<td>
Ruimte met een specifieke functie.</td>
</tr>
</tbody>
</table>
</section>

<section class="notoc">
<h5>Details attribuutsoorten van Luchtvaartzone</h5>
<section class="notoc" id="informatiemodel_imibro_conceptueel_domein_functionele_ruimten_objecttype_luchtvaartzone_attribuutsoort_geometrie" data-md-element="62098b9e-8290-4727-9ce7-4821354d3ce0" data-md-kind="Attribuutsoort">
<h6>geometrie</h6>
<p><strong>Attribuutsoort geometrie van <a class="link" href="#informatiemodel_imibro_conceptueel_domein_functionele_ruimten_objecttype_luchtvaartzone" data-md-ref="056a8cf6-1c45-43e2-8324-8d891c258cb4">Luchtvaartzone</a></strong></p><table style="width: 100%">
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
<section class="notoc" id="informatiemodel_imibro_conceptueel_domein_functionele_ruimten_objecttype_luchtvaartzone_attribuutsoort_naam" data-md-element="e08bef40-9222-4274-905e-2cbf47f9e180" data-md-kind="Attribuutsoort">
<h6>naam</h6>
<p><strong>Attribuutsoort naam van <a class="link" href="#informatiemodel_imibro_conceptueel_domein_functionele_ruimten_objecttype_luchtvaartzone" data-md-ref="056a8cf6-1c45-43e2-8324-8d891c258cb4">Luchtvaartzone</a></strong></p><table style="width: 100%">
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

<section id="informatiemodel_imibro_conceptueel_domein_functionele_ruimten_objecttype_baan_voor_vliegverkeer" data-md-element="f3cef037-107a-4a38-96f1-964bc0f2d627" data-md-kind="Objecttype">
<h5>BaanVoorVliegverkeer</h5>

<table style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#BaanVoorVliegverkeer</td>
</tr>
<tr data-md-field="naam">
<th>Naam</th>
<td>BaanVoorVliegverkeer</td>
</tr>
<tr data-md-field="alias">
<th>Alias</th>
<td>Baan voor vliegverkeer</td>
</tr>
<tr data-md-field="herkomst" data-md-detail>
<th>Herkomst</th>
<td>EMSO</td>
</tr>
<tr data-md-field="definitie" data-md-definition>
<th>Definitie</th>
<td>Baan uitsluitend bedoeld voor vliegverkeer.</td>
</tr>
<tr data-md-field="herkomstDefinitie" data-md-detail>
<th>Herkomst definitie</th>
<td>EMSO</td>
</tr>
<tr data-md-field="begrip">
<th>Begrip</th>
<td>
<a href="https://definities.geostandaarden.nl/ibro/id/begrip/baan_voor_vliegverkeer">https://definities.geostandaarden.nl/ibro/id/begrip/baan_voor_vliegverkeer</a></td>
</tr>
<tr data-md-field="datumOpname" data-md-detail>
<th>Datum opname</th>
<td>2025-06-30</td>
</tr>
<tbody>
</tbody>
</table>

<section class="notoc">
<h5>Details generalisaties van BaanVoorVliegverkeer</h5>
<table id="informatiemodel_imibro_conceptueel_domein_functionele_ruimten_objecttype_baan_voor_vliegverkeer_generalisatie_luchtvaartzone" data-md-element="c213ba1c-35bd-4e45-854d-d1f6a56f3589" data-md-kind="Generalisatie" style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#BaanVoorVliegverkeer.generalisatie-Luchtvaartzone</td>
</tr>
<tr data-md-field="subtype">
<th>Subtype</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_functionele_ruimten_objecttype_baan_voor_vliegverkeer" data-md-ref="f3cef037-107a-4a38-96f1-964bc0f2d627">BaanVoorVliegverkeer</a>
</td>
</tr>
<tr data-md-field="supertype">
<th>Supertype</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_functionele_ruimten_objecttype_luchtvaartzone" data-md-ref="056a8cf6-1c45-43e2-8324-8d891c258cb4">Luchtvaartzone</a>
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
<h5>Overzicht relaties van BaanVoorVliegverkeer</h5>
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
BaanVoorVliegverkeer <a class="link" href="#informatiemodel_imibro_conceptueel_domein_functionele_ruimten_objecttype_baan_voor_vliegverkeer_generalisatie_luchtvaartzone" data-md-ref="c213ba1c-35bd-4e45-854d-d1f6a56f3589">is specialisatie van</a>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_functionele_ruimten_objecttype_luchtvaartzone" data-md-ref="056a8cf6-1c45-43e2-8324-8d891c258cb4">Luchtvaartzone</a>
</td>
<td>
Functionele ruimte die in gebruik is voor luchtvaart.</td>
</tr>
</tbody>
</table>
</section>

</section>

<section id="informatiemodel_imibro_conceptueel_domein_functionele_ruimten_objecttype_luchthaven" data-md-element="22ad3bc8-937a-46e4-9730-7adec80715aa" data-md-kind="Objecttype">
<h5>Luchthaven</h5>

<table style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#Luchthaven</td>
</tr>
<tr data-md-field="naam">
<th>Naam</th>
<td>Luchthaven</td>
</tr>
<tr data-md-field="herkomst" data-md-detail>
<th>Herkomst</th>
<td>EMSO</td>
</tr>
<tr data-md-field="definitie" data-md-definition>
<th>Definitie</th>
<td>Vliegveld voor verkeersvliegtuigen met groot, effen terrein met al dan niet verharde banen, waar vliegtuigen kunnen opstijgen en landen, eventueel met accommodatie voor ontvangst en vertrek van passagiers en verzending van goederen.</td>
</tr>
<tr data-md-field="herkomstDefinitie" data-md-detail>
<th>Herkomst definitie</th>
<td>EMSO</td>
</tr>
<tr data-md-field="begrip">
<th>Begrip</th>
<td>
<a href="https://definities.geostandaarden.nl/ibro/id/begrip/luchthaven">https://definities.geostandaarden.nl/ibro/id/begrip/luchthaven</a></td>
</tr>
<tr data-md-field="datumOpname" data-md-detail>
<th>Datum opname</th>
<td>2025-06-30</td>
</tr>
<tbody>
</tbody>
</table>

<section class="notoc">
<h5>Details generalisaties van Luchthaven</h5>
<table id="informatiemodel_imibro_conceptueel_domein_functionele_ruimten_objecttype_luchthaven_generalisatie_luchtvaartzone" data-md-element="29ea2414-7a84-465e-8ca3-0208b40d5049" data-md-kind="Generalisatie" style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#Luchthaven.generalisatie-Luchtvaartzone</td>
</tr>
<tr data-md-field="subtype">
<th>Subtype</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_functionele_ruimten_objecttype_luchthaven" data-md-ref="22ad3bc8-937a-46e4-9730-7adec80715aa">Luchthaven</a>
</td>
</tr>
<tr data-md-field="supertype">
<th>Supertype</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_functionele_ruimten_objecttype_luchtvaartzone" data-md-ref="056a8cf6-1c45-43e2-8324-8d891c258cb4">Luchtvaartzone</a>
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
<h5>Overzicht relaties van Luchthaven</h5>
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
Luchthaven <a class="link" href="#informatiemodel_imibro_conceptueel_domein_functionele_ruimten_objecttype_luchthaven_generalisatie_luchtvaartzone" data-md-ref="29ea2414-7a84-465e-8ca3-0208b40d5049">is specialisatie van</a>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_functionele_ruimten_objecttype_luchtvaartzone" data-md-ref="056a8cf6-1c45-43e2-8324-8d891c258cb4">Luchtvaartzone</a>
</td>
<td>
Functionele ruimte die in gebruik is voor luchtvaart.</td>
</tr>
</tbody>
</table>
</section>

</section>
</section>

<section id="informatiemodel_imibro_conceptueel_domein_functionele_ruimten_objecttype_oeverzone" data-md-element="4f956978-6284-4c2e-a754-0b4e8331cd25" data-md-kind="Objecttype">
<h4>Oeverzone</h4>

<table style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#Oeverzone</td>
</tr>
<tr data-md-field="naam">
<th>Naam</th>
<td>Oeverzone</td>
</tr>
<tr data-md-field="herkomst" data-md-detail>
<th>Herkomst</th>
<td>EMSO</td>
</tr>
<tr data-md-field="definitie" data-md-definition>
<th>Definitie</th>
<td>Gebied op de grens van water en land waar het dynamisch samenspel van land en water plaatsvindt, lopend van waterpeil tot insteek.</td>
</tr>
<tr data-md-field="herkomstDefinitie" data-md-detail>
<th>Herkomst definitie</th>
<td>EMSO</td>
</tr>
<tr data-md-field="toelichting">
<th>Toelichting</th>
<td>In een later stadium zullen registratieregels worden opgesteld waarin een nadere invulling wordt gegeven aan de interpretatie die aan oeverzone moet worden gegeven. Ook zal dan gedetailleerder worden vastgelegd welke oeverzones in de registratie worden opgenomen. Het is niet de bedoeling om alle waterkanten verplicht te voorzien van een oeverzone. Het betreft het gedeelte van de oever dat bij het voorgeschreven waterpeil droog ligt.</td>
</tr>
<tr data-md-field="begrip">
<th>Begrip</th>
<td>
<a href="https://definities.geostandaarden.nl/ibro/id/begrip/oeverzone">https://definities.geostandaarden.nl/ibro/id/begrip/oeverzone</a></td>
</tr>
<tr data-md-field="populatie">
<th>Populatie</th>
<td>Het betreft hier de bestaande populatie ondersteunend waterdeel, type oever, slootkant zoals deze is opgenomen in de basisregistratie grootschalige topografie.</td>
</tr>
<tr data-md-field="datumOpname" data-md-detail>
<th>Datum opname</th>
<td>2025-06-30</td>
</tr>
<tbody>
</tbody>
</table>

<section class="notoc">
<h5>Details generalisaties van Oeverzone</h5>
<table id="informatiemodel_imibro_conceptueel_domein_functionele_ruimten_objecttype_oeverzone_generalisatie_functionele_ruimte" data-md-element="256c1ccd-0795-4d35-9662-7c66a422fb3c" data-md-kind="Generalisatie" style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#Oeverzone.generalisatie-FunctioneleRuimte</td>
</tr>
<tr data-md-field="subtype">
<th>Subtype</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_functionele_ruimten_objecttype_oeverzone" data-md-ref="4f956978-6284-4c2e-a754-0b4e8331cd25">Oeverzone</a>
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
<h5>Overzicht attribuutsoorten van Oeverzone</h5>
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
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_functionele_ruimten_objecttype_oeverzone_attribuutsoort_geometrie" data-md-ref="0f768cf5-96ae-4a69-a40a-0f2c6e4ab9c5">geometrie</a>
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
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_functionele_ruimten_objecttype_oeverzone_attribuutsoort_indicatie_natuurvriendelijke_oever" data-md-ref="c0ba1459-a4b8-4b22-a70f-2d7936b5c60b">indicatieNatuurvriendelijkeOever</a>
</td>
<td>
Deze oeverzone is al dan niet een door de mens ingericht gebied langs oppervlaktewater waarbij de ontwikkeling van natuur, landschap en ecologie expliciet wordt gestimuleerd.</td>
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
<h5>Overzicht relaties van Oeverzone</h5>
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
Oeverzone <a class="link" href="#informatiemodel_imibro_conceptueel_domein_functionele_ruimten_objecttype_oeverzone_generalisatie_functionele_ruimte" data-md-ref="256c1ccd-0795-4d35-9662-7c66a422fb3c">is specialisatie van</a>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_kern_objecttype_functionele_ruimte" data-md-ref="ce0b2b12-0d4b-42d7-9301-26d771e0620d">FunctioneleRuimte</a>
</td>
<td>
Ruimte met een specifieke functie.</td>
</tr>
</tbody>
</table>
</section>

<section class="notoc">
<h5>Details attribuutsoorten van Oeverzone</h5>
<section class="notoc" id="informatiemodel_imibro_conceptueel_domein_functionele_ruimten_objecttype_oeverzone_attribuutsoort_geometrie" data-md-element="0f768cf5-96ae-4a69-a40a-0f2c6e4ab9c5" data-md-kind="Attribuutsoort">
<h6>geometrie</h6>
<p><strong>Attribuutsoort geometrie van <a class="link" href="#informatiemodel_imibro_conceptueel_domein_functionele_ruimten_objecttype_oeverzone" data-md-ref="4f956978-6284-4c2e-a754-0b4e8331cd25">Oeverzone</a></strong></p><table style="width: 100%">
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
<section class="notoc" id="informatiemodel_imibro_conceptueel_domein_functionele_ruimten_objecttype_oeverzone_attribuutsoort_indicatie_natuurvriendelijke_oever" data-md-element="c0ba1459-a4b8-4b22-a70f-2d7936b5c60b" data-md-kind="Attribuutsoort">
<h6>indicatieNatuurvriendelijkeOever</h6>
<p><strong>Attribuutsoort indicatieNatuurvriendelijkeOever van <a class="link" href="#informatiemodel_imibro_conceptueel_domein_functionele_ruimten_objecttype_oeverzone" data-md-ref="4f956978-6284-4c2e-a754-0b4e8331cd25">Oeverzone</a></strong></p><table style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#indicatieNatuurvriendelijkeOever</td>
</tr>
<tr data-md-field="naam">
<th>Naam</th>
<td>indicatieNatuurvriendelijkeOever</td>
</tr>
<tr data-md-field="alias">
<th>Alias</th>
<td>indicatie natuurvriendelijke oever</td>
</tr>
<tr data-md-field="herkomst" data-md-detail>
<th>Herkomst</th>
<td>EMSO</td>
</tr>
<tr data-md-field="definitie" data-md-definition>
<th>Definitie</th>
<td>Deze oeverzone is al dan niet een door de mens ingericht gebied langs oppervlaktewater waarbij de ontwikkeling van natuur, landschap en ecologie expliciet wordt gestimuleerd.</td>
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

</section>

<section id="informatiemodel_imibro_conceptueel_domein_functionele_ruimten_objecttype_recreatiezone" data-md-element="1a4d56fe-6c08-418c-8e49-8902e5eecb2c" data-md-kind="Objecttype">
<h4>Recreatiezone</h4>

<table style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#Recreatiezone</td>
</tr>
<tr data-md-field="naam">
<th>Naam</th>
<td>Recreatiezone</td>
</tr>
<tr data-md-field="herkomst" data-md-detail>
<th>Herkomst</th>
<td>EMSO</td>
</tr>
<tr data-md-field="definitie" data-md-definition>
<th>Definitie</th>
<td>Functionele ruimte die in gebruik is voor openlucht recreatie.</td>
</tr>
<tr data-md-field="herkomstDefinitie" data-md-detail>
<th>Herkomst definitie</th>
<td>IMGeo 2.2</td>
</tr>
<tr data-md-field="begrip">
<th>Begrip</th>
<td>
<a href="https://definities.geostandaarden.nl/ibro/id/begrip/recreatiezone">https://definities.geostandaarden.nl/ibro/id/begrip/recreatiezone</a></td>
</tr>
<tr data-md-field="populatie">
<th>Populatie</th>
<td>Het betreft hier deels de bestaande populatie typen recreatie zoals deze is opgenomen in de basisregistratie grootschalige topografie.</td>
</tr>
<tr data-md-field="datumOpname" data-md-detail>
<th>Datum opname</th>
<td>2025-06-30</td>
</tr>
<tbody>
</tbody>
</table>

<section class="notoc">
<h5>Details generalisaties van Recreatiezone</h5>
<table id="informatiemodel_imibro_conceptueel_domein_functionele_ruimten_objecttype_recreatiezone_generalisatie_functionele_ruimte" data-md-element="19a5ee00-15b7-45db-95b1-c06cca998372" data-md-kind="Generalisatie" style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#Recreatiezone.generalisatie-FunctioneleRuimte</td>
</tr>
<tr data-md-field="subtype">
<th>Subtype</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_functionele_ruimten_objecttype_recreatiezone" data-md-ref="1a4d56fe-6c08-418c-8e49-8902e5eecb2c">Recreatiezone</a>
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
<h5>Overzicht attribuutsoorten van Recreatiezone</h5>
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
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_functionele_ruimten_objecttype_recreatiezone_attribuutsoort_geometrie" data-md-ref="32a5d725-789c-47ad-b39b-e67c65a5c17a">geometrie</a>
</td>
<td>
Geometrische representatie van het object.</td>
<td>
<a class="external-link" href="https://geonovum.github.io/iso-19107-datatypen/#global_class_ISO191072003Spatialschema_GM_Surface"> GM_Surface</a>
</td>
<td>
1</td>
</tr>
<tr>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_functionele_ruimten_objecttype_recreatiezone_attribuutsoort_naam" data-md-ref="9677122f-8409-4394-ad05-721ec247f906">naam</a>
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
<h5>Overzicht relaties van Recreatiezone</h5>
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
Recreatiezone <a class="link" href="#informatiemodel_imibro_conceptueel_domein_functionele_ruimten_objecttype_recreatiezone_generalisatie_functionele_ruimte" data-md-ref="19a5ee00-15b7-45db-95b1-c06cca998372">is specialisatie van</a>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_kern_objecttype_functionele_ruimte" data-md-ref="ce0b2b12-0d4b-42d7-9301-26d771e0620d">FunctioneleRuimte</a>
</td>
<td>
Ruimte met een specifieke functie.</td>
</tr>
</tbody>
</table>
</section>

<section class="notoc">
<h5>Details attribuutsoorten van Recreatiezone</h5>
<section class="notoc" id="informatiemodel_imibro_conceptueel_domein_functionele_ruimten_objecttype_recreatiezone_attribuutsoort_geometrie" data-md-element="32a5d725-789c-47ad-b39b-e67c65a5c17a" data-md-kind="Attribuutsoort">
<h6>geometrie</h6>
<p><strong>Attribuutsoort geometrie van <a class="link" href="#informatiemodel_imibro_conceptueel_domein_functionele_ruimten_objecttype_recreatiezone" data-md-ref="1a4d56fe-6c08-418c-8e49-8902e5eecb2c">Recreatiezone</a></strong></p><table style="width: 100%">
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
<td>Geometrische representatie van het object.</td>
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
<section class="notoc" id="informatiemodel_imibro_conceptueel_domein_functionele_ruimten_objecttype_recreatiezone_attribuutsoort_naam" data-md-element="9677122f-8409-4394-ad05-721ec247f906" data-md-kind="Attribuutsoort">
<h6>naam</h6>
<p><strong>Attribuutsoort naam van <a class="link" href="#informatiemodel_imibro_conceptueel_domein_functionele_ruimten_objecttype_recreatiezone" data-md-ref="1a4d56fe-6c08-418c-8e49-8902e5eecb2c">Recreatiezone</a></strong></p><table style="width: 100%">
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

<section id="informatiemodel_imibro_conceptueel_domein_functionele_ruimten_objecttype_bungalowpark" data-md-element="9d46a166-6414-42bc-ae4b-7f08364326c4" data-md-kind="Objecttype">
<h5>Bungalowpark</h5>

<table style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#Bungalowpark</td>
</tr>
<tr data-md-field="naam">
<th>Naam</th>
<td>Bungalowpark</td>
</tr>
<tr data-md-field="herkomst" data-md-detail>
<th>Herkomst</th>
<td>EMSO</td>
</tr>
<tr data-md-field="definitie" data-md-definition>
<th>Definitie</th>
<td>Geheel van begroeiing, verharding en gebouwen, bedoeld voor niet-permanente bewoning.</td>
</tr>
<tr data-md-field="herkomstDefinitie" data-md-detail>
<th>Herkomst definitie</th>
<td>EMSO</td>
</tr>
<tr data-md-field="begrip">
<th>Begrip</th>
<td>
<a href="https://definities.geostandaarden.nl/ibro/id/begrip/bungalowpark">https://definities.geostandaarden.nl/ibro/id/begrip/bungalowpark</a></td>
</tr>
<tr data-md-field="datumOpname" data-md-detail>
<th>Datum opname</th>
<td>2025-06-30</td>
</tr>
<tbody>
</tbody>
</table>

<section class="notoc">
<h5>Details generalisaties van Bungalowpark</h5>
<table id="informatiemodel_imibro_conceptueel_domein_functionele_ruimten_objecttype_bungalowpark_generalisatie_recreatiezone" data-md-element="599a5f9c-fad3-4515-b943-27543a7561e1" data-md-kind="Generalisatie" style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#Bungalowpark.generalisatie-Recreatiezone</td>
</tr>
<tr data-md-field="subtype">
<th>Subtype</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_functionele_ruimten_objecttype_bungalowpark" data-md-ref="9d46a166-6414-42bc-ae4b-7f08364326c4">Bungalowpark</a>
</td>
</tr>
<tr data-md-field="supertype">
<th>Supertype</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_functionele_ruimten_objecttype_recreatiezone" data-md-ref="1a4d56fe-6c08-418c-8e49-8902e5eecb2c">Recreatiezone</a>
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
<h5>Overzicht relaties van Bungalowpark</h5>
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
Bungalowpark <a class="link" href="#informatiemodel_imibro_conceptueel_domein_functionele_ruimten_objecttype_bungalowpark_generalisatie_recreatiezone" data-md-ref="599a5f9c-fad3-4515-b943-27543a7561e1">is specialisatie van</a>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_functionele_ruimten_objecttype_recreatiezone" data-md-ref="1a4d56fe-6c08-418c-8e49-8902e5eecb2c">Recreatiezone</a>
</td>
<td>
Functionele ruimte die in gebruik is voor openlucht recreatie.</td>
</tr>
</tbody>
</table>
</section>

</section>

<section id="informatiemodel_imibro_conceptueel_domein_functionele_ruimten_objecttype_camping" data-md-element="ce98e2d8-2921-4a53-b48e-575d7f26cf44" data-md-kind="Objecttype">
<h5>Camping</h5>

<table style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#Camping</td>
</tr>
<tr data-md-field="naam">
<th>Naam</th>
<td>Camping</td>
</tr>
<tr data-md-field="herkomst" data-md-detail>
<th>Herkomst</th>
<td>EMSO</td>
</tr>
<tr data-md-field="definitie" data-md-definition>
<th>Definitie</th>
<td>Geheel van begroeiing, verharding en gebouwen, bedoeld voor tijdelijk verblijf in kampeermiddel.</td>
</tr>
<tr data-md-field="herkomstDefinitie" data-md-detail>
<th>Herkomst definitie</th>
<td>EMSO</td>
</tr>
<tr data-md-field="begrip">
<th>Begrip</th>
<td>
<a href="https://definities.geostandaarden.nl/ibro/id/begrip/camping">https://definities.geostandaarden.nl/ibro/id/begrip/camping</a></td>
</tr>
<tr data-md-field="datumOpname" data-md-detail>
<th>Datum opname</th>
<td>2025-06-30</td>
</tr>
<tbody>
</tbody>
</table>

<section class="notoc">
<h5>Details generalisaties van Camping</h5>
<table id="informatiemodel_imibro_conceptueel_domein_functionele_ruimten_objecttype_camping_generalisatie_recreatiezone" data-md-element="307078a0-3560-4cd1-928b-8db24d52905a" data-md-kind="Generalisatie" style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#Camping.generalisatie-Recreatiezone</td>
</tr>
<tr data-md-field="subtype">
<th>Subtype</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_functionele_ruimten_objecttype_camping" data-md-ref="ce98e2d8-2921-4a53-b48e-575d7f26cf44">Camping</a>
</td>
</tr>
<tr data-md-field="supertype">
<th>Supertype</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_functionele_ruimten_objecttype_recreatiezone" data-md-ref="1a4d56fe-6c08-418c-8e49-8902e5eecb2c">Recreatiezone</a>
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
<h5>Overzicht relaties van Camping</h5>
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
Camping <a class="link" href="#informatiemodel_imibro_conceptueel_domein_functionele_ruimten_objecttype_camping_generalisatie_recreatiezone" data-md-ref="307078a0-3560-4cd1-928b-8db24d52905a">is specialisatie van</a>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_functionele_ruimten_objecttype_recreatiezone" data-md-ref="1a4d56fe-6c08-418c-8e49-8902e5eecb2c">Recreatiezone</a>
</td>
<td>
Functionele ruimte die in gebruik is voor openlucht recreatie.</td>
</tr>
</tbody>
</table>
</section>

</section>

<section id="informatiemodel_imibro_conceptueel_domein_functionele_ruimten_objecttype_park" data-md-element="d785d951-ba76-4c18-981e-0aa7b7b601fb" data-md-kind="Objecttype">
<h5>Park</h5>

<table style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#Park</td>
</tr>
<tr data-md-field="naam">
<th>Naam</th>
<td>Park</td>
</tr>
<tr data-md-field="herkomst" data-md-detail>
<th>Herkomst</th>
<td>EMSO</td>
</tr>
<tr data-md-field="definitie" data-md-definition>
<th>Definitie</th>
<td>Landschappelijk ingericht terrein, met begroeiing, verharding, water en gebouwen, bedoeld als recreatieve voorziening.</td>
</tr>
<tr data-md-field="herkomstDefinitie" data-md-detail>
<th>Herkomst definitie</th>
<td>EMSO</td>
</tr>
<tr data-md-field="begrip">
<th>Begrip</th>
<td>
<a href="https://definities.geostandaarden.nl/ibro/id/begrip/park">https://definities.geostandaarden.nl/ibro/id/begrip/park</a></td>
</tr>
<tr data-md-field="datumOpname" data-md-detail>
<th>Datum opname</th>
<td>2025-06-30</td>
</tr>
<tbody>
</tbody>
</table>

<section class="notoc">
<h5>Details generalisaties van Park</h5>
<table id="informatiemodel_imibro_conceptueel_domein_functionele_ruimten_objecttype_park_generalisatie_recreatiezone" data-md-element="54cef552-6826-4c9d-b9be-d55023ef25f1" data-md-kind="Generalisatie" style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#Park.generalisatie-Recreatiezone</td>
</tr>
<tr data-md-field="subtype">
<th>Subtype</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_functionele_ruimten_objecttype_park" data-md-ref="d785d951-ba76-4c18-981e-0aa7b7b601fb">Park</a>
</td>
</tr>
<tr data-md-field="supertype">
<th>Supertype</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_functionele_ruimten_objecttype_recreatiezone" data-md-ref="1a4d56fe-6c08-418c-8e49-8902e5eecb2c">Recreatiezone</a>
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
<h5>Overzicht relaties van Park</h5>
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
Park <a class="link" href="#informatiemodel_imibro_conceptueel_domein_functionele_ruimten_objecttype_park_generalisatie_recreatiezone" data-md-ref="54cef552-6826-4c9d-b9be-d55023ef25f1">is specialisatie van</a>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_functionele_ruimten_objecttype_recreatiezone" data-md-ref="1a4d56fe-6c08-418c-8e49-8902e5eecb2c">Recreatiezone</a>
</td>
<td>
Functionele ruimte die in gebruik is voor openlucht recreatie.</td>
</tr>
</tbody>
</table>
</section>

</section>

<section id="informatiemodel_imibro_conceptueel_domein_functionele_ruimten_objecttype_speeltuin" data-md-element="9f3532f9-40b0-4fa8-b5af-d8cd6d89326d" data-md-kind="Objecttype">
<h5>Speeltuin</h5>

<table style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#Speeltuin</td>
</tr>
<tr data-md-field="naam">
<th>Naam</th>
<td>Speeltuin</td>
</tr>
<tr data-md-field="herkomst" data-md-detail>
<th>Herkomst</th>
<td>EMSO</td>
</tr>
<tr data-md-field="definitie" data-md-definition>
<th>Definitie</th>
<td>Geheel van speelwerktuigen, begroeiing, verharding en gebouwen, bedoeld als speelplaats voor kinderen.</td>
</tr>
<tr data-md-field="herkomstDefinitie" data-md-detail>
<th>Herkomst definitie</th>
<td>EMSO</td>
</tr>
<tr data-md-field="begrip">
<th>Begrip</th>
<td>
<a href="https://definities.geostandaarden.nl/ibro/id/begrip/speeltuin">https://definities.geostandaarden.nl/ibro/id/begrip/speeltuin</a></td>
</tr>
<tr data-md-field="datumOpname" data-md-detail>
<th>Datum opname</th>
<td>2025-06-30</td>
</tr>
<tbody>
</tbody>
</table>

<section class="notoc">
<h5>Details generalisaties van Speeltuin</h5>
<table id="informatiemodel_imibro_conceptueel_domein_functionele_ruimten_objecttype_speeltuin_generalisatie_recreatiezone" data-md-element="01a1ac0d-1ed5-4502-b2e7-7e3595909cab" data-md-kind="Generalisatie" style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#Speeltuin.generalisatie-Recreatiezone</td>
</tr>
<tr data-md-field="subtype">
<th>Subtype</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_functionele_ruimten_objecttype_speeltuin" data-md-ref="9f3532f9-40b0-4fa8-b5af-d8cd6d89326d">Speeltuin</a>
</td>
</tr>
<tr data-md-field="supertype">
<th>Supertype</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_functionele_ruimten_objecttype_recreatiezone" data-md-ref="1a4d56fe-6c08-418c-8e49-8902e5eecb2c">Recreatiezone</a>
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
<h5>Overzicht relaties van Speeltuin</h5>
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
Speeltuin <a class="link" href="#informatiemodel_imibro_conceptueel_domein_functionele_ruimten_objecttype_speeltuin_generalisatie_recreatiezone" data-md-ref="01a1ac0d-1ed5-4502-b2e7-7e3595909cab">is specialisatie van</a>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_functionele_ruimten_objecttype_recreatiezone" data-md-ref="1a4d56fe-6c08-418c-8e49-8902e5eecb2c">Recreatiezone</a>
</td>
<td>
Functionele ruimte die in gebruik is voor openlucht recreatie.</td>
</tr>
</tbody>
</table>
</section>

</section>

<section id="informatiemodel_imibro_conceptueel_domein_functionele_ruimten_objecttype_sportterrein" data-md-element="36e72319-3c83-4e75-8694-3ea65f62ba6f" data-md-kind="Objecttype">
<h5>Sportterrein</h5>

<table style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#Sportterrein</td>
</tr>
<tr data-md-field="naam">
<th>Naam</th>
<td>Sportterrein</td>
</tr>
<tr data-md-field="herkomst" data-md-detail>
<th>Herkomst</th>
<td>EMSO</td>
</tr>
<tr data-md-field="definitie" data-md-definition>
<th>Definitie</th>
<td>Geheel van begroeiing, verharding en gebouwen bestemd voor sportbeoefening.</td>
</tr>
<tr data-md-field="herkomstDefinitie" data-md-detail>
<th>Herkomst definitie</th>
<td>EMSO</td>
</tr>
<tr data-md-field="begrip">
<th>Begrip</th>
<td>
<a href="https://definities.geostandaarden.nl/ibro/id/begrip/sportterrein">https://definities.geostandaarden.nl/ibro/id/begrip/sportterrein</a></td>
</tr>
<tr data-md-field="datumOpname" data-md-detail>
<th>Datum opname</th>
<td>2025-06-30</td>
</tr>
<tbody>
</tbody>
</table>

<section class="notoc">
<h5>Details generalisaties van Sportterrein</h5>
<table id="informatiemodel_imibro_conceptueel_domein_functionele_ruimten_objecttype_sportterrein_generalisatie_recreatiezone" data-md-element="9e2a9506-e4f4-4a5e-ad36-abf273cbe121" data-md-kind="Generalisatie" style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#Sportterrein.generalisatie-Recreatiezone</td>
</tr>
<tr data-md-field="subtype">
<th>Subtype</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_functionele_ruimten_objecttype_sportterrein" data-md-ref="36e72319-3c83-4e75-8694-3ea65f62ba6f">Sportterrein</a>
</td>
</tr>
<tr data-md-field="supertype">
<th>Supertype</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_functionele_ruimten_objecttype_recreatiezone" data-md-ref="1a4d56fe-6c08-418c-8e49-8902e5eecb2c">Recreatiezone</a>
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
<h5>Overzicht relaties van Sportterrein</h5>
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
Sportterrein <a class="link" href="#informatiemodel_imibro_conceptueel_domein_functionele_ruimten_objecttype_sportterrein_generalisatie_recreatiezone" data-md-ref="9e2a9506-e4f4-4a5e-ad36-abf273cbe121">is specialisatie van</a>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_functionele_ruimten_objecttype_recreatiezone" data-md-ref="1a4d56fe-6c08-418c-8e49-8902e5eecb2c">Recreatiezone</a>
</td>
<td>
Functionele ruimte die in gebruik is voor openlucht recreatie.</td>
</tr>
</tbody>
</table>
</section>

</section>

<section id="informatiemodel_imibro_conceptueel_domein_functionele_ruimten_objecttype_volkstuin" data-md-element="08229cfb-7aeb-425c-9375-4d89cb38553e" data-md-kind="Objecttype">
<h5>Volkstuin</h5>

<table style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#Volkstuin</td>
</tr>
<tr data-md-field="naam">
<th>Naam</th>
<td>Volkstuin</td>
</tr>
<tr data-md-field="herkomst" data-md-detail>
<th>Herkomst</th>
<td>EMSO</td>
</tr>
<tr data-md-field="definitie" data-md-definition>
<th>Definitie</th>
<td>Geheel van begroeiing, verharding en gebouwen in gebruik als particuliere tuinen die niet bij de woning liggen.</td>
</tr>
<tr data-md-field="herkomstDefinitie" data-md-detail>
<th>Herkomst definitie</th>
<td>EMSO</td>
</tr>
<tr data-md-field="begrip">
<th>Begrip</th>
<td>
<a href="https://definities.geostandaarden.nl/ibro/id/begrip/volkstuin">https://definities.geostandaarden.nl/ibro/id/begrip/volkstuin</a></td>
</tr>
<tr data-md-field="datumOpname" data-md-detail>
<th>Datum opname</th>
<td>2025-06-30</td>
</tr>
<tbody>
</tbody>
</table>

<section class="notoc">
<h5>Details generalisaties van Volkstuin</h5>
<table id="informatiemodel_imibro_conceptueel_domein_functionele_ruimten_objecttype_volkstuin_generalisatie_recreatiezone" data-md-element="a29314d9-8281-4008-8f52-9c666a1fb0db" data-md-kind="Generalisatie" style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#Volkstuin.generalisatie-Recreatiezone</td>
</tr>
<tr data-md-field="subtype">
<th>Subtype</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_functionele_ruimten_objecttype_volkstuin" data-md-ref="08229cfb-7aeb-425c-9375-4d89cb38553e">Volkstuin</a>
</td>
</tr>
<tr data-md-field="supertype">
<th>Supertype</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_functionele_ruimten_objecttype_recreatiezone" data-md-ref="1a4d56fe-6c08-418c-8e49-8902e5eecb2c">Recreatiezone</a>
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
<h5>Overzicht relaties van Volkstuin</h5>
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
Volkstuin <a class="link" href="#informatiemodel_imibro_conceptueel_domein_functionele_ruimten_objecttype_volkstuin_generalisatie_recreatiezone" data-md-ref="a29314d9-8281-4008-8f52-9c666a1fb0db">is specialisatie van</a>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_functionele_ruimten_objecttype_recreatiezone" data-md-ref="1a4d56fe-6c08-418c-8e49-8902e5eecb2c">Recreatiezone</a>
</td>
<td>
Functionele ruimte die in gebruik is voor openlucht recreatie.</td>
</tr>
</tbody>
</table>
</section>

</section>
</section>

<section id="informatiemodel_imibro_conceptueel_domein_functionele_ruimten_objecttype_reducering" data-md-element="e8b0c065-7d5f-48c3-8c4b-c472dd9db46e" data-md-kind="Objecttype">
<h4>Reducering</h4>

<table style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#Reducering</td>
</tr>
<tr data-md-field="naam">
<th>Naam</th>
<td>Reducering</td>
</tr>
<tr data-md-field="herkomst" data-md-detail>
<th>Herkomst</th>
<td>EMSO</td>
</tr>
<tr data-md-field="definitie" data-md-definition>
<th>Definitie</th>
<td>Voorziening om bepaalde effecten van omgevingsfactoren te verminderen.</td>
</tr>
<tr data-md-field="herkomstDefinitie" data-md-detail>
<th>Herkomst definitie</th>
<td>EMSO</td>
</tr>
<tr data-md-field="begrip">
<th>Begrip</th>
<td>
<a href="https://definities.geostandaarden.nl/ibro/id/begrip/reducering">https://definities.geostandaarden.nl/ibro/id/begrip/reducering</a></td>
</tr>
<tr data-md-field="populatie">
<th>Populatie</th>
<td>Het betreft hier de functionele vertaling van de bestaande populatie scheiding type geluidscherm zoals deze is opgenomen in de basisregistratie grootschalige topografie.</td>
</tr>
<tr data-md-field="datumOpname" data-md-detail>
<th>Datum opname</th>
<td>2025-06-30</td>
</tr>
<tbody>
</tbody>
</table>

<section class="notoc">
<h5>Details generalisaties van Reducering</h5>
<table id="informatiemodel_imibro_conceptueel_domein_functionele_ruimten_objecttype_reducering_generalisatie_functionele_ruimte" data-md-element="2ea3b03d-f9ce-4f5d-b914-d3a0a26573d2" data-md-kind="Generalisatie" style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#Reducering.generalisatie-FunctioneleRuimte</td>
</tr>
<tr data-md-field="subtype">
<th>Subtype</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_functionele_ruimten_objecttype_reducering" data-md-ref="e8b0c065-7d5f-48c3-8c4b-c472dd9db46e">Reducering</a>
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
<h5>Overzicht attribuutsoorten van Reducering</h5>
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
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_functionele_ruimten_objecttype_reducering_attribuutsoort_geometrie" data-md-ref="109f4302-23ac-4e81-823f-c4468af5d8d7">geometrie</a>
</td>
<td>
Geometrische representatie van een object.</td>
<td>
<a class="external-link" href="https://geonovum.github.io/iso-19107-datatypen/#global_class_ISO191072003Spatialschema_GM_LineString"> GM_LineString</a>
</td>
<td>
1</td>
</tr>
</tbody>
</table>
</section>

<section class="notoc">
<h5>Overzicht relaties van Reducering</h5>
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
Reducering <a class="link" href="#informatiemodel_imibro_conceptueel_domein_functionele_ruimten_objecttype_reducering_generalisatie_functionele_ruimte" data-md-ref="2ea3b03d-f9ce-4f5d-b914-d3a0a26573d2">is specialisatie van</a>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_kern_objecttype_functionele_ruimte" data-md-ref="ce0b2b12-0d4b-42d7-9301-26d771e0620d">FunctioneleRuimte</a>
</td>
<td>
Ruimte met een specifieke functie.</td>
</tr>
</tbody>
</table>
</section>

<section class="notoc">
<h5>Details attribuutsoorten van Reducering</h5>
<section class="notoc" id="informatiemodel_imibro_conceptueel_domein_functionele_ruimten_objecttype_reducering_attribuutsoort_geometrie" data-md-element="109f4302-23ac-4e81-823f-c4468af5d8d7" data-md-kind="Attribuutsoort">
<h6>geometrie</h6>
<p><strong>Attribuutsoort geometrie van <a class="link" href="#informatiemodel_imibro_conceptueel_domein_functionele_ruimten_objecttype_reducering" data-md-ref="e8b0c065-7d5f-48c3-8c4b-c472dd9db46e">Reducering</a></strong></p><table style="width: 100%">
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
<a class="external-link" href="https://geonovum.github.io/iso-19107-datatypen/#global_class_ISO191072003Spatialschema_GM_LineString"> GM_LineString</a>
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

<section id="informatiemodel_imibro_conceptueel_domein_functionele_ruimten_objecttype_fijnstofreducering" data-md-element="a165fb17-1c41-4354-93a3-b36397e555c4" data-md-kind="Objecttype">
<h5>Fijnstofreducering</h5>

<table style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#Fijnstofreducering</td>
</tr>
<tr data-md-field="naam">
<th>Naam</th>
<td>Fijnstofreducering</td>
</tr>
<tr data-md-field="herkomst" data-md-detail>
<th>Herkomst</th>
<td>EMSO</td>
</tr>
<tr data-md-field="definitie" data-md-definition>
<th>Definitie</th>
<td>Voorziening bedoeld om verspreiding van fijnstof te verminderen.</td>
</tr>
<tr data-md-field="herkomstDefinitie" data-md-detail>
<th>Herkomst definitie</th>
<td>EMSO</td>
</tr>
<tr data-md-field="begrip">
<th>Begrip</th>
<td>
<a href="https://definities.geostandaarden.nl/ibro/id/begrip/fijnstofreducering">https://definities.geostandaarden.nl/ibro/id/begrip/fijnstofreducering</a></td>
</tr>
<tr data-md-field="datumOpname" data-md-detail>
<th>Datum opname</th>
<td>2025-06-30</td>
</tr>
<tbody>
</tbody>
</table>

<section class="notoc">
<h5>Details generalisaties van Fijnstofreducering</h5>
<table id="informatiemodel_imibro_conceptueel_domein_functionele_ruimten_objecttype_fijnstofreducering_generalisatie_reducering" data-md-element="92604277-e269-45a1-b7fa-9ef63ee32137" data-md-kind="Generalisatie" style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#Fijnstofreducering.generalisatie-Reducering</td>
</tr>
<tr data-md-field="subtype">
<th>Subtype</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_functionele_ruimten_objecttype_fijnstofreducering" data-md-ref="a165fb17-1c41-4354-93a3-b36397e555c4">Fijnstofreducering</a>
</td>
</tr>
<tr data-md-field="supertype">
<th>Supertype</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_functionele_ruimten_objecttype_reducering" data-md-ref="e8b0c065-7d5f-48c3-8c4b-c472dd9db46e">Reducering</a>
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
<h5>Overzicht relaties van Fijnstofreducering</h5>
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
Fijnstofreducering <a class="link" href="#informatiemodel_imibro_conceptueel_domein_functionele_ruimten_objecttype_fijnstofreducering_generalisatie_reducering" data-md-ref="92604277-e269-45a1-b7fa-9ef63ee32137">is specialisatie van</a>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_functionele_ruimten_objecttype_reducering" data-md-ref="e8b0c065-7d5f-48c3-8c4b-c472dd9db46e">Reducering</a>
</td>
<td>
Voorziening om bepaalde effecten van omgevingsfactoren te verminderen.</td>
</tr>
</tbody>
</table>
</section>

</section>

<section id="informatiemodel_imibro_conceptueel_domein_functionele_ruimten_objecttype_geluidreducering" data-md-element="6e7dcd0a-d1ec-4365-b7db-d2bc15124821" data-md-kind="Objecttype">
<h5>Geluidreducering</h5>

<table style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#Geluidreducering</td>
</tr>
<tr data-md-field="naam">
<th>Naam</th>
<td>Geluidreducering</td>
</tr>
<tr data-md-field="herkomst" data-md-detail>
<th>Herkomst</th>
<td>EMSO</td>
</tr>
<tr data-md-field="definitie" data-md-definition>
<th>Definitie</th>
<td>Voorziening bedoeld om geluidshinder in de buitenlucht te verminderen.</td>
</tr>
<tr data-md-field="herkomstDefinitie" data-md-detail>
<th>Herkomst definitie</th>
<td>EMSO</td>
</tr>
<tr data-md-field="begrip">
<th>Begrip</th>
<td>
<a href="https://definities.geostandaarden.nl/ibro/id/begrip/geluidreducering">https://definities.geostandaarden.nl/ibro/id/begrip/geluidreducering</a></td>
</tr>
<tr data-md-field="datumOpname" data-md-detail>
<th>Datum opname</th>
<td>2025-06-30</td>
</tr>
<tbody>
</tbody>
</table>

<section class="notoc">
<h5>Details generalisaties van Geluidreducering</h5>
<table id="informatiemodel_imibro_conceptueel_domein_functionele_ruimten_objecttype_geluidreducering_generalisatie_reducering" data-md-element="319663ba-34e1-46c7-ab95-d828c01d2b06" data-md-kind="Generalisatie" style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#Geluidreducering.generalisatie-Reducering</td>
</tr>
<tr data-md-field="subtype">
<th>Subtype</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_functionele_ruimten_objecttype_geluidreducering" data-md-ref="6e7dcd0a-d1ec-4365-b7db-d2bc15124821">Geluidreducering</a>
</td>
</tr>
<tr data-md-field="supertype">
<th>Supertype</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_functionele_ruimten_objecttype_reducering" data-md-ref="e8b0c065-7d5f-48c3-8c4b-c472dd9db46e">Reducering</a>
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
<h5>Overzicht relaties van Geluidreducering</h5>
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
Geluidreducering <a class="link" href="#informatiemodel_imibro_conceptueel_domein_functionele_ruimten_objecttype_geluidreducering_generalisatie_reducering" data-md-ref="319663ba-34e1-46c7-ab95-d828c01d2b06">is specialisatie van</a>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_functionele_ruimten_objecttype_reducering" data-md-ref="e8b0c065-7d5f-48c3-8c4b-c472dd9db46e">Reducering</a>
</td>
<td>
Voorziening om bepaalde effecten van omgevingsfactoren te verminderen.</td>
</tr>
</tbody>
</table>
</section>

</section>
</section>

<section id="informatiemodel_imibro_conceptueel_domein_functionele_ruimten_objecttype_spoorzone" data-md-element="dd2f8d77-f945-4924-8fa4-e661943e9b01" data-md-kind="Objecttype">
<h4>Spoorzone</h4>

<table style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#Spoorzone</td>
</tr>
<tr data-md-field="naam">
<th>Naam</th>
<td>Spoorzone</td>
</tr>
<tr data-md-field="herkomst" data-md-detail>
<th>Herkomst</th>
<td>EMSO</td>
</tr>
<tr data-md-field="definitie" data-md-definition>
<th>Definitie</th>
<td>Functionele ruimte die in gebruik is voor spoorwegen.</td>
</tr>
<tr data-md-field="herkomstDefinitie" data-md-detail>
<th>Herkomst definitie</th>
<td>EMSO</td>
</tr>
<tr data-md-field="begrip">
<th>Begrip</th>
<td>
<a href="https://definities.geostandaarden.nl/ibro/id/begrip/spoorzone">https://definities.geostandaarden.nl/ibro/id/begrip/spoorzone</a></td>
</tr>
<tr data-md-field="populatie">
<th>Populatie</th>
<td>Het betreft hier de bestaande populaties van de verschillende type spoorzones zoals deze zijn opgenomen in de basisregistratie grootschalige topografie.</td>
</tr>
<tr data-md-field="datumOpname" data-md-detail>
<th>Datum opname</th>
<td>2025-06-30</td>
</tr>
<tbody>
</tbody>
</table>

<section class="notoc">
<h5>Details generalisaties van Spoorzone</h5>
<table id="informatiemodel_imibro_conceptueel_domein_functionele_ruimten_objecttype_spoorzone_generalisatie_functionele_ruimte" data-md-element="72092a86-d97f-4166-a5ea-cedf6d4f726c" data-md-kind="Generalisatie" style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#Spoorzone.generalisatie-FunctioneleRuimte</td>
</tr>
<tr data-md-field="subtype">
<th>Subtype</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_functionele_ruimten_objecttype_spoorzone" data-md-ref="dd2f8d77-f945-4924-8fa4-e661943e9b01">Spoorzone</a>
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
<h5>Overzicht attribuutsoorten van Spoorzone</h5>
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
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_functionele_ruimten_objecttype_spoorzone_attribuutsoort_geometrie" data-md-ref="9904ee9f-ec83-4a3a-b4b4-138be14e615b">geometrie</a>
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
<h5>Overzicht relaties van Spoorzone</h5>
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
Spoorzone <a class="link" href="#informatiemodel_imibro_conceptueel_domein_functionele_ruimten_objecttype_spoorzone_generalisatie_functionele_ruimte" data-md-ref="72092a86-d97f-4166-a5ea-cedf6d4f726c">is specialisatie van</a>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_kern_objecttype_functionele_ruimte" data-md-ref="ce0b2b12-0d4b-42d7-9301-26d771e0620d">FunctioneleRuimte</a>
</td>
<td>
Ruimte met een specifieke functie.</td>
</tr>
</tbody>
</table>
</section>

<section class="notoc">
<h5>Details attribuutsoorten van Spoorzone</h5>
<section class="notoc" id="informatiemodel_imibro_conceptueel_domein_functionele_ruimten_objecttype_spoorzone_attribuutsoort_geometrie" data-md-element="9904ee9f-ec83-4a3a-b4b4-138be14e615b" data-md-kind="Attribuutsoort">
<h6>geometrie</h6>
<p><strong>Attribuutsoort geometrie van <a class="link" href="#informatiemodel_imibro_conceptueel_domein_functionele_ruimten_objecttype_spoorzone" data-md-ref="dd2f8d77-f945-4924-8fa4-e661943e9b01">Spoorzone</a></strong></p><table style="width: 100%">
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

<section id="informatiemodel_imibro_conceptueel_domein_functionele_ruimten_objecttype_emplacement" data-md-element="e54c76cc-ddd6-489b-a712-2cc39fe8ec3d" data-md-kind="Objecttype">
<h5>Emplacement</h5>

<table style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#Emplacement</td>
</tr>
<tr data-md-field="naam">
<th>Naam</th>
<td>Emplacement</td>
</tr>
<tr data-md-field="herkomst" data-md-detail>
<th>Herkomst</th>
<td>EMSO</td>
</tr>
<tr data-md-field="definitie" data-md-definition>
<th>Definitie</th>
<td>Totaal aan sporen op een terrein ten behoeve van het rangeren en stallen van treinen.</td>
</tr>
<tr data-md-field="herkomstDefinitie" data-md-detail>
<th>Herkomst definitie</th>
<td>EMSO</td>
</tr>
<tr data-md-field="begrip">
<th>Begrip</th>
<td>
<a href="https://definities.geostandaarden.nl/ibro/id/begrip/emplacement">https://definities.geostandaarden.nl/ibro/id/begrip/emplacement</a></td>
</tr>
<tr data-md-field="datumOpname" data-md-detail>
<th>Datum opname</th>
<td>2025-06-30</td>
</tr>
<tbody>
</tbody>
</table>

<section class="notoc">
<h5>Details generalisaties van Emplacement</h5>
<table id="informatiemodel_imibro_conceptueel_domein_functionele_ruimten_objecttype_emplacement_generalisatie_spoorzone" data-md-element="15fe7a66-a842-4f22-ab7f-e3a897e82e0a" data-md-kind="Generalisatie" style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#Emplacement.generalisatie-Spoorzone</td>
</tr>
<tr data-md-field="subtype">
<th>Subtype</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_functionele_ruimten_objecttype_emplacement" data-md-ref="e54c76cc-ddd6-489b-a712-2cc39fe8ec3d">Emplacement</a>
</td>
</tr>
<tr data-md-field="supertype">
<th>Supertype</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_functionele_ruimten_objecttype_spoorzone" data-md-ref="dd2f8d77-f945-4924-8fa4-e661943e9b01">Spoorzone</a>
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
<h5>Overzicht relaties van Emplacement</h5>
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
Emplacement <a class="link" href="#informatiemodel_imibro_conceptueel_domein_functionele_ruimten_objecttype_emplacement_generalisatie_spoorzone" data-md-ref="15fe7a66-a842-4f22-ab7f-e3a897e82e0a">is specialisatie van</a>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_functionele_ruimten_objecttype_spoorzone" data-md-ref="dd2f8d77-f945-4924-8fa4-e661943e9b01">Spoorzone</a>
</td>
<td>
Functionele ruimte die in gebruik is voor spoorwegen.</td>
</tr>
</tbody>
</table>
</section>

</section>

<section id="informatiemodel_imibro_conceptueel_domein_functionele_ruimten_objecttype_overweg" data-md-element="2c363972-323b-4c99-bb9a-7899f06b4f9e" data-md-kind="Objecttype">
<h5>Overweg</h5>

<table style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#Overweg</td>
</tr>
<tr data-md-field="naam">
<th>Naam</th>
<td>Overweg</td>
</tr>
<tr data-md-field="herkomst" data-md-detail>
<th>Herkomst</th>
<td>EMSO</td>
</tr>
<tr data-md-field="definitie" data-md-definition>
<th>Definitie</th>
<td>Gelijkvloerse kruising van een weg met een (spoor)rails.</td>
</tr>
<tr data-md-field="herkomstDefinitie" data-md-detail>
<th>Herkomst definitie</th>
<td>EMSO</td>
</tr>
<tr data-md-field="begrip">
<th>Begrip</th>
<td>
<a href="https://definities.geostandaarden.nl/ibro/id/begrip/overweg">https://definities.geostandaarden.nl/ibro/id/begrip/overweg</a></td>
</tr>
<tr data-md-field="datumOpname" data-md-detail>
<th>Datum opname</th>
<td>2025-06-30</td>
</tr>
<tbody>
</tbody>
</table>

<section class="notoc">
<h5>Details generalisaties van Overweg</h5>
<table id="informatiemodel_imibro_conceptueel_domein_functionele_ruimten_objecttype_overweg_generalisatie_spoorzone" data-md-element="8f4dd821-1d0a-4737-8e32-dfd9715ed88d" data-md-kind="Generalisatie" style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#Overweg.generalisatie-Spoorzone</td>
</tr>
<tr data-md-field="subtype">
<th>Subtype</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_functionele_ruimten_objecttype_overweg" data-md-ref="2c363972-323b-4c99-bb9a-7899f06b4f9e">Overweg</a>
</td>
</tr>
<tr data-md-field="supertype">
<th>Supertype</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_functionele_ruimten_objecttype_spoorzone" data-md-ref="dd2f8d77-f945-4924-8fa4-e661943e9b01">Spoorzone</a>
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
<h5>Overzicht relaties van Overweg</h5>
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
Overweg <a class="link" href="#informatiemodel_imibro_conceptueel_domein_functionele_ruimten_objecttype_overweg_generalisatie_spoorzone" data-md-ref="8f4dd821-1d0a-4737-8e32-dfd9715ed88d">is specialisatie van</a>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_functionele_ruimten_objecttype_spoorzone" data-md-ref="dd2f8d77-f945-4924-8fa4-e661943e9b01">Spoorzone</a>
</td>
<td>
Functionele ruimte die in gebruik is voor spoorwegen.</td>
</tr>
</tbody>
</table>
</section>

</section>

<section id="informatiemodel_imibro_conceptueel_domein_functionele_ruimten_objecttype_perron" data-md-element="f7474628-2b6c-4369-bbc4-8b30e5ee7a3c" data-md-kind="Objecttype">
<h5>Perron</h5>

<table style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#Perron</td>
</tr>
<tr data-md-field="naam">
<th>Naam</th>
<td>Perron</td>
</tr>
<tr data-md-field="herkomst" data-md-detail>
<th>Herkomst</th>
<td>EMSO</td>
</tr>
<tr data-md-field="definitie" data-md-definition>
<th>Definitie</th>
<td>Verhoogde constructie langs een (spoor)rails voor het in- en uitstappen van passagiers of voor het laden en lossen van goederen.</td>
</tr>
<tr data-md-field="herkomstDefinitie" data-md-detail>
<th>Herkomst definitie</th>
<td>EMSO</td>
</tr>
<tr data-md-field="begrip">
<th>Begrip</th>
<td>
<a href="https://definities.geostandaarden.nl/ibro/id/begrip/perron">https://definities.geostandaarden.nl/ibro/id/begrip/perron</a></td>
</tr>
<tr data-md-field="datumOpname" data-md-detail>
<th>Datum opname</th>
<td>2025-06-30</td>
</tr>
<tbody>
</tbody>
</table>

<section class="notoc">
<h5>Details generalisaties van Perron</h5>
<table id="informatiemodel_imibro_conceptueel_domein_functionele_ruimten_objecttype_perron_generalisatie_spoorzone" data-md-element="d58bd5e1-4ff1-4d39-a12a-c0b1954d2df7" data-md-kind="Generalisatie" style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#Perron.generalisatie-Spoorzone</td>
</tr>
<tr data-md-field="subtype">
<th>Subtype</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_functionele_ruimten_objecttype_perron" data-md-ref="f7474628-2b6c-4369-bbc4-8b30e5ee7a3c">Perron</a>
</td>
</tr>
<tr data-md-field="supertype">
<th>Supertype</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_functionele_ruimten_objecttype_spoorzone" data-md-ref="dd2f8d77-f945-4924-8fa4-e661943e9b01">Spoorzone</a>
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
<h5>Overzicht relaties van Perron</h5>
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
Perron <a class="link" href="#informatiemodel_imibro_conceptueel_domein_functionele_ruimten_objecttype_perron_generalisatie_spoorzone" data-md-ref="d58bd5e1-4ff1-4d39-a12a-c0b1954d2df7">is specialisatie van</a>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_functionele_ruimten_objecttype_spoorzone" data-md-ref="dd2f8d77-f945-4924-8fa4-e661943e9b01">Spoorzone</a>
</td>
<td>
Functionele ruimte die in gebruik is voor spoorwegen.</td>
</tr>
</tbody>
</table>
</section>

</section>

<section id="informatiemodel_imibro_conceptueel_domein_functionele_ruimten_objecttype_spoorbaan" data-md-element="1abce938-bab7-407a-9a10-f7d60b8e719b" data-md-kind="Objecttype">
<h5>Spoorbaan</h5>

<table style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#Spoorbaan</td>
</tr>
<tr data-md-field="naam">
<th>Naam</th>
<td>Spoorbaan</td>
</tr>
<tr data-md-field="herkomst" data-md-detail>
<th>Herkomst</th>
<td>EMSO</td>
</tr>
<tr data-md-field="definitie" data-md-definition>
<th>Definitie</th>
<td>Gebaand gedeelte voor het verkeer over rails.</td>
</tr>
<tr data-md-field="herkomstDefinitie" data-md-detail>
<th>Herkomst definitie</th>
<td>EMSO</td>
</tr>
<tr data-md-field="begrip">
<th>Begrip</th>
<td>
<a href="https://definities.geostandaarden.nl/ibro/id/begrip/spoorbaan">https://definities.geostandaarden.nl/ibro/id/begrip/spoorbaan</a></td>
</tr>
<tr data-md-field="datumOpname" data-md-detail>
<th>Datum opname</th>
<td>2025-06-30</td>
</tr>
<tbody>
</tbody>
</table>

<section class="notoc">
<h5>Details generalisaties van Spoorbaan</h5>
<table id="informatiemodel_imibro_conceptueel_domein_functionele_ruimten_objecttype_spoorbaan_generalisatie_spoorzone" data-md-element="404ebc77-7454-4f94-a974-dcd5d99e302d" data-md-kind="Generalisatie" style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#Spoorbaan.generalisatie-Spoorzone</td>
</tr>
<tr data-md-field="subtype">
<th>Subtype</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_functionele_ruimten_objecttype_spoorbaan" data-md-ref="1abce938-bab7-407a-9a10-f7d60b8e719b">Spoorbaan</a>
</td>
</tr>
<tr data-md-field="supertype">
<th>Supertype</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_functionele_ruimten_objecttype_spoorzone" data-md-ref="dd2f8d77-f945-4924-8fa4-e661943e9b01">Spoorzone</a>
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
<h5>Overzicht relaties van Spoorbaan</h5>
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
Spoorbaan <a class="link" href="#informatiemodel_imibro_conceptueel_domein_functionele_ruimten_objecttype_spoorbaan_generalisatie_spoorzone" data-md-ref="404ebc77-7454-4f94-a974-dcd5d99e302d">is specialisatie van</a>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_functionele_ruimten_objecttype_spoorzone" data-md-ref="dd2f8d77-f945-4924-8fa4-e661943e9b01">Spoorzone</a>
</td>
<td>
Functionele ruimte die in gebruik is voor spoorwegen.</td>
</tr>
</tbody>
</table>
</section>

</section>
</section>

<section id="informatiemodel_imibro_conceptueel_domein_functionele_ruimten_objecttype_verkeerskundig_functionele_zone" data-md-element="d355d5c2-9cd5-41e1-8c11-24fe184cd783" data-md-kind="Objecttype">
<h4>VerkeerskundigFunctioneleZone</h4>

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
<h5>Halteplaats</h5>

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
<h5>Inrit</h5>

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
<h5>Knooppunt</h5>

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
<h5>Overstapplaats</h5>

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
<h5>Parkeerplaats</h5>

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
<h5>Parkeervlak</h5>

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
<h5>Snellaadstation</h5>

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
<h5>Tankstation</h5>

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
<h5>Tolplaats</h5>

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
<h5>Verzorgingsplaats</h5>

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
<h5>Woonerf</h5>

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

<section id="informatiemodel_imibro_conceptueel_domein_functionele_ruimten_objecttype_waterbergingsgebied" data-md-element="ea542f9d-efe5-49dc-978c-a51aa49210e1" data-md-kind="Objecttype">
<h4>Waterbergingsgebied</h4>

<table style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#Waterbergingsgebied</td>
</tr>
<tr data-md-field="naam">
<th>Naam</th>
<td>Waterbergingsgebied</td>
</tr>
<tr data-md-field="herkomst" data-md-detail>
<th>Herkomst</th>
<td>Waterwet</td>
</tr>
<tr data-md-field="definitie" data-md-definition>
<th>Definitie</th>
<td>Gebied, niet zijnde een oppervlaktewaterlichaam of onderdeel daarvan, dat dient ter verruiming van de bergingscapaciteit van een of meer watersystemen.</td>
</tr>
<tr data-md-field="herkomstDefinitie" data-md-detail>
<th>Herkomst definitie</th>
<td>Waterwet</td>
</tr>
<tr data-md-field="toelichting">
<th>Toelichting</th>
<td>Een wadi is een voorbeeld van een waterbergingsgebied.</td>
</tr>
<tr data-md-field="begrip">
<th>Begrip</th>
<td>
<a href="https://definities.geostandaarden.nl/ibro/id/begrip/waterbergingsgebied">https://definities.geostandaarden.nl/ibro/id/begrip/waterbergingsgebied</a></td>
</tr>
<tr data-md-field="datumOpname" data-md-detail>
<th>Datum opname</th>
<td>2025-06-30</td>
</tr>
<tbody>
</tbody>
</table>

<section class="notoc">
<h5>Details generalisaties van Waterbergingsgebied</h5>
<table id="informatiemodel_imibro_conceptueel_domein_functionele_ruimten_objecttype_waterbergingsgebied_generalisatie_functionele_ruimte" data-md-element="546e6e2b-74a6-4f61-bec2-6487033bf30a" data-md-kind="Generalisatie" style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#Waterbergingsgebied.generalisatie-FunctioneleRuimte</td>
</tr>
<tr data-md-field="subtype">
<th>Subtype</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_functionele_ruimten_objecttype_waterbergingsgebied" data-md-ref="ea542f9d-efe5-49dc-978c-a51aa49210e1">Waterbergingsgebied</a>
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
<h5>Overzicht attribuutsoorten van Waterbergingsgebied</h5>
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
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_functionele_ruimten_objecttype_waterbergingsgebied_attribuutsoort_geometrie" data-md-ref="f9b03cbd-a7d2-4f08-b199-378d381152af">geometrie</a>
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
<h5>Overzicht relaties van Waterbergingsgebied</h5>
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
Waterbergingsgebied <a class="link" href="#informatiemodel_imibro_conceptueel_domein_functionele_ruimten_objecttype_waterbergingsgebied_generalisatie_functionele_ruimte" data-md-ref="546e6e2b-74a6-4f61-bec2-6487033bf30a">is specialisatie van</a>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_kern_objecttype_functionele_ruimte" data-md-ref="ce0b2b12-0d4b-42d7-9301-26d771e0620d">FunctioneleRuimte</a>
</td>
<td>
Ruimte met een specifieke functie.</td>
</tr>
</tbody>
</table>
</section>

<section class="notoc">
<h5>Details attribuutsoorten van Waterbergingsgebied</h5>
<section class="notoc" id="informatiemodel_imibro_conceptueel_domein_functionele_ruimten_objecttype_waterbergingsgebied_attribuutsoort_geometrie" data-md-element="f9b03cbd-a7d2-4f08-b199-378d381152af" data-md-kind="Attribuutsoort">
<h6>geometrie</h6>
<p><strong>Attribuutsoort geometrie van <a class="link" href="#informatiemodel_imibro_conceptueel_domein_functionele_ruimten_objecttype_waterbergingsgebied" data-md-ref="ea542f9d-efe5-49dc-978c-a51aa49210e1">Waterbergingsgebied</a></strong></p><table style="width: 100%">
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

</section>

<section id="informatiemodel_imibro_conceptueel_domein_functionele_ruimten_objecttype_wegzone" data-md-element="0e595c39-e8a6-45d3-84f5-ebdfe3cf70ef" data-md-kind="Objecttype">
<h4>Wegzone</h4>

<table style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#Wegzone</td>
</tr>
<tr data-md-field="naam">
<th>Naam</th>
<td>Wegzone</td>
</tr>
<tr data-md-field="herkomst" data-md-detail>
<th>Herkomst</th>
<td>EMSO</td>
</tr>
<tr data-md-field="definitie" data-md-definition>
<th>Definitie</th>
<td>Functionele ruimte die in gebruik is voor weginrichting.</td>
</tr>
<tr data-md-field="herkomstDefinitie" data-md-detail>
<th>Herkomst definitie</th>
<td>EMSO</td>
</tr>
<tr data-md-field="begrip">
<th>Begrip</th>
<td>
<a href="https://definities.geostandaarden.nl/ibro/id/begrip/wegzone">https://definities.geostandaarden.nl/ibro/id/begrip/wegzone</a></td>
</tr>
<tr data-md-field="populatie">
<th>Populatie</th>
<td>Het betreft hier de bestaande populaties van de verschillende type wegzones zoals deze zijn opgenomen in de basisregistratie grootschalige topografie.</td>
</tr>
<tr data-md-field="datumOpname" data-md-detail>
<th>Datum opname</th>
<td>2025-06-30</td>
</tr>
<tbody>
</tbody>
</table>

<section class="notoc">
<h5>Details generalisaties van Wegzone</h5>
<table id="informatiemodel_imibro_conceptueel_domein_functionele_ruimten_objecttype_wegzone_generalisatie_functionele_ruimte" data-md-element="88cd8ba1-c9b6-4525-9653-e3ae8bfc11a3" data-md-kind="Generalisatie" style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#Wegzone.generalisatie-FunctioneleRuimte</td>
</tr>
<tr data-md-field="subtype">
<th>Subtype</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_functionele_ruimten_objecttype_wegzone" data-md-ref="0e595c39-e8a6-45d3-84f5-ebdfe3cf70ef">Wegzone</a>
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
<h5>Overzicht attribuutsoorten van Wegzone</h5>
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
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_functionele_ruimten_objecttype_wegzone_attribuutsoort_geometrie" data-md-ref="1ed9a0e2-b8ee-4330-b27f-3715eea74a75">geometrie</a>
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
<h5>Overzicht relaties van Wegzone</h5>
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
Wegzone <a class="link" href="#informatiemodel_imibro_conceptueel_domein_functionele_ruimten_objecttype_wegzone_generalisatie_functionele_ruimte" data-md-ref="88cd8ba1-c9b6-4525-9653-e3ae8bfc11a3">is specialisatie van</a>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_kern_objecttype_functionele_ruimte" data-md-ref="ce0b2b12-0d4b-42d7-9301-26d771e0620d">FunctioneleRuimte</a>
</td>
<td>
Ruimte met een specifieke functie.</td>
</tr>
</tbody>
</table>
</section>

<section class="notoc">
<h5>Details attribuutsoorten van Wegzone</h5>
<section class="notoc" id="informatiemodel_imibro_conceptueel_domein_functionele_ruimten_objecttype_wegzone_attribuutsoort_geometrie" data-md-element="1ed9a0e2-b8ee-4330-b27f-3715eea74a75" data-md-kind="Attribuutsoort">
<h6>geometrie</h6>
<p><strong>Attribuutsoort geometrie van <a class="link" href="#informatiemodel_imibro_conceptueel_domein_functionele_ruimten_objecttype_wegzone" data-md-ref="0e595c39-e8a6-45d3-84f5-ebdfe3cf70ef">Wegzone</a></strong></p><table style="width: 100%">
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

<section id="informatiemodel_imibro_conceptueel_domein_functionele_ruimten_objecttype_berm" data-md-element="fe74836c-3629-49c8-9c96-1c5cb5b3520b" data-md-kind="Objecttype">
<h5>Berm</h5>

<table style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#Berm</td>
</tr>
<tr data-md-field="naam">
<th>Naam</th>
<td>Berm</td>
</tr>
<tr data-md-field="herkomst" data-md-detail>
<th>Herkomst</th>
<td>EMSO</td>
</tr>
<tr data-md-field="definitie" data-md-definition>
<th>Definitie</th>
<td>Strook grond langs een weg of spoorweg bedoeld voor het uitwijken van voertuigen, het scheiden van verkeerstromen, het plaatsen van verkeersondersteunend meubiliar, afwatering en/of het verbinden van zones met ecologische infrastructurele waarden.</td>
</tr>
<tr data-md-field="herkomstDefinitie" data-md-detail>
<th>Herkomst definitie</th>
<td>EMSO</td>
</tr>
<tr data-md-field="begrip">
<th>Begrip</th>
<td>
<a href="https://definities.geostandaarden.nl/ibro/id/begrip/berm">https://definities.geostandaarden.nl/ibro/id/begrip/berm</a></td>
</tr>
<tr data-md-field="datumOpname" data-md-detail>
<th>Datum opname</th>
<td>2025-06-30</td>
</tr>
<tbody>
</tbody>
</table>

<section class="notoc">
<h5>Details generalisaties van Berm</h5>
<table id="informatiemodel_imibro_conceptueel_domein_functionele_ruimten_objecttype_berm_generalisatie_wegzone" data-md-element="0bbfdb4b-5171-4ce3-9c8b-0d010cd9a367" data-md-kind="Generalisatie" style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#Berm.generalisatie-Wegzone</td>
</tr>
<tr data-md-field="subtype">
<th>Subtype</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_functionele_ruimten_objecttype_berm" data-md-ref="fe74836c-3629-49c8-9c96-1c5cb5b3520b">Berm</a>
</td>
</tr>
<tr data-md-field="supertype">
<th>Supertype</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_functionele_ruimten_objecttype_wegzone" data-md-ref="0e595c39-e8a6-45d3-84f5-ebdfe3cf70ef">Wegzone</a>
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
<h5>Overzicht relaties van Berm</h5>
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
Berm <a class="link" href="#informatiemodel_imibro_conceptueel_domein_functionele_ruimten_objecttype_berm_generalisatie_wegzone" data-md-ref="0bbfdb4b-5171-4ce3-9c8b-0d010cd9a367">is specialisatie van</a>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_functionele_ruimten_objecttype_wegzone" data-md-ref="0e595c39-e8a6-45d3-84f5-ebdfe3cf70ef">Wegzone</a>
</td>
<td>
Functionele ruimte die in gebruik is voor weginrichting.</td>
</tr>
</tbody>
</table>
</section>

</section>

<section id="informatiemodel_imibro_conceptueel_domein_functionele_ruimten_objecttype_verkeersdrempel" data-md-element="4b126a21-2273-41a0-982a-61be3626875e" data-md-kind="Objecttype">
<h5>Verkeersdrempel</h5>

<table style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#Verkeersdrempel</td>
</tr>
<tr data-md-field="naam">
<th>Naam</th>
<td>Verkeersdrempel</td>
</tr>
<tr data-md-field="herkomst" data-md-detail>
<th>Herkomst</th>
<td>EMSO</td>
</tr>
<tr data-md-field="definitie" data-md-definition>
<th>Definitie</th>
<td>Verhoging in een regionale rijbaan, bedoeld om het gemotoriseerde verkeer met een lage snelheid te laten rijden.</td>
</tr>
<tr data-md-field="herkomstDefinitie" data-md-detail>
<th>Herkomst definitie</th>
<td>EMSO</td>
</tr>
<tr data-md-field="begrip">
<th>Begrip</th>
<td>
<a href="https://definities.geostandaarden.nl/ibro/id/begrip/verkeersdrempel">https://definities.geostandaarden.nl/ibro/id/begrip/verkeersdrempel</a></td>
</tr>
<tr data-md-field="datumOpname" data-md-detail>
<th>Datum opname</th>
<td>2025-06-30</td>
</tr>
<tbody>
</tbody>
</table>

<section class="notoc">
<h5>Details generalisaties van Verkeersdrempel</h5>
<table id="informatiemodel_imibro_conceptueel_domein_functionele_ruimten_objecttype_verkeersdrempel_generalisatie_wegzone" data-md-element="7ad2a2bf-a903-41a3-8ed6-bf018f78a245" data-md-kind="Generalisatie" style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#Verkeersdrempel.generalisatie-Wegzone</td>
</tr>
<tr data-md-field="subtype">
<th>Subtype</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_functionele_ruimten_objecttype_verkeersdrempel" data-md-ref="4b126a21-2273-41a0-982a-61be3626875e">Verkeersdrempel</a>
</td>
</tr>
<tr data-md-field="supertype">
<th>Supertype</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_functionele_ruimten_objecttype_wegzone" data-md-ref="0e595c39-e8a6-45d3-84f5-ebdfe3cf70ef">Wegzone</a>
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
<h5>Overzicht relaties van Verkeersdrempel</h5>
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
Verkeersdrempel <a class="link" href="#informatiemodel_imibro_conceptueel_domein_functionele_ruimten_objecttype_verkeersdrempel_generalisatie_wegzone" data-md-ref="7ad2a2bf-a903-41a3-8ed6-bf018f78a245">is specialisatie van</a>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_functionele_ruimten_objecttype_wegzone" data-md-ref="0e595c39-e8a6-45d3-84f5-ebdfe3cf70ef">Wegzone</a>
</td>
<td>
Functionele ruimte die in gebruik is voor weginrichting.</td>
</tr>
</tbody>
</table>
</section>

</section>

<section id="informatiemodel_imibro_conceptueel_domein_functionele_ruimten_objecttype_verkeerseiland" data-md-element="7b21e7fa-66f0-402e-bb23-6bd542358d15" data-md-kind="Objecttype">
<h5>Verkeerseiland</h5>

<table style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#Verkeerseiland</td>
</tr>
<tr data-md-field="naam">
<th>Naam</th>
<td>Verkeerseiland</td>
</tr>
<tr data-md-field="herkomst" data-md-detail>
<th>Herkomst</th>
<td>EMSO</td>
</tr>
<tr data-md-field="definitie" data-md-definition>
<th>Definitie</th>
<td>Weggedeelte van beperkte omvang, uitgevoerd als een verhoging of wegmarkering, dat wordt omsloten door rijbanen of rijstroken en als doel heeft verkeersstromen te scheiden.</td>
</tr>
<tr data-md-field="herkomstDefinitie" data-md-detail>
<th>Herkomst definitie</th>
<td>EMSO</td>
</tr>
<tr data-md-field="begrip">
<th>Begrip</th>
<td>
<a href="https://definities.geostandaarden.nl/ibro/id/begrip/verkeerseiland">https://definities.geostandaarden.nl/ibro/id/begrip/verkeerseiland</a></td>
</tr>
<tr data-md-field="datumOpname" data-md-detail>
<th>Datum opname</th>
<td>2025-06-30</td>
</tr>
<tbody>
</tbody>
</table>

<section class="notoc">
<h5>Details generalisaties van Verkeerseiland</h5>
<table id="informatiemodel_imibro_conceptueel_domein_functionele_ruimten_objecttype_verkeerseiland_generalisatie_wegzone" data-md-element="f54f9e0d-2309-40b3-b58a-24d667be0cf0" data-md-kind="Generalisatie" style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#Verkeerseiland.generalisatie-Wegzone</td>
</tr>
<tr data-md-field="subtype">
<th>Subtype</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_functionele_ruimten_objecttype_verkeerseiland" data-md-ref="7b21e7fa-66f0-402e-bb23-6bd542358d15">Verkeerseiland</a>
</td>
</tr>
<tr data-md-field="supertype">
<th>Supertype</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_functionele_ruimten_objecttype_wegzone" data-md-ref="0e595c39-e8a6-45d3-84f5-ebdfe3cf70ef">Wegzone</a>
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
<h5>Overzicht relaties van Verkeerseiland</h5>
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
Verkeerseiland <a class="link" href="#informatiemodel_imibro_conceptueel_domein_functionele_ruimten_objecttype_verkeerseiland_generalisatie_wegzone" data-md-ref="f54f9e0d-2309-40b3-b58a-24d667be0cf0">is specialisatie van</a>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_functionele_ruimten_objecttype_wegzone" data-md-ref="0e595c39-e8a6-45d3-84f5-ebdfe3cf70ef">Wegzone</a>
</td>
<td>
Functionele ruimte die in gebruik is voor weginrichting.</td>
</tr>
</tbody>
</table>
</section>

</section>

<section id="informatiemodel_imibro_conceptueel_domein_functionele_ruimten_objecttype_wildrooster" data-md-element="6899bc28-1a64-497b-b1a9-d188390527e3" data-md-kind="Objecttype">
<h5>Wildrooster</h5>

<table style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#Wildrooster</td>
</tr>
<tr data-md-field="naam">
<th>Naam</th>
<td>Wildrooster</td>
</tr>
<tr data-md-field="herkomst" data-md-detail>
<th>Herkomst</th>
<td>EMSO</td>
</tr>
<tr data-md-field="definitie" data-md-definition>
<th>Definitie</th>
<td>Horizontaal raamwerk dat dient om wild de doorgang te beletten.</td>
</tr>
<tr data-md-field="herkomstDefinitie" data-md-detail>
<th>Herkomst definitie</th>
<td>EMSO</td>
</tr>
<tr data-md-field="begrip">
<th>Begrip</th>
<td>
<a href="https://definities.geostandaarden.nl/ibro/id/begrip/wildrooster">https://definities.geostandaarden.nl/ibro/id/begrip/wildrooster</a></td>
</tr>
<tr data-md-field="datumOpname" data-md-detail>
<th>Datum opname</th>
<td>2025-06-30</td>
</tr>
<tbody>
</tbody>
</table>

<section class="notoc">
<h5>Details generalisaties van Wildrooster</h5>
<table id="informatiemodel_imibro_conceptueel_domein_functionele_ruimten_objecttype_wildrooster_generalisatie_wegzone" data-md-element="a8f80b28-f854-46cd-9b0b-497cedfc7875" data-md-kind="Generalisatie" style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#Wildrooster.generalisatie-Wegzone</td>
</tr>
<tr data-md-field="subtype">
<th>Subtype</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_functionele_ruimten_objecttype_wildrooster" data-md-ref="6899bc28-1a64-497b-b1a9-d188390527e3">Wildrooster</a>
</td>
</tr>
<tr data-md-field="supertype">
<th>Supertype</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_functionele_ruimten_objecttype_wegzone" data-md-ref="0e595c39-e8a6-45d3-84f5-ebdfe3cf70ef">Wegzone</a>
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
<h5>Overzicht relaties van Wildrooster</h5>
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
Wildrooster <a class="link" href="#informatiemodel_imibro_conceptueel_domein_functionele_ruimten_objecttype_wildrooster_generalisatie_wegzone" data-md-ref="a8f80b28-f854-46cd-9b0b-497cedfc7875">is specialisatie van</a>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_functionele_ruimten_objecttype_wegzone" data-md-ref="0e595c39-e8a6-45d3-84f5-ebdfe3cf70ef">Wegzone</a>
</td>
<td>
Functionele ruimte die in gebruik is voor weginrichting.</td>
</tr>
</tbody>
</table>
</section>

</section>
</section>

### Keuzen tussen relatiedoelen

<h4 id="informatiemodel_imibro_conceptueel_domein_functionele_ruimten_keuze_relatiedoel__kering_of_afscheiding" data-md-element="28faa21f-bbca-45f2-9bae-1964de0063fa" data-md-kind="Keuze[Relatiedoel]">KeringOfAfscheiding</h4>

<table style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#KeringOfAfscheiding</td>
</tr>
<tr data-md-field="naam">
<th>Naam</th>
<td>KeringOfAfscheiding</td>
</tr>
<tr data-md-field="alias">
<th>Alias</th>
<td>Kering of afscheiding</td>
</tr>
<tr data-md-field="herkomst" data-md-detail>
<th>Herkomst</th>
<td>EMSO</td>
</tr>
<tr data-md-field="definitie" data-md-definition>
<th>Definitie</th>
<td>Keuze uit een kering of een afscheiding.</td>
</tr>
<tr data-md-field="herkomstDefinitie" data-md-detail>
<th>Herkomst definitie</th>
<td>EMSO</td>
</tr>
<tr data-md-field="datumOpname" data-md-detail>
<th>Datum opname</th>
<td>2025-06-30</td>
</tr>
<tbody>
</tbody>
</table>

<section class="notoc">
<h5>Overzicht relatiedoelkeuzen van KeringOfAfscheiding</h5>
<table data-md-summary style="width: 100%">
<colgroup style="width: 50%"></colgroup>
<tbody>
<tr>
  <th>Datatype</th>
</tr>
<tr>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_functionele_ruimten_objecttype_kering" data-md-ref="c7b7b36a-f176-4a70-be4d-dadf752ea442">Kering</a>
</td>
<tr>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_functionele_ruimten_objecttype_afscheiding" data-md-ref="435b1ff2-6865-4bec-aaab-c3d7fb178311">Afscheiding</a>
</td>
</tbody>
</table>
</section>
