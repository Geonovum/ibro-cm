<h2 id="informatiemodel_imibro_conceptueel_domein_gebruikzonetypen" data-md-element="3e8fc975-6fe0-450e-92f4-00d519277348" data-md-kind="Domein">Domein Gebruikzonetypen</h2>

<figure data-md-diagram="bce43342-072f-4e69-92c2-32efa732e866">
<div data-include="data/model/gebruikzonetypen/package-view.svg" data-include-format="html"><img src="data/model/gebruikzonetypen/package-view.png" alt="Domein Gebruikzonetypen" loading="lazy"></div>
<figcaption>Domein Gebruikzonetypen</figcaption>
</figure>

### Objecttypen

<section id="informatiemodel_imibro_conceptueel_domein_gebruikzonetypen_objecttype_agrarisch_bedrijf" data-md-element="20b44ba1-f1bd-4e66-96bc-6cb9255a8910" data-md-kind="Objecttype">
<h4>AgrarischBedrijf</h4>

<table style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#AgrarischBedrijf</td>
</tr>
<tr data-md-field="naam">
<th>Naam</th>
<td>AgrarischBedrijf</td>
</tr>
<tr data-md-field="herkomst" data-md-detail>
<th>Herkomst</th>
<td>EMSO</td>
</tr>
<tr data-md-field="definitie" data-md-definition>
<th>Definitie</th>
<td>Bedrijfsmatige activiteiten gericht op het voortbrengen van producten door middel van het telen van gewassen of het houden van vee.</td>
</tr>
<tr data-md-field="herkomstDefinitie" data-md-detail>
<th>Herkomst definitie</th>
<td>EMSO</td>
</tr>
<tr data-md-field="begrip">
<th>Begrip</th>
<td>
<a href="https://definities.geostandaarden.nl/ibro/id/begrip/agrarisch_bedrijf">https://definities.geostandaarden.nl/ibro/id/begrip/agrarisch_bedrijf</a></td>
</tr>
<tr data-md-field="datumOpname" data-md-detail>
<th>Datum opname</th>
<td>2025-06-30</td>
</tr>
<tbody>
</tbody>
</table>

<section class="notoc">
<h5>Details generalisaties van AgrarischBedrijf</h5>
<table id="informatiemodel_imibro_conceptueel_domein_gebruikzonetypen_objecttype_agrarisch_bedrijf_generalisatie_gebruikzone" data-md-element="d4d07830-bddc-4a2a-8eda-5e04f86763da" data-md-kind="Generalisatie" style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#AgrarischBedrijf.generalisatie-Gebruikzone</td>
</tr>
<tr data-md-field="subtype">
<th>Subtype</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_gebruikzonetypen_objecttype_agrarisch_bedrijf" data-md-ref="20b44ba1-f1bd-4e66-96bc-6cb9255a8910">AgrarischBedrijf</a>
</td>
</tr>
<tr data-md-field="supertype">
<th>Supertype</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_gebouwen_objecttype_gebruikzone" data-md-ref="7dc89991-6592-4ca2-9005-5c389200857e">Gebruikzone</a>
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
<h5>Overzicht relaties van AgrarischBedrijf</h5>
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
AgrarischBedrijf <a class="link" href="#informatiemodel_imibro_conceptueel_domein_gebruikzonetypen_objecttype_agrarisch_bedrijf_generalisatie_gebruikzone" data-md-ref="d4d07830-bddc-4a2a-8eda-5e04f86763da">is specialisatie van</a>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_gebouwen_objecttype_gebruikzone" data-md-ref="7dc89991-6592-4ca2-9005-5c389200857e">Gebruikzone</a>
</td>
<td>
De grootst mogelijke clustering van (aaneengesloten) ruimten en op dezelfde bouwlaag binnen een Pand (inclusief Panddelen), waarvoor geldt dat deze deel uit maakt van een zelfstandige eenheid van gebruik.</td>
</tr>
</tbody>
</table>
</section>

<section id="informatiemodel_imibro_conceptueel_domein_gebruikzonetypen_objecttype_akkerbouw" data-md-element="eed8f496-5240-4004-88ae-58712fcaed90" data-md-kind="Objecttype">
<h5>Akkerbouw</h5>

<table style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#Akkerbouw</td>
</tr>
<tr data-md-field="naam">
<th>Naam</th>
<td>Akkerbouw</td>
</tr>
<tr data-md-field="herkomst" data-md-detail>
<th>Herkomst</th>
<td>EMSO</td>
</tr>
<tr data-md-field="definitie" data-md-definition>
<th>Definitie</th>
<td>Economische activiteiten waarbij het natuurlijke milieu wordt aangepast ten behoeve van de productie van planten voor menselijk of dierlijk gebruik.</td>
</tr>
<tr data-md-field="herkomstDefinitie" data-md-detail>
<th>Herkomst definitie</th>
<td>EMSO</td>
</tr>
<tr data-md-field="begrip">
<th>Begrip</th>
<td>
<a href="https://definities.geostandaarden.nl/ibro/id/begrip/akkerbouw">https://definities.geostandaarden.nl/ibro/id/begrip/akkerbouw</a></td>
</tr>
<tr data-md-field="datumOpname" data-md-detail>
<th>Datum opname</th>
<td>2025-06-30</td>
</tr>
<tbody>
</tbody>
</table>

<section class="notoc">
<h5>Details generalisaties van Akkerbouw</h5>
<table id="informatiemodel_imibro_conceptueel_domein_gebruikzonetypen_objecttype_akkerbouw_generalisatie_agrarisch_bedrijf" data-md-element="e9b631c4-7674-4964-825f-af0c01505188" data-md-kind="Generalisatie" style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#Akkerbouw.generalisatie-AgrarischBedrijf</td>
</tr>
<tr data-md-field="subtype">
<th>Subtype</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_gebruikzonetypen_objecttype_akkerbouw" data-md-ref="eed8f496-5240-4004-88ae-58712fcaed90">Akkerbouw</a>
</td>
</tr>
<tr data-md-field="supertype">
<th>Supertype</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_gebruikzonetypen_objecttype_agrarisch_bedrijf" data-md-ref="20b44ba1-f1bd-4e66-96bc-6cb9255a8910">AgrarischBedrijf</a>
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
<h5>Overzicht relaties van Akkerbouw</h5>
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
Akkerbouw <a class="link" href="#informatiemodel_imibro_conceptueel_domein_gebruikzonetypen_objecttype_akkerbouw_generalisatie_agrarisch_bedrijf" data-md-ref="e9b631c4-7674-4964-825f-af0c01505188">is specialisatie van</a>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_gebruikzonetypen_objecttype_agrarisch_bedrijf" data-md-ref="20b44ba1-f1bd-4e66-96bc-6cb9255a8910">AgrarischBedrijf</a>
</td>
<td>
Bedrijfsmatige activiteiten gericht op het voortbrengen van producten door middel van het telen van gewassen of het houden van vee.</td>
</tr>
</tbody>
</table>
</section>

</section>

<section id="informatiemodel_imibro_conceptueel_domein_gebruikzonetypen_objecttype_tuinbouw" data-md-element="80808fc4-a11e-4b06-b388-b2ba7ab87bd3" data-md-kind="Objecttype">
<h5>Tuinbouw</h5>

<table style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#Tuinbouw</td>
</tr>
<tr data-md-field="naam">
<th>Naam</th>
<td>Tuinbouw</td>
</tr>
<tr data-md-field="herkomst" data-md-detail>
<th>Herkomst</th>
<td>EMSO</td>
</tr>
<tr data-md-field="definitie" data-md-definition>
<th>Definitie</th>
<td>Op commerciële basis op intensieve wijze telen van groenten, paddenstoelen, fruit, bloemen, planten, bomen, bollen of zaden.</td>
</tr>
<tr data-md-field="herkomstDefinitie" data-md-detail>
<th>Herkomst definitie</th>
<td>EMSO</td>
</tr>
<tr data-md-field="begrip">
<th>Begrip</th>
<td>
<a href="https://definities.geostandaarden.nl/ibro/id/begrip/tuinbouw">https://definities.geostandaarden.nl/ibro/id/begrip/tuinbouw</a></td>
</tr>
<tr data-md-field="datumOpname" data-md-detail>
<th>Datum opname</th>
<td>2025-06-30</td>
</tr>
<tbody>
</tbody>
</table>

<section class="notoc">
<h5>Details generalisaties van Tuinbouw</h5>
<table id="informatiemodel_imibro_conceptueel_domein_gebruikzonetypen_objecttype_tuinbouw_generalisatie_agrarisch_bedrijf" data-md-element="0ebc63cf-526a-441a-b679-00afbca04393" data-md-kind="Generalisatie" style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#Tuinbouw.generalisatie-AgrarischBedrijf</td>
</tr>
<tr data-md-field="subtype">
<th>Subtype</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_gebruikzonetypen_objecttype_tuinbouw" data-md-ref="80808fc4-a11e-4b06-b388-b2ba7ab87bd3">Tuinbouw</a>
</td>
</tr>
<tr data-md-field="supertype">
<th>Supertype</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_gebruikzonetypen_objecttype_agrarisch_bedrijf" data-md-ref="20b44ba1-f1bd-4e66-96bc-6cb9255a8910">AgrarischBedrijf</a>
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
<h5>Overzicht relaties van Tuinbouw</h5>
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
Tuinbouw <a class="link" href="#informatiemodel_imibro_conceptueel_domein_gebruikzonetypen_objecttype_tuinbouw_generalisatie_agrarisch_bedrijf" data-md-ref="0ebc63cf-526a-441a-b679-00afbca04393">is specialisatie van</a>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_gebruikzonetypen_objecttype_agrarisch_bedrijf" data-md-ref="20b44ba1-f1bd-4e66-96bc-6cb9255a8910">AgrarischBedrijf</a>
</td>
<td>
Bedrijfsmatige activiteiten gericht op het voortbrengen van producten door middel van het telen van gewassen of het houden van vee.</td>
</tr>
</tbody>
</table>
</section>

</section>

<section id="informatiemodel_imibro_conceptueel_domein_gebruikzonetypen_objecttype_veehouderij" data-md-element="093c1d4d-723e-444d-b185-47eae31ef3ff" data-md-kind="Objecttype">
<h5>Veehouderij</h5>

<table style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#Veehouderij</td>
</tr>
<tr data-md-field="naam">
<th>Naam</th>
<td>Veehouderij</td>
</tr>
<tr data-md-field="herkomst" data-md-detail>
<th>Herkomst</th>
<td>EMSO</td>
</tr>
<tr data-md-field="definitie" data-md-definition>
<th>Definitie</th>
<td>Bedrijfsmatige activiteiten gericht op het houden van vee ten behoeve van het verkrijgen van melk, eieren of vlees.</td>
</tr>
<tr data-md-field="herkomstDefinitie" data-md-detail>
<th>Herkomst definitie</th>
<td>EMSO</td>
</tr>
<tr data-md-field="begrip">
<th>Begrip</th>
<td>
<a href="https://definities.geostandaarden.nl/ibro/id/begrip/veehouderij">https://definities.geostandaarden.nl/ibro/id/begrip/veehouderij</a></td>
</tr>
<tr data-md-field="datumOpname" data-md-detail>
<th>Datum opname</th>
<td>2025-06-30</td>
</tr>
<tbody>
</tbody>
</table>

<section class="notoc">
<h5>Details generalisaties van Veehouderij</h5>
<table id="informatiemodel_imibro_conceptueel_domein_gebruikzonetypen_objecttype_veehouderij_generalisatie_agrarisch_bedrijf" data-md-element="951f0d98-15f4-4ab0-bf86-aac8bba0e94c" data-md-kind="Generalisatie" style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#Veehouderij.generalisatie-AgrarischBedrijf</td>
</tr>
<tr data-md-field="subtype">
<th>Subtype</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_gebruikzonetypen_objecttype_veehouderij" data-md-ref="093c1d4d-723e-444d-b185-47eae31ef3ff">Veehouderij</a>
</td>
</tr>
<tr data-md-field="supertype">
<th>Supertype</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_gebruikzonetypen_objecttype_agrarisch_bedrijf" data-md-ref="20b44ba1-f1bd-4e66-96bc-6cb9255a8910">AgrarischBedrijf</a>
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
<h5>Overzicht relaties van Veehouderij</h5>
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
Veehouderij <a class="link" href="#informatiemodel_imibro_conceptueel_domein_gebruikzonetypen_objecttype_veehouderij_generalisatie_agrarisch_bedrijf" data-md-ref="951f0d98-15f4-4ab0-bf86-aac8bba0e94c">is specialisatie van</a>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_gebruikzonetypen_objecttype_agrarisch_bedrijf" data-md-ref="20b44ba1-f1bd-4e66-96bc-6cb9255a8910">AgrarischBedrijf</a>
</td>
<td>
Bedrijfsmatige activiteiten gericht op het voortbrengen van producten door middel van het telen van gewassen of het houden van vee.</td>
</tr>
</tbody>
</table>
</section>

</section>

<section id="informatiemodel_imibro_conceptueel_domein_gebruikzonetypen_objecttype_viskwekerij" data-md-element="872e281b-a3a9-414f-8bb1-1cd7c334b01c" data-md-kind="Objecttype">
<h5>Viskwekerij</h5>

<table style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#Viskwekerij</td>
</tr>
<tr data-md-field="naam">
<th>Naam</th>
<td>Viskwekerij</td>
</tr>
<tr data-md-field="herkomst" data-md-detail>
<th>Herkomst</th>
<td>EMSO</td>
</tr>
<tr data-md-field="definitie" data-md-definition>
<th>Definitie</th>
<td>Vorm van aquacultuur, waarbij vissen op een commerciële manier worden gekweekt voor consumptie.</td>
</tr>
<tr data-md-field="herkomstDefinitie" data-md-detail>
<th>Herkomst definitie</th>
<td>EMSO</td>
</tr>
<tr data-md-field="begrip">
<th>Begrip</th>
<td>
<a href="https://definities.geostandaarden.nl/ibro/id/begrip/viskwekerij">https://definities.geostandaarden.nl/ibro/id/begrip/viskwekerij</a></td>
</tr>
<tr data-md-field="datumOpname" data-md-detail>
<th>Datum opname</th>
<td>2025-06-30</td>
</tr>
<tbody>
</tbody>
</table>

<section class="notoc">
<h5>Details generalisaties van Viskwekerij</h5>
<table id="informatiemodel_imibro_conceptueel_domein_gebruikzonetypen_objecttype_viskwekerij_generalisatie_agrarisch_bedrijf" data-md-element="d13a2451-36c9-4e48-947c-7b47d192a828" data-md-kind="Generalisatie" style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#Viskwekerij.generalisatie-AgrarischBedrijf</td>
</tr>
<tr data-md-field="subtype">
<th>Subtype</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_gebruikzonetypen_objecttype_viskwekerij" data-md-ref="872e281b-a3a9-414f-8bb1-1cd7c334b01c">Viskwekerij</a>
</td>
</tr>
<tr data-md-field="supertype">
<th>Supertype</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_gebruikzonetypen_objecttype_agrarisch_bedrijf" data-md-ref="20b44ba1-f1bd-4e66-96bc-6cb9255a8910">AgrarischBedrijf</a>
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
<h5>Overzicht relaties van Viskwekerij</h5>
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
Viskwekerij <a class="link" href="#informatiemodel_imibro_conceptueel_domein_gebruikzonetypen_objecttype_viskwekerij_generalisatie_agrarisch_bedrijf" data-md-ref="d13a2451-36c9-4e48-947c-7b47d192a828">is specialisatie van</a>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_gebruikzonetypen_objecttype_agrarisch_bedrijf" data-md-ref="20b44ba1-f1bd-4e66-96bc-6cb9255a8910">AgrarischBedrijf</a>
</td>
<td>
Bedrijfsmatige activiteiten gericht op het voortbrengen van producten door middel van het telen van gewassen of het houden van vee.</td>
</tr>
</tbody>
</table>
</section>

</section>
</section>

<section id="informatiemodel_imibro_conceptueel_domein_gebruikzonetypen_objecttype_bijeenkomsten" data-md-element="b58c34c9-cb90-4709-a0ed-609d15f5d56c" data-md-kind="Objecttype">
<h4>Bijeenkomsten</h4>

<table style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#Bijeenkomsten</td>
</tr>
<tr data-md-field="naam">
<th>Naam</th>
<td>Bijeenkomsten</td>
</tr>
<tr data-md-field="herkomst" data-md-detail>
<th>Herkomst</th>
<td>EMSO</td>
</tr>
<tr data-md-field="definitie" data-md-definition>
<th>Definitie</th>
<td>Activiteiten waarin grotere groepen bijeen worden gebracht voor communicatieve doeleinden.</td>
</tr>
<tr data-md-field="herkomstDefinitie" data-md-detail>
<th>Herkomst definitie</th>
<td>EMSO</td>
</tr>
<tr data-md-field="begrip">
<th>Begrip</th>
<td>
 https://definities.geostandaarden.nl/ibro/id/begrip/bijeenkomst_feitelijk_gebruik</td>
</tr>
<tr data-md-field="datumOpname" data-md-detail>
<th>Datum opname</th>
<td>2025-06-30</td>
</tr>
<tbody>
</tbody>
</table>

<section class="notoc">
<h5>Details generalisaties van Bijeenkomsten</h5>
<table id="informatiemodel_imibro_conceptueel_domein_gebruikzonetypen_objecttype_bijeenkomsten_generalisatie_gebruikzone" data-md-element="0d81eabe-9614-49e0-85d6-fa4d61c18f9d" data-md-kind="Generalisatie" style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#Bijeenkomsten.generalisatie-Gebruikzone</td>
</tr>
<tr data-md-field="subtype">
<th>Subtype</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_gebruikzonetypen_objecttype_bijeenkomsten" data-md-ref="b58c34c9-cb90-4709-a0ed-609d15f5d56c">Bijeenkomsten</a>
</td>
</tr>
<tr data-md-field="supertype">
<th>Supertype</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_gebouwen_objecttype_gebruikzone" data-md-ref="7dc89991-6592-4ca2-9005-5c389200857e">Gebruikzone</a>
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
<h5>Overzicht relaties van Bijeenkomsten</h5>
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
Bijeenkomsten <a class="link" href="#informatiemodel_imibro_conceptueel_domein_gebruikzonetypen_objecttype_bijeenkomsten_generalisatie_gebruikzone" data-md-ref="0d81eabe-9614-49e0-85d6-fa4d61c18f9d">is specialisatie van</a>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_gebouwen_objecttype_gebruikzone" data-md-ref="7dc89991-6592-4ca2-9005-5c389200857e">Gebruikzone</a>
</td>
<td>
De grootst mogelijke clustering van (aaneengesloten) ruimten en op dezelfde bouwlaag binnen een Pand (inclusief Panddelen), waarvoor geldt dat deze deel uit maakt van een zelfstandige eenheid van gebruik.</td>
</tr>
</tbody>
</table>
</section>

</section>

<section id="informatiemodel_imibro_conceptueel_domein_gebruikzonetypen_objecttype_cellen" data-md-element="078998c7-fbc2-408c-aed4-1ce6355a7be0" data-md-kind="Objecttype">
<h4>Cellen</h4>

<table style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#Cellen</td>
</tr>
<tr data-md-field="naam">
<th>Naam</th>
<td>Cellen</td>
</tr>
<tr data-md-field="herkomst" data-md-detail>
<th>Herkomst</th>
<td>EMSO</td>
</tr>
<tr data-md-field="definitie" data-md-definition>
<th>Definitie</th>
<td>Dwangverblijf van personen.</td>
</tr>
<tr data-md-field="herkomstDefinitie" data-md-detail>
<th>Herkomst definitie</th>
<td>EMSO</td>
</tr>
<tr data-md-field="begrip">
<th>Begrip</th>
<td>
 https://definities.geostandaarden.nl/ibro/id/begrip/cel_feitelijk_gebruik</td>
</tr>
<tr data-md-field="datumOpname" data-md-detail>
<th>Datum opname</th>
<td>2025-06-30</td>
</tr>
<tbody>
</tbody>
</table>

<section class="notoc">
<h5>Details generalisaties van Cellen</h5>
<table id="informatiemodel_imibro_conceptueel_domein_gebruikzonetypen_objecttype_cellen_generalisatie_gebruikzone" data-md-element="dce21c83-7327-4110-9e91-c8d32492c051" data-md-kind="Generalisatie" style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#Cellen.generalisatie-Gebruikzone</td>
</tr>
<tr data-md-field="subtype">
<th>Subtype</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_gebruikzonetypen_objecttype_cellen" data-md-ref="078998c7-fbc2-408c-aed4-1ce6355a7be0">Cellen</a>
</td>
</tr>
<tr data-md-field="supertype">
<th>Supertype</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_gebouwen_objecttype_gebruikzone" data-md-ref="7dc89991-6592-4ca2-9005-5c389200857e">Gebruikzone</a>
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
<h5>Overzicht relaties van Cellen</h5>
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
Cellen <a class="link" href="#informatiemodel_imibro_conceptueel_domein_gebruikzonetypen_objecttype_cellen_generalisatie_gebruikzone" data-md-ref="dce21c83-7327-4110-9e91-c8d32492c051">is specialisatie van</a>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_gebouwen_objecttype_gebruikzone" data-md-ref="7dc89991-6592-4ca2-9005-5c389200857e">Gebruikzone</a>
</td>
<td>
De grootst mogelijke clustering van (aaneengesloten) ruimten en op dezelfde bouwlaag binnen een Pand (inclusief Panddelen), waarvoor geldt dat deze deel uit maakt van een zelfstandige eenheid van gebruik.</td>
</tr>
</tbody>
</table>
</section>

</section>

<section id="informatiemodel_imibro_conceptueel_domein_gebruikzonetypen_objecttype_detailhandel" data-md-element="061ca3f9-4ce4-4d0e-bb51-b5fa00aabbc8" data-md-kind="Objecttype">
<h4>Detailhandel</h4>

<table style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#Detailhandel</td>
</tr>
<tr data-md-field="naam">
<th>Naam</th>
<td>Detailhandel</td>
</tr>
<tr data-md-field="herkomst" data-md-detail>
<th>Herkomst</th>
<td>EMSO</td>
</tr>
<tr data-md-field="definitie" data-md-definition>
<th>Definitie</th>
<td>Bedrijfsmatige levering van fysieke goederen voor persoonlijk gebruik aan consumenten.</td>
</tr>
<tr data-md-field="herkomstDefinitie" data-md-detail>
<th>Herkomst definitie</th>
<td>EMSO</td>
</tr>
<tr data-md-field="begrip">
<th>Begrip</th>
<td>
<a href="https://definities.geostandaarden.nl/ibro/id/begrip/detailhandel">https://definities.geostandaarden.nl/ibro/id/begrip/detailhandel</a></td>
</tr>
<tr data-md-field="datumOpname" data-md-detail>
<th>Datum opname</th>
<td>2025-06-30</td>
</tr>
<tbody>
</tbody>
</table>

<section class="notoc">
<h5>Details generalisaties van Detailhandel</h5>
<table id="informatiemodel_imibro_conceptueel_domein_gebruikzonetypen_objecttype_detailhandel_generalisatie_gebruikzone" data-md-element="736cb0f8-c1ca-4581-bec7-9b4544d9dec3" data-md-kind="Generalisatie" style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#Detailhandel.generalisatie-Gebruikzone</td>
</tr>
<tr data-md-field="subtype">
<th>Subtype</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_gebruikzonetypen_objecttype_detailhandel" data-md-ref="061ca3f9-4ce4-4d0e-bb51-b5fa00aabbc8">Detailhandel</a>
</td>
</tr>
<tr data-md-field="supertype">
<th>Supertype</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_gebouwen_objecttype_gebruikzone" data-md-ref="7dc89991-6592-4ca2-9005-5c389200857e">Gebruikzone</a>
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
<h5>Overzicht relaties van Detailhandel</h5>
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
Detailhandel <a class="link" href="#informatiemodel_imibro_conceptueel_domein_gebruikzonetypen_objecttype_detailhandel_generalisatie_gebruikzone" data-md-ref="736cb0f8-c1ca-4581-bec7-9b4544d9dec3">is specialisatie van</a>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_gebouwen_objecttype_gebruikzone" data-md-ref="7dc89991-6592-4ca2-9005-5c389200857e">Gebruikzone</a>
</td>
<td>
De grootst mogelijke clustering van (aaneengesloten) ruimten en op dezelfde bouwlaag binnen een Pand (inclusief Panddelen), waarvoor geldt dat deze deel uit maakt van een zelfstandige eenheid van gebruik.</td>
</tr>
</tbody>
</table>
</section>

</section>

<section id="informatiemodel_imibro_conceptueel_domein_gebruikzonetypen_objecttype_dienstverlening" data-md-element="e99f1479-ed8d-4d89-a89b-d26fcaebe83c" data-md-kind="Objecttype">
<h4>Dienstverlening</h4>

<table style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#Dienstverlening</td>
</tr>
<tr data-md-field="naam">
<th>Naam</th>
<td>Dienstverlening</td>
</tr>
<tr data-md-field="herkomst" data-md-detail>
<th>Herkomst</th>
<td>EMSO</td>
</tr>
<tr data-md-field="definitie" data-md-definition>
<th>Definitie</th>
<td>Levering van niet-fysieke goederen door een persoon, instantie of onderneming aan een andere partij.</td>
</tr>
<tr data-md-field="herkomstDefinitie" data-md-detail>
<th>Herkomst definitie</th>
<td>EMSO</td>
</tr>
<tr data-md-field="begrip">
<th>Begrip</th>
<td>
<a href="https://definities.geostandaarden.nl/ibro/id/begrip/dienstverlening">https://definities.geostandaarden.nl/ibro/id/begrip/dienstverlening</a></td>
</tr>
<tr data-md-field="datumOpname" data-md-detail>
<th>Datum opname</th>
<td>2025-06-30</td>
</tr>
<tbody>
</tbody>
</table>

<section class="notoc">
<h5>Details generalisaties van Dienstverlening</h5>
<table id="informatiemodel_imibro_conceptueel_domein_gebruikzonetypen_objecttype_dienstverlening_generalisatie_gebruikzone" data-md-element="db8e6fed-2f79-4c0d-bce7-a9445f4996b7" data-md-kind="Generalisatie" style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#Dienstverlening.generalisatie-Gebruikzone</td>
</tr>
<tr data-md-field="subtype">
<th>Subtype</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_gebruikzonetypen_objecttype_dienstverlening" data-md-ref="e99f1479-ed8d-4d89-a89b-d26fcaebe83c">Dienstverlening</a>
</td>
</tr>
<tr data-md-field="supertype">
<th>Supertype</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_gebouwen_objecttype_gebruikzone" data-md-ref="7dc89991-6592-4ca2-9005-5c389200857e">Gebruikzone</a>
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
<h5>Overzicht relaties van Dienstverlening</h5>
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
Dienstverlening <a class="link" href="#informatiemodel_imibro_conceptueel_domein_gebruikzonetypen_objecttype_dienstverlening_generalisatie_gebruikzone" data-md-ref="db8e6fed-2f79-4c0d-bce7-a9445f4996b7">is specialisatie van</a>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_gebouwen_objecttype_gebruikzone" data-md-ref="7dc89991-6592-4ca2-9005-5c389200857e">Gebruikzone</a>
</td>
<td>
De grootst mogelijke clustering van (aaneengesloten) ruimten en op dezelfde bouwlaag binnen een Pand (inclusief Panddelen), waarvoor geldt dat deze deel uit maakt van een zelfstandige eenheid van gebruik.</td>
</tr>
</tbody>
</table>
</section>

<section id="informatiemodel_imibro_conceptueel_domein_gebruikzonetypen_objecttype_bibliotheek" data-md-element="52cd819c-5d01-4e28-8afe-71f4a6ec744b" data-md-kind="Objecttype">
<h5>Bibliotheek</h5>

<table style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#Bibliotheek</td>
</tr>
<tr data-md-field="naam">
<th>Naam</th>
<td>Bibliotheek</td>
</tr>
<tr data-md-field="herkomst" data-md-detail>
<th>Herkomst</th>
<td>EMSO</td>
</tr>
<tr data-md-field="definitie" data-md-definition>
<th>Definitie</th>
<td>Bewaarplaats voor boeken en andere media waarbij deze al dan niet aan het publiek worden uitgeleend of ter inzage aangeboden.</td>
</tr>
<tr data-md-field="herkomstDefinitie" data-md-detail>
<th>Herkomst definitie</th>
<td>EMSO</td>
</tr>
<tr data-md-field="begrip">
<th>Begrip</th>
<td>
<a href="https://definities.geostandaarden.nl/ibro/id/begrip/bibliotheek">https://definities.geostandaarden.nl/ibro/id/begrip/bibliotheek</a></td>
</tr>
<tr data-md-field="datumOpname" data-md-detail>
<th>Datum opname</th>
<td>2025-06-30</td>
</tr>
<tbody>
</tbody>
</table>

<section class="notoc">
<h5>Details generalisaties van Bibliotheek</h5>
<table id="informatiemodel_imibro_conceptueel_domein_gebruikzonetypen_objecttype_bibliotheek_generalisatie_dienstverlening" data-md-element="8cf6eeb6-bded-4f24-b046-52e2bf566e3a" data-md-kind="Generalisatie" style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#Bibliotheek.generalisatie-Dienstverlening</td>
</tr>
<tr data-md-field="subtype">
<th>Subtype</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_gebruikzonetypen_objecttype_bibliotheek" data-md-ref="52cd819c-5d01-4e28-8afe-71f4a6ec744b">Bibliotheek</a>
</td>
</tr>
<tr data-md-field="supertype">
<th>Supertype</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_gebruikzonetypen_objecttype_dienstverlening" data-md-ref="e99f1479-ed8d-4d89-a89b-d26fcaebe83c">Dienstverlening</a>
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
<h5>Overzicht relaties van Bibliotheek</h5>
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
Bibliotheek <a class="link" href="#informatiemodel_imibro_conceptueel_domein_gebruikzonetypen_objecttype_bibliotheek_generalisatie_dienstverlening" data-md-ref="8cf6eeb6-bded-4f24-b046-52e2bf566e3a">is specialisatie van</a>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_gebruikzonetypen_objecttype_dienstverlening" data-md-ref="e99f1479-ed8d-4d89-a89b-d26fcaebe83c">Dienstverlening</a>
</td>
<td>
Levering van niet-fysieke goederen door een persoon, instantie of onderneming aan een andere partij.</td>
</tr>
</tbody>
</table>
</section>

</section>

<section id="informatiemodel_imibro_conceptueel_domein_gebruikzonetypen_objecttype_buurtgebouw" data-md-element="b9825f5f-fc23-4881-9806-e14945920bab" data-md-kind="Objecttype">
<h5>Buurtgebouw</h5>

<table style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#Buurtgebouw</td>
</tr>
<tr data-md-field="naam">
<th>Naam</th>
<td>Buurtgebouw</td>
</tr>
<tr data-md-field="herkomst" data-md-detail>
<th>Herkomst</th>
<td>EMSO</td>
</tr>
<tr data-md-field="definitie" data-md-definition>
<th>Definitie</th>
<td>Activiteitencentrum in een wijk, buurt of dorp waar activiteiten plaatsvinden van en voor de bewoners hiervan.</td>
</tr>
<tr data-md-field="herkomstDefinitie" data-md-detail>
<th>Herkomst definitie</th>
<td>EMSO</td>
</tr>
<tr data-md-field="begrip">
<th>Begrip</th>
<td>
<a href="https://definities.geostandaarden.nl/ibro/id/begrip/buurtgebouw">https://definities.geostandaarden.nl/ibro/id/begrip/buurtgebouw</a></td>
</tr>
<tr data-md-field="datumOpname" data-md-detail>
<th>Datum opname</th>
<td>2025-06-30</td>
</tr>
<tbody>
</tbody>
</table>

<section class="notoc">
<h5>Details generalisaties van Buurtgebouw</h5>
<table id="informatiemodel_imibro_conceptueel_domein_gebruikzonetypen_objecttype_buurtgebouw_generalisatie_dienstverlening" data-md-element="88f2a5a3-65c9-45f9-aa7f-407cd1da5588" data-md-kind="Generalisatie" style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#Buurtgebouw.generalisatie-Dienstverlening</td>
</tr>
<tr data-md-field="subtype">
<th>Subtype</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_gebruikzonetypen_objecttype_buurtgebouw" data-md-ref="b9825f5f-fc23-4881-9806-e14945920bab">Buurtgebouw</a>
</td>
</tr>
<tr data-md-field="supertype">
<th>Supertype</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_gebruikzonetypen_objecttype_dienstverlening" data-md-ref="e99f1479-ed8d-4d89-a89b-d26fcaebe83c">Dienstverlening</a>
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
<h5>Overzicht relaties van Buurtgebouw</h5>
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
Buurtgebouw <a class="link" href="#informatiemodel_imibro_conceptueel_domein_gebruikzonetypen_objecttype_buurtgebouw_generalisatie_dienstverlening" data-md-ref="88f2a5a3-65c9-45f9-aa7f-407cd1da5588">is specialisatie van</a>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_gebruikzonetypen_objecttype_dienstverlening" data-md-ref="e99f1479-ed8d-4d89-a89b-d26fcaebe83c">Dienstverlening</a>
</td>
<td>
Levering van niet-fysieke goederen door een persoon, instantie of onderneming aan een andere partij.</td>
</tr>
</tbody>
</table>
</section>

</section>

<section id="informatiemodel_imibro_conceptueel_domein_gebruikzonetypen_objecttype_crematorium" data-md-element="69dc327b-44a7-4d44-b032-a116dfdb5c32" data-md-kind="Objecttype">
<h5>Crematorium</h5>

<table style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#Crematorium</td>
</tr>
<tr data-md-field="naam">
<th>Naam</th>
<td>Crematorium</td>
</tr>
<tr data-md-field="herkomst" data-md-detail>
<th>Herkomst</th>
<td>EMSO</td>
</tr>
<tr data-md-field="definitie" data-md-definition>
<th>Definitie</th>
<td>Verbranding van lichamen van overledenen in een speciale oven.</td>
</tr>
<tr data-md-field="herkomstDefinitie" data-md-detail>
<th>Herkomst definitie</th>
<td>EMSO</td>
</tr>
<tr data-md-field="begrip">
<th>Begrip</th>
<td>
<a href="https://definities.geostandaarden.nl/ibro/id/begrip/crematorium">https://definities.geostandaarden.nl/ibro/id/begrip/crematorium</a></td>
</tr>
<tr data-md-field="datumOpname" data-md-detail>
<th>Datum opname</th>
<td>2025-06-30</td>
</tr>
<tbody>
</tbody>
</table>

<section class="notoc">
<h5>Details generalisaties van Crematorium</h5>
<table id="informatiemodel_imibro_conceptueel_domein_gebruikzonetypen_objecttype_crematorium_generalisatie_dienstverlening" data-md-element="f94a97ea-9369-4028-9168-d1888a53a8e1" data-md-kind="Generalisatie" style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#Crematorium.generalisatie-Dienstverlening</td>
</tr>
<tr data-md-field="subtype">
<th>Subtype</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_gebruikzonetypen_objecttype_crematorium" data-md-ref="69dc327b-44a7-4d44-b032-a116dfdb5c32">Crematorium</a>
</td>
</tr>
<tr data-md-field="supertype">
<th>Supertype</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_gebruikzonetypen_objecttype_dienstverlening" data-md-ref="e99f1479-ed8d-4d89-a89b-d26fcaebe83c">Dienstverlening</a>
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
<h5>Overzicht relaties van Crematorium</h5>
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
Crematorium <a class="link" href="#informatiemodel_imibro_conceptueel_domein_gebruikzonetypen_objecttype_crematorium_generalisatie_dienstverlening" data-md-ref="f94a97ea-9369-4028-9168-d1888a53a8e1">is specialisatie van</a>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_gebruikzonetypen_objecttype_dienstverlening" data-md-ref="e99f1479-ed8d-4d89-a89b-d26fcaebe83c">Dienstverlening</a>
</td>
<td>
Levering van niet-fysieke goederen door een persoon, instantie of onderneming aan een andere partij.</td>
</tr>
</tbody>
</table>
</section>

</section>

<section id="informatiemodel_imibro_conceptueel_domein_gebruikzonetypen_objecttype_gemeentekantoor" data-md-element="14719e02-08fc-4bc2-9a95-0db6776f4085" data-md-kind="Objecttype">
<h5>Gemeentekantoor</h5>

<table style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#Gemeentekantoor</td>
</tr>
<tr data-md-field="naam">
<th>Naam</th>
<td>Gemeentekantoor</td>
</tr>
<tr data-md-field="herkomst" data-md-detail>
<th>Herkomst</th>
<td>EMSO</td>
</tr>
<tr data-md-field="definitie" data-md-definition>
<th>Definitie</th>
<td>Directe dienstverlening vanuit een gemeente aan inwoners en bedrijven.</td>
</tr>
<tr data-md-field="herkomstDefinitie" data-md-detail>
<th>Herkomst definitie</th>
<td>EMSO</td>
</tr>
<tr data-md-field="begrip">
<th>Begrip</th>
<td>
<a href="https://definities.geostandaarden.nl/ibro/id/begrip/gemeentekantoor">https://definities.geostandaarden.nl/ibro/id/begrip/gemeentekantoor</a></td>
</tr>
<tr data-md-field="datumOpname" data-md-detail>
<th>Datum opname</th>
<td>2025-06-30</td>
</tr>
<tbody>
</tbody>
</table>

<section class="notoc">
<h5>Details generalisaties van Gemeentekantoor</h5>
<table id="informatiemodel_imibro_conceptueel_domein_gebruikzonetypen_objecttype_gemeentekantoor_generalisatie_dienstverlening" data-md-element="aabd9c27-19ab-4be8-a40e-6db81a777c52" data-md-kind="Generalisatie" style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#Gemeentekantoor.generalisatie-Dienstverlening</td>
</tr>
<tr data-md-field="subtype">
<th>Subtype</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_gebruikzonetypen_objecttype_gemeentekantoor" data-md-ref="14719e02-08fc-4bc2-9a95-0db6776f4085">Gemeentekantoor</a>
</td>
</tr>
<tr data-md-field="supertype">
<th>Supertype</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_gebruikzonetypen_objecttype_dienstverlening" data-md-ref="e99f1479-ed8d-4d89-a89b-d26fcaebe83c">Dienstverlening</a>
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
<h5>Overzicht relaties van Gemeentekantoor</h5>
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
Gemeentekantoor <a class="link" href="#informatiemodel_imibro_conceptueel_domein_gebruikzonetypen_objecttype_gemeentekantoor_generalisatie_dienstverlening" data-md-ref="aabd9c27-19ab-4be8-a40e-6db81a777c52">is specialisatie van</a>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_gebruikzonetypen_objecttype_dienstverlening" data-md-ref="e99f1479-ed8d-4d89-a89b-d26fcaebe83c">Dienstverlening</a>
</td>
<td>
Levering van niet-fysieke goederen door een persoon, instantie of onderneming aan een andere partij.</td>
</tr>
</tbody>
</table>
</section>

</section>

<section id="informatiemodel_imibro_conceptueel_domein_gebruikzonetypen_objecttype_laboratorium" data-md-element="493de3b7-f4f3-4c71-beb2-9bd1360862d0" data-md-kind="Objecttype">
<h5>Laboratorium</h5>

<table style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#Laboratorium</td>
</tr>
<tr data-md-field="naam">
<th>Naam</th>
<td>Laboratorium</td>
</tr>
<tr data-md-field="herkomst" data-md-detail>
<th>Herkomst</th>
<td>EMSO</td>
</tr>
<tr data-md-field="definitie" data-md-definition>
<th>Definitie</th>
<td>Natuurwetenschappelijke werkplaats voor het maken of onderzoeken van stoffen.</td>
</tr>
<tr data-md-field="herkomstDefinitie" data-md-detail>
<th>Herkomst definitie</th>
<td>EMSO</td>
</tr>
<tr data-md-field="begrip">
<th>Begrip</th>
<td>
<a href="https://definities.geostandaarden.nl/ibro/id/begrip/laboratorium">https://definities.geostandaarden.nl/ibro/id/begrip/laboratorium</a></td>
</tr>
<tr data-md-field="datumOpname" data-md-detail>
<th>Datum opname</th>
<td>2025-06-30</td>
</tr>
<tbody>
</tbody>
</table>

<section class="notoc">
<h5>Details generalisaties van Laboratorium</h5>
<table id="informatiemodel_imibro_conceptueel_domein_gebruikzonetypen_objecttype_laboratorium_generalisatie_dienstverlening" data-md-element="15b65aad-9344-42fc-b810-cdddab514f30" data-md-kind="Generalisatie" style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#Laboratorium.generalisatie-Dienstverlening</td>
</tr>
<tr data-md-field="subtype">
<th>Subtype</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_gebruikzonetypen_objecttype_laboratorium" data-md-ref="493de3b7-f4f3-4c71-beb2-9bd1360862d0">Laboratorium</a>
</td>
</tr>
<tr data-md-field="supertype">
<th>Supertype</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_gebruikzonetypen_objecttype_dienstverlening" data-md-ref="e99f1479-ed8d-4d89-a89b-d26fcaebe83c">Dienstverlening</a>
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
<h5>Overzicht relaties van Laboratorium</h5>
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
Laboratorium <a class="link" href="#informatiemodel_imibro_conceptueel_domein_gebruikzonetypen_objecttype_laboratorium_generalisatie_dienstverlening" data-md-ref="15b65aad-9344-42fc-b810-cdddab514f30">is specialisatie van</a>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_gebruikzonetypen_objecttype_dienstverlening" data-md-ref="e99f1479-ed8d-4d89-a89b-d26fcaebe83c">Dienstverlening</a>
</td>
<td>
Levering van niet-fysieke goederen door een persoon, instantie of onderneming aan een andere partij.</td>
</tr>
</tbody>
</table>
</section>

</section>

<section id="informatiemodel_imibro_conceptueel_domein_gebruikzonetypen_objecttype_paleis" data-md-element="16bb73a6-3572-4ba8-8b24-c46aa66b09c3" data-md-kind="Objecttype">
<h5>Paleis</h5>

<table style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#Paleis</td>
</tr>
<tr data-md-field="naam">
<th>Naam</th>
<td>Paleis</td>
</tr>
<tr data-md-field="herkomst" data-md-detail>
<th>Herkomst</th>
<td>EMSO</td>
</tr>
<tr data-md-field="definitie" data-md-definition>
<th>Definitie</th>
<td>Ambtsverblijf dat een openbare of ceremoniële functie heeft.</td>
</tr>
<tr data-md-field="herkomstDefinitie" data-md-detail>
<th>Herkomst definitie</th>
<td>EMSO</td>
</tr>
<tr data-md-field="begrip">
<th>Begrip</th>
<td>
<a href="https://definities.geostandaarden.nl/ibro/id/begrip/paleis">https://definities.geostandaarden.nl/ibro/id/begrip/paleis</a></td>
</tr>
<tr data-md-field="datumOpname" data-md-detail>
<th>Datum opname</th>
<td>2025-06-30</td>
</tr>
<tbody>
</tbody>
</table>

<section class="notoc">
<h5>Details generalisaties van Paleis</h5>
<table id="informatiemodel_imibro_conceptueel_domein_gebruikzonetypen_objecttype_paleis_generalisatie_dienstverlening" data-md-element="690f3552-e5e5-47b4-be3d-c83d23a5bd19" data-md-kind="Generalisatie" style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#Paleis.generalisatie-Dienstverlening</td>
</tr>
<tr data-md-field="subtype">
<th>Subtype</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_gebruikzonetypen_objecttype_paleis" data-md-ref="16bb73a6-3572-4ba8-8b24-c46aa66b09c3">Paleis</a>
</td>
</tr>
<tr data-md-field="supertype">
<th>Supertype</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_gebruikzonetypen_objecttype_dienstverlening" data-md-ref="e99f1479-ed8d-4d89-a89b-d26fcaebe83c">Dienstverlening</a>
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
<h5>Overzicht relaties van Paleis</h5>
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
Paleis <a class="link" href="#informatiemodel_imibro_conceptueel_domein_gebruikzonetypen_objecttype_paleis_generalisatie_dienstverlening" data-md-ref="690f3552-e5e5-47b4-be3d-c83d23a5bd19">is specialisatie van</a>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_gebruikzonetypen_objecttype_dienstverlening" data-md-ref="e99f1479-ed8d-4d89-a89b-d26fcaebe83c">Dienstverlening</a>
</td>
<td>
Levering van niet-fysieke goederen door een persoon, instantie of onderneming aan een andere partij.</td>
</tr>
</tbody>
</table>
</section>

</section>

<section id="informatiemodel_imibro_conceptueel_domein_gebruikzonetypen_objecttype_politiebureau" data-md-element="609b294e-2fce-4502-9332-bbfdd5ba93de" data-md-kind="Objecttype">
<h5>Politiebureau</h5>

<table style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#Politiebureau</td>
</tr>
<tr data-md-field="naam">
<th>Naam</th>
<td>Politiebureau</td>
</tr>
<tr data-md-field="herkomst" data-md-detail>
<th>Herkomst</th>
<td>EMSO</td>
</tr>
<tr data-md-field="definitie" data-md-definition>
<th>Definitie</th>
<td>Dienstverlening door de politie aan de samenleving.</td>
</tr>
<tr data-md-field="herkomstDefinitie" data-md-detail>
<th>Herkomst definitie</th>
<td>EMSO</td>
</tr>
<tr data-md-field="begrip">
<th>Begrip</th>
<td>
<a href="https://definities.geostandaarden.nl/ibro/id/begrip/politiebureau">https://definities.geostandaarden.nl/ibro/id/begrip/politiebureau</a></td>
</tr>
<tr data-md-field="datumOpname" data-md-detail>
<th>Datum opname</th>
<td>2025-06-30</td>
</tr>
<tbody>
</tbody>
</table>

<section class="notoc">
<h5>Details generalisaties van Politiebureau</h5>
<table id="informatiemodel_imibro_conceptueel_domein_gebruikzonetypen_objecttype_politiebureau_generalisatie_dienstverlening" data-md-element="9cca7fd2-ac43-4ca5-8af6-2730005a5b05" data-md-kind="Generalisatie" style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#Politiebureau.generalisatie-Dienstverlening</td>
</tr>
<tr data-md-field="subtype">
<th>Subtype</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_gebruikzonetypen_objecttype_politiebureau" data-md-ref="609b294e-2fce-4502-9332-bbfdd5ba93de">Politiebureau</a>
</td>
</tr>
<tr data-md-field="supertype">
<th>Supertype</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_gebruikzonetypen_objecttype_dienstverlening" data-md-ref="e99f1479-ed8d-4d89-a89b-d26fcaebe83c">Dienstverlening</a>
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
<h5>Overzicht relaties van Politiebureau</h5>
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
Politiebureau <a class="link" href="#informatiemodel_imibro_conceptueel_domein_gebruikzonetypen_objecttype_politiebureau_generalisatie_dienstverlening" data-md-ref="9cca7fd2-ac43-4ca5-8af6-2730005a5b05">is specialisatie van</a>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_gebruikzonetypen_objecttype_dienstverlening" data-md-ref="e99f1479-ed8d-4d89-a89b-d26fcaebe83c">Dienstverlening</a>
</td>
<td>
Levering van niet-fysieke goederen door een persoon, instantie of onderneming aan een andere partij.</td>
</tr>
</tbody>
</table>
</section>

</section>

<section id="informatiemodel_imibro_conceptueel_domein_gebruikzonetypen_objecttype_rechtbank" data-md-element="bcbe5eae-76c4-4bea-81a9-2f4c975d2b1f" data-md-kind="Objecttype">
<h5>Rechtbank</h5>

<table style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#Rechtbank</td>
</tr>
<tr data-md-field="naam">
<th>Naam</th>
<td>Rechtbank</td>
</tr>
<tr data-md-field="herkomst" data-md-detail>
<th>Herkomst</th>
<td>EMSO</td>
</tr>
<tr data-md-field="definitie" data-md-definition>
<th>Definitie</th>
<td>Locatie van waaruit recht gesproken wordt.</td>
</tr>
<tr data-md-field="herkomstDefinitie" data-md-detail>
<th>Herkomst definitie</th>
<td>EMSO</td>
</tr>
<tr data-md-field="begrip">
<th>Begrip</th>
<td>
<a href="https://definities.geostandaarden.nl/ibro/id/begrip/rechtbank">https://definities.geostandaarden.nl/ibro/id/begrip/rechtbank</a></td>
</tr>
<tr data-md-field="datumOpname" data-md-detail>
<th>Datum opname</th>
<td>2025-06-30</td>
</tr>
<tbody>
</tbody>
</table>

<section class="notoc">
<h5>Details generalisaties van Rechtbank</h5>
<table id="informatiemodel_imibro_conceptueel_domein_gebruikzonetypen_objecttype_rechtbank_generalisatie_dienstverlening" data-md-element="67e336a4-ec29-43f3-a43b-9f31c17ea905" data-md-kind="Generalisatie" style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#Rechtbank.generalisatie-Dienstverlening</td>
</tr>
<tr data-md-field="subtype">
<th>Subtype</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_gebruikzonetypen_objecttype_rechtbank" data-md-ref="bcbe5eae-76c4-4bea-81a9-2f4c975d2b1f">Rechtbank</a>
</td>
</tr>
<tr data-md-field="supertype">
<th>Supertype</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_gebruikzonetypen_objecttype_dienstverlening" data-md-ref="e99f1479-ed8d-4d89-a89b-d26fcaebe83c">Dienstverlening</a>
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
<h5>Overzicht relaties van Rechtbank</h5>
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
Rechtbank <a class="link" href="#informatiemodel_imibro_conceptueel_domein_gebruikzonetypen_objecttype_rechtbank_generalisatie_dienstverlening" data-md-ref="67e336a4-ec29-43f3-a43b-9f31c17ea905">is specialisatie van</a>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_gebruikzonetypen_objecttype_dienstverlening" data-md-ref="e99f1479-ed8d-4d89-a89b-d26fcaebe83c">Dienstverlening</a>
</td>
<td>
Levering van niet-fysieke goederen door een persoon, instantie of onderneming aan een andere partij.</td>
</tr>
</tbody>
</table>
</section>

</section>

<section id="informatiemodel_imibro_conceptueel_domein_gebruikzonetypen_objecttype_tol" data-md-element="df64a08f-7ecb-4ca8-bfb7-4f593fe7a55c" data-md-kind="Objecttype">
<h5>Tol</h5>

<table style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#Tol</td>
</tr>
<tr data-md-field="naam">
<th>Naam</th>
<td>Tol</td>
</tr>
<tr data-md-field="herkomst" data-md-detail>
<th>Herkomst</th>
<td>EMSO</td>
</tr>
<tr data-md-field="definitie" data-md-definition>
<th>Definitie</th>
<td>Tolheffing ten behoeve van het gebruik van verkeers- of waterwegen.</td>
</tr>
<tr data-md-field="herkomstDefinitie" data-md-detail>
<th>Herkomst definitie</th>
<td>EMSO</td>
</tr>
<tr data-md-field="begrip">
<th>Begrip</th>
<td>
<a href="https://definities.geostandaarden.nl/ibro/id/begrip/tol">https://definities.geostandaarden.nl/ibro/id/begrip/tol</a></td>
</tr>
<tr data-md-field="datumOpname" data-md-detail>
<th>Datum opname</th>
<td>2025-06-30</td>
</tr>
<tbody>
</tbody>
</table>

<section class="notoc">
<h5>Details generalisaties van Tol</h5>
<table id="informatiemodel_imibro_conceptueel_domein_gebruikzonetypen_objecttype_tol_generalisatie_dienstverlening" data-md-element="48ed0b29-91d1-40d3-8316-599a465d6f90" data-md-kind="Generalisatie" style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#Tol.generalisatie-Dienstverlening</td>
</tr>
<tr data-md-field="subtype">
<th>Subtype</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_gebruikzonetypen_objecttype_tol" data-md-ref="df64a08f-7ecb-4ca8-bfb7-4f593fe7a55c">Tol</a>
</td>
</tr>
<tr data-md-field="supertype">
<th>Supertype</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_gebruikzonetypen_objecttype_dienstverlening" data-md-ref="e99f1479-ed8d-4d89-a89b-d26fcaebe83c">Dienstverlening</a>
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
<h5>Overzicht relaties van Tol</h5>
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
Tol <a class="link" href="#informatiemodel_imibro_conceptueel_domein_gebruikzonetypen_objecttype_tol_generalisatie_dienstverlening" data-md-ref="48ed0b29-91d1-40d3-8316-599a465d6f90">is specialisatie van</a>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_gebruikzonetypen_objecttype_dienstverlening" data-md-ref="e99f1479-ed8d-4d89-a89b-d26fcaebe83c">Dienstverlening</a>
</td>
<td>
Levering van niet-fysieke goederen door een persoon, instantie of onderneming aan een andere partij.</td>
</tr>
</tbody>
</table>
</section>

</section>

<section id="informatiemodel_imibro_conceptueel_domein_gebruikzonetypen_objecttype_verkeerstoren" data-md-element="684ebe11-631e-43dd-97ef-57c39a509ab4" data-md-kind="Objecttype">
<h5>Verkeerstoren</h5>

<table style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#Verkeerstoren</td>
</tr>
<tr data-md-field="naam">
<th>Naam</th>
<td>Verkeerstoren</td>
</tr>
<tr data-md-field="herkomst" data-md-detail>
<th>Herkomst</th>
<td>EMSO</td>
</tr>
<tr data-md-field="definitie" data-md-definition>
<th>Definitie</th>
<td>Punt van waaruit verkeersregulatie te land, ter zee of in de lucht plaatsvindt.</td>
</tr>
<tr data-md-field="herkomstDefinitie" data-md-detail>
<th>Herkomst definitie</th>
<td>EMSO</td>
</tr>
<tr data-md-field="begrip">
<th>Begrip</th>
<td>
<a href="https://definities.geostandaarden.nl/ibro/id/begrip/verkeerstoren">https://definities.geostandaarden.nl/ibro/id/begrip/verkeerstoren</a></td>
</tr>
<tr data-md-field="datumOpname" data-md-detail>
<th>Datum opname</th>
<td>2025-06-30</td>
</tr>
<tbody>
</tbody>
</table>

<section class="notoc">
<h5>Details generalisaties van Verkeerstoren</h5>
<table id="informatiemodel_imibro_conceptueel_domein_gebruikzonetypen_objecttype_verkeerstoren_generalisatie_dienstverlening" data-md-element="75927de2-ee5c-48c0-a6f8-4b36cfbebea6" data-md-kind="Generalisatie" style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#Verkeerstoren.generalisatie-Dienstverlening</td>
</tr>
<tr data-md-field="subtype">
<th>Subtype</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_gebruikzonetypen_objecttype_verkeerstoren" data-md-ref="684ebe11-631e-43dd-97ef-57c39a509ab4">Verkeerstoren</a>
</td>
</tr>
<tr data-md-field="supertype">
<th>Supertype</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_gebruikzonetypen_objecttype_dienstverlening" data-md-ref="e99f1479-ed8d-4d89-a89b-d26fcaebe83c">Dienstverlening</a>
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
<h5>Overzicht relaties van Verkeerstoren</h5>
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
Verkeerstoren <a class="link" href="#informatiemodel_imibro_conceptueel_domein_gebruikzonetypen_objecttype_verkeerstoren_generalisatie_dienstverlening" data-md-ref="75927de2-ee5c-48c0-a6f8-4b36cfbebea6">is specialisatie van</a>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_gebruikzonetypen_objecttype_dienstverlening" data-md-ref="e99f1479-ed8d-4d89-a89b-d26fcaebe83c">Dienstverlening</a>
</td>
<td>
Levering van niet-fysieke goederen door een persoon, instantie of onderneming aan een andere partij.</td>
</tr>
</tbody>
</table>
</section>

</section>

<section id="informatiemodel_imibro_conceptueel_domein_gebruikzonetypen_objecttype_wasstraat" data-md-element="82741bb3-d82a-4d48-8b24-91d82319e53d" data-md-kind="Objecttype">
<h5>Wasstraat</h5>

<table style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#Wasstraat</td>
</tr>
<tr data-md-field="naam">
<th>Naam</th>
<td>Wasstraat</td>
</tr>
<tr data-md-field="herkomst" data-md-detail>
<th>Herkomst</th>
<td>EMSO</td>
</tr>
<tr data-md-field="definitie" data-md-definition>
<th>Definitie</th>
<td>Dienstverlening in de vorm van mechanische reiniging van de buitenzijde van voertuigen.</td>
</tr>
<tr data-md-field="herkomstDefinitie" data-md-detail>
<th>Herkomst definitie</th>
<td>EMSO</td>
</tr>
<tr data-md-field="begrip">
<th>Begrip</th>
<td>
<a href="https://definities.geostandaarden.nl/ibro/id/begrip/wasstraat">https://definities.geostandaarden.nl/ibro/id/begrip/wasstraat</a></td>
</tr>
<tr data-md-field="datumOpname" data-md-detail>
<th>Datum opname</th>
<td>2025-06-30</td>
</tr>
<tbody>
</tbody>
</table>

<section class="notoc">
<h5>Details generalisaties van Wasstraat</h5>
<table id="informatiemodel_imibro_conceptueel_domein_gebruikzonetypen_objecttype_wasstraat_generalisatie_dienstverlening" data-md-element="b7e28e03-4af4-4cf5-8ccc-987d60c99939" data-md-kind="Generalisatie" style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#Wasstraat.generalisatie-Dienstverlening</td>
</tr>
<tr data-md-field="subtype">
<th>Subtype</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_gebruikzonetypen_objecttype_wasstraat" data-md-ref="82741bb3-d82a-4d48-8b24-91d82319e53d">Wasstraat</a>
</td>
</tr>
<tr data-md-field="supertype">
<th>Supertype</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_gebruikzonetypen_objecttype_dienstverlening" data-md-ref="e99f1479-ed8d-4d89-a89b-d26fcaebe83c">Dienstverlening</a>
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
<h5>Overzicht relaties van Wasstraat</h5>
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
Wasstraat <a class="link" href="#informatiemodel_imibro_conceptueel_domein_gebruikzonetypen_objecttype_wasstraat_generalisatie_dienstverlening" data-md-ref="b7e28e03-4af4-4cf5-8ccc-987d60c99939">is specialisatie van</a>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_gebruikzonetypen_objecttype_dienstverlening" data-md-ref="e99f1479-ed8d-4d89-a89b-d26fcaebe83c">Dienstverlening</a>
</td>
<td>
Levering van niet-fysieke goederen door een persoon, instantie of onderneming aan een andere partij.</td>
</tr>
</tbody>
</table>
</section>

</section>
</section>

<section id="informatiemodel_imibro_conceptueel_domein_gebruikzonetypen_objecttype_energievoorziening" data-md-element="35cddbe2-b5d2-448b-a819-72746a18f6b3" data-md-kind="Objecttype">
<h4>Energievoorziening</h4>

<table style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#Energievoorziening</td>
</tr>
<tr data-md-field="naam">
<th>Naam</th>
<td>Energievoorziening</td>
</tr>
<tr data-md-field="herkomst" data-md-detail>
<th>Herkomst</th>
<td>EMSO</td>
</tr>
<tr data-md-field="definitie" data-md-definition>
<th>Definitie</th>
<td>Levering van elektriciteit en warmte aan consumenten en bedrijven.</td>
</tr>
<tr data-md-field="herkomstDefinitie" data-md-detail>
<th>Herkomst definitie</th>
<td>EMSO</td>
</tr>
<tr data-md-field="begrip">
<th>Begrip</th>
<td>
<a href="https://definities.geostandaarden.nl/ibro/id/begrip/energievoorziening">https://definities.geostandaarden.nl/ibro/id/begrip/energievoorziening</a></td>
</tr>
<tr data-md-field="datumOpname" data-md-detail>
<th>Datum opname</th>
<td>2025-06-30</td>
</tr>
<tbody>
</tbody>
</table>

<section class="notoc">
<h5>Details generalisaties van Energievoorziening</h5>
<table id="informatiemodel_imibro_conceptueel_domein_gebruikzonetypen_objecttype_energievoorziening_generalisatie_gebruikzone" data-md-element="fd84e5f9-cd5b-4233-bb20-703574e3c3b8" data-md-kind="Generalisatie" style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#Energievoorziening.generalisatie-Gebruikzone</td>
</tr>
<tr data-md-field="subtype">
<th>Subtype</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_gebruikzonetypen_objecttype_energievoorziening" data-md-ref="35cddbe2-b5d2-448b-a819-72746a18f6b3">Energievoorziening</a>
</td>
</tr>
<tr data-md-field="supertype">
<th>Supertype</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_gebouwen_objecttype_gebruikzone" data-md-ref="7dc89991-6592-4ca2-9005-5c389200857e">Gebruikzone</a>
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
<h5>Overzicht relaties van Energievoorziening</h5>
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
Energievoorziening <a class="link" href="#informatiemodel_imibro_conceptueel_domein_gebruikzonetypen_objecttype_energievoorziening_generalisatie_gebruikzone" data-md-ref="fd84e5f9-cd5b-4233-bb20-703574e3c3b8">is specialisatie van</a>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_gebouwen_objecttype_gebruikzone" data-md-ref="7dc89991-6592-4ca2-9005-5c389200857e">Gebruikzone</a>
</td>
<td>
De grootst mogelijke clustering van (aaneengesloten) ruimten en op dezelfde bouwlaag binnen een Pand (inclusief Panddelen), waarvoor geldt dat deze deel uit maakt van een zelfstandige eenheid van gebruik.</td>
</tr>
</tbody>
</table>
</section>

</section>

<section id="informatiemodel_imibro_conceptueel_domein_gebruikzonetypen_objecttype_groothandel" data-md-element="1c627bfd-59d3-451a-8759-7cc04316e2b9" data-md-kind="Objecttype">
<h4>Groothandel</h4>

<table style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#Groothandel</td>
</tr>
<tr data-md-field="naam">
<th>Naam</th>
<td>Groothandel</td>
</tr>
<tr data-md-field="herkomst" data-md-detail>
<th>Herkomst</th>
<td>EMSO</td>
</tr>
<tr data-md-field="definitie" data-md-definition>
<th>Definitie</th>
<td>Bedrijfsmatige levering van fysieke goederen aan bedrijfsmatige afnemers.</td>
</tr>
<tr data-md-field="herkomstDefinitie" data-md-detail>
<th>Herkomst definitie</th>
<td>EMSO</td>
</tr>
<tr data-md-field="begrip">
<th>Begrip</th>
<td>
<a href="https://definities.geostandaarden.nl/ibro/id/begrip/groothandel">https://definities.geostandaarden.nl/ibro/id/begrip/groothandel</a></td>
</tr>
<tr data-md-field="datumOpname" data-md-detail>
<th>Datum opname</th>
<td>2025-06-30</td>
</tr>
<tbody>
</tbody>
</table>

<section class="notoc">
<h5>Details generalisaties van Groothandel</h5>
<table id="informatiemodel_imibro_conceptueel_domein_gebruikzonetypen_objecttype_groothandel_generalisatie_gebruikzone" data-md-element="16e14a89-25f1-449a-91b4-76500ec7453d" data-md-kind="Generalisatie" style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#Groothandel.generalisatie-Gebruikzone</td>
</tr>
<tr data-md-field="subtype">
<th>Subtype</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_gebruikzonetypen_objecttype_groothandel" data-md-ref="1c627bfd-59d3-451a-8759-7cc04316e2b9">Groothandel</a>
</td>
</tr>
<tr data-md-field="supertype">
<th>Supertype</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_gebouwen_objecttype_gebruikzone" data-md-ref="7dc89991-6592-4ca2-9005-5c389200857e">Gebruikzone</a>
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
<h5>Overzicht relaties van Groothandel</h5>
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
Groothandel <a class="link" href="#informatiemodel_imibro_conceptueel_domein_gebruikzonetypen_objecttype_groothandel_generalisatie_gebruikzone" data-md-ref="16e14a89-25f1-449a-91b4-76500ec7453d">is specialisatie van</a>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_gebouwen_objecttype_gebruikzone" data-md-ref="7dc89991-6592-4ca2-9005-5c389200857e">Gebruikzone</a>
</td>
<td>
De grootst mogelijke clustering van (aaneengesloten) ruimten en op dezelfde bouwlaag binnen een Pand (inclusief Panddelen), waarvoor geldt dat deze deel uit maakt van een zelfstandige eenheid van gebruik.</td>
</tr>
</tbody>
</table>
</section>

<section id="informatiemodel_imibro_conceptueel_domein_gebruikzonetypen_objecttype_grossier" data-md-element="6fe1eeb9-9634-4f92-8a8c-d1e63cfeee91" data-md-kind="Objecttype">
<h5>Grossier</h5>

<table style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#Grossier</td>
</tr>
<tr data-md-field="naam">
<th>Naam</th>
<td>Grossier</td>
</tr>
<tr data-md-field="herkomst" data-md-detail>
<th>Herkomst</th>
<td>EMSO</td>
</tr>
<tr data-md-field="definitie" data-md-definition>
<th>Definitie</th>
<td>Activiteiten gericht op het in grote partijen inkopen van goederen en deze als tussenhandelaar doorverkopen aan detailhandel of andere professionele grootverbruikers.</td>
</tr>
<tr data-md-field="herkomstDefinitie" data-md-detail>
<th>Herkomst definitie</th>
<td>EMSO</td>
</tr>
<tr data-md-field="begrip">
<th>Begrip</th>
<td>
<a href="https://definities.geostandaarden.nl/ibro/id/begrip/grossier">https://definities.geostandaarden.nl/ibro/id/begrip/grossier</a></td>
</tr>
<tr data-md-field="datumOpname" data-md-detail>
<th>Datum opname</th>
<td>2025-06-30</td>
</tr>
<tbody>
</tbody>
</table>

<section class="notoc">
<h5>Details generalisaties van Grossier</h5>
<table id="informatiemodel_imibro_conceptueel_domein_gebruikzonetypen_objecttype_grossier_generalisatie_groothandel" data-md-element="e8725b0a-1753-4b19-996c-468f642e6fc1" data-md-kind="Generalisatie" style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#Grossier.generalisatie-Groothandel</td>
</tr>
<tr data-md-field="subtype">
<th>Subtype</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_gebruikzonetypen_objecttype_grossier" data-md-ref="6fe1eeb9-9634-4f92-8a8c-d1e63cfeee91">Grossier</a>
</td>
</tr>
<tr data-md-field="supertype">
<th>Supertype</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_gebruikzonetypen_objecttype_groothandel" data-md-ref="1c627bfd-59d3-451a-8759-7cc04316e2b9">Groothandel</a>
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
<h5>Overzicht relaties van Grossier</h5>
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
Grossier <a class="link" href="#informatiemodel_imibro_conceptueel_domein_gebruikzonetypen_objecttype_grossier_generalisatie_groothandel" data-md-ref="e8725b0a-1753-4b19-996c-468f642e6fc1">is specialisatie van</a>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_gebruikzonetypen_objecttype_groothandel" data-md-ref="1c627bfd-59d3-451a-8759-7cc04316e2b9">Groothandel</a>
</td>
<td>
Bedrijfsmatige levering van fysieke goederen aan bedrijfsmatige afnemers.</td>
</tr>
</tbody>
</table>
</section>

</section>

<section id="informatiemodel_imibro_conceptueel_domein_gebruikzonetypen_objecttype_veiling" data-md-element="eb0fc7bf-fdc4-457e-bf34-6162be4472da" data-md-kind="Objecttype">
<h5>Veiling</h5>

<table style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#Veiling</td>
</tr>
<tr data-md-field="naam">
<th>Naam</th>
<td>Veiling</td>
</tr>
<tr data-md-field="herkomst" data-md-detail>
<th>Herkomst</th>
<td>EMSO</td>
</tr>
<tr data-md-field="definitie" data-md-definition>
<th>Definitie</th>
<td>Activiteiten gericht op het op grote schaal openbaar verkopen van goederen.</td>
</tr>
<tr data-md-field="herkomstDefinitie" data-md-detail>
<th>Herkomst definitie</th>
<td>EMSO</td>
</tr>
<tr data-md-field="begrip">
<th>Begrip</th>
<td>
<a href="https://definities.geostandaarden.nl/ibro/id/begrip/veiling">https://definities.geostandaarden.nl/ibro/id/begrip/veiling</a></td>
</tr>
<tr data-md-field="datumOpname" data-md-detail>
<th>Datum opname</th>
<td>2025-06-30</td>
</tr>
<tbody>
</tbody>
</table>

<section class="notoc">
<h5>Details generalisaties van Veiling</h5>
<table id="informatiemodel_imibro_conceptueel_domein_gebruikzonetypen_objecttype_veiling_generalisatie_groothandel" data-md-element="249246c0-5f51-4bdc-b394-bb11659d57d8" data-md-kind="Generalisatie" style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#Veiling.generalisatie-Groothandel</td>
</tr>
<tr data-md-field="subtype">
<th>Subtype</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_gebruikzonetypen_objecttype_veiling" data-md-ref="eb0fc7bf-fdc4-457e-bf34-6162be4472da">Veiling</a>
</td>
</tr>
<tr data-md-field="supertype">
<th>Supertype</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_gebruikzonetypen_objecttype_groothandel" data-md-ref="1c627bfd-59d3-451a-8759-7cc04316e2b9">Groothandel</a>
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
<h5>Overzicht relaties van Veiling</h5>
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
Veiling <a class="link" href="#informatiemodel_imibro_conceptueel_domein_gebruikzonetypen_objecttype_veiling_generalisatie_groothandel" data-md-ref="249246c0-5f51-4bdc-b394-bb11659d57d8">is specialisatie van</a>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_gebruikzonetypen_objecttype_groothandel" data-md-ref="1c627bfd-59d3-451a-8759-7cc04316e2b9">Groothandel</a>
</td>
<td>
Bedrijfsmatige levering van fysieke goederen aan bedrijfsmatige afnemers.</td>
</tr>
</tbody>
</table>
</section>

</section>
</section>

<section id="informatiemodel_imibro_conceptueel_domein_gebruikzonetypen_objecttype_horeca" data-md-element="0d52c796-e1a1-45f7-9a21-bc03f3ce52b0" data-md-kind="Objecttype">
<h4>Horeca</h4>

<table style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#Horeca</td>
</tr>
<tr data-md-field="naam">
<th>Naam</th>
<td>Horeca</td>
</tr>
<tr data-md-field="herkomst" data-md-detail>
<th>Herkomst</th>
<td>EMSO</td>
</tr>
<tr data-md-field="definitie" data-md-definition>
<th>Definitie</th>
<td>Verstrekken van logies en/of bereide maaltijden, snacks en dranken aan gasten voor onmiddellijke consumptie.</td>
</tr>
<tr data-md-field="herkomstDefinitie" data-md-detail>
<th>Herkomst definitie</th>
<td>EMSO</td>
</tr>
<tr data-md-field="begrip">
<th>Begrip</th>
<td>
<a href="https://definities.geostandaarden.nl/ibro/id/begrip/horeca">https://definities.geostandaarden.nl/ibro/id/begrip/horeca</a></td>
</tr>
<tr data-md-field="datumOpname" data-md-detail>
<th>Datum opname</th>
<td>2025-06-30</td>
</tr>
<tbody>
</tbody>
</table>

<section class="notoc">
<h5>Details generalisaties van Horeca</h5>
<table id="informatiemodel_imibro_conceptueel_domein_gebruikzonetypen_objecttype_horeca_generalisatie_gebruikzone" data-md-element="50af59e1-1bc6-4d51-8bb5-09e2fb742c6a" data-md-kind="Generalisatie" style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#Horeca.generalisatie-Gebruikzone</td>
</tr>
<tr data-md-field="subtype">
<th>Subtype</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_gebruikzonetypen_objecttype_horeca" data-md-ref="0d52c796-e1a1-45f7-9a21-bc03f3ce52b0">Horeca</a>
</td>
</tr>
<tr data-md-field="supertype">
<th>Supertype</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_gebouwen_objecttype_gebruikzone" data-md-ref="7dc89991-6592-4ca2-9005-5c389200857e">Gebruikzone</a>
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
<h5>Overzicht relaties van Horeca</h5>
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
Horeca <a class="link" href="#informatiemodel_imibro_conceptueel_domein_gebruikzonetypen_objecttype_horeca_generalisatie_gebruikzone" data-md-ref="50af59e1-1bc6-4d51-8bb5-09e2fb742c6a">is specialisatie van</a>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_gebouwen_objecttype_gebruikzone" data-md-ref="7dc89991-6592-4ca2-9005-5c389200857e">Gebruikzone</a>
</td>
<td>
De grootst mogelijke clustering van (aaneengesloten) ruimten en op dezelfde bouwlaag binnen een Pand (inclusief Panddelen), waarvoor geldt dat deze deel uit maakt van een zelfstandige eenheid van gebruik.</td>
</tr>
</tbody>
</table>
</section>

<section id="informatiemodel_imibro_conceptueel_domein_gebruikzonetypen_objecttype_hotel" data-md-element="6a75a9f2-b1e7-4c5f-969d-8a39315c7b8d" data-md-kind="Objecttype">
<h5>Hotel</h5>

<table style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#Hotel</td>
</tr>
<tr data-md-field="naam">
<th>Naam</th>
<td>Hotel</td>
</tr>
<tr data-md-field="herkomst" data-md-detail>
<th>Herkomst</th>
<td>EMSO</td>
</tr>
<tr data-md-field="definitie" data-md-definition>
<th>Definitie</th>
<td>Dienstverlening gericht op het met een commercieel oogmerk aanbieden van overnachtingen.</td>
</tr>
<tr data-md-field="herkomstDefinitie" data-md-detail>
<th>Herkomst definitie</th>
<td>EMSO</td>
</tr>
<tr data-md-field="begrip">
<th>Begrip</th>
<td>
<a href="https://definities.geostandaarden.nl/ibro/id/begrip/hotel">https://definities.geostandaarden.nl/ibro/id/begrip/hotel</a></td>
</tr>
<tr data-md-field="datumOpname" data-md-detail>
<th>Datum opname</th>
<td>2025-06-30</td>
</tr>
<tbody>
</tbody>
</table>

<section class="notoc">
<h5>Details generalisaties van Hotel</h5>
<table id="informatiemodel_imibro_conceptueel_domein_gebruikzonetypen_objecttype_hotel_generalisatie_horeca" data-md-element="4505fa4a-8239-4bbf-99a8-b725bbb12068" data-md-kind="Generalisatie" style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#Hotel.generalisatie-Horeca</td>
</tr>
<tr data-md-field="subtype">
<th>Subtype</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_gebruikzonetypen_objecttype_hotel" data-md-ref="6a75a9f2-b1e7-4c5f-969d-8a39315c7b8d">Hotel</a>
</td>
</tr>
<tr data-md-field="supertype">
<th>Supertype</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_gebruikzonetypen_objecttype_horeca" data-md-ref="0d52c796-e1a1-45f7-9a21-bc03f3ce52b0">Horeca</a>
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
<h5>Overzicht relaties van Hotel</h5>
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
Hotel <a class="link" href="#informatiemodel_imibro_conceptueel_domein_gebruikzonetypen_objecttype_hotel_generalisatie_horeca" data-md-ref="4505fa4a-8239-4bbf-99a8-b725bbb12068">is specialisatie van</a>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_gebruikzonetypen_objecttype_horeca" data-md-ref="0d52c796-e1a1-45f7-9a21-bc03f3ce52b0">Horeca</a>
</td>
<td>
Verstrekken van logies en/of bereide maaltijden, snacks en dranken aan gasten voor onmiddellijke consumptie.</td>
</tr>
</tbody>
</table>
</section>

</section>

<section id="informatiemodel_imibro_conceptueel_domein_gebruikzonetypen_objecttype_strandpaviljoen" data-md-element="e5323326-ec59-4178-a7f2-39cf4cd7ceca" data-md-kind="Objecttype">
<h5>Strandpaviljoen</h5>

<table style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#Strandpaviljoen</td>
</tr>
<tr data-md-field="naam">
<th>Naam</th>
<td>Strandpaviljoen</td>
</tr>
<tr data-md-field="herkomst" data-md-detail>
<th>Herkomst</th>
<td>EMSO</td>
</tr>
<tr data-md-field="definitie" data-md-definition>
<th>Definitie</th>
<td>Verstrekken van bereide maaltijden, snacks en dranken aan gasten voor onmiddellijke consumptie vanuit een op het strand gelegen voorziening.</td>
</tr>
<tr data-md-field="herkomstDefinitie" data-md-detail>
<th>Herkomst definitie</th>
<td>EMSO</td>
</tr>
<tr data-md-field="begrip">
<th>Begrip</th>
<td>
<a href="https://definities.geostandaarden.nl/ibro/id/begrip/strandpaviljoen">https://definities.geostandaarden.nl/ibro/id/begrip/strandpaviljoen</a></td>
</tr>
<tr data-md-field="datumOpname" data-md-detail>
<th>Datum opname</th>
<td>2025-06-30</td>
</tr>
<tbody>
</tbody>
</table>

<section class="notoc">
<h5>Details generalisaties van Strandpaviljoen</h5>
<table id="informatiemodel_imibro_conceptueel_domein_gebruikzonetypen_objecttype_strandpaviljoen_generalisatie_horeca" data-md-element="136c5b1a-b9ce-45ea-bf8e-7c4a02ee3019" data-md-kind="Generalisatie" style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#Strandpaviljoen.generalisatie-Horeca</td>
</tr>
<tr data-md-field="subtype">
<th>Subtype</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_gebruikzonetypen_objecttype_strandpaviljoen" data-md-ref="e5323326-ec59-4178-a7f2-39cf4cd7ceca">Strandpaviljoen</a>
</td>
</tr>
<tr data-md-field="supertype">
<th>Supertype</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_gebruikzonetypen_objecttype_horeca" data-md-ref="0d52c796-e1a1-45f7-9a21-bc03f3ce52b0">Horeca</a>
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
<h5>Overzicht relaties van Strandpaviljoen</h5>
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
Strandpaviljoen <a class="link" href="#informatiemodel_imibro_conceptueel_domein_gebruikzonetypen_objecttype_strandpaviljoen_generalisatie_horeca" data-md-ref="136c5b1a-b9ce-45ea-bf8e-7c4a02ee3019">is specialisatie van</a>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_gebruikzonetypen_objecttype_horeca" data-md-ref="0d52c796-e1a1-45f7-9a21-bc03f3ce52b0">Horeca</a>
</td>
<td>
Verstrekken van logies en/of bereide maaltijden, snacks en dranken aan gasten voor onmiddellijke consumptie.</td>
</tr>
</tbody>
</table>
</section>

</section>
</section>

<section id="informatiemodel_imibro_conceptueel_domein_gebruikzonetypen_objecttype_industrie" data-md-element="2f34cd53-de01-416c-a00d-5995d7818df2" data-md-kind="Objecttype">
<h4>Industrie</h4>

<table style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#Industrie</td>
</tr>
<tr data-md-field="naam">
<th>Naam</th>
<td>Industrie</td>
</tr>
<tr data-md-field="herkomst" data-md-detail>
<th>Herkomst</th>
<td>EMSO</td>
</tr>
<tr data-md-field="definitie" data-md-definition>
<th>Definitie</th>
<td>Met een hoge graad van mechanisering en automatisering produceren van materiële goederen of artikelen.</td>
</tr>
<tr data-md-field="herkomstDefinitie" data-md-detail>
<th>Herkomst definitie</th>
<td>EMSO</td>
</tr>
<tr data-md-field="begrip">
<th>Begrip</th>
<td>
<a href="https://definities.geostandaarden.nl/ibro/id/begrip/industrie_feitelijk_gebruik">https://definities.geostandaarden.nl/ibro/id/begrip/industrie_feitelijk_gebruik</a></td>
</tr>
<tr data-md-field="datumOpname" data-md-detail>
<th>Datum opname</th>
<td>2025-06-30</td>
</tr>
<tbody>
</tbody>
</table>

<section class="notoc">
<h5>Details generalisaties van Industrie</h5>
<table id="informatiemodel_imibro_conceptueel_domein_gebruikzonetypen_objecttype_industrie_generalisatie_gebruikzone" data-md-element="427709a1-8a7a-47f1-a127-80a2e6cc3288" data-md-kind="Generalisatie" style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#Industrie.generalisatie-Gebruikzone</td>
</tr>
<tr data-md-field="subtype">
<th>Subtype</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_gebruikzonetypen_objecttype_industrie" data-md-ref="2f34cd53-de01-416c-a00d-5995d7818df2">Industrie</a>
</td>
</tr>
<tr data-md-field="supertype">
<th>Supertype</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_gebouwen_objecttype_gebruikzone" data-md-ref="7dc89991-6592-4ca2-9005-5c389200857e">Gebruikzone</a>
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
<h5>Overzicht relaties van Industrie</h5>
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
Industrie <a class="link" href="#informatiemodel_imibro_conceptueel_domein_gebruikzonetypen_objecttype_industrie_generalisatie_gebruikzone" data-md-ref="427709a1-8a7a-47f1-a127-80a2e6cc3288">is specialisatie van</a>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_gebouwen_objecttype_gebruikzone" data-md-ref="7dc89991-6592-4ca2-9005-5c389200857e">Gebruikzone</a>
</td>
<td>
De grootst mogelijke clustering van (aaneengesloten) ruimten en op dezelfde bouwlaag binnen een Pand (inclusief Panddelen), waarvoor geldt dat deze deel uit maakt van een zelfstandige eenheid van gebruik.</td>
</tr>
</tbody>
</table>
</section>

<section id="informatiemodel_imibro_conceptueel_domein_gebruikzonetypen_objecttype_werf" data-md-element="752dd182-d132-475c-b21f-001053c9fd81" data-md-kind="Objecttype">
<h5>Werf</h5>

<table style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#Werf</td>
</tr>
<tr data-md-field="naam">
<th>Naam</th>
<td>Werf</td>
</tr>
<tr data-md-field="herkomst" data-md-detail>
<th>Herkomst</th>
<td>EMSO</td>
</tr>
<tr data-md-field="definitie" data-md-definition>
<th>Definitie</th>
<td>Werkplaats waar schepen worden gebouwd of hersteld.</td>
</tr>
<tr data-md-field="herkomstDefinitie" data-md-detail>
<th>Herkomst definitie</th>
<td>EMSO</td>
</tr>
<tr data-md-field="begrip">
<th>Begrip</th>
<td>
<a href="https://definities.geostandaarden.nl/ibro/id/begrip/werf">https://definities.geostandaarden.nl/ibro/id/begrip/werf</a></td>
</tr>
<tr data-md-field="datumOpname" data-md-detail>
<th>Datum opname</th>
<td>2025-06-30</td>
</tr>
<tbody>
</tbody>
</table>

<section class="notoc">
<h5>Details generalisaties van Werf</h5>
<table id="informatiemodel_imibro_conceptueel_domein_gebruikzonetypen_objecttype_werf_generalisatie_industrie" data-md-element="fbea4011-7f0d-45dd-b93c-5dfde2eb05ca" data-md-kind="Generalisatie" style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#Werf.generalisatie-Industrie</td>
</tr>
<tr data-md-field="subtype">
<th>Subtype</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_gebruikzonetypen_objecttype_werf" data-md-ref="752dd182-d132-475c-b21f-001053c9fd81">Werf</a>
</td>
</tr>
<tr data-md-field="supertype">
<th>Supertype</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_gebruikzonetypen_objecttype_industrie" data-md-ref="2f34cd53-de01-416c-a00d-5995d7818df2">Industrie</a>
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
<h5>Overzicht relaties van Werf</h5>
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
Werf <a class="link" href="#informatiemodel_imibro_conceptueel_domein_gebruikzonetypen_objecttype_werf_generalisatie_industrie" data-md-ref="fbea4011-7f0d-45dd-b93c-5dfde2eb05ca">is specialisatie van</a>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_gebruikzonetypen_objecttype_industrie" data-md-ref="2f34cd53-de01-416c-a00d-5995d7818df2">Industrie</a>
</td>
<td>
Met een hoge graad van mechanisering en automatisering produceren van materiële goederen of artikelen.</td>
</tr>
</tbody>
</table>
</section>

</section>
</section>

<section id="informatiemodel_imibro_conceptueel_domein_gebruikzonetypen_objecttype_kantoor" data-md-element="f34c5e79-0463-442d-831f-10140e28d15c" data-md-kind="Objecttype">
<h4>Kantoor</h4>

<table style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#Kantoor</td>
</tr>
<tr data-md-field="naam">
<th>Naam</th>
<td>Kantoor</td>
</tr>
<tr data-md-field="herkomst" data-md-detail>
<th>Herkomst</th>
<td>EMSO</td>
</tr>
<tr data-md-field="definitie" data-md-definition>
<th>Definitie</th>
<td>Uitoefening van een bedrijf, beroep of dienst waarin geen product wordt vervaardigd maar uitsluitend dienstverlening wordt bedreven.</td>
</tr>
<tr data-md-field="herkomstDefinitie" data-md-detail>
<th>Herkomst definitie</th>
<td>EMSO</td>
</tr>
<tr data-md-field="begrip">
<th>Begrip</th>
<td>
<a href="https://definities.geostandaarden.nl/ibro/id/begrip/kantoor_feitelijk_gebruik">https://definities.geostandaarden.nl/ibro/id/begrip/kantoor_feitelijk_gebruik</a></td>
</tr>
<tr data-md-field="datumOpname" data-md-detail>
<th>Datum opname</th>
<td>2025-06-30</td>
</tr>
<tbody>
</tbody>
</table>

<section class="notoc">
<h5>Details generalisaties van Kantoor</h5>
<table id="informatiemodel_imibro_conceptueel_domein_gebruikzonetypen_objecttype_kantoor_generalisatie_gebruikzone" data-md-element="dd385a91-bc34-4608-8c1d-95f309f20f8c" data-md-kind="Generalisatie" style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#Kantoor.generalisatie-Gebruikzone</td>
</tr>
<tr data-md-field="subtype">
<th>Subtype</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_gebruikzonetypen_objecttype_kantoor" data-md-ref="f34c5e79-0463-442d-831f-10140e28d15c">Kantoor</a>
</td>
</tr>
<tr data-md-field="supertype">
<th>Supertype</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_gebouwen_objecttype_gebruikzone" data-md-ref="7dc89991-6592-4ca2-9005-5c389200857e">Gebruikzone</a>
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
<h5>Overzicht relaties van Kantoor</h5>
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
Kantoor <a class="link" href="#informatiemodel_imibro_conceptueel_domein_gebruikzonetypen_objecttype_kantoor_generalisatie_gebruikzone" data-md-ref="dd385a91-bc34-4608-8c1d-95f309f20f8c">is specialisatie van</a>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_gebouwen_objecttype_gebruikzone" data-md-ref="7dc89991-6592-4ca2-9005-5c389200857e">Gebruikzone</a>
</td>
<td>
De grootst mogelijke clustering van (aaneengesloten) ruimten en op dezelfde bouwlaag binnen een Pand (inclusief Panddelen), waarvoor geldt dat deze deel uit maakt van een zelfstandige eenheid van gebruik.</td>
</tr>
</tbody>
</table>
</section>

</section>

<section id="informatiemodel_imibro_conceptueel_domein_gebruikzonetypen_objecttype_kunst" data-md-element="5d0ae790-d363-4165-b261-04ea194cdefb" data-md-kind="Objecttype">
<h4>Kunst</h4>

<table style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#Kunst</td>
</tr>
<tr data-md-field="naam">
<th>Naam</th>
<td>Kunst</td>
</tr>
<tr data-md-field="herkomst" data-md-detail>
<th>Herkomst</th>
<td>EMSO</td>
</tr>
<tr data-md-field="definitie" data-md-definition>
<th>Definitie</th>
<td>Activiteiten waarin met behulp van vaardigheden en verbeelding unieke creatieve producten worden gecreëerd.</td>
</tr>
<tr data-md-field="herkomstDefinitie" data-md-detail>
<th>Herkomst definitie</th>
<td>EMSO</td>
</tr>
<tr data-md-field="begrip">
<th>Begrip</th>
<td>
<a href="https://definities.geostandaarden.nl/ibro/id/begrip/kunst">https://definities.geostandaarden.nl/ibro/id/begrip/kunst</a></td>
</tr>
<tr data-md-field="datumOpname" data-md-detail>
<th>Datum opname</th>
<td>2025-06-30</td>
</tr>
<tbody>
</tbody>
</table>

<section class="notoc">
<h5>Details generalisaties van Kunst</h5>
<table id="informatiemodel_imibro_conceptueel_domein_gebruikzonetypen_objecttype_kunst_generalisatie_gebruikzone" data-md-element="be5dfa58-ad98-469b-b91c-dbbf652faae5" data-md-kind="Generalisatie" style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#Kunst.generalisatie-Gebruikzone</td>
</tr>
<tr data-md-field="subtype">
<th>Subtype</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_gebruikzonetypen_objecttype_kunst" data-md-ref="5d0ae790-d363-4165-b261-04ea194cdefb">Kunst</a>
</td>
</tr>
<tr data-md-field="supertype">
<th>Supertype</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_gebouwen_objecttype_gebruikzone" data-md-ref="7dc89991-6592-4ca2-9005-5c389200857e">Gebruikzone</a>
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
<h5>Overzicht relaties van Kunst</h5>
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
Kunst <a class="link" href="#informatiemodel_imibro_conceptueel_domein_gebruikzonetypen_objecttype_kunst_generalisatie_gebruikzone" data-md-ref="be5dfa58-ad98-469b-b91c-dbbf652faae5">is specialisatie van</a>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_gebouwen_objecttype_gebruikzone" data-md-ref="7dc89991-6592-4ca2-9005-5c389200857e">Gebruikzone</a>
</td>
<td>
De grootst mogelijke clustering van (aaneengesloten) ruimten en op dezelfde bouwlaag binnen een Pand (inclusief Panddelen), waarvoor geldt dat deze deel uit maakt van een zelfstandige eenheid van gebruik.</td>
</tr>
</tbody>
</table>
</section>

<section id="informatiemodel_imibro_conceptueel_domein_gebruikzonetypen_objecttype_bioscoop" data-md-element="b024e23d-7234-4f47-a6f6-d022eae7f1c1" data-md-kind="Objecttype">
<h5>Bioscoop</h5>

<table style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#Bioscoop</td>
</tr>
<tr data-md-field="naam">
<th>Naam</th>
<td>Bioscoop</td>
</tr>
<tr data-md-field="herkomst" data-md-detail>
<th>Herkomst</th>
<td>EMSO</td>
</tr>
<tr data-md-field="definitie" data-md-definition>
<th>Definitie</th>
<td>Publieke uitgaansgelegenheid die speciaal is bedoeld voor het bekijken van films.</td>
</tr>
<tr data-md-field="herkomstDefinitie" data-md-detail>
<th>Herkomst definitie</th>
<td>EMSO</td>
</tr>
<tr data-md-field="begrip">
<th>Begrip</th>
<td>
<a href="https://definities.geostandaarden.nl/ibro/id/begrip/bioscoop">https://definities.geostandaarden.nl/ibro/id/begrip/bioscoop</a></td>
</tr>
<tr data-md-field="datumOpname" data-md-detail>
<th>Datum opname</th>
<td>2025-06-30</td>
</tr>
<tbody>
</tbody>
</table>

<section class="notoc">
<h5>Details generalisaties van Bioscoop</h5>
<table id="informatiemodel_imibro_conceptueel_domein_gebruikzonetypen_objecttype_bioscoop_generalisatie_kunst" data-md-element="7fb9989b-dc66-4a95-bbf3-cb370186120d" data-md-kind="Generalisatie" style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#Bioscoop.generalisatie-Kunst</td>
</tr>
<tr data-md-field="subtype">
<th>Subtype</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_gebruikzonetypen_objecttype_bioscoop" data-md-ref="b024e23d-7234-4f47-a6f6-d022eae7f1c1">Bioscoop</a>
</td>
</tr>
<tr data-md-field="supertype">
<th>Supertype</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_gebruikzonetypen_objecttype_kunst" data-md-ref="5d0ae790-d363-4165-b261-04ea194cdefb">Kunst</a>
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
<h5>Overzicht relaties van Bioscoop</h5>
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
Bioscoop <a class="link" href="#informatiemodel_imibro_conceptueel_domein_gebruikzonetypen_objecttype_bioscoop_generalisatie_kunst" data-md-ref="7fb9989b-dc66-4a95-bbf3-cb370186120d">is specialisatie van</a>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_gebruikzonetypen_objecttype_kunst" data-md-ref="5d0ae790-d363-4165-b261-04ea194cdefb">Kunst</a>
</td>
<td>
Activiteiten waarin met behulp van vaardigheden en verbeelding unieke creatieve producten worden gecreëerd.</td>
</tr>
</tbody>
</table>
</section>

</section>

<section id="informatiemodel_imibro_conceptueel_domein_gebruikzonetypen_objecttype_museum" data-md-element="a80425e2-acd7-4497-9818-0e64831cf470" data-md-kind="Objecttype">
<h5>Museum</h5>

<table style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#Museum</td>
</tr>
<tr data-md-field="naam">
<th>Naam</th>
<td>Museum</td>
</tr>
<tr data-md-field="herkomst" data-md-detail>
<th>Herkomst</th>
<td>EMSO</td>
</tr>
<tr data-md-field="definitie" data-md-definition>
<th>Definitie</th>
<td>Activiteiten gericht op het bijeenbrengen en (ten minste voor een gedeelte) voortdurend voor het publiek uitstallen van materiële en immateriële getuigenissen van de mens en zijn omgeving.</td>
</tr>
<tr data-md-field="herkomstDefinitie" data-md-detail>
<th>Herkomst definitie</th>
<td>EMSO</td>
</tr>
<tr data-md-field="begrip">
<th>Begrip</th>
<td>
<a href="https://definities.geostandaarden.nl/ibro/id/begrip/museum">https://definities.geostandaarden.nl/ibro/id/begrip/museum</a></td>
</tr>
<tr data-md-field="datumOpname" data-md-detail>
<th>Datum opname</th>
<td>2025-06-30</td>
</tr>
<tbody>
</tbody>
</table>

<section class="notoc">
<h5>Details generalisaties van Museum</h5>
<table id="informatiemodel_imibro_conceptueel_domein_gebruikzonetypen_objecttype_museum_generalisatie_kunst" data-md-element="309bb948-7695-4afd-b93c-1e1720c0d10a" data-md-kind="Generalisatie" style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#Museum.generalisatie-Kunst</td>
</tr>
<tr data-md-field="subtype">
<th>Subtype</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_gebruikzonetypen_objecttype_museum" data-md-ref="a80425e2-acd7-4497-9818-0e64831cf470">Museum</a>
</td>
</tr>
<tr data-md-field="supertype">
<th>Supertype</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_gebruikzonetypen_objecttype_kunst" data-md-ref="5d0ae790-d363-4165-b261-04ea194cdefb">Kunst</a>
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
<h5>Overzicht relaties van Museum</h5>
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
Museum <a class="link" href="#informatiemodel_imibro_conceptueel_domein_gebruikzonetypen_objecttype_museum_generalisatie_kunst" data-md-ref="309bb948-7695-4afd-b93c-1e1720c0d10a">is specialisatie van</a>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_gebruikzonetypen_objecttype_kunst" data-md-ref="5d0ae790-d363-4165-b261-04ea194cdefb">Kunst</a>
</td>
<td>
Activiteiten waarin met behulp van vaardigheden en verbeelding unieke creatieve producten worden gecreëerd.</td>
</tr>
</tbody>
</table>
</section>

</section>

<section id="informatiemodel_imibro_conceptueel_domein_gebruikzonetypen_objecttype_podiumkunst" data-md-element="ff14c319-310f-482a-ba84-f801f31858f6" data-md-kind="Objecttype">
<h5>Podiumkunst</h5>

<table style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#Podiumkunst</td>
</tr>
<tr data-md-field="naam">
<th>Naam</th>
<td>Podiumkunst</td>
</tr>
<tr data-md-field="herkomst" data-md-detail>
<th>Herkomst</th>
<td>EMSO</td>
</tr>
<tr data-md-field="definitie" data-md-definition>
<th>Definitie</th>
<td>Publieke uitgaansgelegenheid bedoeld voor vormen van kunst die uitgevoerd worden op een podium in de aanwezigheid van publiek.</td>
</tr>
<tr data-md-field="herkomstDefinitie" data-md-detail>
<th>Herkomst definitie</th>
<td>EMSO</td>
</tr>
<tr data-md-field="begrip">
<th>Begrip</th>
<td>
 https://definities.geostandaarden.nl/ibro/id/begrip/podiumkunst_feitelijk_gebruik</td>
</tr>
<tr data-md-field="datumOpname" data-md-detail>
<th>Datum opname</th>
<td>2025-06-30</td>
</tr>
<tbody>
</tbody>
</table>

<section class="notoc">
<h5>Details generalisaties van Podiumkunst</h5>
<table id="informatiemodel_imibro_conceptueel_domein_gebruikzonetypen_objecttype_podiumkunst_generalisatie_kunst" data-md-element="8d0f430d-6939-4469-8d89-ae10a8a9ccfd" data-md-kind="Generalisatie" style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#Podiumkunst.generalisatie-Kunst</td>
</tr>
<tr data-md-field="subtype">
<th>Subtype</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_gebruikzonetypen_objecttype_podiumkunst" data-md-ref="ff14c319-310f-482a-ba84-f801f31858f6">Podiumkunst</a>
</td>
</tr>
<tr data-md-field="supertype">
<th>Supertype</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_gebruikzonetypen_objecttype_kunst" data-md-ref="5d0ae790-d363-4165-b261-04ea194cdefb">Kunst</a>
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
<h5>Overzicht relaties van Podiumkunst</h5>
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
Podiumkunst <a class="link" href="#informatiemodel_imibro_conceptueel_domein_gebruikzonetypen_objecttype_podiumkunst_generalisatie_kunst" data-md-ref="8d0f430d-6939-4469-8d89-ae10a8a9ccfd">is specialisatie van</a>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_gebruikzonetypen_objecttype_kunst" data-md-ref="5d0ae790-d363-4165-b261-04ea194cdefb">Kunst</a>
</td>
<td>
Activiteiten waarin met behulp van vaardigheden en verbeelding unieke creatieve producten worden gecreëerd.</td>
</tr>
</tbody>
</table>
</section>

</section>
</section>

<section id="informatiemodel_imibro_conceptueel_domein_gebruikzonetypen_objecttype_onderwijs" data-md-element="d6edb2ae-b30c-40cf-9666-735aaec19717" data-md-kind="Objecttype">
<h4>Onderwijs</h4>

<table style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#Onderwijs</td>
</tr>
<tr data-md-field="naam">
<th>Naam</th>
<td>Onderwijs</td>
</tr>
<tr data-md-field="herkomst" data-md-detail>
<th>Herkomst</th>
<td>EMSO</td>
</tr>
<tr data-md-field="definitie" data-md-definition>
<th>Definitie</th>
<td>Activiteiten gericht op het overbrengen van kennis, vaardigheden en attitudes met vooraf vastgelegde doelen.</td>
</tr>
<tr data-md-field="herkomstDefinitie" data-md-detail>
<th>Herkomst definitie</th>
<td>EMSO</td>
</tr>
<tr data-md-field="begrip">
<th>Begrip</th>
<td>
<a href="https://definities.geostandaarden.nl/ibro/id/begrip/onderwijs_feitelijk_gebruik">https://definities.geostandaarden.nl/ibro/id/begrip/onderwijs_feitelijk_gebruik</a></td>
</tr>
<tr data-md-field="datumOpname" data-md-detail>
<th>Datum opname</th>
<td>2025-06-30</td>
</tr>
<tbody>
</tbody>
</table>

<section class="notoc">
<h5>Details generalisaties van Onderwijs</h5>
<table id="informatiemodel_imibro_conceptueel_domein_gebruikzonetypen_objecttype_onderwijs_generalisatie_gebruikzone" data-md-element="88d23c2f-79aa-4f9e-b03a-e4c4f37364a4" data-md-kind="Generalisatie" style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#Onderwijs.generalisatie-Gebruikzone</td>
</tr>
<tr data-md-field="subtype">
<th>Subtype</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_gebruikzonetypen_objecttype_onderwijs" data-md-ref="d6edb2ae-b30c-40cf-9666-735aaec19717">Onderwijs</a>
</td>
</tr>
<tr data-md-field="supertype">
<th>Supertype</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_gebouwen_objecttype_gebruikzone" data-md-ref="7dc89991-6592-4ca2-9005-5c389200857e">Gebruikzone</a>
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
<h5>Overzicht relaties van Onderwijs</h5>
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
Onderwijs <a class="link" href="#informatiemodel_imibro_conceptueel_domein_gebruikzonetypen_objecttype_onderwijs_generalisatie_gebruikzone" data-md-ref="88d23c2f-79aa-4f9e-b03a-e4c4f37364a4">is specialisatie van</a>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_gebouwen_objecttype_gebruikzone" data-md-ref="7dc89991-6592-4ca2-9005-5c389200857e">Gebruikzone</a>
</td>
<td>
De grootst mogelijke clustering van (aaneengesloten) ruimten en op dezelfde bouwlaag binnen een Pand (inclusief Panddelen), waarvoor geldt dat deze deel uit maakt van een zelfstandige eenheid van gebruik.</td>
</tr>
</tbody>
</table>
</section>

</section>

<section id="informatiemodel_imibro_conceptueel_domein_gebruikzonetypen_objecttype_opslag" data-md-element="aebdb044-c5a6-410d-9962-ddfd717078b5" data-md-kind="Objecttype">
<h4>Opslag</h4>

<table style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#Opslag</td>
</tr>
<tr data-md-field="naam">
<th>Naam</th>
<td>Opslag</td>
</tr>
<tr data-md-field="herkomst" data-md-detail>
<th>Herkomst</th>
<td>EMSO</td>
</tr>
<tr data-md-field="definitie" data-md-definition>
<th>Definitie</th>
<td>Activiteiten gericht op het voor kortere of langere tijd bewaren van goederen.</td>
</tr>
<tr data-md-field="herkomstDefinitie" data-md-detail>
<th>Herkomst definitie</th>
<td>EMSO</td>
</tr>
<tr data-md-field="begrip">
<th>Begrip</th>
<td>
<a href="https://definities.geostandaarden.nl/ibro/id/begrip/opslag">https://definities.geostandaarden.nl/ibro/id/begrip/opslag</a></td>
</tr>
<tr data-md-field="datumOpname" data-md-detail>
<th>Datum opname</th>
<td>2025-06-30</td>
</tr>
<tbody>
</tbody>
</table>

<section class="notoc">
<h5>Details generalisaties van Opslag</h5>
<table id="informatiemodel_imibro_conceptueel_domein_gebruikzonetypen_objecttype_opslag_generalisatie_gebruikzone" data-md-element="3a8d5dc3-d0ea-4696-a389-0e132c8c4a12" data-md-kind="Generalisatie" style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#Opslag.generalisatie-Gebruikzone</td>
</tr>
<tr data-md-field="subtype">
<th>Subtype</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_gebruikzonetypen_objecttype_opslag" data-md-ref="aebdb044-c5a6-410d-9962-ddfd717078b5">Opslag</a>
</td>
</tr>
<tr data-md-field="supertype">
<th>Supertype</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_gebouwen_objecttype_gebruikzone" data-md-ref="7dc89991-6592-4ca2-9005-5c389200857e">Gebruikzone</a>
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
<h5>Overzicht relaties van Opslag</h5>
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
Opslag <a class="link" href="#informatiemodel_imibro_conceptueel_domein_gebruikzonetypen_objecttype_opslag_generalisatie_gebruikzone" data-md-ref="3a8d5dc3-d0ea-4696-a389-0e132c8c4a12">is specialisatie van</a>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_gebouwen_objecttype_gebruikzone" data-md-ref="7dc89991-6592-4ca2-9005-5c389200857e">Gebruikzone</a>
</td>
<td>
De grootst mogelijke clustering van (aaneengesloten) ruimten en op dezelfde bouwlaag binnen een Pand (inclusief Panddelen), waarvoor geldt dat deze deel uit maakt van een zelfstandige eenheid van gebruik.</td>
</tr>
</tbody>
</table>
</section>

<section id="informatiemodel_imibro_conceptueel_domein_gebruikzonetypen_objecttype_distributiecentrum" data-md-element="d57d9ab1-2d80-4af8-b842-8eee7c4c430e" data-md-kind="Objecttype">
<h5>Distributiecentrum</h5>

<table style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#Distributiecentrum</td>
</tr>
<tr data-md-field="naam">
<th>Naam</th>
<td>Distributiecentrum</td>
</tr>
<tr data-md-field="herkomst" data-md-detail>
<th>Herkomst</th>
<td>EMSO</td>
</tr>
<tr data-md-field="definitie" data-md-definition>
<th>Definitie</th>
<td>Activiteiten gericht op het vanaf een geconcentreerde locatie verspreiden van goederen door een bedrijf.</td>
</tr>
<tr data-md-field="herkomstDefinitie" data-md-detail>
<th>Herkomst definitie</th>
<td>EMSO</td>
</tr>
<tr data-md-field="begrip">
<th>Begrip</th>
<td>
<a href="https://definities.geostandaarden.nl/ibro/id/begrip/distributiecentrum">https://definities.geostandaarden.nl/ibro/id/begrip/distributiecentrum</a></td>
</tr>
<tr data-md-field="datumOpname" data-md-detail>
<th>Datum opname</th>
<td>2025-06-30</td>
</tr>
<tbody>
</tbody>
</table>

<section class="notoc">
<h5>Details generalisaties van Distributiecentrum</h5>
<table id="informatiemodel_imibro_conceptueel_domein_gebruikzonetypen_objecttype_distributiecentrum_generalisatie_opslag" data-md-element="34631de0-f29a-4188-9da6-af01af751272" data-md-kind="Generalisatie" style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#Distributiecentrum.generalisatie-Opslag</td>
</tr>
<tr data-md-field="subtype">
<th>Subtype</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_gebruikzonetypen_objecttype_distributiecentrum" data-md-ref="d57d9ab1-2d80-4af8-b842-8eee7c4c430e">Distributiecentrum</a>
</td>
</tr>
<tr data-md-field="supertype">
<th>Supertype</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_gebruikzonetypen_objecttype_opslag" data-md-ref="aebdb044-c5a6-410d-9962-ddfd717078b5">Opslag</a>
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
<h5>Overzicht relaties van Distributiecentrum</h5>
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
Distributiecentrum <a class="link" href="#informatiemodel_imibro_conceptueel_domein_gebruikzonetypen_objecttype_distributiecentrum_generalisatie_opslag" data-md-ref="34631de0-f29a-4188-9da6-af01af751272">is specialisatie van</a>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_gebruikzonetypen_objecttype_opslag" data-md-ref="aebdb044-c5a6-410d-9962-ddfd717078b5">Opslag</a>
</td>
<td>
Activiteiten gericht op het voor kortere of langere tijd bewaren van goederen.</td>
</tr>
</tbody>
</table>
</section>

</section>

<section id="informatiemodel_imibro_conceptueel_domein_gebruikzonetypen_objecttype_koelcel" data-md-element="c9fd5a7f-f065-4652-8e8f-5fbdc8b17e27" data-md-kind="Objecttype">
<h5>Koelcel</h5>

<table style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#Koelcel</td>
</tr>
<tr data-md-field="naam">
<th>Naam</th>
<td>Koelcel</td>
</tr>
<tr data-md-field="herkomst" data-md-detail>
<th>Herkomst</th>
<td>EMSO</td>
</tr>
<tr data-md-field="definitie" data-md-definition>
<th>Definitie</th>
<td>Activiteiten gericht op het opzettelijk gekoeld houden ten behoeve van de opslag van producten.</td>
</tr>
<tr data-md-field="herkomstDefinitie" data-md-detail>
<th>Herkomst definitie</th>
<td>EMSO</td>
</tr>
<tr data-md-field="begrip">
<th>Begrip</th>
<td>
<a href="https://definities.geostandaarden.nl/ibro/id/begrip/koelcel">https://definities.geostandaarden.nl/ibro/id/begrip/koelcel</a></td>
</tr>
<tr data-md-field="datumOpname" data-md-detail>
<th>Datum opname</th>
<td>2025-06-30</td>
</tr>
<tbody>
</tbody>
</table>

<section class="notoc">
<h5>Details generalisaties van Koelcel</h5>
<table id="informatiemodel_imibro_conceptueel_domein_gebruikzonetypen_objecttype_koelcel_generalisatie_opslag" data-md-element="d9d4472d-7bc3-4e95-87b3-997537b59a38" data-md-kind="Generalisatie" style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#Koelcel.generalisatie-Opslag</td>
</tr>
<tr data-md-field="subtype">
<th>Subtype</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_gebruikzonetypen_objecttype_koelcel" data-md-ref="c9fd5a7f-f065-4652-8e8f-5fbdc8b17e27">Koelcel</a>
</td>
</tr>
<tr data-md-field="supertype">
<th>Supertype</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_gebruikzonetypen_objecttype_opslag" data-md-ref="aebdb044-c5a6-410d-9962-ddfd717078b5">Opslag</a>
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
<h5>Overzicht relaties van Koelcel</h5>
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
Koelcel <a class="link" href="#informatiemodel_imibro_conceptueel_domein_gebruikzonetypen_objecttype_koelcel_generalisatie_opslag" data-md-ref="d9d4472d-7bc3-4e95-87b3-997537b59a38">is specialisatie van</a>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_gebruikzonetypen_objecttype_opslag" data-md-ref="aebdb044-c5a6-410d-9962-ddfd717078b5">Opslag</a>
</td>
<td>
Activiteiten gericht op het voor kortere of langere tijd bewaren van goederen.</td>
</tr>
</tbody>
</table>
</section>

</section>

<section id="informatiemodel_imibro_conceptueel_domein_gebruikzonetypen_objecttype_magazijn" data-md-element="61dcbe48-4c46-46f6-82af-270947cc401a" data-md-kind="Objecttype">
<h5>Magazijn</h5>

<table style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#Magazijn</td>
</tr>
<tr data-md-field="naam">
<th>Naam</th>
<td>Magazijn</td>
</tr>
<tr data-md-field="herkomst" data-md-detail>
<th>Herkomst</th>
<td>EMSO</td>
</tr>
<tr data-md-field="definitie" data-md-definition>
<th>Definitie</th>
<td>Tijdelijke opslag van goederen.</td>
</tr>
<tr data-md-field="herkomstDefinitie" data-md-detail>
<th>Herkomst definitie</th>
<td>EMSO</td>
</tr>
<tr data-md-field="begrip">
<th>Begrip</th>
<td>
<a href="https://definities.geostandaarden.nl/ibro/id/begrip/magazijn">https://definities.geostandaarden.nl/ibro/id/begrip/magazijn</a></td>
</tr>
<tr data-md-field="datumOpname" data-md-detail>
<th>Datum opname</th>
<td>2025-06-30</td>
</tr>
<tbody>
</tbody>
</table>

<section class="notoc">
<h5>Details generalisaties van Magazijn</h5>
<table id="informatiemodel_imibro_conceptueel_domein_gebruikzonetypen_objecttype_magazijn_generalisatie_opslag" data-md-element="c81febf4-e1ba-43a4-9d5b-9be13fca9503" data-md-kind="Generalisatie" style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#Magazijn.generalisatie-Opslag</td>
</tr>
<tr data-md-field="subtype">
<th>Subtype</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_gebruikzonetypen_objecttype_magazijn" data-md-ref="61dcbe48-4c46-46f6-82af-270947cc401a">Magazijn</a>
</td>
</tr>
<tr data-md-field="supertype">
<th>Supertype</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_gebruikzonetypen_objecttype_opslag" data-md-ref="aebdb044-c5a6-410d-9962-ddfd717078b5">Opslag</a>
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
<h5>Overzicht relaties van Magazijn</h5>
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
Magazijn <a class="link" href="#informatiemodel_imibro_conceptueel_domein_gebruikzonetypen_objecttype_magazijn_generalisatie_opslag" data-md-ref="c81febf4-e1ba-43a4-9d5b-9be13fca9503">is specialisatie van</a>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_gebruikzonetypen_objecttype_opslag" data-md-ref="aebdb044-c5a6-410d-9962-ddfd717078b5">Opslag</a>
</td>
<td>
Activiteiten gericht op het voor kortere of langere tijd bewaren van goederen.</td>
</tr>
</tbody>
</table>
</section>

</section>

<section id="informatiemodel_imibro_conceptueel_domein_gebruikzonetypen_objecttype_munitiedepot" data-md-element="2aa16d3e-e7ed-4234-95f4-759192b66174" data-md-kind="Objecttype">
<h5>Munitiedepot</h5>

<table style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#Munitiedepot</td>
</tr>
<tr data-md-field="naam">
<th>Naam</th>
<td>Munitiedepot</td>
</tr>
<tr data-md-field="herkomst" data-md-detail>
<th>Herkomst</th>
<td>EMSO</td>
</tr>
<tr data-md-field="definitie" data-md-definition>
<th>Definitie</th>
<td>Opslagplaats voor munitie en explosieven.</td>
</tr>
<tr data-md-field="herkomstDefinitie" data-md-detail>
<th>Herkomst definitie</th>
<td>EMSO</td>
</tr>
<tr data-md-field="begrip">
<th>Begrip</th>
<td>
<a href="https://definities.geostandaarden.nl/ibro/id/begrip/munitiedepot">https://definities.geostandaarden.nl/ibro/id/begrip/munitiedepot</a></td>
</tr>
<tr data-md-field="datumOpname" data-md-detail>
<th>Datum opname</th>
<td>2025-06-30</td>
</tr>
<tbody>
</tbody>
</table>

<section class="notoc">
<h5>Details generalisaties van Munitiedepot</h5>
<table id="informatiemodel_imibro_conceptueel_domein_gebruikzonetypen_objecttype_munitiedepot_generalisatie_opslag" data-md-element="1c7e2df3-58c9-4d2f-8429-610c60e5b4ba" data-md-kind="Generalisatie" style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#Munitiedepot.generalisatie-Opslag</td>
</tr>
<tr data-md-field="subtype">
<th>Subtype</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_gebruikzonetypen_objecttype_munitiedepot" data-md-ref="2aa16d3e-e7ed-4234-95f4-759192b66174">Munitiedepot</a>
</td>
</tr>
<tr data-md-field="supertype">
<th>Supertype</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_gebruikzonetypen_objecttype_opslag" data-md-ref="aebdb044-c5a6-410d-9962-ddfd717078b5">Opslag</a>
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
<h5>Overzicht relaties van Munitiedepot</h5>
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
Munitiedepot <a class="link" href="#informatiemodel_imibro_conceptueel_domein_gebruikzonetypen_objecttype_munitiedepot_generalisatie_opslag" data-md-ref="1c7e2df3-58c9-4d2f-8429-610c60e5b4ba">is specialisatie van</a>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_gebruikzonetypen_objecttype_opslag" data-md-ref="aebdb044-c5a6-410d-9962-ddfd717078b5">Opslag</a>
</td>
<td>
Activiteiten gericht op het voor kortere of langere tijd bewaren van goederen.</td>
</tr>
</tbody>
</table>
</section>

</section>
</section>

<section id="informatiemodel_imibro_conceptueel_domein_gebruikzonetypen_objecttype_productverwerking" data-md-element="b28803c5-c9cb-4d23-bc4d-f6b31191e0bc" data-md-kind="Objecttype">
<h4>Productverwerking</h4>

<table style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#Productverwerking</td>
</tr>
<tr data-md-field="naam">
<th>Naam</th>
<td>Productverwerking</td>
</tr>
<tr data-md-field="herkomst" data-md-detail>
<th>Herkomst</th>
<td>EMSO</td>
</tr>
<tr data-md-field="definitie" data-md-definition>
<th>Definitie</th>
<td>Activiteiten gericht op het verwerken van een product tot een ander product.</td>
</tr>
<tr data-md-field="herkomstDefinitie" data-md-detail>
<th>Herkomst definitie</th>
<td>EMSO</td>
</tr>
<tr data-md-field="begrip">
<th>Begrip</th>
<td>
<a href="https://definities.geostandaarden.nl/ibro/id/begrip/productverwerking">https://definities.geostandaarden.nl/ibro/id/begrip/productverwerking</a></td>
</tr>
<tr data-md-field="datumOpname" data-md-detail>
<th>Datum opname</th>
<td>2025-06-30</td>
</tr>
<tbody>
</tbody>
</table>

<section class="notoc">
<h5>Details generalisaties van Productverwerking</h5>
<table id="informatiemodel_imibro_conceptueel_domein_gebruikzonetypen_objecttype_productverwerking_generalisatie_gebruikzone" data-md-element="6ccd58a8-3f92-4596-b726-bc90cd5ceac4" data-md-kind="Generalisatie" style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#Productverwerking.generalisatie-Gebruikzone</td>
</tr>
<tr data-md-field="subtype">
<th>Subtype</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_gebruikzonetypen_objecttype_productverwerking" data-md-ref="b28803c5-c9cb-4d23-bc4d-f6b31191e0bc">Productverwerking</a>
</td>
</tr>
<tr data-md-field="supertype">
<th>Supertype</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_gebouwen_objecttype_gebruikzone" data-md-ref="7dc89991-6592-4ca2-9005-5c389200857e">Gebruikzone</a>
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
<h5>Overzicht relaties van Productverwerking</h5>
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
Productverwerking <a class="link" href="#informatiemodel_imibro_conceptueel_domein_gebruikzonetypen_objecttype_productverwerking_generalisatie_gebruikzone" data-md-ref="6ccd58a8-3f92-4596-b726-bc90cd5ceac4">is specialisatie van</a>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_gebouwen_objecttype_gebruikzone" data-md-ref="7dc89991-6592-4ca2-9005-5c389200857e">Gebruikzone</a>
</td>
<td>
De grootst mogelijke clustering van (aaneengesloten) ruimten en op dezelfde bouwlaag binnen een Pand (inclusief Panddelen), waarvoor geldt dat deze deel uit maakt van een zelfstandige eenheid van gebruik.</td>
</tr>
</tbody>
</table>
</section>

</section>

<section id="informatiemodel_imibro_conceptueel_domein_gebruikzonetypen_objecttype_recreatie" data-md-element="3ec828cc-1ac2-484f-a36e-e991d149d73e" data-md-kind="Objecttype">
<h4>Recreatie</h4>

<table style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#Recreatie</td>
</tr>
<tr data-md-field="naam">
<th>Naam</th>
<td>Recreatie</td>
</tr>
<tr data-md-field="herkomst" data-md-detail>
<th>Herkomst</th>
<td>EMSO</td>
</tr>
<tr data-md-field="definitie" data-md-definition>
<th>Definitie</th>
<td>Uitoefening van vormen van vrijetijdsbesteding die in hoofdzaak geen lichamelijke beweging omvatten.</td>
</tr>
<tr data-md-field="herkomstDefinitie" data-md-detail>
<th>Herkomst definitie</th>
<td>EMSO</td>
</tr>
<tr data-md-field="begrip">
<th>Begrip</th>
<td>
<a href="https://definities.geostandaarden.nl/ibro/id/begrip/recreatie">https://definities.geostandaarden.nl/ibro/id/begrip/recreatie</a></td>
</tr>
<tr data-md-field="datumOpname" data-md-detail>
<th>Datum opname</th>
<td>2025-06-30</td>
</tr>
<tbody>
</tbody>
</table>

<section class="notoc">
<h5>Details generalisaties van Recreatie</h5>
<table id="informatiemodel_imibro_conceptueel_domein_gebruikzonetypen_objecttype_recreatie_generalisatie_gebruikzone" data-md-element="74d26c4a-6d6a-47f8-81c6-b8be36c38974" data-md-kind="Generalisatie" style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#Recreatie.generalisatie-Gebruikzone</td>
</tr>
<tr data-md-field="subtype">
<th>Subtype</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_gebruikzonetypen_objecttype_recreatie" data-md-ref="3ec828cc-1ac2-484f-a36e-e991d149d73e">Recreatie</a>
</td>
</tr>
<tr data-md-field="supertype">
<th>Supertype</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_gebouwen_objecttype_gebruikzone" data-md-ref="7dc89991-6592-4ca2-9005-5c389200857e">Gebruikzone</a>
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
<h5>Overzicht relaties van Recreatie</h5>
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
Recreatie <a class="link" href="#informatiemodel_imibro_conceptueel_domein_gebruikzonetypen_objecttype_recreatie_generalisatie_gebruikzone" data-md-ref="74d26c4a-6d6a-47f8-81c6-b8be36c38974">is specialisatie van</a>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_gebouwen_objecttype_gebruikzone" data-md-ref="7dc89991-6592-4ca2-9005-5c389200857e">Gebruikzone</a>
</td>
<td>
De grootst mogelijke clustering van (aaneengesloten) ruimten en op dezelfde bouwlaag binnen een Pand (inclusief Panddelen), waarvoor geldt dat deze deel uit maakt van een zelfstandige eenheid van gebruik.</td>
</tr>
</tbody>
</table>
</section>

<section id="informatiemodel_imibro_conceptueel_domein_gebruikzonetypen_objecttype_clubgebouw" data-md-element="0a3e4acd-02a0-499d-87ad-e02e94e40dfd" data-md-kind="Objecttype">
<h5>Clubgebouw</h5>

<table style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#Clubgebouw</td>
</tr>
<tr data-md-field="naam">
<th>Naam</th>
<td>Clubgebouw</td>
</tr>
<tr data-md-field="herkomst" data-md-detail>
<th>Herkomst</th>
<td>EMSO</td>
</tr>
<tr data-md-field="definitie" data-md-definition>
<th>Definitie</th>
<td>Activiteiten gericht op het ten behoeve van leden of andere deelnemers aan een groep verzorgen van ontspannende activiteiten of samenkomsten.</td>
</tr>
<tr data-md-field="herkomstDefinitie" data-md-detail>
<th>Herkomst definitie</th>
<td>EMSO</td>
</tr>
<tr data-md-field="begrip">
<th>Begrip</th>
<td>
<a href="https://definities.geostandaarden.nl/ibro/id/begrip/clubgebouw">https://definities.geostandaarden.nl/ibro/id/begrip/clubgebouw</a></td>
</tr>
<tr data-md-field="datumOpname" data-md-detail>
<th>Datum opname</th>
<td>2025-06-30</td>
</tr>
<tbody>
</tbody>
</table>

<section class="notoc">
<h5>Details generalisaties van Clubgebouw</h5>
<table id="informatiemodel_imibro_conceptueel_domein_gebruikzonetypen_objecttype_clubgebouw_generalisatie_recreatie" data-md-element="c511e9b2-88ea-4a76-a479-cc50cd715327" data-md-kind="Generalisatie" style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#Clubgebouw.generalisatie-Recreatie</td>
</tr>
<tr data-md-field="subtype">
<th>Subtype</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_gebruikzonetypen_objecttype_clubgebouw" data-md-ref="0a3e4acd-02a0-499d-87ad-e02e94e40dfd">Clubgebouw</a>
</td>
</tr>
<tr data-md-field="supertype">
<th>Supertype</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_gebruikzonetypen_objecttype_recreatie" data-md-ref="3ec828cc-1ac2-484f-a36e-e991d149d73e">Recreatie</a>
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
<h5>Overzicht relaties van Clubgebouw</h5>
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
Clubgebouw <a class="link" href="#informatiemodel_imibro_conceptueel_domein_gebruikzonetypen_objecttype_clubgebouw_generalisatie_recreatie" data-md-ref="c511e9b2-88ea-4a76-a479-cc50cd715327">is specialisatie van</a>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_gebruikzonetypen_objecttype_recreatie" data-md-ref="3ec828cc-1ac2-484f-a36e-e991d149d73e">Recreatie</a>
</td>
<td>
Uitoefening van vormen van vrijetijdsbesteding die in hoofdzaak geen lichamelijke beweging omvatten.</td>
</tr>
</tbody>
</table>
</section>

</section>
</section>

<section id="informatiemodel_imibro_conceptueel_domein_gebruikzonetypen_objecttype_religie" data-md-element="bf68df19-5772-4f83-894c-30e331c42c06" data-md-kind="Objecttype">
<h4>Religie</h4>

<table style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#Religie</td>
</tr>
<tr data-md-field="naam">
<th>Naam</th>
<td>Religie</td>
</tr>
<tr data-md-field="herkomst" data-md-detail>
<th>Herkomst</th>
<td>EMSO</td>
</tr>
<tr data-md-field="definitie" data-md-definition>
<th>Definitie</th>
<td>Activiteiten verbonden aan zingeving of het zoeken naar betekenisvolle verbindingen, waarbij meestal een hogere macht, opperwezen of god centraal staat.</td>
</tr>
<tr data-md-field="herkomstDefinitie" data-md-detail>
<th>Herkomst definitie</th>
<td>EMSO</td>
</tr>
<tr data-md-field="begrip">
<th>Begrip</th>
<td>
<a href="https://definities.geostandaarden.nl/ibro/id/begrip/religie">https://definities.geostandaarden.nl/ibro/id/begrip/religie</a></td>
</tr>
<tr data-md-field="datumOpname" data-md-detail>
<th>Datum opname</th>
<td>2025-06-30</td>
</tr>
<tbody>
</tbody>
</table>

<section class="notoc">
<h5>Details generalisaties van Religie</h5>
<table id="informatiemodel_imibro_conceptueel_domein_gebruikzonetypen_objecttype_religie_generalisatie_gebruikzone" data-md-element="2bc713ff-ca64-4cb2-88e7-a86693692eb6" data-md-kind="Generalisatie" style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#Religie.generalisatie-Gebruikzone</td>
</tr>
<tr data-md-field="subtype">
<th>Subtype</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_gebruikzonetypen_objecttype_religie" data-md-ref="bf68df19-5772-4f83-894c-30e331c42c06">Religie</a>
</td>
</tr>
<tr data-md-field="supertype">
<th>Supertype</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_gebouwen_objecttype_gebruikzone" data-md-ref="7dc89991-6592-4ca2-9005-5c389200857e">Gebruikzone</a>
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
<h5>Overzicht relaties van Religie</h5>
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
Religie <a class="link" href="#informatiemodel_imibro_conceptueel_domein_gebruikzonetypen_objecttype_religie_generalisatie_gebruikzone" data-md-ref="2bc713ff-ca64-4cb2-88e7-a86693692eb6">is specialisatie van</a>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_gebouwen_objecttype_gebruikzone" data-md-ref="7dc89991-6592-4ca2-9005-5c389200857e">Gebruikzone</a>
</td>
<td>
De grootst mogelijke clustering van (aaneengesloten) ruimten en op dezelfde bouwlaag binnen een Pand (inclusief Panddelen), waarvoor geldt dat deze deel uit maakt van een zelfstandige eenheid van gebruik.</td>
</tr>
</tbody>
</table>
</section>

</section>

<section id="informatiemodel_imibro_conceptueel_domein_gebruikzonetypen_objecttype_sport" data-md-element="070d1cff-71cc-403c-87fb-ce4a5160bd96" data-md-kind="Objecttype">
<h4>Sport</h4>

<table style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#Sport</td>
</tr>
<tr data-md-field="naam">
<th>Naam</th>
<td>Sport</td>
</tr>
<tr data-md-field="herkomst" data-md-detail>
<th>Herkomst</th>
<td>EMSO</td>
</tr>
<tr data-md-field="definitie" data-md-definition>
<th>Definitie</th>
<td>Activiteiten gericht op lichamelijke oefeningen en ontspanning waarbij vaardigheid, kracht en inzicht vereist worden.</td>
</tr>
<tr data-md-field="herkomstDefinitie" data-md-detail>
<th>Herkomst definitie</th>
<td>EMSO</td>
</tr>
<tr data-md-field="begrip">
<th>Begrip</th>
<td>
<a href="https://definities.geostandaarden.nl/ibro/id/begrip/sport_feitelijk_gebruik">https://definities.geostandaarden.nl/ibro/id/begrip/sport_feitelijk_gebruik</a></td>
</tr>
<tr data-md-field="datumOpname" data-md-detail>
<th>Datum opname</th>
<td>2025-06-30</td>
</tr>
<tbody>
</tbody>
</table>

<section class="notoc">
<h5>Details generalisaties van Sport</h5>
<table id="informatiemodel_imibro_conceptueel_domein_gebruikzonetypen_objecttype_sport_generalisatie_gebruikzone" data-md-element="38e65834-8782-4a91-af55-f7df3034bfaa" data-md-kind="Generalisatie" style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#Sport.generalisatie-Gebruikzone</td>
</tr>
<tr data-md-field="subtype">
<th>Subtype</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_gebruikzonetypen_objecttype_sport" data-md-ref="070d1cff-71cc-403c-87fb-ce4a5160bd96">Sport</a>
</td>
</tr>
<tr data-md-field="supertype">
<th>Supertype</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_gebouwen_objecttype_gebruikzone" data-md-ref="7dc89991-6592-4ca2-9005-5c389200857e">Gebruikzone</a>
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
<h5>Overzicht relaties van Sport</h5>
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
Sport <a class="link" href="#informatiemodel_imibro_conceptueel_domein_gebruikzonetypen_objecttype_sport_generalisatie_gebruikzone" data-md-ref="38e65834-8782-4a91-af55-f7df3034bfaa">is specialisatie van</a>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_gebouwen_objecttype_gebruikzone" data-md-ref="7dc89991-6592-4ca2-9005-5c389200857e">Gebruikzone</a>
</td>
<td>
De grootst mogelijke clustering van (aaneengesloten) ruimten en op dezelfde bouwlaag binnen een Pand (inclusief Panddelen), waarvoor geldt dat deze deel uit maakt van een zelfstandige eenheid van gebruik.</td>
</tr>
</tbody>
</table>
</section>

<section id="informatiemodel_imibro_conceptueel_domein_gebruikzonetypen_objecttype_manege" data-md-element="f8277f4d-9734-4638-87d9-53d8e4555e50" data-md-kind="Objecttype">
<h5>Manege</h5>

<table style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#Manege</td>
</tr>
<tr data-md-field="naam">
<th>Naam</th>
<td>Manege</td>
</tr>
<tr data-md-field="herkomst" data-md-detail>
<th>Herkomst</th>
<td>EMSO</td>
</tr>
<tr data-md-field="definitie" data-md-definition>
<th>Definitie</th>
<td>Beoefening van het paardrijden in een besloten omgeving.</td>
</tr>
<tr data-md-field="herkomstDefinitie" data-md-detail>
<th>Herkomst definitie</th>
<td>EMSO</td>
</tr>
<tr data-md-field="begrip">
<th>Begrip</th>
<td>
<a href="https://definities.geostandaarden.nl/ibro/id/begrip/manege">https://definities.geostandaarden.nl/ibro/id/begrip/manege</a></td>
</tr>
<tr data-md-field="datumOpname" data-md-detail>
<th>Datum opname</th>
<td>2025-06-30</td>
</tr>
<tbody>
</tbody>
</table>

<section class="notoc">
<h5>Details generalisaties van Manege</h5>
<table id="informatiemodel_imibro_conceptueel_domein_gebruikzonetypen_objecttype_manege_generalisatie_sport" data-md-element="b50156d3-48ce-49cb-83d7-2bf1543132cb" data-md-kind="Generalisatie" style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#Manege.generalisatie-Sport</td>
</tr>
<tr data-md-field="subtype">
<th>Subtype</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_gebruikzonetypen_objecttype_manege" data-md-ref="f8277f4d-9734-4638-87d9-53d8e4555e50">Manege</a>
</td>
</tr>
<tr data-md-field="supertype">
<th>Supertype</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_gebruikzonetypen_objecttype_sport" data-md-ref="070d1cff-71cc-403c-87fb-ce4a5160bd96">Sport</a>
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
<h5>Overzicht relaties van Manege</h5>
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
Manege <a class="link" href="#informatiemodel_imibro_conceptueel_domein_gebruikzonetypen_objecttype_manege_generalisatie_sport" data-md-ref="b50156d3-48ce-49cb-83d7-2bf1543132cb">is specialisatie van</a>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_gebruikzonetypen_objecttype_sport" data-md-ref="070d1cff-71cc-403c-87fb-ce4a5160bd96">Sport</a>
</td>
<td>
Activiteiten gericht op lichamelijke oefeningen en ontspanning waarbij vaardigheid, kracht en inzicht vereist worden.</td>
</tr>
</tbody>
</table>
</section>

</section>

<section id="informatiemodel_imibro_conceptueel_domein_gebruikzonetypen_objecttype_zwembadzone" data-md-element="1334acd6-ae81-47f3-a0e6-32af8a8e3e53" data-md-kind="Objecttype">
<h5>Zwembadzone</h5>

<table style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#Zwembadzone</td>
</tr>
<tr data-md-field="naam">
<th>Naam</th>
<td>Zwembadzone</td>
</tr>
<tr data-md-field="herkomst" data-md-detail>
<th>Herkomst</th>
<td>EMSO</td>
</tr>
<tr data-md-field="definitie" data-md-definition>
<th>Definitie</th>
<td>Openbaar toegankelijke zwemactiviteiten.</td>
</tr>
<tr data-md-field="herkomstDefinitie" data-md-detail>
<th>Herkomst definitie</th>
<td>EMSO</td>
</tr>
<tr data-md-field="begrip">
<th>Begrip</th>
<td>
<a href="https://definities.geostandaarden.nl/ibro/id/begrip/zwembad_feitelijk_gebruik">https://definities.geostandaarden.nl/ibro/id/begrip/zwembad_feitelijk_gebruik</a></td>
</tr>
<tr data-md-field="datumOpname" data-md-detail>
<th>Datum opname</th>
<td>2025-06-30</td>
</tr>
<tbody>
</tbody>
</table>

<section class="notoc">
<h5>Details generalisaties van Zwembadzone</h5>
<table id="informatiemodel_imibro_conceptueel_domein_gebruikzonetypen_objecttype_zwembadzone_generalisatie_sport" data-md-element="c0258c8c-b29b-4bab-b5a8-7de9356ff249" data-md-kind="Generalisatie" style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#Zwembadzone.generalisatie-Sport</td>
</tr>
<tr data-md-field="subtype">
<th>Subtype</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_gebruikzonetypen_objecttype_zwembadzone" data-md-ref="1334acd6-ae81-47f3-a0e6-32af8a8e3e53">Zwembadzone</a>
</td>
</tr>
<tr data-md-field="supertype">
<th>Supertype</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_gebruikzonetypen_objecttype_sport" data-md-ref="070d1cff-71cc-403c-87fb-ce4a5160bd96">Sport</a>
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
<h5>Overzicht relaties van Zwembadzone</h5>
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
Zwembadzone <a class="link" href="#informatiemodel_imibro_conceptueel_domein_gebruikzonetypen_objecttype_zwembadzone_generalisatie_sport" data-md-ref="c0258c8c-b29b-4bab-b5a8-7de9356ff249">is specialisatie van</a>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_gebruikzonetypen_objecttype_sport" data-md-ref="070d1cff-71cc-403c-87fb-ce4a5160bd96">Sport</a>
</td>
<td>
Activiteiten gericht op lichamelijke oefeningen en ontspanning waarbij vaardigheid, kracht en inzicht vereist worden.</td>
</tr>
</tbody>
</table>
</section>

</section>
</section>

<section id="informatiemodel_imibro_conceptueel_domein_gebruikzonetypen_objecttype_techniek" data-md-element="15959637-c508-456f-8b47-f0bceec4fc80" data-md-kind="Objecttype">
<h4>Techniek</h4>

<table style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#Techniek</td>
</tr>
<tr data-md-field="naam">
<th>Naam</th>
<td>Techniek</td>
</tr>
<tr data-md-field="herkomst" data-md-detail>
<th>Herkomst</th>
<td>EMSO</td>
</tr>
<tr data-md-field="definitie" data-md-definition>
<th>Definitie</th>
<td>Activiteiten waarin de ontwikkeling of het gebruik van apparaten, machines en andere complexe voorwerpen centraal staat.</td>
</tr>
<tr data-md-field="herkomstDefinitie" data-md-detail>
<th>Herkomst definitie</th>
<td>EMSO</td>
</tr>
<tr data-md-field="begrip">
<th>Begrip</th>
<td>
<a href="https://definities.geostandaarden.nl/ibro/id/begrip/techniek">https://definities.geostandaarden.nl/ibro/id/begrip/techniek</a></td>
</tr>
<tr data-md-field="datumOpname" data-md-detail>
<th>Datum opname</th>
<td>2025-06-30</td>
</tr>
<tbody>
</tbody>
</table>

<section class="notoc">
<h5>Details generalisaties van Techniek</h5>
<table id="informatiemodel_imibro_conceptueel_domein_gebruikzonetypen_objecttype_techniek_generalisatie_gebruikzone" data-md-element="fd4baca4-06a2-43a0-998e-d80dfe0e05c9" data-md-kind="Generalisatie" style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#Techniek.generalisatie-Gebruikzone</td>
</tr>
<tr data-md-field="subtype">
<th>Subtype</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_gebruikzonetypen_objecttype_techniek" data-md-ref="15959637-c508-456f-8b47-f0bceec4fc80">Techniek</a>
</td>
</tr>
<tr data-md-field="supertype">
<th>Supertype</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_gebouwen_objecttype_gebruikzone" data-md-ref="7dc89991-6592-4ca2-9005-5c389200857e">Gebruikzone</a>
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
<h5>Overzicht relaties van Techniek</h5>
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
Techniek <a class="link" href="#informatiemodel_imibro_conceptueel_domein_gebruikzonetypen_objecttype_techniek_generalisatie_gebruikzone" data-md-ref="fd4baca4-06a2-43a0-998e-d80dfe0e05c9">is specialisatie van</a>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_gebouwen_objecttype_gebruikzone" data-md-ref="7dc89991-6592-4ca2-9005-5c389200857e">Gebruikzone</a>
</td>
<td>
De grootst mogelijke clustering van (aaneengesloten) ruimten en op dezelfde bouwlaag binnen een Pand (inclusief Panddelen), waarvoor geldt dat deze deel uit maakt van een zelfstandige eenheid van gebruik.</td>
</tr>
</tbody>
</table>
</section>

<section id="informatiemodel_imibro_conceptueel_domein_gebruikzonetypen_objecttype_brugwachtershuis" data-md-element="487de3dc-0bad-4032-8eab-8c077881f66b" data-md-kind="Objecttype">
<h5>Brugwachtershuis</h5>

<table style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#Brugwachtershuis</td>
</tr>
<tr data-md-field="naam">
<th>Naam</th>
<td>Brugwachtershuis</td>
</tr>
<tr data-md-field="herkomst" data-md-detail>
<th>Herkomst</th>
<td>EMSO</td>
</tr>
<tr data-md-field="definitie" data-md-definition>
<th>Definitie</th>
<td>Activiteiten gericht op het bedienen van de technische voorzieningen die behoren bij een brug die geopend kan worden.</td>
</tr>
<tr data-md-field="herkomstDefinitie" data-md-detail>
<th>Herkomst definitie</th>
<td>EMSO</td>
</tr>
<tr data-md-field="begrip">
<th>Begrip</th>
<td>
<a href="https://definities.geostandaarden.nl/ibro/id/begrip/brugwachtershuis">https://definities.geostandaarden.nl/ibro/id/begrip/brugwachtershuis</a></td>
</tr>
<tr data-md-field="datumOpname" data-md-detail>
<th>Datum opname</th>
<td>2025-06-30</td>
</tr>
<tbody>
</tbody>
</table>

<section class="notoc">
<h5>Details generalisaties van Brugwachtershuis</h5>
<table id="informatiemodel_imibro_conceptueel_domein_gebruikzonetypen_objecttype_brugwachtershuis_generalisatie_techniek" data-md-element="2dfd254b-f494-4969-abc5-4252d3641eb3" data-md-kind="Generalisatie" style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#Brugwachtershuis.generalisatie-Techniek</td>
</tr>
<tr data-md-field="subtype">
<th>Subtype</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_gebruikzonetypen_objecttype_brugwachtershuis" data-md-ref="487de3dc-0bad-4032-8eab-8c077881f66b">Brugwachtershuis</a>
</td>
</tr>
<tr data-md-field="supertype">
<th>Supertype</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_gebruikzonetypen_objecttype_techniek" data-md-ref="15959637-c508-456f-8b47-f0bceec4fc80">Techniek</a>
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
<h5>Overzicht relaties van Brugwachtershuis</h5>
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
Brugwachtershuis <a class="link" href="#informatiemodel_imibro_conceptueel_domein_gebruikzonetypen_objecttype_brugwachtershuis_generalisatie_techniek" data-md-ref="2dfd254b-f494-4969-abc5-4252d3641eb3">is specialisatie van</a>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_gebruikzonetypen_objecttype_techniek" data-md-ref="15959637-c508-456f-8b47-f0bceec4fc80">Techniek</a>
</td>
<td>
Activiteiten waarin de ontwikkeling of het gebruik van apparaten, machines en andere complexe voorwerpen centraal staat.</td>
</tr>
</tbody>
</table>
</section>

</section>

<section id="informatiemodel_imibro_conceptueel_domein_gebruikzonetypen_objecttype_gasverdeelstation" data-md-element="a8384e91-ff89-4dc1-b2c8-be6fb5c1ba90" data-md-kind="Objecttype">
<h5>Gasverdeelstation</h5>

<table style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#Gasverdeelstation</td>
</tr>
<tr data-md-field="naam">
<th>Naam</th>
<td>Gasverdeelstation</td>
</tr>
<tr data-md-field="herkomst" data-md-detail>
<th>Herkomst</th>
<td>EMSO</td>
</tr>
<tr data-md-field="definitie" data-md-definition>
<th>Definitie</th>
<td>Drukverlaging van aardgas in een netwerk ten behoeve van toevoer in een lokaal net.</td>
</tr>
<tr data-md-field="herkomstDefinitie" data-md-detail>
<th>Herkomst definitie</th>
<td>EMSO</td>
</tr>
<tr data-md-field="begrip">
<th>Begrip</th>
<td>
<a href="https://definities.geostandaarden.nl/ibro/id/begrip/gasverdeelstation">https://definities.geostandaarden.nl/ibro/id/begrip/gasverdeelstation</a></td>
</tr>
<tr data-md-field="datumOpname" data-md-detail>
<th>Datum opname</th>
<td>2025-06-30</td>
</tr>
<tbody>
</tbody>
</table>

<section class="notoc">
<h5>Details generalisaties van Gasverdeelstation</h5>
<table id="informatiemodel_imibro_conceptueel_domein_gebruikzonetypen_objecttype_gasverdeelstation_generalisatie_techniek" data-md-element="e5a77e3e-c8d9-4786-9475-8e1b8f42d905" data-md-kind="Generalisatie" style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#Gasverdeelstation.generalisatie-Techniek</td>
</tr>
<tr data-md-field="subtype">
<th>Subtype</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_gebruikzonetypen_objecttype_gasverdeelstation" data-md-ref="a8384e91-ff89-4dc1-b2c8-be6fb5c1ba90">Gasverdeelstation</a>
</td>
</tr>
<tr data-md-field="supertype">
<th>Supertype</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_gebruikzonetypen_objecttype_techniek" data-md-ref="15959637-c508-456f-8b47-f0bceec4fc80">Techniek</a>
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
<h5>Overzicht relaties van Gasverdeelstation</h5>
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
Gasverdeelstation <a class="link" href="#informatiemodel_imibro_conceptueel_domein_gebruikzonetypen_objecttype_gasverdeelstation_generalisatie_techniek" data-md-ref="e5a77e3e-c8d9-4786-9475-8e1b8f42d905">is specialisatie van</a>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_gebruikzonetypen_objecttype_techniek" data-md-ref="15959637-c508-456f-8b47-f0bceec4fc80">Techniek</a>
</td>
<td>
Activiteiten waarin de ontwikkeling of het gebruik van apparaten, machines en andere complexe voorwerpen centraal staat.</td>
</tr>
</tbody>
</table>
</section>

</section>

<section id="informatiemodel_imibro_conceptueel_domein_gebruikzonetypen_objecttype_observatorium" data-md-element="1ae2fd29-807e-42f0-9827-0bc9cf4937ed" data-md-kind="Objecttype">
<h5>Observatorium</h5>

<table style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#Observatorium</td>
</tr>
<tr data-md-field="naam">
<th>Naam</th>
<td>Observatorium</td>
</tr>
<tr data-md-field="herkomst" data-md-detail>
<th>Herkomst</th>
<td>EMSO</td>
</tr>
<tr data-md-field="definitie" data-md-definition>
<th>Definitie</th>
<td>Waarnemingen in de ruimte.</td>
</tr>
<tr data-md-field="herkomstDefinitie" data-md-detail>
<th>Herkomst definitie</th>
<td>EMSO</td>
</tr>
<tr data-md-field="begrip">
<th>Begrip</th>
<td>
<a href="https://definities.geostandaarden.nl/ibro/id/begrip/observatorium">https://definities.geostandaarden.nl/ibro/id/begrip/observatorium</a></td>
</tr>
<tr data-md-field="datumOpname" data-md-detail>
<th>Datum opname</th>
<td>2025-06-30</td>
</tr>
<tbody>
</tbody>
</table>

<section class="notoc">
<h5>Details generalisaties van Observatorium</h5>
<table id="informatiemodel_imibro_conceptueel_domein_gebruikzonetypen_objecttype_observatorium_generalisatie_techniek" data-md-element="d79babbc-5484-4abf-b4fa-ba67de9f38c5" data-md-kind="Generalisatie" style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#Observatorium.generalisatie-Techniek</td>
</tr>
<tr data-md-field="subtype">
<th>Subtype</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_gebruikzonetypen_objecttype_observatorium" data-md-ref="1ae2fd29-807e-42f0-9827-0bc9cf4937ed">Observatorium</a>
</td>
</tr>
<tr data-md-field="supertype">
<th>Supertype</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_gebruikzonetypen_objecttype_techniek" data-md-ref="15959637-c508-456f-8b47-f0bceec4fc80">Techniek</a>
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
<h5>Overzicht relaties van Observatorium</h5>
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
Observatorium <a class="link" href="#informatiemodel_imibro_conceptueel_domein_gebruikzonetypen_objecttype_observatorium_generalisatie_techniek" data-md-ref="d79babbc-5484-4abf-b4fa-ba67de9f38c5">is specialisatie van</a>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_gebruikzonetypen_objecttype_techniek" data-md-ref="15959637-c508-456f-8b47-f0bceec4fc80">Techniek</a>
</td>
<td>
Activiteiten waarin de ontwikkeling of het gebruik van apparaten, machines en andere complexe voorwerpen centraal staat.</td>
</tr>
</tbody>
</table>
</section>

</section>

<section id="informatiemodel_imibro_conceptueel_domein_gebruikzonetypen_objecttype_peilmeetstation" data-md-element="ab9c6ebb-498b-4735-96b6-3e2c1f52ba45" data-md-kind="Objecttype">
<h5>Peilmeetstation</h5>

<table style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#Peilmeetstation</td>
</tr>
<tr data-md-field="naam">
<th>Naam</th>
<td>Peilmeetstation</td>
</tr>
<tr data-md-field="herkomst" data-md-detail>
<th>Herkomst</th>
<td>EMSO</td>
</tr>
<tr data-md-field="definitie" data-md-definition>
<th>Definitie</th>
<td>Meting van landelijke of regionale waterstanden via het Monitoring Systeem Water met behulp van een Digitaal Niveau Meter (DNM).</td>
</tr>
<tr data-md-field="herkomstDefinitie" data-md-detail>
<th>Herkomst definitie</th>
<td>EMSO</td>
</tr>
<tr data-md-field="begrip">
<th>Begrip</th>
<td>
<a href="https://definities.geostandaarden.nl/ibro/id/begrip/peilmeetstation">https://definities.geostandaarden.nl/ibro/id/begrip/peilmeetstation</a></td>
</tr>
<tr data-md-field="datumOpname" data-md-detail>
<th>Datum opname</th>
<td>2025-06-30</td>
</tr>
<tbody>
</tbody>
</table>

<section class="notoc">
<h5>Details generalisaties van Peilmeetstation</h5>
<table id="informatiemodel_imibro_conceptueel_domein_gebruikzonetypen_objecttype_peilmeetstation_generalisatie_techniek" data-md-element="86a5a634-b153-4cf7-bd55-39d23bebcd8d" data-md-kind="Generalisatie" style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#Peilmeetstation.generalisatie-Techniek</td>
</tr>
<tr data-md-field="subtype">
<th>Subtype</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_gebruikzonetypen_objecttype_peilmeetstation" data-md-ref="ab9c6ebb-498b-4735-96b6-3e2c1f52ba45">Peilmeetstation</a>
</td>
</tr>
<tr data-md-field="supertype">
<th>Supertype</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_gebruikzonetypen_objecttype_techniek" data-md-ref="15959637-c508-456f-8b47-f0bceec4fc80">Techniek</a>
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
<h5>Overzicht relaties van Peilmeetstation</h5>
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
Peilmeetstation <a class="link" href="#informatiemodel_imibro_conceptueel_domein_gebruikzonetypen_objecttype_peilmeetstation_generalisatie_techniek" data-md-ref="86a5a634-b153-4cf7-bd55-39d23bebcd8d">is specialisatie van</a>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_gebruikzonetypen_objecttype_techniek" data-md-ref="15959637-c508-456f-8b47-f0bceec4fc80">Techniek</a>
</td>
<td>
Activiteiten waarin de ontwikkeling of het gebruik van apparaten, machines en andere complexe voorwerpen centraal staat.</td>
</tr>
</tbody>
</table>
</section>

</section>

<section id="informatiemodel_imibro_conceptueel_domein_gebruikzonetypen_objecttype_pompstation" data-md-element="bfad29b9-d78b-4b84-b442-b0b6f7846854" data-md-kind="Objecttype">
<h5>Pompstation</h5>

<table style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#Pompstation</td>
</tr>
<tr data-md-field="naam">
<th>Naam</th>
<td>Pompstation</td>
</tr>
<tr data-md-field="herkomst" data-md-detail>
<th>Herkomst</th>
<td>EMSO</td>
</tr>
<tr data-md-field="definitie" data-md-definition>
<th>Definitie</th>
<td>Op- of doorpompen van vloeistoffen door middel van een installatie.</td>
</tr>
<tr data-md-field="herkomstDefinitie" data-md-detail>
<th>Herkomst definitie</th>
<td>EMSO</td>
</tr>
<tr data-md-field="begrip">
<th>Begrip</th>
<td>
<a href="https://definities.geostandaarden.nl/ibro/id/begrip/pompstation">https://definities.geostandaarden.nl/ibro/id/begrip/pompstation</a></td>
</tr>
<tr data-md-field="datumOpname" data-md-detail>
<th>Datum opname</th>
<td>2025-06-30</td>
</tr>
<tbody>
</tbody>
</table>

<section class="notoc">
<h5>Details generalisaties van Pompstation</h5>
<table id="informatiemodel_imibro_conceptueel_domein_gebruikzonetypen_objecttype_pompstation_generalisatie_techniek" data-md-element="23ca7922-f759-4e29-98d8-ba210a764784" data-md-kind="Generalisatie" style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#Pompstation.generalisatie-Techniek</td>
</tr>
<tr data-md-field="subtype">
<th>Subtype</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_gebruikzonetypen_objecttype_pompstation" data-md-ref="bfad29b9-d78b-4b84-b442-b0b6f7846854">Pompstation</a>
</td>
</tr>
<tr data-md-field="supertype">
<th>Supertype</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_gebruikzonetypen_objecttype_techniek" data-md-ref="15959637-c508-456f-8b47-f0bceec4fc80">Techniek</a>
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
<h5>Overzicht relaties van Pompstation</h5>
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
Pompstation <a class="link" href="#informatiemodel_imibro_conceptueel_domein_gebruikzonetypen_objecttype_pompstation_generalisatie_techniek" data-md-ref="23ca7922-f759-4e29-98d8-ba210a764784">is specialisatie van</a>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_gebruikzonetypen_objecttype_techniek" data-md-ref="15959637-c508-456f-8b47-f0bceec4fc80">Techniek</a>
</td>
<td>
Activiteiten waarin de ontwikkeling of het gebruik van apparaten, machines en andere complexe voorwerpen centraal staat.</td>
</tr>
</tbody>
</table>
</section>

</section>

<section id="informatiemodel_imibro_conceptueel_domein_gebruikzonetypen_objecttype_radarpost" data-md-element="12f15b9a-8fa8-41dc-a494-ff6b28dbbaff" data-md-kind="Objecttype">
<h5>Radarpost</h5>

<table style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#Radarpost</td>
</tr>
<tr data-md-field="naam">
<th>Naam</th>
<td>Radarpost</td>
</tr>
<tr data-md-field="herkomst" data-md-detail>
<th>Herkomst</th>
<td>EMSO</td>
</tr>
<tr data-md-field="definitie" data-md-definition>
<th>Definitie</th>
<td>Waarnemingen met behulp van radar om vliegtuigen en scheepsbewegingen te observeren.</td>
</tr>
<tr data-md-field="herkomstDefinitie" data-md-detail>
<th>Herkomst definitie</th>
<td>EMSO</td>
</tr>
<tr data-md-field="begrip">
<th>Begrip</th>
<td>
<a href="https://definities.geostandaarden.nl/ibro/id/begrip/radarpost">https://definities.geostandaarden.nl/ibro/id/begrip/radarpost</a></td>
</tr>
<tr data-md-field="datumOpname" data-md-detail>
<th>Datum opname</th>
<td>2025-06-30</td>
</tr>
<tbody>
</tbody>
</table>

<section class="notoc">
<h5>Details generalisaties van Radarpost</h5>
<table id="informatiemodel_imibro_conceptueel_domein_gebruikzonetypen_objecttype_radarpost_generalisatie_techniek" data-md-element="cb413603-03b4-4cec-84ca-13dba82edb63" data-md-kind="Generalisatie" style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#Radarpost.generalisatie-Techniek</td>
</tr>
<tr data-md-field="subtype">
<th>Subtype</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_gebruikzonetypen_objecttype_radarpost" data-md-ref="12f15b9a-8fa8-41dc-a494-ff6b28dbbaff">Radarpost</a>
</td>
</tr>
<tr data-md-field="supertype">
<th>Supertype</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_gebruikzonetypen_objecttype_techniek" data-md-ref="15959637-c508-456f-8b47-f0bceec4fc80">Techniek</a>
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
<h5>Overzicht relaties van Radarpost</h5>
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
Radarpost <a class="link" href="#informatiemodel_imibro_conceptueel_domein_gebruikzonetypen_objecttype_radarpost_generalisatie_techniek" data-md-ref="cb413603-03b4-4cec-84ca-13dba82edb63">is specialisatie van</a>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_gebruikzonetypen_objecttype_techniek" data-md-ref="15959637-c508-456f-8b47-f0bceec4fc80">Techniek</a>
</td>
<td>
Activiteiten waarin de ontwikkeling of het gebruik van apparaten, machines en andere complexe voorwerpen centraal staat.</td>
</tr>
</tbody>
</table>
</section>

</section>

<section id="informatiemodel_imibro_conceptueel_domein_gebruikzonetypen_objecttype_rioolgemaal" data-md-element="e59989ac-1fd0-4b38-a2d3-a83d3a3b8edb" data-md-kind="Objecttype">
<h5>Rioolgemaal</h5>

<table style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#Rioolgemaal</td>
</tr>
<tr data-md-field="naam">
<th>Naam</th>
<td>Rioolgemaal</td>
</tr>
<tr data-md-field="herkomst" data-md-detail>
<th>Herkomst</th>
<td>EMSO</td>
</tr>
<tr data-md-field="definitie" data-md-definition>
<th>Definitie</th>
<td>Activiteiten gericht op het binnen een rioolstelsel naar een hoger peil brengen of over langere afstand transporteren van afvalwater.</td>
</tr>
<tr data-md-field="herkomstDefinitie" data-md-detail>
<th>Herkomst definitie</th>
<td>EMSO</td>
</tr>
<tr data-md-field="begrip">
<th>Begrip</th>
<td>
<a href="https://definities.geostandaarden.nl/ibro/id/begrip/rioolgemaal">https://definities.geostandaarden.nl/ibro/id/begrip/rioolgemaal</a></td>
</tr>
<tr data-md-field="datumOpname" data-md-detail>
<th>Datum opname</th>
<td>2025-06-30</td>
</tr>
<tbody>
</tbody>
</table>

<section class="notoc">
<h5>Details generalisaties van Rioolgemaal</h5>
<table id="informatiemodel_imibro_conceptueel_domein_gebruikzonetypen_objecttype_rioolgemaal_generalisatie_techniek" data-md-element="a2e6da7f-d958-4d15-8b0e-9844772f0f71" data-md-kind="Generalisatie" style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#Rioolgemaal.generalisatie-Techniek</td>
</tr>
<tr data-md-field="subtype">
<th>Subtype</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_gebruikzonetypen_objecttype_rioolgemaal" data-md-ref="e59989ac-1fd0-4b38-a2d3-a83d3a3b8edb">Rioolgemaal</a>
</td>
</tr>
<tr data-md-field="supertype">
<th>Supertype</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_gebruikzonetypen_objecttype_techniek" data-md-ref="15959637-c508-456f-8b47-f0bceec4fc80">Techniek</a>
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
<h5>Overzicht relaties van Rioolgemaal</h5>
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
Rioolgemaal <a class="link" href="#informatiemodel_imibro_conceptueel_domein_gebruikzonetypen_objecttype_rioolgemaal_generalisatie_techniek" data-md-ref="a2e6da7f-d958-4d15-8b0e-9844772f0f71">is specialisatie van</a>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_gebruikzonetypen_objecttype_techniek" data-md-ref="15959637-c508-456f-8b47-f0bceec4fc80">Techniek</a>
</td>
<td>
Activiteiten waarin de ontwikkeling of het gebruik van apparaten, machines en andere complexe voorwerpen centraal staat.</td>
</tr>
</tbody>
</table>
</section>

</section>

<section id="informatiemodel_imibro_conceptueel_domein_gebruikzonetypen_objecttype_telecommunicatie" data-md-element="0495e0ce-78dc-4127-a03e-984660a4078e" data-md-kind="Objecttype">
<h5>Telecommunicatie</h5>

<table style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#Telecommunicatie</td>
</tr>
<tr data-md-field="naam">
<th>Naam</th>
<td>Telecommunicatie</td>
</tr>
<tr data-md-field="herkomst" data-md-detail>
<th>Herkomst</th>
<td>EMSO</td>
</tr>
<tr data-md-field="definitie" data-md-definition>
<th>Definitie</th>
<td>Activiteiten gericht op het in stand houden van voorzieningen die benodigd zijn voor het op afstand met behulp van elektronische middelen kunnen communiceren.</td>
</tr>
<tr data-md-field="herkomstDefinitie" data-md-detail>
<th>Herkomst definitie</th>
<td>EMSO</td>
</tr>
<tr data-md-field="begrip">
<th>Begrip</th>
<td>
<a href="https://definities.geostandaarden.nl/ibro/id/begrip/telecommunicatie">https://definities.geostandaarden.nl/ibro/id/begrip/telecommunicatie</a></td>
</tr>
<tr data-md-field="datumOpname" data-md-detail>
<th>Datum opname</th>
<td>2025-06-30</td>
</tr>
<tbody>
</tbody>
</table>

<section class="notoc">
<h5>Details generalisaties van Telecommunicatie</h5>
<table id="informatiemodel_imibro_conceptueel_domein_gebruikzonetypen_objecttype_telecommunicatie_generalisatie_techniek" data-md-element="a4914dbb-1b13-41bb-b8d2-0f27f87bd650" data-md-kind="Generalisatie" style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#Telecommunicatie.generalisatie-Techniek</td>
</tr>
<tr data-md-field="subtype">
<th>Subtype</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_gebruikzonetypen_objecttype_telecommunicatie" data-md-ref="0495e0ce-78dc-4127-a03e-984660a4078e">Telecommunicatie</a>
</td>
</tr>
<tr data-md-field="supertype">
<th>Supertype</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_gebruikzonetypen_objecttype_techniek" data-md-ref="15959637-c508-456f-8b47-f0bceec4fc80">Techniek</a>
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
<h5>Overzicht relaties van Telecommunicatie</h5>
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
Telecommunicatie <a class="link" href="#informatiemodel_imibro_conceptueel_domein_gebruikzonetypen_objecttype_telecommunicatie_generalisatie_techniek" data-md-ref="a4914dbb-1b13-41bb-b8d2-0f27f87bd650">is specialisatie van</a>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_gebruikzonetypen_objecttype_techniek" data-md-ref="15959637-c508-456f-8b47-f0bceec4fc80">Techniek</a>
</td>
<td>
Activiteiten waarin de ontwikkeling of het gebruik van apparaten, machines en andere complexe voorwerpen centraal staat.</td>
</tr>
</tbody>
</table>
</section>

</section>

<section id="informatiemodel_imibro_conceptueel_domein_gebruikzonetypen_objecttype_transformatorstation" data-md-element="4c8a64f0-157d-4355-8887-67725b6533cd" data-md-kind="Objecttype">
<h5>Transformatorstation</h5>

<table style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#Transformatorstation</td>
</tr>
<tr data-md-field="naam">
<th>Naam</th>
<td>Transformatorstation</td>
</tr>
<tr data-md-field="herkomst" data-md-detail>
<th>Herkomst</th>
<td>EMSO</td>
</tr>
<tr data-md-field="definitie" data-md-definition>
<th>Definitie</th>
<td>Transformeren van elektrische wisselspanning van hoge naar lage spanning en andersom.</td>
</tr>
<tr data-md-field="herkomstDefinitie" data-md-detail>
<th>Herkomst definitie</th>
<td>EMSO</td>
</tr>
<tr data-md-field="begrip">
<th>Begrip</th>
<td>
<a href="https://definities.geostandaarden.nl/ibro/id/begrip/transformatorstation">https://definities.geostandaarden.nl/ibro/id/begrip/transformatorstation</a></td>
</tr>
<tr data-md-field="datumOpname" data-md-detail>
<th>Datum opname</th>
<td>2025-06-30</td>
</tr>
<tbody>
</tbody>
</table>

<section class="notoc">
<h5>Details generalisaties van Transformatorstation</h5>
<table id="informatiemodel_imibro_conceptueel_domein_gebruikzonetypen_objecttype_transformatorstation_generalisatie_techniek" data-md-element="fa02f048-1285-496b-a50a-782d45acddf4" data-md-kind="Generalisatie" style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#Transformatorstation.generalisatie-Techniek</td>
</tr>
<tr data-md-field="subtype">
<th>Subtype</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_gebruikzonetypen_objecttype_transformatorstation" data-md-ref="4c8a64f0-157d-4355-8887-67725b6533cd">Transformatorstation</a>
</td>
</tr>
<tr data-md-field="supertype">
<th>Supertype</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_gebruikzonetypen_objecttype_techniek" data-md-ref="15959637-c508-456f-8b47-f0bceec4fc80">Techniek</a>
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
<h5>Overzicht relaties van Transformatorstation</h5>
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
Transformatorstation <a class="link" href="#informatiemodel_imibro_conceptueel_domein_gebruikzonetypen_objecttype_transformatorstation_generalisatie_techniek" data-md-ref="fa02f048-1285-496b-a50a-782d45acddf4">is specialisatie van</a>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_gebruikzonetypen_objecttype_techniek" data-md-ref="15959637-c508-456f-8b47-f0bceec4fc80">Techniek</a>
</td>
<td>
Activiteiten waarin de ontwikkeling of het gebruik van apparaten, machines en andere complexe voorwerpen centraal staat.</td>
</tr>
</tbody>
</table>
</section>

</section>
</section>

<section id="informatiemodel_imibro_conceptueel_domein_gebruikzonetypen_objecttype_voertuigen" data-md-element="fa490018-7900-47d6-a4da-d932985df431" data-md-kind="Objecttype">
<h4>Voertuigen</h4>

<table style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#Voertuigen</td>
</tr>
<tr data-md-field="naam">
<th>Naam</th>
<td>Voertuigen</td>
</tr>
<tr data-md-field="herkomst" data-md-detail>
<th>Herkomst</th>
<td>EMSO</td>
</tr>
<tr data-md-field="definitie" data-md-definition>
<th>Definitie</th>
<td>Bedrijfsmatige stalling of opstelpunt van voertuigen.</td>
</tr>
<tr data-md-field="herkomstDefinitie" data-md-detail>
<th>Herkomst definitie</th>
<td>EMSO</td>
</tr>
<tr data-md-field="begrip">
<th>Begrip</th>
<td>
<a href="https://definities.geostandaarden.nl/ibro/id/begrip/voertuigen">https://definities.geostandaarden.nl/ibro/id/begrip/voertuigen</a></td>
</tr>
<tr data-md-field="datumOpname" data-md-detail>
<th>Datum opname</th>
<td>2025-06-30</td>
</tr>
<tbody>
</tbody>
</table>

<section class="notoc">
<h5>Details generalisaties van Voertuigen</h5>
<table id="informatiemodel_imibro_conceptueel_domein_gebruikzonetypen_objecttype_voertuigen_generalisatie_gebruikzone" data-md-element="42f87324-54f4-4fe6-b00b-07c5e102b59c" data-md-kind="Generalisatie" style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#Voertuigen.generalisatie-Gebruikzone</td>
</tr>
<tr data-md-field="subtype">
<th>Subtype</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_gebruikzonetypen_objecttype_voertuigen" data-md-ref="fa490018-7900-47d6-a4da-d932985df431">Voertuigen</a>
</td>
</tr>
<tr data-md-field="supertype">
<th>Supertype</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_gebouwen_objecttype_gebruikzone" data-md-ref="7dc89991-6592-4ca2-9005-5c389200857e">Gebruikzone</a>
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
<h5>Overzicht relaties van Voertuigen</h5>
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
Voertuigen <a class="link" href="#informatiemodel_imibro_conceptueel_domein_gebruikzonetypen_objecttype_voertuigen_generalisatie_gebruikzone" data-md-ref="42f87324-54f4-4fe6-b00b-07c5e102b59c">is specialisatie van</a>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_gebouwen_objecttype_gebruikzone" data-md-ref="7dc89991-6592-4ca2-9005-5c389200857e">Gebruikzone</a>
</td>
<td>
De grootst mogelijke clustering van (aaneengesloten) ruimten en op dezelfde bouwlaag binnen een Pand (inclusief Panddelen), waarvoor geldt dat deze deel uit maakt van een zelfstandige eenheid van gebruik.</td>
</tr>
</tbody>
</table>
</section>

<section id="informatiemodel_imibro_conceptueel_domein_gebruikzonetypen_objecttype_ambulancepost" data-md-element="735a37c8-d4b1-4a75-a73f-080d2a8ae228" data-md-kind="Objecttype">
<h5>Ambulancepost</h5>

<table style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#Ambulancepost</td>
</tr>
<tr data-md-field="naam">
<th>Naam</th>
<td>Ambulancepost</td>
</tr>
<tr data-md-field="herkomst" data-md-detail>
<th>Herkomst</th>
<td>EMSO</td>
</tr>
<tr data-md-field="definitie" data-md-definition>
<th>Definitie</th>
<td>Opstelpunt voor voertuigen om medische hulpverleners te vervoeren naar een plaats waar behoefte is aan spoedeisende hulp of om slachtoffers of patiënten te vervoeren naar een ziekenhuis.</td>
</tr>
<tr data-md-field="herkomstDefinitie" data-md-detail>
<th>Herkomst definitie</th>
<td>EMSO</td>
</tr>
<tr data-md-field="begrip">
<th>Begrip</th>
<td>
<a href="https://definities.geostandaarden.nl/ibro/id/begrip/ambulancepost">https://definities.geostandaarden.nl/ibro/id/begrip/ambulancepost</a></td>
</tr>
<tr data-md-field="datumOpname" data-md-detail>
<th>Datum opname</th>
<td>2025-06-30</td>
</tr>
<tbody>
</tbody>
</table>

<section class="notoc">
<h5>Details generalisaties van Ambulancepost</h5>
<table id="informatiemodel_imibro_conceptueel_domein_gebruikzonetypen_objecttype_ambulancepost_generalisatie_voertuigen" data-md-element="455d21fc-7177-4b30-9ddf-dae412364e36" data-md-kind="Generalisatie" style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#Ambulancepost.generalisatie-Voertuigen</td>
</tr>
<tr data-md-field="subtype">
<th>Subtype</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_gebruikzonetypen_objecttype_ambulancepost" data-md-ref="735a37c8-d4b1-4a75-a73f-080d2a8ae228">Ambulancepost</a>
</td>
</tr>
<tr data-md-field="supertype">
<th>Supertype</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_gebruikzonetypen_objecttype_voertuigen" data-md-ref="fa490018-7900-47d6-a4da-d932985df431">Voertuigen</a>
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
<h5>Overzicht relaties van Ambulancepost</h5>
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
Ambulancepost <a class="link" href="#informatiemodel_imibro_conceptueel_domein_gebruikzonetypen_objecttype_ambulancepost_generalisatie_voertuigen" data-md-ref="455d21fc-7177-4b30-9ddf-dae412364e36">is specialisatie van</a>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_gebruikzonetypen_objecttype_voertuigen" data-md-ref="fa490018-7900-47d6-a4da-d932985df431">Voertuigen</a>
</td>
<td>
Bedrijfsmatige stalling of opstelpunt van voertuigen.</td>
</tr>
</tbody>
</table>
</section>

</section>

<section id="informatiemodel_imibro_conceptueel_domein_gebruikzonetypen_objecttype_brandweerkazerne" data-md-element="caa66105-aceb-4c46-81ac-3a42cfe28572" data-md-kind="Objecttype">
<h5>Brandweerkazerne</h5>

<table style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#Brandweerkazerne</td>
</tr>
<tr data-md-field="naam">
<th>Naam</th>
<td>Brandweerkazerne</td>
</tr>
<tr data-md-field="herkomst" data-md-detail>
<th>Herkomst</th>
<td>EMSO</td>
</tr>
<tr data-md-field="definitie" data-md-definition>
<th>Definitie</th>
<td>Opstelpunt van materieel en manschappen ten behoeve van brandbestrijding.</td>
</tr>
<tr data-md-field="herkomstDefinitie" data-md-detail>
<th>Herkomst definitie</th>
<td>EMSO</td>
</tr>
<tr data-md-field="begrip">
<th>Begrip</th>
<td>
<a href="https://definities.geostandaarden.nl/ibro/id/begrip/brandweerkazerne">https://definities.geostandaarden.nl/ibro/id/begrip/brandweerkazerne</a></td>
</tr>
<tr data-md-field="datumOpname" data-md-detail>
<th>Datum opname</th>
<td>2025-06-30</td>
</tr>
<tbody>
</tbody>
</table>

<section class="notoc">
<h5>Details generalisaties van Brandweerkazerne</h5>
<table id="informatiemodel_imibro_conceptueel_domein_gebruikzonetypen_objecttype_brandweerkazerne_generalisatie_voertuigen" data-md-element="ecd27afa-fe8c-4c77-bbaa-69b2da82bcf8" data-md-kind="Generalisatie" style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#Brandweerkazerne.generalisatie-Voertuigen</td>
</tr>
<tr data-md-field="subtype">
<th>Subtype</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_gebruikzonetypen_objecttype_brandweerkazerne" data-md-ref="caa66105-aceb-4c46-81ac-3a42cfe28572">Brandweerkazerne</a>
</td>
</tr>
<tr data-md-field="supertype">
<th>Supertype</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_gebruikzonetypen_objecttype_voertuigen" data-md-ref="fa490018-7900-47d6-a4da-d932985df431">Voertuigen</a>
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
<h5>Overzicht relaties van Brandweerkazerne</h5>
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
Brandweerkazerne <a class="link" href="#informatiemodel_imibro_conceptueel_domein_gebruikzonetypen_objecttype_brandweerkazerne_generalisatie_voertuigen" data-md-ref="ecd27afa-fe8c-4c77-bbaa-69b2da82bcf8">is specialisatie van</a>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_gebruikzonetypen_objecttype_voertuigen" data-md-ref="fa490018-7900-47d6-a4da-d932985df431">Voertuigen</a>
</td>
<td>
Bedrijfsmatige stalling of opstelpunt van voertuigen.</td>
</tr>
</tbody>
</table>
</section>

</section>

<section id="informatiemodel_imibro_conceptueel_domein_gebruikzonetypen_objecttype_metrostation" data-md-element="cd8d23bb-04c7-47dc-9a05-970587cfbdde" data-md-kind="Objecttype">
<h5>Metrostation</h5>

<table style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#Metrostation</td>
</tr>
<tr data-md-field="naam">
<th>Naam</th>
<td>Metrostation</td>
</tr>
<tr data-md-field="herkomst" data-md-detail>
<th>Herkomst</th>
<td>EMSO</td>
</tr>
<tr data-md-field="definitie" data-md-definition>
<th>Definitie</th>
<td>Gebruiksgebied dat bedoeld is voor het in- en uitstappen in metrovoertuigen.</td>
</tr>
<tr data-md-field="herkomstDefinitie" data-md-detail>
<th>Herkomst definitie</th>
<td>EMSO</td>
</tr>
<tr data-md-field="begrip">
<th>Begrip</th>
<td>
<a href="https://definities.geostandaarden.nl/ibro/id/begrip/metrostation">https://definities.geostandaarden.nl/ibro/id/begrip/metrostation</a></td>
</tr>
<tr data-md-field="datumOpname" data-md-detail>
<th>Datum opname</th>
<td>2025-06-30</td>
</tr>
<tbody>
</tbody>
</table>

<section class="notoc">
<h5>Details generalisaties van Metrostation</h5>
<table id="informatiemodel_imibro_conceptueel_domein_gebruikzonetypen_objecttype_metrostation_generalisatie_voertuigen" data-md-element="bec1359b-b684-4e34-9b6a-995dbc0c55f1" data-md-kind="Generalisatie" style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#Metrostation.generalisatie-Voertuigen</td>
</tr>
<tr data-md-field="subtype">
<th>Subtype</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_gebruikzonetypen_objecttype_metrostation" data-md-ref="cd8d23bb-04c7-47dc-9a05-970587cfbdde">Metrostation</a>
</td>
</tr>
<tr data-md-field="supertype">
<th>Supertype</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_gebruikzonetypen_objecttype_voertuigen" data-md-ref="fa490018-7900-47d6-a4da-d932985df431">Voertuigen</a>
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
<h5>Overzicht relaties van Metrostation</h5>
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
Metrostation <a class="link" href="#informatiemodel_imibro_conceptueel_domein_gebruikzonetypen_objecttype_metrostation_generalisatie_voertuigen" data-md-ref="bec1359b-b684-4e34-9b6a-995dbc0c55f1">is specialisatie van</a>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_gebruikzonetypen_objecttype_voertuigen" data-md-ref="fa490018-7900-47d6-a4da-d932985df431">Voertuigen</a>
</td>
<td>
Bedrijfsmatige stalling of opstelpunt van voertuigen.</td>
</tr>
</tbody>
</table>
</section>

</section>

<section id="informatiemodel_imibro_conceptueel_domein_gebruikzonetypen_objecttype_parkeergaragezone" data-md-element="83e131ab-6c12-459d-8c63-f43ee1e6a7bc" data-md-kind="Objecttype">
<h5>Parkeergaragezone</h5>

<table style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#Parkeergaragezone</td>
</tr>
<tr data-md-field="naam">
<th>Naam</th>
<td>Parkeergaragezone</td>
</tr>
<tr data-md-field="herkomst" data-md-detail>
<th>Herkomst</th>
<td>EMSO</td>
</tr>
<tr data-md-field="definitie" data-md-definition>
<th>Definitie</th>
<td>Openbare voorziening voor het parkeren van voertuigen.</td>
</tr>
<tr data-md-field="herkomstDefinitie" data-md-detail>
<th>Herkomst definitie</th>
<td>EMSO</td>
</tr>
<tr data-md-field="begrip">
<th>Begrip</th>
<td>
<a href="https://definities.geostandaarden.nl/ibro/id/begrip/parkeergarage_feitelijk_gebruik">https://definities.geostandaarden.nl/ibro/id/begrip/parkeergarage_feitelijk_gebruik</a></td>
</tr>
<tr data-md-field="datumOpname" data-md-detail>
<th>Datum opname</th>
<td>2025-06-30</td>
</tr>
<tbody>
</tbody>
</table>

<section class="notoc">
<h5>Details generalisaties van Parkeergaragezone</h5>
<table id="informatiemodel_imibro_conceptueel_domein_gebruikzonetypen_objecttype_parkeergaragezone_generalisatie_voertuigen" data-md-element="ddbe1ad1-be20-4749-a07c-c9d0eb7609f1" data-md-kind="Generalisatie" style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#Parkeergaragezone.generalisatie-Voertuigen</td>
</tr>
<tr data-md-field="subtype">
<th>Subtype</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_gebruikzonetypen_objecttype_parkeergaragezone" data-md-ref="83e131ab-6c12-459d-8c63-f43ee1e6a7bc">Parkeergaragezone</a>
</td>
</tr>
<tr data-md-field="supertype">
<th>Supertype</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_gebruikzonetypen_objecttype_voertuigen" data-md-ref="fa490018-7900-47d6-a4da-d932985df431">Voertuigen</a>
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
<h5>Overzicht relaties van Parkeergaragezone</h5>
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
Parkeergaragezone <a class="link" href="#informatiemodel_imibro_conceptueel_domein_gebruikzonetypen_objecttype_parkeergaragezone_generalisatie_voertuigen" data-md-ref="ddbe1ad1-be20-4749-a07c-c9d0eb7609f1">is specialisatie van</a>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_gebruikzonetypen_objecttype_voertuigen" data-md-ref="fa490018-7900-47d6-a4da-d932985df431">Voertuigen</a>
</td>
<td>
Bedrijfsmatige stalling of opstelpunt van voertuigen.</td>
</tr>
</tbody>
</table>
</section>

</section>

<section id="informatiemodel_imibro_conceptueel_domein_gebruikzonetypen_objecttype_remise" data-md-element="f887cd10-18b9-49f4-b28e-bc2ce4607d37" data-md-kind="Objecttype">
<h5>Remise</h5>

<table style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#Remise</td>
</tr>
<tr data-md-field="naam">
<th>Naam</th>
<td>Remise</td>
</tr>
<tr data-md-field="herkomst" data-md-detail>
<th>Herkomst</th>
<td>EMSO</td>
</tr>
<tr data-md-field="definitie" data-md-definition>
<th>Definitie</th>
<td>Stallingsplaats voor trams en bussen in de nacht en andere tijdstippen dat ze niet nodig zijn voor het vervoer van reizigers.</td>
</tr>
<tr data-md-field="herkomstDefinitie" data-md-detail>
<th>Herkomst definitie</th>
<td>EMSO</td>
</tr>
<tr data-md-field="begrip">
<th>Begrip</th>
<td>
<a href="https://definities.geostandaarden.nl/ibro/id/begrip/remise">https://definities.geostandaarden.nl/ibro/id/begrip/remise</a></td>
</tr>
<tr data-md-field="datumOpname" data-md-detail>
<th>Datum opname</th>
<td>2025-06-30</td>
</tr>
<tbody>
</tbody>
</table>

<section class="notoc">
<h5>Details generalisaties van Remise</h5>
<table id="informatiemodel_imibro_conceptueel_domein_gebruikzonetypen_objecttype_remise_generalisatie_voertuigen" data-md-element="2150a8d9-c093-4d90-a45d-68279ef1c154" data-md-kind="Generalisatie" style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#Remise.generalisatie-Voertuigen</td>
</tr>
<tr data-md-field="subtype">
<th>Subtype</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_gebruikzonetypen_objecttype_remise" data-md-ref="f887cd10-18b9-49f4-b28e-bc2ce4607d37">Remise</a>
</td>
</tr>
<tr data-md-field="supertype">
<th>Supertype</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_gebruikzonetypen_objecttype_voertuigen" data-md-ref="fa490018-7900-47d6-a4da-d932985df431">Voertuigen</a>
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
<h5>Overzicht relaties van Remise</h5>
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
Remise <a class="link" href="#informatiemodel_imibro_conceptueel_domein_gebruikzonetypen_objecttype_remise_generalisatie_voertuigen" data-md-ref="2150a8d9-c093-4d90-a45d-68279ef1c154">is specialisatie van</a>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_gebruikzonetypen_objecttype_voertuigen" data-md-ref="fa490018-7900-47d6-a4da-d932985df431">Voertuigen</a>
</td>
<td>
Bedrijfsmatige stalling of opstelpunt van voertuigen.</td>
</tr>
</tbody>
</table>
</section>

</section>

<section id="informatiemodel_imibro_conceptueel_domein_gebruikzonetypen_objecttype_station" data-md-element="5561e78d-1b34-4875-9141-32618d54ec5a" data-md-kind="Objecttype">
<h5>Station</h5>

<table style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#Station</td>
</tr>
<tr data-md-field="naam">
<th>Naam</th>
<td>Station</td>
</tr>
<tr data-md-field="herkomst" data-md-detail>
<th>Herkomst</th>
<td>EMSO</td>
</tr>
<tr data-md-field="definitie" data-md-definition>
<th>Definitie</th>
<td>Gebruiksgebied dat bedoeld is voor het in- en uitstappen in treinen.</td>
</tr>
<tr data-md-field="herkomstDefinitie" data-md-detail>
<th>Herkomst definitie</th>
<td>EMSO</td>
</tr>
<tr data-md-field="begrip">
<th>Begrip</th>
<td>
<a href="https://definities.geostandaarden.nl/ibro/id/begrip/station">https://definities.geostandaarden.nl/ibro/id/begrip/station</a></td>
</tr>
<tr data-md-field="datumOpname" data-md-detail>
<th>Datum opname</th>
<td>2025-06-30</td>
</tr>
<tbody>
</tbody>
</table>

<section class="notoc">
<h5>Details generalisaties van Station</h5>
<table id="informatiemodel_imibro_conceptueel_domein_gebruikzonetypen_objecttype_station_generalisatie_voertuigen" data-md-element="b6323d72-f95f-44d5-962f-748375031946" data-md-kind="Generalisatie" style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#Station.generalisatie-Voertuigen</td>
</tr>
<tr data-md-field="subtype">
<th>Subtype</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_gebruikzonetypen_objecttype_station" data-md-ref="5561e78d-1b34-4875-9141-32618d54ec5a">Station</a>
</td>
</tr>
<tr data-md-field="supertype">
<th>Supertype</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_gebruikzonetypen_objecttype_voertuigen" data-md-ref="fa490018-7900-47d6-a4da-d932985df431">Voertuigen</a>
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
<h5>Overzicht relaties van Station</h5>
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
Station <a class="link" href="#informatiemodel_imibro_conceptueel_domein_gebruikzonetypen_objecttype_station_generalisatie_voertuigen" data-md-ref="b6323d72-f95f-44d5-962f-748375031946">is specialisatie van</a>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_gebruikzonetypen_objecttype_voertuigen" data-md-ref="fa490018-7900-47d6-a4da-d932985df431">Voertuigen</a>
</td>
<td>
Bedrijfsmatige stalling of opstelpunt van voertuigen.</td>
</tr>
</tbody>
</table>
</section>

</section>
</section>

<section id="informatiemodel_imibro_conceptueel_domein_gebruikzonetypen_objecttype_wonen" data-md-element="93a22fd2-8e6f-4d8f-90d4-f4bc03cbd83c" data-md-kind="Objecttype">
<h4>Wonen</h4>

<table style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#Wonen</td>
</tr>
<tr data-md-field="naam">
<th>Naam</th>
<td>Wonen</td>
</tr>
<tr data-md-field="herkomst" data-md-detail>
<th>Herkomst</th>
<td>EMSO</td>
</tr>
<tr data-md-field="definitie" data-md-definition>
<th>Definitie</th>
<td>Permanent verblijf van personen voor niet bedrijfsmatige activiteiten.</td>
</tr>
<tr data-md-field="herkomstDefinitie" data-md-detail>
<th>Herkomst definitie</th>
<td>EMSO</td>
</tr>
<tr data-md-field="begrip">
<th>Begrip</th>
<td>
<a href="https://definities.geostandaarden.nl/ibro/id/begrip/wonen_feitelijk_gebruik">https://definities.geostandaarden.nl/ibro/id/begrip/wonen_feitelijk_gebruik</a></td>
</tr>
<tr data-md-field="datumOpname" data-md-detail>
<th>Datum opname</th>
<td>2025-06-30</td>
</tr>
<tbody>
</tbody>
</table>

<section class="notoc">
<h5>Details generalisaties van Wonen</h5>
<table id="informatiemodel_imibro_conceptueel_domein_gebruikzonetypen_objecttype_wonen_generalisatie_gebruikzone" data-md-element="db5ba6d0-04f4-4978-a5dc-23bf82e0e8bc" data-md-kind="Generalisatie" style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#Wonen.generalisatie-Gebruikzone</td>
</tr>
<tr data-md-field="subtype">
<th>Subtype</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_gebruikzonetypen_objecttype_wonen" data-md-ref="93a22fd2-8e6f-4d8f-90d4-f4bc03cbd83c">Wonen</a>
</td>
</tr>
<tr data-md-field="supertype">
<th>Supertype</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_gebouwen_objecttype_gebruikzone" data-md-ref="7dc89991-6592-4ca2-9005-5c389200857e">Gebruikzone</a>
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
<h5>Overzicht relaties van Wonen</h5>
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
Wonen <a class="link" href="#informatiemodel_imibro_conceptueel_domein_gebruikzonetypen_objecttype_wonen_generalisatie_gebruikzone" data-md-ref="db5ba6d0-04f4-4978-a5dc-23bf82e0e8bc">is specialisatie van</a>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_gebouwen_objecttype_gebruikzone" data-md-ref="7dc89991-6592-4ca2-9005-5c389200857e">Gebruikzone</a>
</td>
<td>
De grootst mogelijke clustering van (aaneengesloten) ruimten en op dezelfde bouwlaag binnen een Pand (inclusief Panddelen), waarvoor geldt dat deze deel uit maakt van een zelfstandige eenheid van gebruik.</td>
</tr>
</tbody>
</table>
</section>

<section id="informatiemodel_imibro_conceptueel_domein_gebruikzonetypen_objecttype_twee_onder_een_kap_woning" data-md-element="80cea028-9d7f-4f82-9ab6-27ab6555de39" data-md-kind="Objecttype">
<h5>TweeOnderEenKapWoning</h5>

<table style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#TweeOnderEenKapWoning</td>
</tr>
<tr data-md-field="naam">
<th>Naam</th>
<td>TweeOnderEenKapWoning</td>
</tr>
<tr data-md-field="alias">
<th>Alias</th>
<td>2-onder-1-kapwoning</td>
</tr>
<tr data-md-field="herkomst" data-md-detail>
<th>Herkomst</th>
<td>EMSO</td>
</tr>
<tr data-md-field="definitie" data-md-definition>
<th>Definitie</th>
<td>Eengezinswoning waarvan het hoofdgebouw is verbonden met het hoofdgebouw van één andere gelijksoortige en gelijkvormige woning (niet zijnde een tussenwoning).</td>
</tr>
<tr data-md-field="herkomstDefinitie" data-md-detail>
<th>Herkomst definitie</th>
<td>EMSO</td>
</tr>
<tr data-md-field="begrip">
<th>Begrip</th>
<td>
<a href="https://definities.geostandaarden.nl/ibro/id/begrip/2-onder-1-kapwoning">https://definities.geostandaarden.nl/ibro/id/begrip/2-onder-1-kapwoning</a></td>
</tr>
<tr data-md-field="datumOpname" data-md-detail>
<th>Datum opname</th>
<td>2025-06-30</td>
</tr>
<tbody>
</tbody>
</table>

<section class="notoc">
<h5>Details generalisaties van TweeOnderEenKapWoning</h5>
<table id="informatiemodel_imibro_conceptueel_domein_gebruikzonetypen_objecttype_twee_onder_een_kap_woning_generalisatie_wonen" data-md-element="476b78b8-3a58-4b1e-9959-1b1841e3c9cb" data-md-kind="Generalisatie" style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#TweeOnderEenKapWoning.generalisatie-Wonen</td>
</tr>
<tr data-md-field="subtype">
<th>Subtype</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_gebruikzonetypen_objecttype_twee_onder_een_kap_woning" data-md-ref="80cea028-9d7f-4f82-9ab6-27ab6555de39">TweeOnderEenKapWoning</a>
</td>
</tr>
<tr data-md-field="supertype">
<th>Supertype</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_gebruikzonetypen_objecttype_wonen" data-md-ref="93a22fd2-8e6f-4d8f-90d4-f4bc03cbd83c">Wonen</a>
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
<h5>Overzicht relaties van TweeOnderEenKapWoning</h5>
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
TweeOnderEenKapWoning <a class="link" href="#informatiemodel_imibro_conceptueel_domein_gebruikzonetypen_objecttype_twee_onder_een_kap_woning_generalisatie_wonen" data-md-ref="476b78b8-3a58-4b1e-9959-1b1841e3c9cb">is specialisatie van</a>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_gebruikzonetypen_objecttype_wonen" data-md-ref="93a22fd2-8e6f-4d8f-90d4-f4bc03cbd83c">Wonen</a>
</td>
<td>
Permanent verblijf van personen voor niet bedrijfsmatige activiteiten.</td>
</tr>
</tbody>
</table>
</section>

</section>

<section id="informatiemodel_imibro_conceptueel_domein_gebruikzonetypen_objecttype_benedenwoning" data-md-element="88e45c42-58bb-49be-aaa3-7e264cec7b80" data-md-kind="Objecttype">
<h5>Benedenwoning</h5>

<table style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#Benedenwoning</td>
</tr>
<tr data-md-field="naam">
<th>Naam</th>
<td>Benedenwoning</td>
</tr>
<tr data-md-field="herkomst" data-md-detail>
<th>Herkomst</th>
<td>EMSO</td>
</tr>
<tr data-md-field="definitie" data-md-definition>
<th>Definitie</th>
<td>Etagewoning of flatwoning op de begane grond met een voordeur die op straat uitkomt.</td>
</tr>
<tr data-md-field="herkomstDefinitie" data-md-detail>
<th>Herkomst definitie</th>
<td>EMSO</td>
</tr>
<tr data-md-field="begrip">
<th>Begrip</th>
<td>
<a href="https://definities.geostandaarden.nl/ibro/id/begrip/benedenwoning">https://definities.geostandaarden.nl/ibro/id/begrip/benedenwoning</a></td>
</tr>
<tr data-md-field="datumOpname" data-md-detail>
<th>Datum opname</th>
<td>2025-06-30</td>
</tr>
<tbody>
</tbody>
</table>

<section class="notoc">
<h5>Details generalisaties van Benedenwoning</h5>
<table id="informatiemodel_imibro_conceptueel_domein_gebruikzonetypen_objecttype_benedenwoning_generalisatie_wonen" data-md-element="04bcacaf-fb84-4582-9f27-6572de62aabf" data-md-kind="Generalisatie" style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#Benedenwoning.generalisatie-Wonen</td>
</tr>
<tr data-md-field="subtype">
<th>Subtype</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_gebruikzonetypen_objecttype_benedenwoning" data-md-ref="88e45c42-58bb-49be-aaa3-7e264cec7b80">Benedenwoning</a>
</td>
</tr>
<tr data-md-field="supertype">
<th>Supertype</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_gebruikzonetypen_objecttype_wonen" data-md-ref="93a22fd2-8e6f-4d8f-90d4-f4bc03cbd83c">Wonen</a>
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
<h5>Overzicht relaties van Benedenwoning</h5>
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
Benedenwoning <a class="link" href="#informatiemodel_imibro_conceptueel_domein_gebruikzonetypen_objecttype_benedenwoning_generalisatie_wonen" data-md-ref="04bcacaf-fb84-4582-9f27-6572de62aabf">is specialisatie van</a>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_gebruikzonetypen_objecttype_wonen" data-md-ref="93a22fd2-8e6f-4d8f-90d4-f4bc03cbd83c">Wonen</a>
</td>
<td>
Permanent verblijf van personen voor niet bedrijfsmatige activiteiten.</td>
</tr>
</tbody>
</table>
</section>

</section>

<section id="informatiemodel_imibro_conceptueel_domein_gebruikzonetypen_objecttype_bovenwoning" data-md-element="e81d050c-8d7a-4888-bea8-e4edd1d26280" data-md-kind="Objecttype">
<h5>Bovenwoning</h5>

<table style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#Bovenwoning</td>
</tr>
<tr data-md-field="naam">
<th>Naam</th>
<td>Bovenwoning</td>
</tr>
<tr data-md-field="herkomst" data-md-detail>
<th>Herkomst</th>
<td>EMSO</td>
</tr>
<tr data-md-field="definitie" data-md-definition>
<th>Definitie</th>
<td>Etagewoning of flatwoning op een etage die bereikbaar is via een binnentrap met een mogelijk gemeenschappelijke voordeur die op straat uitkomt of een eigen voordeur heeft die niet in een portiek uitkomt.</td>
</tr>
<tr data-md-field="herkomstDefinitie" data-md-detail>
<th>Herkomst definitie</th>
<td>EMSO</td>
</tr>
<tr data-md-field="begrip">
<th>Begrip</th>
<td>
<a href="https://definities.geostandaarden.nl/ibro/id/begrip/bovenwoning">https://definities.geostandaarden.nl/ibro/id/begrip/bovenwoning</a></td>
</tr>
<tr data-md-field="datumOpname" data-md-detail>
<th>Datum opname</th>
<td>2025-06-30</td>
</tr>
<tbody>
</tbody>
</table>

<section class="notoc">
<h5>Details generalisaties van Bovenwoning</h5>
<table id="informatiemodel_imibro_conceptueel_domein_gebruikzonetypen_objecttype_bovenwoning_generalisatie_wonen" data-md-element="bfaad694-9082-472d-826a-c14e7ae5380a" data-md-kind="Generalisatie" style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#Bovenwoning.generalisatie-Wonen</td>
</tr>
<tr data-md-field="subtype">
<th>Subtype</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_gebruikzonetypen_objecttype_bovenwoning" data-md-ref="e81d050c-8d7a-4888-bea8-e4edd1d26280">Bovenwoning</a>
</td>
</tr>
<tr data-md-field="supertype">
<th>Supertype</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_gebruikzonetypen_objecttype_wonen" data-md-ref="93a22fd2-8e6f-4d8f-90d4-f4bc03cbd83c">Wonen</a>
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
<h5>Overzicht relaties van Bovenwoning</h5>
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
Bovenwoning <a class="link" href="#informatiemodel_imibro_conceptueel_domein_gebruikzonetypen_objecttype_bovenwoning_generalisatie_wonen" data-md-ref="bfaad694-9082-472d-826a-c14e7ae5380a">is specialisatie van</a>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_gebruikzonetypen_objecttype_wonen" data-md-ref="93a22fd2-8e6f-4d8f-90d4-f4bc03cbd83c">Wonen</a>
</td>
<td>
Permanent verblijf van personen voor niet bedrijfsmatige activiteiten.</td>
</tr>
</tbody>
</table>
</section>

</section>

<section id="informatiemodel_imibro_conceptueel_domein_gebruikzonetypen_objecttype_corridorflatwoning" data-md-element="ae426d02-de3c-475d-818d-e6255c932a61" data-md-kind="Objecttype">
<h5>Corridorflatwoning</h5>

<table style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#Corridorflatwoning</td>
</tr>
<tr data-md-field="naam">
<th>Naam</th>
<td>Corridorflatwoning</td>
</tr>
<tr data-md-field="herkomst" data-md-detail>
<th>Herkomst</th>
<td>EMSO</td>
</tr>
<tr data-md-field="definitie" data-md-definition>
<th>Definitie</th>
<td>Flatwoning waarbij de voordeur uitkomt op een centraal binnen de bouwmassa per etage gelegen loopgang dan wel op een centrale hal op de etage.</td>
</tr>
<tr data-md-field="herkomstDefinitie" data-md-detail>
<th>Herkomst definitie</th>
<td>EMSO</td>
</tr>
<tr data-md-field="begrip">
<th>Begrip</th>
<td>
<a href="https://definities.geostandaarden.nl/ibro/id/begrip/corridorflatwoning">https://definities.geostandaarden.nl/ibro/id/begrip/corridorflatwoning</a></td>
</tr>
<tr data-md-field="datumOpname" data-md-detail>
<th>Datum opname</th>
<td>2025-06-30</td>
</tr>
<tbody>
</tbody>
</table>

<section class="notoc">
<h5>Details generalisaties van Corridorflatwoning</h5>
<table id="informatiemodel_imibro_conceptueel_domein_gebruikzonetypen_objecttype_corridorflatwoning_generalisatie_wonen" data-md-element="caae97bc-0282-4e23-96f6-9d0bfe1957f3" data-md-kind="Generalisatie" style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#Corridorflatwoning.generalisatie-Wonen</td>
</tr>
<tr data-md-field="subtype">
<th>Subtype</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_gebruikzonetypen_objecttype_corridorflatwoning" data-md-ref="ae426d02-de3c-475d-818d-e6255c932a61">Corridorflatwoning</a>
</td>
</tr>
<tr data-md-field="supertype">
<th>Supertype</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_gebruikzonetypen_objecttype_wonen" data-md-ref="93a22fd2-8e6f-4d8f-90d4-f4bc03cbd83c">Wonen</a>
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
<h5>Overzicht relaties van Corridorflatwoning</h5>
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
Corridorflatwoning <a class="link" href="#informatiemodel_imibro_conceptueel_domein_gebruikzonetypen_objecttype_corridorflatwoning_generalisatie_wonen" data-md-ref="caae97bc-0282-4e23-96f6-9d0bfe1957f3">is specialisatie van</a>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_gebruikzonetypen_objecttype_wonen" data-md-ref="93a22fd2-8e6f-4d8f-90d4-f4bc03cbd83c">Wonen</a>
</td>
<td>
Permanent verblijf van personen voor niet bedrijfsmatige activiteiten.</td>
</tr>
</tbody>
</table>
</section>

</section>

<section id="informatiemodel_imibro_conceptueel_domein_gebruikzonetypen_objecttype_eindwoning" data-md-element="a5016b9a-0305-41c7-94f6-36630ead67a9" data-md-kind="Objecttype">
<h5>Eindwoning</h5>

<table style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#Eindwoning</td>
</tr>
<tr data-md-field="naam">
<th>Naam</th>
<td>Eindwoning</td>
</tr>
<tr data-md-field="herkomst" data-md-detail>
<th>Herkomst</th>
<td>EMSO</td>
</tr>
<tr data-md-field="definitie" data-md-definition>
<th>Definitie</th>
<td>Eengezinswoning die grenst aan een aanliggende woning en die ligt op het begin of einde van de reeks woningen zonder (extra) bij de woning behorende grond aan de zijkant van de woning.</td>
</tr>
<tr data-md-field="herkomstDefinitie" data-md-detail>
<th>Herkomst definitie</th>
<td>EMSO</td>
</tr>
<tr data-md-field="begrip">
<th>Begrip</th>
<td>
<a href="https://definities.geostandaarden.nl/ibro/id/begrip/eindwoning">https://definities.geostandaarden.nl/ibro/id/begrip/eindwoning</a></td>
</tr>
<tr data-md-field="datumOpname" data-md-detail>
<th>Datum opname</th>
<td>2025-06-30</td>
</tr>
<tbody>
</tbody>
</table>

<section class="notoc">
<h5>Details generalisaties van Eindwoning</h5>
<table id="informatiemodel_imibro_conceptueel_domein_gebruikzonetypen_objecttype_eindwoning_generalisatie_wonen" data-md-element="e9843bca-a26d-4b43-94ab-a1a3038b2c30" data-md-kind="Generalisatie" style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#Eindwoning.generalisatie-Wonen</td>
</tr>
<tr data-md-field="subtype">
<th>Subtype</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_gebruikzonetypen_objecttype_eindwoning" data-md-ref="a5016b9a-0305-41c7-94f6-36630ead67a9">Eindwoning</a>
</td>
</tr>
<tr data-md-field="supertype">
<th>Supertype</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_gebruikzonetypen_objecttype_wonen" data-md-ref="93a22fd2-8e6f-4d8f-90d4-f4bc03cbd83c">Wonen</a>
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
<h5>Overzicht relaties van Eindwoning</h5>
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
Eindwoning <a class="link" href="#informatiemodel_imibro_conceptueel_domein_gebruikzonetypen_objecttype_eindwoning_generalisatie_wonen" data-md-ref="e9843bca-a26d-4b43-94ab-a1a3038b2c30">is specialisatie van</a>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_gebruikzonetypen_objecttype_wonen" data-md-ref="93a22fd2-8e6f-4d8f-90d4-f4bc03cbd83c">Wonen</a>
</td>
<td>
Permanent verblijf van personen voor niet bedrijfsmatige activiteiten.</td>
</tr>
</tbody>
</table>
</section>

</section>

<section id="informatiemodel_imibro_conceptueel_domein_gebruikzonetypen_objecttype_galerijflatwoning" data-md-element="ab82db58-18a3-41d1-a1c5-455900330e11" data-md-kind="Objecttype">
<h5>Galerijflatwoning</h5>

<table style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#Galerijflatwoning</td>
</tr>
<tr data-md-field="naam">
<th>Naam</th>
<td>Galerijflatwoning</td>
</tr>
<tr data-md-field="herkomst" data-md-detail>
<th>Herkomst</th>
<td>EMSO</td>
</tr>
<tr data-md-field="definitie" data-md-definition>
<th>Definitie</th>
<td>Flatwoning waarbij de voordeur uitkomt op een aan de buitenkant gelegen loopgang.</td>
</tr>
<tr data-md-field="herkomstDefinitie" data-md-detail>
<th>Herkomst definitie</th>
<td>EMSO</td>
</tr>
<tr data-md-field="begrip">
<th>Begrip</th>
<td>
<a href="https://definities.geostandaarden.nl/ibro/id/begrip/galerijflatwoning">https://definities.geostandaarden.nl/ibro/id/begrip/galerijflatwoning</a></td>
</tr>
<tr data-md-field="datumOpname" data-md-detail>
<th>Datum opname</th>
<td>2025-06-30</td>
</tr>
<tbody>
</tbody>
</table>

<section class="notoc">
<h5>Details generalisaties van Galerijflatwoning</h5>
<table id="informatiemodel_imibro_conceptueel_domein_gebruikzonetypen_objecttype_galerijflatwoning_generalisatie_wonen" data-md-element="3db6b889-d3ad-4aae-9c48-17eba44c7fc6" data-md-kind="Generalisatie" style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#Galerijflatwoning.generalisatie-Wonen</td>
</tr>
<tr data-md-field="subtype">
<th>Subtype</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_gebruikzonetypen_objecttype_galerijflatwoning" data-md-ref="ab82db58-18a3-41d1-a1c5-455900330e11">Galerijflatwoning</a>
</td>
</tr>
<tr data-md-field="supertype">
<th>Supertype</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_gebruikzonetypen_objecttype_wonen" data-md-ref="93a22fd2-8e6f-4d8f-90d4-f4bc03cbd83c">Wonen</a>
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
<h5>Overzicht relaties van Galerijflatwoning</h5>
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
Galerijflatwoning <a class="link" href="#informatiemodel_imibro_conceptueel_domein_gebruikzonetypen_objecttype_galerijflatwoning_generalisatie_wonen" data-md-ref="3db6b889-d3ad-4aae-9c48-17eba44c7fc6">is specialisatie van</a>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_gebruikzonetypen_objecttype_wonen" data-md-ref="93a22fd2-8e6f-4d8f-90d4-f4bc03cbd83c">Wonen</a>
</td>
<td>
Permanent verblijf van personen voor niet bedrijfsmatige activiteiten.</td>
</tr>
</tbody>
</table>
</section>

</section>

<section id="informatiemodel_imibro_conceptueel_domein_gebruikzonetypen_objecttype_geschakelde_woning" data-md-element="dca5e196-4eb6-419d-8f26-33bfc00a8aa6" data-md-kind="Objecttype">
<h5>GeschakeldeWoning</h5>

<table style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#GeschakeldeWoning</td>
</tr>
<tr data-md-field="naam">
<th>Naam</th>
<td>GeschakeldeWoning</td>
</tr>
<tr data-md-field="alias">
<th>Alias</th>
<td>Geschakelde woning</td>
</tr>
<tr data-md-field="herkomst" data-md-detail>
<th>Herkomst</th>
<td>EMSO</td>
</tr>
<tr data-md-field="definitie" data-md-definition>
<th>Definitie</th>
<td>Eengezinswoning waarbij de muren of muren van aanbouwen gedeeltelijk aan (aanbouwen van) andere woningen grenzen.</td>
</tr>
<tr data-md-field="herkomstDefinitie" data-md-detail>
<th>Herkomst definitie</th>
<td>EMSO</td>
</tr>
<tr data-md-field="begrip">
<th>Begrip</th>
<td>
<a href="https://definities.geostandaarden.nl/ibro/id/begrip/geschakelde_woning">https://definities.geostandaarden.nl/ibro/id/begrip/geschakelde_woning</a></td>
</tr>
<tr data-md-field="datumOpname" data-md-detail>
<th>Datum opname</th>
<td>2025-06-30</td>
</tr>
<tbody>
</tbody>
</table>

<section class="notoc">
<h5>Details generalisaties van GeschakeldeWoning</h5>
<table id="informatiemodel_imibro_conceptueel_domein_gebruikzonetypen_objecttype_geschakelde_woning_generalisatie_wonen" data-md-element="68d61879-6442-4c36-ad41-691c77755ba2" data-md-kind="Generalisatie" style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#GeschakeldeWoning.generalisatie-Wonen</td>
</tr>
<tr data-md-field="subtype">
<th>Subtype</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_gebruikzonetypen_objecttype_geschakelde_woning" data-md-ref="dca5e196-4eb6-419d-8f26-33bfc00a8aa6">GeschakeldeWoning</a>
</td>
</tr>
<tr data-md-field="supertype">
<th>Supertype</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_gebruikzonetypen_objecttype_wonen" data-md-ref="93a22fd2-8e6f-4d8f-90d4-f4bc03cbd83c">Wonen</a>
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
<h5>Overzicht relaties van GeschakeldeWoning</h5>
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
GeschakeldeWoning <a class="link" href="#informatiemodel_imibro_conceptueel_domein_gebruikzonetypen_objecttype_geschakelde_woning_generalisatie_wonen" data-md-ref="68d61879-6442-4c36-ad41-691c77755ba2">is specialisatie van</a>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_gebruikzonetypen_objecttype_wonen" data-md-ref="93a22fd2-8e6f-4d8f-90d4-f4bc03cbd83c">Wonen</a>
</td>
<td>
Permanent verblijf van personen voor niet bedrijfsmatige activiteiten.</td>
</tr>
</tbody>
</table>
</section>

</section>

<section id="informatiemodel_imibro_conceptueel_domein_gebruikzonetypen_objecttype_geschakelde_twee_onder_een_kap_woning" data-md-element="1e684e29-7b5c-4fd9-9e71-e5aa0e754d48" data-md-kind="Objecttype">
<h5>GeschakeldeTweeOnderEenKapWoning</h5>

<table style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#GeschakeldeTweeOnderEenKapWoning</td>
</tr>
<tr data-md-field="naam">
<th>Naam</th>
<td>GeschakeldeTweeOnderEenKapWoning</td>
</tr>
<tr data-md-field="alias">
<th>Alias</th>
<td>Geschakelde 2-onder-1-kapwoning</td>
</tr>
<tr data-md-field="herkomst" data-md-detail>
<th>Herkomst</th>
<td>EMSO</td>
</tr>
<tr data-md-field="definitie" data-md-definition>
<th>Definitie</th>
<td>2-onder-1-kapwoning waarbij de muren van aanbouwen gedeeltelijk aan (aanbouwen van) andere woningen grenzen.</td>
</tr>
<tr data-md-field="herkomstDefinitie" data-md-detail>
<th>Herkomst definitie</th>
<td>EMSO</td>
</tr>
<tr data-md-field="begrip">
<th>Begrip</th>
<td>
<a href="https://definities.geostandaarden.nl/ibro/id/begrip/geschakelde_2-onder-1-kapwoning">https://definities.geostandaarden.nl/ibro/id/begrip/geschakelde_2-onder-1-kapwoning</a></td>
</tr>
<tr data-md-field="datumOpname" data-md-detail>
<th>Datum opname</th>
<td>2025-06-30</td>
</tr>
<tbody>
</tbody>
</table>

<section class="notoc">
<h5>Details generalisaties van GeschakeldeTweeOnderEenKapWoning</h5>
<table id="informatiemodel_imibro_conceptueel_domein_gebruikzonetypen_objecttype_geschakelde_twee_onder_een_kap_woning_generalisatie_wonen" data-md-element="c128580c-7bb1-4a8c-8486-323166348bb4" data-md-kind="Generalisatie" style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#GeschakeldeTweeOnderEenKapWoning.generalisatie-Wonen</td>
</tr>
<tr data-md-field="subtype">
<th>Subtype</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_gebruikzonetypen_objecttype_geschakelde_twee_onder_een_kap_woning" data-md-ref="1e684e29-7b5c-4fd9-9e71-e5aa0e754d48">GeschakeldeTweeOnderEenKapWoning</a>
</td>
</tr>
<tr data-md-field="supertype">
<th>Supertype</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_gebruikzonetypen_objecttype_wonen" data-md-ref="93a22fd2-8e6f-4d8f-90d4-f4bc03cbd83c">Wonen</a>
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
<h5>Overzicht relaties van GeschakeldeTweeOnderEenKapWoning</h5>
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
GeschakeldeTweeOnderEenKapWoning <a class="link" href="#informatiemodel_imibro_conceptueel_domein_gebruikzonetypen_objecttype_geschakelde_twee_onder_een_kap_woning_generalisatie_wonen" data-md-ref="c128580c-7bb1-4a8c-8486-323166348bb4">is specialisatie van</a>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_gebruikzonetypen_objecttype_wonen" data-md-ref="93a22fd2-8e6f-4d8f-90d4-f4bc03cbd83c">Wonen</a>
</td>
<td>
Permanent verblijf van personen voor niet bedrijfsmatige activiteiten.</td>
</tr>
</tbody>
</table>
</section>

</section>

<section id="informatiemodel_imibro_conceptueel_domein_gebruikzonetypen_objecttype_maisonnette" data-md-element="1daca246-98a1-49a8-b048-9f259af8fd28" data-md-kind="Objecttype">
<h5>Maisonnette</h5>

<table style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#Maisonnette</td>
</tr>
<tr data-md-field="naam">
<th>Naam</th>
<td>Maisonnette</td>
</tr>
<tr data-md-field="herkomst" data-md-detail>
<th>Herkomst</th>
<td>EMSO</td>
</tr>
<tr data-md-field="definitie" data-md-definition>
<th>Definitie</th>
<td>Specifiek type flatwoning waarbij de woning zelf twee of meer bouwlagen heeft en de voordeur uitkomt op een gemeenschappelijke loopgang, op een gemeenschappelijk afsluitbaar trappenhuis, een centrale hal of gesloten portiek.</td>
</tr>
<tr data-md-field="herkomstDefinitie" data-md-detail>
<th>Herkomst definitie</th>
<td>EMSO</td>
</tr>
<tr data-md-field="begrip">
<th>Begrip</th>
<td>
<a href="https://definities.geostandaarden.nl/ibro/id/begrip/maisonnette">https://definities.geostandaarden.nl/ibro/id/begrip/maisonnette</a></td>
</tr>
<tr data-md-field="datumOpname" data-md-detail>
<th>Datum opname</th>
<td>2025-06-30</td>
</tr>
<tbody>
</tbody>
</table>

<section class="notoc">
<h5>Details generalisaties van Maisonnette</h5>
<table id="informatiemodel_imibro_conceptueel_domein_gebruikzonetypen_objecttype_maisonnette_generalisatie_wonen" data-md-element="ad018f60-7e1b-427c-bd83-1080c285fe18" data-md-kind="Generalisatie" style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#Maisonnette.generalisatie-Wonen</td>
</tr>
<tr data-md-field="subtype">
<th>Subtype</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_gebruikzonetypen_objecttype_maisonnette" data-md-ref="1daca246-98a1-49a8-b048-9f259af8fd28">Maisonnette</a>
</td>
</tr>
<tr data-md-field="supertype">
<th>Supertype</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_gebruikzonetypen_objecttype_wonen" data-md-ref="93a22fd2-8e6f-4d8f-90d4-f4bc03cbd83c">Wonen</a>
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
<h5>Overzicht relaties van Maisonnette</h5>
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
Maisonnette <a class="link" href="#informatiemodel_imibro_conceptueel_domein_gebruikzonetypen_objecttype_maisonnette_generalisatie_wonen" data-md-ref="ad018f60-7e1b-427c-bd83-1080c285fe18">is specialisatie van</a>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_gebruikzonetypen_objecttype_wonen" data-md-ref="93a22fd2-8e6f-4d8f-90d4-f4bc03cbd83c">Wonen</a>
</td>
<td>
Permanent verblijf van personen voor niet bedrijfsmatige activiteiten.</td>
</tr>
</tbody>
</table>
</section>

</section>

<section id="informatiemodel_imibro_conceptueel_domein_gebruikzonetypen_objecttype_personeelshuisvesting" data-md-element="57e5b4bb-c638-4cdc-b8b0-cd104f758a14" data-md-kind="Objecttype">
<h5>Personeelshuisvesting</h5>

<table style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#Personeelshuisvesting</td>
</tr>
<tr data-md-field="naam">
<th>Naam</th>
<td>Personeelshuisvesting</td>
</tr>
<tr data-md-field="herkomst" data-md-detail>
<th>Herkomst</th>
<td>EMSO</td>
</tr>
<tr data-md-field="definitie" data-md-definition>
<th>Definitie</th>
<td>Woonruimte die specifiek bedoeld is voor het onderbrengen van personeel van een bepaalde organisatie.</td>
</tr>
<tr data-md-field="herkomstDefinitie" data-md-detail>
<th>Herkomst definitie</th>
<td>EMSO</td>
</tr>
<tr data-md-field="begrip">
<th>Begrip</th>
<td>
<a href="https://definities.geostandaarden.nl/ibro/id/begrip/personeelshuisvesting">https://definities.geostandaarden.nl/ibro/id/begrip/personeelshuisvesting</a></td>
</tr>
<tr data-md-field="datumOpname" data-md-detail>
<th>Datum opname</th>
<td>2025-06-30</td>
</tr>
<tbody>
</tbody>
</table>

<section class="notoc">
<h5>Details generalisaties van Personeelshuisvesting</h5>
<table id="informatiemodel_imibro_conceptueel_domein_gebruikzonetypen_objecttype_personeelshuisvesting_generalisatie_wonen" data-md-element="bff82c50-8f43-4774-8ff6-5ef1e326f29a" data-md-kind="Generalisatie" style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#Personeelshuisvesting.generalisatie-Wonen</td>
</tr>
<tr data-md-field="subtype">
<th>Subtype</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_gebruikzonetypen_objecttype_personeelshuisvesting" data-md-ref="57e5b4bb-c638-4cdc-b8b0-cd104f758a14">Personeelshuisvesting</a>
</td>
</tr>
<tr data-md-field="supertype">
<th>Supertype</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_gebruikzonetypen_objecttype_wonen" data-md-ref="93a22fd2-8e6f-4d8f-90d4-f4bc03cbd83c">Wonen</a>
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
<h5>Overzicht relaties van Personeelshuisvesting</h5>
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
Personeelshuisvesting <a class="link" href="#informatiemodel_imibro_conceptueel_domein_gebruikzonetypen_objecttype_personeelshuisvesting_generalisatie_wonen" data-md-ref="bff82c50-8f43-4774-8ff6-5ef1e326f29a">is specialisatie van</a>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_gebruikzonetypen_objecttype_wonen" data-md-ref="93a22fd2-8e6f-4d8f-90d4-f4bc03cbd83c">Wonen</a>
</td>
<td>
Permanent verblijf van personen voor niet bedrijfsmatige activiteiten.</td>
</tr>
</tbody>
</table>
</section>

</section>

<section id="informatiemodel_imibro_conceptueel_domein_gebruikzonetypen_objecttype_portiekflatwoning" data-md-element="1a79fad2-74be-48b7-8c39-e8ec67125eca" data-md-kind="Objecttype">
<h5>Portiekflatwoning</h5>

<table style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#Portiekflatwoning</td>
</tr>
<tr data-md-field="naam">
<th>Naam</th>
<td>Portiekflatwoning</td>
</tr>
<tr data-md-field="herkomst" data-md-detail>
<th>Herkomst</th>
<td>EMSO</td>
</tr>
<tr data-md-field="definitie" data-md-definition>
<th>Definitie</th>
<td>Flatwoning waarbij de voordeur uitkomt op een gemeenschappelijk afsluitbaar trappenhuis, een centrale hal of een gesloten portiek.</td>
</tr>
<tr data-md-field="herkomstDefinitie" data-md-detail>
<th>Herkomst definitie</th>
<td>EMSO</td>
</tr>
<tr data-md-field="begrip">
<th>Begrip</th>
<td>
<a href="https://definities.geostandaarden.nl/ibro/id/begrip/portiekflatwoning">https://definities.geostandaarden.nl/ibro/id/begrip/portiekflatwoning</a></td>
</tr>
<tr data-md-field="datumOpname" data-md-detail>
<th>Datum opname</th>
<td>2025-06-30</td>
</tr>
<tbody>
</tbody>
</table>

<section class="notoc">
<h5>Details generalisaties van Portiekflatwoning</h5>
<table id="informatiemodel_imibro_conceptueel_domein_gebruikzonetypen_objecttype_portiekflatwoning_generalisatie_wonen" data-md-element="877dafe0-f558-4d8f-955f-23cdc5f6ee77" data-md-kind="Generalisatie" style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#Portiekflatwoning.generalisatie-Wonen</td>
</tr>
<tr data-md-field="subtype">
<th>Subtype</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_gebruikzonetypen_objecttype_portiekflatwoning" data-md-ref="1a79fad2-74be-48b7-8c39-e8ec67125eca">Portiekflatwoning</a>
</td>
</tr>
<tr data-md-field="supertype">
<th>Supertype</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_gebruikzonetypen_objecttype_wonen" data-md-ref="93a22fd2-8e6f-4d8f-90d4-f4bc03cbd83c">Wonen</a>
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
<h5>Overzicht relaties van Portiekflatwoning</h5>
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
Portiekflatwoning <a class="link" href="#informatiemodel_imibro_conceptueel_domein_gebruikzonetypen_objecttype_portiekflatwoning_generalisatie_wonen" data-md-ref="877dafe0-f558-4d8f-955f-23cdc5f6ee77">is specialisatie van</a>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_gebruikzonetypen_objecttype_wonen" data-md-ref="93a22fd2-8e6f-4d8f-90d4-f4bc03cbd83c">Wonen</a>
</td>
<td>
Permanent verblijf van personen voor niet bedrijfsmatige activiteiten.</td>
</tr>
</tbody>
</table>
</section>

</section>

<section id="informatiemodel_imibro_conceptueel_domein_gebruikzonetypen_objecttype_portiekwoning" data-md-element="1ad2f9bc-8734-4edb-bee1-96839b08aa09" data-md-kind="Objecttype">
<h5>Portiekwoning</h5>

<table style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#Portiekwoning</td>
</tr>
<tr data-md-field="naam">
<th>Naam</th>
<td>Portiekwoning</td>
</tr>
<tr data-md-field="herkomst" data-md-detail>
<th>Herkomst</th>
<td>EMSO</td>
</tr>
<tr data-md-field="definitie" data-md-definition>
<th>Definitie</th>
<td>Etagewoning waarbij de voordeur uitkomt in een open portiek.</td>
</tr>
<tr data-md-field="herkomstDefinitie" data-md-detail>
<th>Herkomst definitie</th>
<td>EMSO</td>
</tr>
<tr data-md-field="begrip">
<th>Begrip</th>
<td>
<a href="https://definities.geostandaarden.nl/ibro/id/begrip/portiekwoning">https://definities.geostandaarden.nl/ibro/id/begrip/portiekwoning</a></td>
</tr>
<tr data-md-field="datumOpname" data-md-detail>
<th>Datum opname</th>
<td>2025-06-30</td>
</tr>
<tbody>
</tbody>
</table>

<section class="notoc">
<h5>Details generalisaties van Portiekwoning</h5>
<table id="informatiemodel_imibro_conceptueel_domein_gebruikzonetypen_objecttype_portiekwoning_generalisatie_wonen" data-md-element="8aee5243-2d7f-4a8b-8525-5c9100cbc65f" data-md-kind="Generalisatie" style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#Portiekwoning.generalisatie-Wonen</td>
</tr>
<tr data-md-field="subtype">
<th>Subtype</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_gebruikzonetypen_objecttype_portiekwoning" data-md-ref="1ad2f9bc-8734-4edb-bee1-96839b08aa09">Portiekwoning</a>
</td>
</tr>
<tr data-md-field="supertype">
<th>Supertype</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_gebruikzonetypen_objecttype_wonen" data-md-ref="93a22fd2-8e6f-4d8f-90d4-f4bc03cbd83c">Wonen</a>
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
<h5>Overzicht relaties van Portiekwoning</h5>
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
Portiekwoning <a class="link" href="#informatiemodel_imibro_conceptueel_domein_gebruikzonetypen_objecttype_portiekwoning_generalisatie_wonen" data-md-ref="8aee5243-2d7f-4a8b-8525-5c9100cbc65f">is specialisatie van</a>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_gebruikzonetypen_objecttype_wonen" data-md-ref="93a22fd2-8e6f-4d8f-90d4-f4bc03cbd83c">Wonen</a>
</td>
<td>
Permanent verblijf van personen voor niet bedrijfsmatige activiteiten.</td>
</tr>
</tbody>
</table>
</section>

</section>

<section id="informatiemodel_imibro_conceptueel_domein_gebruikzonetypen_objecttype_tussenwoning" data-md-element="593eeb04-1f04-4f78-8671-8e6d4884c81b" data-md-kind="Objecttype">
<h5>Tussenwoning</h5>

<table style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#Tussenwoning</td>
</tr>
<tr data-md-field="naam">
<th>Naam</th>
<td>Tussenwoning</td>
</tr>
<tr data-md-field="herkomst" data-md-detail>
<th>Herkomst</th>
<td>EMSO</td>
</tr>
<tr data-md-field="definitie" data-md-definition>
<th>Definitie</th>
<td>Eengezinswoning waarbij de tussenmuren aan andere panden grenzen en waarbij de woningen ten opzichte van elkaar in een gelijk vlak of lijn liggen.</td>
</tr>
<tr data-md-field="herkomstDefinitie" data-md-detail>
<th>Herkomst definitie</th>
<td>EMSO</td>
</tr>
<tr data-md-field="begrip">
<th>Begrip</th>
<td>
<a href="https://definities.geostandaarden.nl/ibro/id/begrip/tussenwoning">https://definities.geostandaarden.nl/ibro/id/begrip/tussenwoning</a></td>
</tr>
<tr data-md-field="datumOpname" data-md-detail>
<th>Datum opname</th>
<td>2025-06-30</td>
</tr>
<tbody>
</tbody>
</table>

<section class="notoc">
<h5>Details generalisaties van Tussenwoning</h5>
<table id="informatiemodel_imibro_conceptueel_domein_gebruikzonetypen_objecttype_tussenwoning_generalisatie_wonen" data-md-element="71e33a0b-79da-4955-b7d4-c871a7f4f7b8" data-md-kind="Generalisatie" style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#Tussenwoning.generalisatie-Wonen</td>
</tr>
<tr data-md-field="subtype">
<th>Subtype</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_gebruikzonetypen_objecttype_tussenwoning" data-md-ref="593eeb04-1f04-4f78-8671-8e6d4884c81b">Tussenwoning</a>
</td>
</tr>
<tr data-md-field="supertype">
<th>Supertype</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_gebruikzonetypen_objecttype_wonen" data-md-ref="93a22fd2-8e6f-4d8f-90d4-f4bc03cbd83c">Wonen</a>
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
<h5>Overzicht relaties van Tussenwoning</h5>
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
Tussenwoning <a class="link" href="#informatiemodel_imibro_conceptueel_domein_gebruikzonetypen_objecttype_tussenwoning_generalisatie_wonen" data-md-ref="71e33a0b-79da-4955-b7d4-c871a7f4f7b8">is specialisatie van</a>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_gebruikzonetypen_objecttype_wonen" data-md-ref="93a22fd2-8e6f-4d8f-90d4-f4bc03cbd83c">Wonen</a>
</td>
<td>
Permanent verblijf van personen voor niet bedrijfsmatige activiteiten.</td>
</tr>
</tbody>
</table>
</section>

</section>

<section id="informatiemodel_imibro_conceptueel_domein_gebruikzonetypen_objecttype_vrijstaande_woning" data-md-element="638990dd-eddc-449a-9747-bb5a9c86008a" data-md-kind="Objecttype">
<h5>VrijstaandeWoning</h5>

<table style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#VrijstaandeWoning</td>
</tr>
<tr data-md-field="naam">
<th>Naam</th>
<td>VrijstaandeWoning</td>
</tr>
<tr data-md-field="alias">
<th>Alias</th>
<td>Vrijstaande woning</td>
</tr>
<tr data-md-field="herkomst" data-md-detail>
<th>Herkomst</th>
<td>EMSO</td>
</tr>
<tr data-md-field="definitie" data-md-definition>
<th>Definitie</th>
<td>Eengezinswoning die los staat van (eventueel) aanwezige andere objecten.</td>
</tr>
<tr data-md-field="herkomstDefinitie" data-md-detail>
<th>Herkomst definitie</th>
<td>EMSO</td>
</tr>
<tr data-md-field="begrip">
<th>Begrip</th>
<td>
<a href="https://definities.geostandaarden.nl/ibro/id/begrip/vrijstaande_woning">https://definities.geostandaarden.nl/ibro/id/begrip/vrijstaande_woning</a></td>
</tr>
<tr data-md-field="datumOpname" data-md-detail>
<th>Datum opname</th>
<td>2025-06-30</td>
</tr>
<tbody>
</tbody>
</table>

<section class="notoc">
<h5>Details generalisaties van VrijstaandeWoning</h5>
<table id="informatiemodel_imibro_conceptueel_domein_gebruikzonetypen_objecttype_vrijstaande_woning_generalisatie_wonen" data-md-element="64b25466-7f76-4963-8776-c5a4c13dfa24" data-md-kind="Generalisatie" style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#VrijstaandeWoning.generalisatie-Wonen</td>
</tr>
<tr data-md-field="subtype">
<th>Subtype</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_gebruikzonetypen_objecttype_vrijstaande_woning" data-md-ref="638990dd-eddc-449a-9747-bb5a9c86008a">VrijstaandeWoning</a>
</td>
</tr>
<tr data-md-field="supertype">
<th>Supertype</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_gebruikzonetypen_objecttype_wonen" data-md-ref="93a22fd2-8e6f-4d8f-90d4-f4bc03cbd83c">Wonen</a>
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
<h5>Overzicht relaties van VrijstaandeWoning</h5>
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
VrijstaandeWoning <a class="link" href="#informatiemodel_imibro_conceptueel_domein_gebruikzonetypen_objecttype_vrijstaande_woning_generalisatie_wonen" data-md-ref="64b25466-7f76-4963-8776-c5a4c13dfa24">is specialisatie van</a>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_gebruikzonetypen_objecttype_wonen" data-md-ref="93a22fd2-8e6f-4d8f-90d4-f4bc03cbd83c">Wonen</a>
</td>
<td>
Permanent verblijf van personen voor niet bedrijfsmatige activiteiten.</td>
</tr>
</tbody>
</table>
</section>

</section>
</section>

<section id="informatiemodel_imibro_conceptueel_domein_gebruikzonetypen_objecttype_zorg" data-md-element="51141874-ede9-422a-9ecd-c97b6a7334c6" data-md-kind="Objecttype">
<h4>Zorg</h4>

<table style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#Zorg</td>
</tr>
<tr data-md-field="naam">
<th>Naam</th>
<td>Zorg</td>
</tr>
<tr data-md-field="herkomst" data-md-detail>
<th>Herkomst</th>
<td>EMSO</td>
</tr>
<tr data-md-field="definitie" data-md-definition>
<th>Definitie</th>
<td>Bieden van lichamelijke of geestelijke hulp of aandacht.</td>
</tr>
<tr data-md-field="herkomstDefinitie" data-md-detail>
<th>Herkomst definitie</th>
<td>EMSO</td>
</tr>
<tr data-md-field="begrip">
<th>Begrip</th>
<td>
<a href="https://definities.geostandaarden.nl/ibro/id/begrip/zorg">https://definities.geostandaarden.nl/ibro/id/begrip/zorg</a></td>
</tr>
<tr data-md-field="datumOpname" data-md-detail>
<th>Datum opname</th>
<td>2025-06-30</td>
</tr>
<tbody>
</tbody>
</table>

<section class="notoc">
<h5>Details generalisaties van Zorg</h5>
<table id="informatiemodel_imibro_conceptueel_domein_gebruikzonetypen_objecttype_zorg_generalisatie_gebruikzone" data-md-element="c8133278-5212-477a-ba49-c99c1980eef8" data-md-kind="Generalisatie" style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#Zorg.generalisatie-Gebruikzone</td>
</tr>
<tr data-md-field="subtype">
<th>Subtype</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_gebruikzonetypen_objecttype_zorg" data-md-ref="51141874-ede9-422a-9ecd-c97b6a7334c6">Zorg</a>
</td>
</tr>
<tr data-md-field="supertype">
<th>Supertype</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_gebouwen_objecttype_gebruikzone" data-md-ref="7dc89991-6592-4ca2-9005-5c389200857e">Gebruikzone</a>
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
<h5>Overzicht relaties van Zorg</h5>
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
Zorg <a class="link" href="#informatiemodel_imibro_conceptueel_domein_gebruikzonetypen_objecttype_zorg_generalisatie_gebruikzone" data-md-ref="c8133278-5212-477a-ba49-c99c1980eef8">is specialisatie van</a>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_gebouwen_objecttype_gebruikzone" data-md-ref="7dc89991-6592-4ca2-9005-5c389200857e">Gebruikzone</a>
</td>
<td>
De grootst mogelijke clustering van (aaneengesloten) ruimten en op dezelfde bouwlaag binnen een Pand (inclusief Panddelen), waarvoor geldt dat deze deel uit maakt van een zelfstandige eenheid van gebruik.</td>
</tr>
</tbody>
</table>
</section>

<section id="informatiemodel_imibro_conceptueel_domein_gebruikzonetypen_objecttype_institutioneel_huishouden" data-md-element="7cba5860-0fc5-40f0-856a-77610df18587" data-md-kind="Objecttype">
<h5>InstitutioneelHuishouden</h5>

<table style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#InstitutioneelHuishouden</td>
</tr>
<tr data-md-field="naam">
<th>Naam</th>
<td>InstitutioneelHuishouden</td>
</tr>
<tr data-md-field="alias">
<th>Alias</th>
<td>Institutioneel huishouden</td>
</tr>
<tr data-md-field="herkomst" data-md-detail>
<th>Herkomst</th>
<td>EMSO</td>
</tr>
<tr data-md-field="definitie" data-md-definition>
<th>Definitie</th>
<td>Bedrijfsmatige huishoudelijke verzorging van een groep personen.</td>
</tr>
<tr data-md-field="herkomstDefinitie" data-md-detail>
<th>Herkomst definitie</th>
<td>EMSO</td>
</tr>
<tr data-md-field="begrip">
<th>Begrip</th>
<td>
<a href="https://definities.geostandaarden.nl/ibro/id/begrip/institutioneel_huishouden">https://definities.geostandaarden.nl/ibro/id/begrip/institutioneel_huishouden</a></td>
</tr>
<tr data-md-field="datumOpname" data-md-detail>
<th>Datum opname</th>
<td>2025-06-30</td>
</tr>
<tbody>
</tbody>
</table>

<section class="notoc">
<h5>Details generalisaties van InstitutioneelHuishouden</h5>
<table id="informatiemodel_imibro_conceptueel_domein_gebruikzonetypen_objecttype_institutioneel_huishouden_generalisatie_zorg" data-md-element="833be394-cf43-483c-aa72-fb8cfdb758ee" data-md-kind="Generalisatie" style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#InstitutioneelHuishouden.generalisatie-Zorg</td>
</tr>
<tr data-md-field="subtype">
<th>Subtype</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_gebruikzonetypen_objecttype_institutioneel_huishouden" data-md-ref="7cba5860-0fc5-40f0-856a-77610df18587">InstitutioneelHuishouden</a>
</td>
</tr>
<tr data-md-field="supertype">
<th>Supertype</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_gebruikzonetypen_objecttype_zorg" data-md-ref="51141874-ede9-422a-9ecd-c97b6a7334c6">Zorg</a>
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
<h5>Overzicht relaties van InstitutioneelHuishouden</h5>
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
InstitutioneelHuishouden <a class="link" href="#informatiemodel_imibro_conceptueel_domein_gebruikzonetypen_objecttype_institutioneel_huishouden_generalisatie_zorg" data-md-ref="833be394-cf43-483c-aa72-fb8cfdb758ee">is specialisatie van</a>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_gebruikzonetypen_objecttype_zorg" data-md-ref="51141874-ede9-422a-9ecd-c97b6a7334c6">Zorg</a>
</td>
<td>
Bieden van lichamelijke of geestelijke hulp of aandacht.</td>
</tr>
</tbody>
</table>
</section>

</section>

<section id="informatiemodel_imibro_conceptueel_domein_gebruikzonetypen_objecttype_ziekenhuis" data-md-element="fa447565-ebed-47b8-a9f1-53bec4df130c" data-md-kind="Objecttype">
<h5>Ziekenhuis</h5>

<table style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#Ziekenhuis</td>
</tr>
<tr data-md-field="naam">
<th>Naam</th>
<td>Ziekenhuis</td>
</tr>
<tr data-md-field="herkomst" data-md-detail>
<th>Herkomst</th>
<td>EMSO</td>
</tr>
<tr data-md-field="definitie" data-md-definition>
<th>Definitie</th>
<td>Onderzoek, behandeling en verpleging van patiënten in het kader van professionele gezondheidszorg.</td>
</tr>
<tr data-md-field="herkomstDefinitie" data-md-detail>
<th>Herkomst definitie</th>
<td>EMSO</td>
</tr>
<tr data-md-field="begrip">
<th>Begrip</th>
<td>
<a href="https://definities.geostandaarden.nl/ibro/id/begrip/ziekenhuis">https://definities.geostandaarden.nl/ibro/id/begrip/ziekenhuis</a></td>
</tr>
<tr data-md-field="datumOpname" data-md-detail>
<th>Datum opname</th>
<td>2025-06-30</td>
</tr>
<tbody>
</tbody>
</table>

<section class="notoc">
<h5>Details generalisaties van Ziekenhuis</h5>
<table id="informatiemodel_imibro_conceptueel_domein_gebruikzonetypen_objecttype_ziekenhuis_generalisatie_zorg" data-md-element="468bdd25-a7ae-4058-bae0-12354e07e95d" data-md-kind="Generalisatie" style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#Ziekenhuis.generalisatie-Zorg</td>
</tr>
<tr data-md-field="subtype">
<th>Subtype</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_gebruikzonetypen_objecttype_ziekenhuis" data-md-ref="fa447565-ebed-47b8-a9f1-53bec4df130c">Ziekenhuis</a>
</td>
</tr>
<tr data-md-field="supertype">
<th>Supertype</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_gebruikzonetypen_objecttype_zorg" data-md-ref="51141874-ede9-422a-9ecd-c97b6a7334c6">Zorg</a>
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
<h5>Overzicht relaties van Ziekenhuis</h5>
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
Ziekenhuis <a class="link" href="#informatiemodel_imibro_conceptueel_domein_gebruikzonetypen_objecttype_ziekenhuis_generalisatie_zorg" data-md-ref="468bdd25-a7ae-4058-bae0-12354e07e95d">is specialisatie van</a>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_gebruikzonetypen_objecttype_zorg" data-md-ref="51141874-ede9-422a-9ecd-c97b6a7334c6">Zorg</a>
</td>
<td>
Bieden van lichamelijke of geestelijke hulp of aandacht.</td>
</tr>
</tbody>
</table>
</section>

</section>
</section>
