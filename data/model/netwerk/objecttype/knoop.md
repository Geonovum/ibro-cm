<section id="informatiemodel_imibro_conceptueel_domein_netwerk_objecttype_knoop" data-md-element="f3a6c8a3-cdfd-46e4-89e5-2d86b44e1a42" data-md-kind="Objecttype">
<h2>Knoop</h2>

<table style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#Knoop</td>
</tr>
<tr data-md-field="naam">
<th>Naam</th>
<td>Knoop</td>
</tr>
<tr data-md-field="herkomst" data-md-detail>
<th>Herkomst</th>
<td>D2.10.1 INSPIRE Data Specifications – Base Models – Generic Network Model</td>
</tr>
<tr data-md-field="definitie" data-md-definition>
<th>Definitie</th>
<td>Vertegenwoordigt een belangrijke positie in het netwerk die altijd voorkomt aan het begin of het einde van een verbinding.</td>
</tr>
<tr data-md-field="herkomstDefinitie" data-md-detail>
<th>Herkomst definitie</th>
<td>D2.10.1 INSPIRE Data Specifications – Base Models – Generic Network Model</td>
</tr>
<tr data-md-field="begrip">
<th>Begrip</th>
<td>
<a href="https://definities.geostandaarden.nl/ibro/id/begrip/knoop">https://definities.geostandaarden.nl/ibro/id/begrip/knoop</a></td>
</tr>
<tr data-md-field="datumOpname" data-md-detail>
<th>Datum opname</th>
<td>2025-06-30</td>
</tr>
<tbody>
</tbody>
</table>

<section class="notoc">
<h5>Details generalisaties van Knoop</h5>
<table id="informatiemodel_imibro_conceptueel_domein_netwerk_objecttype_knoop_generalisatie_netwerkelement" data-md-element="7a392d1d-6d60-41bb-997a-36a72afc28ae" data-md-kind="Generalisatie" style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#Knoop.generalisatie-Netwerkelement</td>
</tr>
<tr data-md-field="subtype">
<th>Subtype</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_netwerk_objecttype_knoop" data-md-ref="f3a6c8a3-cdfd-46e4-89e5-2d86b44e1a42">Knoop</a>
</td>
</tr>
<tr data-md-field="supertype">
<th>Supertype</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_netwerk_objecttype_netwerkelement" data-md-ref="4afa6324-a113-439d-8421-c23aa19eae00">Netwerkelement</a>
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
<table id="informatiemodel_imibro_conceptueel_domein_netwerk_objecttype_knoop_generalisatie_node" data-md-element="2feb7b28-344b-4572-b619-3e289092dc31" data-md-kind="Generalisatie" style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#Knoop.generalisatie-Node</td>
</tr>
<tr data-md-field="subtype">
<th>Subtype</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_netwerk_objecttype_knoop" data-md-ref="f3a6c8a3-cdfd-46e4-89e5-2d86b44e1a42">Knoop</a>
</td>
</tr>
<tr data-md-field="supertype">
<th>Supertype</th>
<td>
<a class="link" href="#extern_inspire_generic_network_model_objecttype_node" data-md-ref="d20043a0-0496-44d0-a64c-5fd0cca11592">Node</a>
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
<h5>Overzicht attribuutsoorten van Knoop</h5>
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
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_netwerk_objecttype_knoop_attribuutsoort_geometrie" data-md-ref="5e2821f7-54c4-4deb-bc7c-97c187b3444d">geometrie</a>
</td>
<td>
Geometrische representatie van een object.</td>
<td>
<a class="external-link" href="https://geonovum.github.io/iso-19107-datatypen/#global_class_ISO191072003Spatialschema_GM_Point"> GM_Point</a>
</td>
<td>
1</td>
</tr>
</tbody>
</table>
</section>

<section class="notoc">
<h5>Overzicht relaties van Knoop</h5>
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
Knoop <a class="link" href="#informatiemodel_imibro_conceptueel_domein_netwerk_objecttype_knoop_relatiesoort_inkomende_verbinding" data-md-ref="f0f793e5-256e-4847-95e9-655b5504ae64">inkomendeVerbinding</a>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_netwerk_objecttype_verbinding" data-md-ref="04e8069a-2dfb-4a07-8fd0-e7f98be065f2">Verbinding</a>
[ 0..* ]
</td>
<td>
De verbindingen die de knoop binnenkomen.</td>
</tr>
<tr>
<td>
Knoop <a class="link" href="#informatiemodel_imibro_conceptueel_domein_netwerk_objecttype_knoop_relatiesoort_uitgaande_verbinding" data-md-ref="563fb378-87c8-4b4a-ab56-cd07134b9cfe">uitgaandeVerbinding</a>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_netwerk_objecttype_verbinding" data-md-ref="04e8069a-2dfb-4a07-8fd0-e7f98be065f2">Verbinding</a>
[ 0..* ]
</td>
<td>
De verbindingen die de knoop verlaten.</td>
</tr>
<tr>
<td>
Knoop <a class="link" href="#informatiemodel_imibro_conceptueel_domein_netwerk_objecttype_knoop_generalisatie_netwerkelement" data-md-ref="7a392d1d-6d60-41bb-997a-36a72afc28ae">is specialisatie van</a>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_netwerk_objecttype_netwerkelement" data-md-ref="4afa6324-a113-439d-8421-c23aa19eae00">Netwerkelement</a>
</td>
<td>
Een element in een netwerk. Elk element in een netwerk biedt een functie die van belang is in het netwerk.</td>
</tr>
<tr>
<td>
Knoop <a class="link" href="#informatiemodel_imibro_conceptueel_domein_netwerk_objecttype_knoop_generalisatie_node" data-md-ref="2feb7b28-344b-4572-b619-3e289092dc31">is specialisatie van</a>
<a class="link" href="#extern_inspire_generic_network_model_objecttype_node" data-md-ref="d20043a0-0496-44d0-a64c-5fd0cca11592">Node</a>
</td>
<td>
Represents a significant position in the network that always occurs at the beginning or the end of a link.</td>
</tr>
</tbody>
</table>
</section>

<section class="notoc">
<h5>Details attribuutsoorten van Knoop</h5>
<section class="notoc" id="informatiemodel_imibro_conceptueel_domein_netwerk_objecttype_knoop_attribuutsoort_geometrie" data-md-element="5e2821f7-54c4-4deb-bc7c-97c187b3444d" data-md-kind="Attribuutsoort">
<h6>geometrie</h6>
<p><strong>Attribuutsoort geometrie van <a class="link" href="#informatiemodel_imibro_conceptueel_domein_netwerk_objecttype_knoop" data-md-ref="f3a6c8a3-cdfd-46e4-89e5-2d86b44e1a42">Knoop</a></strong></p><table style="width: 100%">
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
<td>D2.10.1 INSPIRE Data Specifications – Base Models – Generic Network Model</td>
</tr>
<tr data-md-field="definitie" data-md-definition>
<th>Definitie</th>
<td>Geometrische representatie van een object.</td>
</tr>
<tr data-md-field="herkomstDefinitie" data-md-detail>
<th>Herkomst definitie</th>
<td>D2.10.1 INSPIRE Data Specifications – Base Models – Generic Network Model</td>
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
<a class="external-link" href="https://geonovum.github.io/iso-19107-datatypen/#global_class_ISO191072003Spatialschema_GM_Point"> GM_Point</a>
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

<section class="notoc">
<h5>Details Relatiesoorten van Knoop</h5>
<section class="notoc" id="informatiemodel_imibro_conceptueel_domein_netwerk_objecttype_knoop_relatiesoort_inkomende_verbinding" data-md-element="f0f793e5-256e-4847-95e9-655b5504ae64" data-md-kind="Relatiesoort">
<h6>inkomendeVerbinding</h6>
<p><strong>Relatiesoort inkomendeVerbinding van <a class="link" href="#informatiemodel_imibro_conceptueel_domein_netwerk_objecttype_knoop" data-md-ref="f3a6c8a3-cdfd-46e4-89e5-2d86b44e1a42">Knoop</a></strong></p><table style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#inkomendeVerbinding</td>
</tr>
<tr data-md-field="naam">
<th>Naam</th>
<td>inkomendeVerbinding</td>
</tr>
<tr data-md-field="alias">
<th>Alias</th>
<td>inkomende verbinding</td>
</tr>
<tr data-md-field="herkomst" data-md-detail>
<th>Herkomst</th>
<td>D2.10.1 INSPIRE Data Specifications – Base Models – Generic Network Model</td>
</tr>
<tr data-md-field="definitie" data-md-definition>
<th>Definitie</th>
<td>De verbindingen die de knoop binnenkomen.</td>
</tr>
<tr data-md-field="herkomstDefinitie" data-md-detail>
<th>Herkomst definitie</th>
<td>D2.10.1 INSPIRE Data Specifications – Base Models – Generic Network Model</td>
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
<td>0..*</td>
</tr>
<tr data-md-field="kardinaliteitRelatieBron">
<th>Kardinaliteit relatie bron</th>
<td>0..1</td>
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
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_netwerk_objecttype_knoop" data-md-ref="f3a6c8a3-cdfd-46e4-89e5-2d86b44e1a42">Knoop</a>
</td>
</tr>
<tr data-md-field="doel">
<th>Doel</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_netwerk_objecttype_verbinding" data-md-ref="04e8069a-2dfb-4a07-8fd0-e7f98be065f2">Verbinding</a>
</td>
</tr>
<tbody>
</tbody>
</table>
</section>
<section class="notoc" id="informatiemodel_imibro_conceptueel_domein_netwerk_objecttype_knoop_relatiesoort_uitgaande_verbinding" data-md-element="563fb378-87c8-4b4a-ab56-cd07134b9cfe" data-md-kind="Relatiesoort">
<h6>uitgaandeVerbinding</h6>
<p><strong>Relatiesoort uitgaandeVerbinding van <a class="link" href="#informatiemodel_imibro_conceptueel_domein_netwerk_objecttype_knoop" data-md-ref="f3a6c8a3-cdfd-46e4-89e5-2d86b44e1a42">Knoop</a></strong></p><table style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#uitgaandeVerbinding</td>
</tr>
<tr data-md-field="naam">
<th>Naam</th>
<td>uitgaandeVerbinding</td>
</tr>
<tr data-md-field="alias">
<th>Alias</th>
<td>uitgaande verbinding</td>
</tr>
<tr data-md-field="herkomst" data-md-detail>
<th>Herkomst</th>
<td>D2.10.1 INSPIRE Data Specifications – Base Models – Generic Network Model</td>
</tr>
<tr data-md-field="definitie" data-md-definition>
<th>Definitie</th>
<td>De verbindingen die de knoop verlaten.</td>
</tr>
<tr data-md-field="herkomstDefinitie" data-md-detail>
<th>Herkomst definitie</th>
<td>D2.10.1 INSPIRE Data Specifications – Base Models – Generic Network Model</td>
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
<td>0..*</td>
</tr>
<tr data-md-field="kardinaliteitRelatieBron">
<th>Kardinaliteit relatie bron</th>
<td>0..1</td>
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
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_netwerk_objecttype_knoop" data-md-ref="f3a6c8a3-cdfd-46e4-89e5-2d86b44e1a42">Knoop</a>
</td>
</tr>
<tr data-md-field="doel">
<th>Doel</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_netwerk_objecttype_verbinding" data-md-ref="04e8069a-2dfb-4a07-8fd0-e7f98be065f2">Verbinding</a>
</td>
</tr>
<tbody>
</tbody>
</table>
</section>
</section>

</section>
