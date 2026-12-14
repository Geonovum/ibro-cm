<h2 id="informatiemodel_imibro_conceptueel_domein_groen" data-md-element="9ca680e8-2903-48a4-896a-5a79031980a3" data-md-kind="Domein">Domein Groen</h2>

<figure data-md-diagram="6a3d3f73-bbf8-4ff2-b78d-1a9f962030a3">
<div data-include="data/model/groen/package-view.svg" data-include-format="html"><img src="data/model/groen/package-view.png" alt="Domein Groen" loading="lazy"></div>
<figcaption>Domein Groen</figcaption>
</figure>

### Objecttypen

<section id="informatiemodel_imibro_conceptueel_domein_groen_objecttype_begroeiing" data-md-element="7d98d80f-e4aa-444b-82e4-141bcb8dde27" data-md-kind="Objecttype">
<h4>Begroeiing</h4>

<table style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#Begroeiing</td>
</tr>
<tr data-md-field="naam">
<th>Naam</th>
<td>Begroeiing</td>
</tr>
<tr data-md-field="herkomst" data-md-detail>
<th>Herkomst</th>
<td>EMSO</td>
</tr>
<tr data-md-field="definitie" data-md-definition>
<th>Definitie</th>
<td>Planten die op natuurlijke wijze zijn ontstaan of door mensen zijn aangeplant.</td>
</tr>
<tr data-md-field="herkomstDefinitie" data-md-detail>
<th>Herkomst definitie</th>
<td>NEN 3610:2022 nl</td>
</tr>
<tr data-md-field="toelichting">
<th>Toelichting</th>
<td>Dit objecttype is gelijk aan het objecttype Begroeiing uit NEN 3610, maar is opgenomen als specialisatie daarvan omdat er specifieke kenmerken voor zijn gedefinieerd.</td>
</tr>
<tr data-md-field="begrip">
<th>Begrip</th>
<td>
<a href="https://definities.geostandaarden.nl/ibro/id/begrip/begroeiing">https://definities.geostandaarden.nl/ibro/id/begrip/begroeiing</a></td>
</tr>
<tr data-md-field="datumOpname" data-md-detail>
<th>Datum opname</th>
<td>2025-06-30</td>
</tr>
<tbody>
</tbody>
</table>

<section class="notoc">
<h5>Details generalisaties van Begroeiing</h5>
<table id="informatiemodel_imibro_conceptueel_domein_groen_objecttype_begroeiing_generalisatie_reeel_object" data-md-element="62181aea-2030-4264-ac24-ac49bf458f31" data-md-kind="Generalisatie" style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#Begroeiing.generalisatie-ReeelObject</td>
</tr>
<tr data-md-field="subtype">
<th>Subtype</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_groen_objecttype_begroeiing" data-md-ref="7d98d80f-e4aa-444b-82e4-141bcb8dde27">Begroeiing</a>
</td>
</tr>
<tr data-md-field="supertype">
<th>Supertype</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_kern_objecttype_reeel_object" data-md-ref="eb4e8b35-9c7d-47ed-80b7-526f428d64b8">ReeelObject</a>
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
<table id="informatiemodel_imibro_conceptueel_domein_groen_objecttype_begroeiing_generalisatie_begroeiing" data-md-element="e6b9558e-34d7-4e9d-b9c8-3254f5fb1bed" data-md-kind="Generalisatie" style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#Begroeiing.generalisatie-Begroeiing</td>
</tr>
<tr data-md-field="subtype">
<th>Subtype</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_groen_objecttype_begroeiing" data-md-ref="7d98d80f-e4aa-444b-82e4-141bcb8dde27">Begroeiing</a>
</td>
</tr>
<tr data-md-field="supertype">
<th>Supertype</th>
<td>
<a class="link" href="#informatiemodel_nen3610_domein_semantisch_model_objecttype_begroeiing" data-md-ref="4936b66d-48a7-43ce-8ec7-6e5d138e0c1b">Begroeiing (NEN 3610:2022 - Basismodel geo-informatie)</a>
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
<h5>Overzicht relaties van Begroeiing</h5>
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
Begroeiing <a class="link" href="#informatiemodel_imibro_conceptueel_domein_groen_objecttype_begroeiing_generalisatie_reeel_object" data-md-ref="62181aea-2030-4264-ac24-ac49bf458f31">is specialisatie van</a>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_kern_objecttype_reeel_object" data-md-ref="eb4e8b35-9c7d-47ed-80b7-526f428d64b8">ReeelObject</a>
</td>
<td>
Geo-object dat zich geheel materieel manifesteert.</td>
</tr>
<tr>
<td>
Begroeiing <a class="link" href="#informatiemodel_imibro_conceptueel_domein_groen_objecttype_begroeiing_generalisatie_begroeiing" data-md-ref="e6b9558e-34d7-4e9d-b9c8-3254f5fb1bed">is specialisatie van</a>
<a class="link" href="#informatiemodel_nen3610_domein_semantisch_model_objecttype_begroeiing" data-md-ref="4936b66d-48a7-43ce-8ec7-6e5d138e0c1b">Begroeiing (NEN 3610:2022 - Basismodel geo-informatie)</a>
</td>
<td>
Planten die op natuurlijke wijze zijn ontstaan of door mensen zijn aangeplant.</td>
</tr>
</tbody>
</table>
</section>

<section id="informatiemodel_imibro_conceptueel_domein_groen_objecttype_bos" data-md-element="6adb8ab1-3e93-43d1-a054-797ac297a334" data-md-kind="Objecttype">
<h5>Bos</h5>

<table style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#Bos</td>
</tr>
<tr data-md-field="naam">
<th>Naam</th>
<td>Bos</td>
</tr>
<tr data-md-field="herkomst" data-md-detail>
<th>Herkomst</th>
<td>EMSO</td>
</tr>
<tr data-md-field="definitie" data-md-definition>
<th>Definitie</th>
<td>Begroeiing die een dusdanige aantal bomen betreft dat deze een min of meer gesloten geheel vormen of, na volgroeiing van de bomen, zullen vormen.</td>
</tr>
<tr data-md-field="herkomstDefinitie" data-md-detail>
<th>Herkomst definitie</th>
<td>Gebaseerd op de definities van bos in de BGT 1.2 en van Griend en Hakhout uit IMGeo 2.2</td>
</tr>
<tr data-md-field="toelichting">
<th>Toelichting</th>
<td>De definitie van Bos laat voldoende ruimte voor plaatselijke aanwezigheid van struiken.</td>
</tr>
<tr data-md-field="begrip">
<th>Begrip</th>
<td>
<a href="https://definities.geostandaarden.nl/ibro/id/begrip/bos">https://definities.geostandaarden.nl/ibro/id/begrip/bos</a></td>
</tr>
<tr data-md-field="populatie">
<th>Populatie</th>
<td>Het betreft hier grotendeels de bestaande populatie fysiek voorkomen loofbos, naaldbos en gemengd bos en groenvoorziening van type bosplantsoen van begroeid terreindeel zoals deze is opgenomen in de basisregistratie grootschalige topografie.</td>
</tr>
<tr data-md-field="datumOpname" data-md-detail>
<th>Datum opname</th>
<td>2025-06-30</td>
</tr>
<tbody>
</tbody>
</table>

<section class="notoc">
<h5>Details generalisaties van Bos</h5>
<table id="informatiemodel_imibro_conceptueel_domein_groen_objecttype_bos_generalisatie_begroeiing" data-md-element="25ae1cde-ff44-42eb-90fb-903cd17b6e6e" data-md-kind="Generalisatie" style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#Bos.generalisatie-Begroeiing</td>
</tr>
<tr data-md-field="subtype">
<th>Subtype</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_groen_objecttype_bos" data-md-ref="6adb8ab1-3e93-43d1-a054-797ac297a334">Bos</a>
</td>
</tr>
<tr data-md-field="supertype">
<th>Supertype</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_groen_objecttype_begroeiing" data-md-ref="7d98d80f-e4aa-444b-82e4-141bcb8dde27">Begroeiing</a>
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
<h5>Overzicht relaties van Bos</h5>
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
Bos <a class="link" href="#informatiemodel_imibro_conceptueel_domein_groen_objecttype_bos_generalisatie_begroeiing" data-md-ref="25ae1cde-ff44-42eb-90fb-903cd17b6e6e">is specialisatie van</a>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_groen_objecttype_begroeiing" data-md-ref="7d98d80f-e4aa-444b-82e4-141bcb8dde27">Begroeiing</a>
</td>
<td>
Planten die op natuurlijke wijze zijn ontstaan of door mensen zijn aangeplant.</td>
</tr>
</tbody>
</table>
</section>

<section id="informatiemodel_imibro_conceptueel_domein_groen_objecttype_gemengd_bos" data-md-element="f99ca6f7-1e3a-4a13-9fb8-756d1408d39d" data-md-kind="Objecttype">
<h6>GemengdBos</h6>

<table style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#GemengdBos</td>
</tr>
<tr data-md-field="naam">
<th>Naam</th>
<td>GemengdBos</td>
</tr>
<tr data-md-field="alias">
<th>Alias</th>
<td>Gemengd bos</td>
</tr>
<tr data-md-field="herkomst" data-md-detail>
<th>Herkomst</th>
<td>EMSO</td>
</tr>
<tr data-md-field="definitie" data-md-definition>
<th>Definitie</th>
<td>Terrein begroeid met een dusdanig aantal naald- en loofbomen dat deze een min of meer gesloten geheel vormen of, na volgroeiing van de bomen, zullen vormen.</td>
</tr>
<tr data-md-field="herkomstDefinitie" data-md-detail>
<th>Herkomst definitie</th>
<td>EMSO</td>
</tr>
<tr data-md-field="begrip">
<th>Begrip</th>
<td>
<a href="https://definities.geostandaarden.nl/ibro/id/begrip/gemengd_bos">https://definities.geostandaarden.nl/ibro/id/begrip/gemengd_bos</a></td>
</tr>
<tr data-md-field="datumOpname" data-md-detail>
<th>Datum opname</th>
<td>2025-06-30</td>
</tr>
<tbody>
</tbody>
</table>

<section class="notoc">
<h5>Details generalisaties van GemengdBos</h5>
<table id="informatiemodel_imibro_conceptueel_domein_groen_objecttype_gemengd_bos_generalisatie_bos" data-md-element="5f18dab4-dab8-4fb4-a35f-65488e9447ab" data-md-kind="Generalisatie" style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#GemengdBos.generalisatie-Bos</td>
</tr>
<tr data-md-field="subtype">
<th>Subtype</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_groen_objecttype_gemengd_bos" data-md-ref="f99ca6f7-1e3a-4a13-9fb8-756d1408d39d">GemengdBos</a>
</td>
</tr>
<tr data-md-field="supertype">
<th>Supertype</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_groen_objecttype_bos" data-md-ref="6adb8ab1-3e93-43d1-a054-797ac297a334">Bos</a>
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
<h5>Overzicht relaties van GemengdBos</h5>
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
GemengdBos <a class="link" href="#informatiemodel_imibro_conceptueel_domein_groen_objecttype_gemengd_bos_generalisatie_bos" data-md-ref="5f18dab4-dab8-4fb4-a35f-65488e9447ab">is specialisatie van</a>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_groen_objecttype_bos" data-md-ref="6adb8ab1-3e93-43d1-a054-797ac297a334">Bos</a>
</td>
<td>
Begroeiing die een dusdanige aantal bomen betreft dat deze een min of meer gesloten geheel vormen of, na volgroeiing van de bomen, zullen vormen.</td>
</tr>
</tbody>
</table>
</section>

</section>

<section id="informatiemodel_imibro_conceptueel_domein_groen_objecttype_griend_en_hakhout" data-md-element="6d1e82a0-35e2-4cd7-84e7-c322859687e5" data-md-kind="Objecttype">
<h6>GriendEnHakhout</h6>

<table style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#GriendEnHakhout</td>
</tr>
<tr data-md-field="naam">
<th>Naam</th>
<td>GriendEnHakhout</td>
</tr>
<tr data-md-field="alias">
<th>Alias</th>
<td>Griend en hakhout</td>
</tr>
<tr data-md-field="herkomst" data-md-detail>
<th>Herkomst</th>
<td>EMSO</td>
</tr>
<tr data-md-field="definitie" data-md-definition>
<th>Definitie</th>
<td>Terrein begroeid met loofbomen, in een dicht groeiverband die periodiek wordt ingekort.</td>
</tr>
<tr data-md-field="herkomstDefinitie" data-md-detail>
<th>Herkomst definitie</th>
<td>EMSO</td>
</tr>
<tr data-md-field="begrip">
<th>Begrip</th>
<td>
<a href="https://definities.geostandaarden.nl/ibro/id/begrip/griend_en_hakhout">https://definities.geostandaarden.nl/ibro/id/begrip/griend_en_hakhout</a></td>
</tr>
<tr data-md-field="datumOpname" data-md-detail>
<th>Datum opname</th>
<td>2025-06-30</td>
</tr>
<tbody>
</tbody>
</table>

<section class="notoc">
<h5>Details generalisaties van GriendEnHakhout</h5>
<table id="informatiemodel_imibro_conceptueel_domein_groen_objecttype_griend_en_hakhout_generalisatie_bos" data-md-element="158dd50e-d3ba-4bea-81ac-fa287079f754" data-md-kind="Generalisatie" style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#GriendEnHakhout.generalisatie-Bos</td>
</tr>
<tr data-md-field="subtype">
<th>Subtype</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_groen_objecttype_griend_en_hakhout" data-md-ref="6d1e82a0-35e2-4cd7-84e7-c322859687e5">GriendEnHakhout</a>
</td>
</tr>
<tr data-md-field="supertype">
<th>Supertype</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_groen_objecttype_bos" data-md-ref="6adb8ab1-3e93-43d1-a054-797ac297a334">Bos</a>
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
<h5>Overzicht relaties van GriendEnHakhout</h5>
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
GriendEnHakhout <a class="link" href="#informatiemodel_imibro_conceptueel_domein_groen_objecttype_griend_en_hakhout_generalisatie_bos" data-md-ref="158dd50e-d3ba-4bea-81ac-fa287079f754">is specialisatie van</a>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_groen_objecttype_bos" data-md-ref="6adb8ab1-3e93-43d1-a054-797ac297a334">Bos</a>
</td>
<td>
Begroeiing die een dusdanige aantal bomen betreft dat deze een min of meer gesloten geheel vormen of, na volgroeiing van de bomen, zullen vormen.</td>
</tr>
</tbody>
</table>
</section>

</section>

<section id="informatiemodel_imibro_conceptueel_domein_groen_objecttype_loofbos" data-md-element="3c32f67b-62e7-49c5-ab99-899c30044d4a" data-md-kind="Objecttype">
<h6>Loofbos</h6>

<table style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#Loofbos</td>
</tr>
<tr data-md-field="naam">
<th>Naam</th>
<td>Loofbos</td>
</tr>
<tr data-md-field="herkomst" data-md-detail>
<th>Herkomst</th>
<td>EMSO</td>
</tr>
<tr data-md-field="definitie" data-md-definition>
<th>Definitie</th>
<td>Terrein begroeid met een dusdanige aantal loofbomen dat deze een min of meer gesloten geheel vormen of, na volgroeiing van de bomen, zullen vormen.</td>
</tr>
<tr data-md-field="herkomstDefinitie" data-md-detail>
<th>Herkomst definitie</th>
<td>EMSO</td>
</tr>
<tr data-md-field="begrip">
<th>Begrip</th>
<td>
<a href="https://definities.geostandaarden.nl/ibro/id/begrip/loofbos">https://definities.geostandaarden.nl/ibro/id/begrip/loofbos</a></td>
</tr>
<tr data-md-field="datumOpname" data-md-detail>
<th>Datum opname</th>
<td>2025-06-30</td>
</tr>
<tbody>
</tbody>
</table>

<section class="notoc">
<h5>Details generalisaties van Loofbos</h5>
<table id="informatiemodel_imibro_conceptueel_domein_groen_objecttype_loofbos_generalisatie_bos" data-md-element="4b712cb0-ef23-4d35-ad15-9b6bb3e78cbc" data-md-kind="Generalisatie" style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#Loofbos.generalisatie-Bos</td>
</tr>
<tr data-md-field="subtype">
<th>Subtype</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_groen_objecttype_loofbos" data-md-ref="3c32f67b-62e7-49c5-ab99-899c30044d4a">Loofbos</a>
</td>
</tr>
<tr data-md-field="supertype">
<th>Supertype</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_groen_objecttype_bos" data-md-ref="6adb8ab1-3e93-43d1-a054-797ac297a334">Bos</a>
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
<h5>Overzicht relaties van Loofbos</h5>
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
Loofbos <a class="link" href="#informatiemodel_imibro_conceptueel_domein_groen_objecttype_loofbos_generalisatie_bos" data-md-ref="4b712cb0-ef23-4d35-ad15-9b6bb3e78cbc">is specialisatie van</a>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_groen_objecttype_bos" data-md-ref="6adb8ab1-3e93-43d1-a054-797ac297a334">Bos</a>
</td>
<td>
Begroeiing die een dusdanige aantal bomen betreft dat deze een min of meer gesloten geheel vormen of, na volgroeiing van de bomen, zullen vormen.</td>
</tr>
</tbody>
</table>
</section>

</section>

<section id="informatiemodel_imibro_conceptueel_domein_groen_objecttype_naaldbos" data-md-element="659a23c4-72d5-40f1-9cbc-19556e2c67e3" data-md-kind="Objecttype">
<h6>Naaldbos</h6>

<table style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#Naaldbos</td>
</tr>
<tr data-md-field="naam">
<th>Naam</th>
<td>Naaldbos</td>
</tr>
<tr data-md-field="herkomst" data-md-detail>
<th>Herkomst</th>
<td>EMSO</td>
</tr>
<tr data-md-field="definitie" data-md-definition>
<th>Definitie</th>
<td>Terrein begroeid met een dusdanige aantal naaldbomen dat deze een min of meer gesloten geheel vormen of, na volgroeiing van de bomen, zullen vormen.</td>
</tr>
<tr data-md-field="herkomstDefinitie" data-md-detail>
<th>Herkomst definitie</th>
<td>EMSO</td>
</tr>
<tr data-md-field="begrip">
<th>Begrip</th>
<td>
<a href="https://definities.geostandaarden.nl/ibro/id/begrip/naaldbos">https://definities.geostandaarden.nl/ibro/id/begrip/naaldbos</a></td>
</tr>
<tr data-md-field="datumOpname" data-md-detail>
<th>Datum opname</th>
<td>2025-06-30</td>
</tr>
<tbody>
</tbody>
</table>

<section class="notoc">
<h5>Details generalisaties van Naaldbos</h5>
<table id="informatiemodel_imibro_conceptueel_domein_groen_objecttype_naaldbos_generalisatie_bos" data-md-element="21eebf6f-b7ab-4432-b0b2-cb50f714f048" data-md-kind="Generalisatie" style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#Naaldbos.generalisatie-Bos</td>
</tr>
<tr data-md-field="subtype">
<th>Subtype</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_groen_objecttype_naaldbos" data-md-ref="659a23c4-72d5-40f1-9cbc-19556e2c67e3">Naaldbos</a>
</td>
</tr>
<tr data-md-field="supertype">
<th>Supertype</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_groen_objecttype_bos" data-md-ref="6adb8ab1-3e93-43d1-a054-797ac297a334">Bos</a>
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
<h5>Overzicht relaties van Naaldbos</h5>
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
Naaldbos <a class="link" href="#informatiemodel_imibro_conceptueel_domein_groen_objecttype_naaldbos_generalisatie_bos" data-md-ref="21eebf6f-b7ab-4432-b0b2-cb50f714f048">is specialisatie van</a>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_groen_objecttype_bos" data-md-ref="6adb8ab1-3e93-43d1-a054-797ac297a334">Bos</a>
</td>
<td>
Begroeiing die een dusdanige aantal bomen betreft dat deze een min of meer gesloten geheel vormen of, na volgroeiing van de bomen, zullen vormen.</td>
</tr>
</tbody>
</table>
</section>

</section>
</section>

<section id="informatiemodel_imibro_conceptueel_domein_groen_objecttype_boom" data-md-element="c62a4f95-6426-44c6-b84e-c62ba94950bd" data-md-kind="Objecttype">
<h5>Boom</h5>

<table style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#Boom</td>
</tr>
<tr data-md-field="naam">
<th>Naam</th>
<td>Boom</td>
</tr>
<tr data-md-field="herkomst" data-md-detail>
<th>Herkomst</th>
<td>EMSO</td>
</tr>
<tr data-md-field="definitie" data-md-definition>
<th>Definitie</th>
<td>Een overblijvende plant met verhoute stam en kroon.</td>
</tr>
<tr data-md-field="herkomstDefinitie" data-md-detail>
<th>Herkomst definitie</th>
<td>EMSO</td>
</tr>
<tr data-md-field="toelichting">
<th>Toelichting</th>
<td>In een later stadium zullen registratieregels worden opgesteld waarin een nadere invulling wordt gegeven welke bomen verplicht in de registratie worden opgenomen. Ook zal dan nader worden uitgewerkt wat de exacte relatie is tussen boom, houtsingel, bomenrij en bos, hoe deze begrippen zich verhouden tot andere aan het landschap gerelateerde begrippen en op welke wijze de geometrie van deze begrippen wordt vormgegeven.</td>
</tr>
<tr data-md-field="begrip">
<th>Begrip</th>
<td>
<a href="https://definities.geostandaarden.nl/ibro/id/begrip/boom">https://definities.geostandaarden.nl/ibro/id/begrip/boom</a></td>
</tr>
<tr data-md-field="populatie">
<th>Populatie</th>
<td>Het betreft hier de bestaande populatie boom zoals deze is opgenomen in de basisregistratie grootschalige topografie.</td>
</tr>
<tr data-md-field="datumOpname" data-md-detail>
<th>Datum opname</th>
<td>2025-06-30</td>
</tr>
<tbody>
</tbody>
</table>

<section class="notoc">
<h5>Details generalisaties van Boom</h5>
<table id="informatiemodel_imibro_conceptueel_domein_groen_objecttype_boom_generalisatie_begroeiing" data-md-element="09ebc86d-639f-4d96-9837-0b6286f4e734" data-md-kind="Generalisatie" style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#Boom.generalisatie-Begroeiing</td>
</tr>
<tr data-md-field="subtype">
<th>Subtype</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_groen_objecttype_boom" data-md-ref="c62a4f95-6426-44c6-b84e-c62ba94950bd">Boom</a>
</td>
</tr>
<tr data-md-field="supertype">
<th>Supertype</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_groen_objecttype_begroeiing" data-md-ref="7d98d80f-e4aa-444b-82e4-141bcb8dde27">Begroeiing</a>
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
<h5>Overzicht relaties van Boom</h5>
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
Boom <a class="link" href="#informatiemodel_imibro_conceptueel_domein_groen_objecttype_boom_generalisatie_begroeiing" data-md-ref="09ebc86d-639f-4d96-9837-0b6286f4e734">is specialisatie van</a>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_groen_objecttype_begroeiing" data-md-ref="7d98d80f-e4aa-444b-82e4-141bcb8dde27">Begroeiing</a>
</td>
<td>
Planten die op natuurlijke wijze zijn ontstaan of door mensen zijn aangeplant.</td>
</tr>
</tbody>
</table>
</section>

</section>

<section id="informatiemodel_imibro_conceptueel_domein_groen_objecttype_houtsingel" data-md-element="a4bab531-c2ff-41eb-aab2-e45185bd8905" data-md-kind="Objecttype">
<h5>Houtsingel</h5>

<table style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#Houtsingel</td>
</tr>
<tr data-md-field="naam">
<th>Naam</th>
<td>Houtsingel</td>
</tr>
<tr data-md-field="herkomst" data-md-detail>
<th>Herkomst</th>
<td>EMSO</td>
</tr>
<tr data-md-field="definitie" data-md-definition>
<th>Definitie</th>
<td>Opgaande rijvormige begroeiing van bomen (enkelvoudige/meervoudige stammen) mét ondergroei van struiken.</td>
</tr>
<tr data-md-field="herkomstDefinitie" data-md-detail>
<th>Herkomst definitie</th>
<td>EMSO</td>
</tr>
<tr data-md-field="toelichting">
<th>Toelichting</th>
<td> In een later stadium zullen registratieregels worden opgesteld waarin nader wordt uitgewerkt wat de exacte relatie is tussen boom, houtsingel, bomenrij en bos, hoe deze begrippen zich verhouden tot andere aan het landschap gerelateerde begrippen en op welke wijze de geometrie van deze begrippen wordt vormgegeven.</td>
</tr>
<tr data-md-field="begrip">
<th>Begrip</th>
<td>
<a href="https://definities.geostandaarden.nl/ibro/id/begrip/houtsingel">https://definities.geostandaarden.nl/ibro/id/begrip/houtsingel</a></td>
</tr>
<tr data-md-field="populatie">
<th>Populatie</th>
<td>Het betreft hier de bestaande populatie houtwal zoals deze is opgenomen in de basisregistratie grootschalige topografie.</td>
</tr>
<tr data-md-field="datumOpname" data-md-detail>
<th>Datum opname</th>
<td>2025-06-30</td>
</tr>
<tbody>
</tbody>
</table>

<section class="notoc">
<h5>Details generalisaties van Houtsingel</h5>
<table id="informatiemodel_imibro_conceptueel_domein_groen_objecttype_houtsingel_generalisatie_begroeiing" data-md-element="af18486f-6a67-4aee-a8ae-a164856fa327" data-md-kind="Generalisatie" style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#Houtsingel.generalisatie-Begroeiing</td>
</tr>
<tr data-md-field="subtype">
<th>Subtype</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_groen_objecttype_houtsingel" data-md-ref="a4bab531-c2ff-41eb-aab2-e45185bd8905">Houtsingel</a>
</td>
</tr>
<tr data-md-field="supertype">
<th>Supertype</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_groen_objecttype_begroeiing" data-md-ref="7d98d80f-e4aa-444b-82e4-141bcb8dde27">Begroeiing</a>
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
<h5>Overzicht relaties van Houtsingel</h5>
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
Houtsingel <a class="link" href="#informatiemodel_imibro_conceptueel_domein_groen_objecttype_houtsingel_generalisatie_begroeiing" data-md-ref="af18486f-6a67-4aee-a8ae-a164856fa327">is specialisatie van</a>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_groen_objecttype_begroeiing" data-md-ref="7d98d80f-e4aa-444b-82e4-141bcb8dde27">Begroeiing</a>
</td>
<td>
Planten die op natuurlijke wijze zijn ontstaan of door mensen zijn aangeplant.</td>
</tr>
</tbody>
</table>
</section>

</section>

<section id="informatiemodel_imibro_conceptueel_domein_groen_objecttype_fruit_of_kweekbomen" data-md-element="72491afe-0056-4a7b-b7fc-c6950e9ce507" data-md-kind="Objecttype">
<h5>FruitOfKweekbomen</h5>

<table style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#FruitOfKweekbomen</td>
</tr>
<tr data-md-field="naam">
<th>Naam</th>
<td>FruitOfKweekbomen</td>
</tr>
<tr data-md-field="alias">
<th>Alias</th>
<td>Fruit of kweekbomen</td>
</tr>
<tr data-md-field="herkomst" data-md-detail>
<th>Herkomst</th>
<td>EMSO</td>
</tr>
<tr data-md-field="definitie" data-md-definition>
<th>Definitie</th>
<td>Begroeiing die het kweken van meerjarige siergewassen en bomen betreft ten behoeve van een later gebruik elders of voor het kweken van fruit.</td>
</tr>
<tr data-md-field="herkomstDefinitie" data-md-detail>
<th>Herkomst definitie</th>
<td>EMSO</td>
</tr>
<tr data-md-field="toelichting">
<th>Toelichting</th>
<td>De hier bedoelde kwekerijen onderscheiden zich van kwekerijen van potplanten door de langdurige stand/teelt van gewassen.</td>
</tr>
<tr data-md-field="begrip">
<th>Begrip</th>
<td>
<a href="https://definities.geostandaarden.nl/ibro/id/begrip/fruit-_of_kweekbomen">https://definities.geostandaarden.nl/ibro/id/begrip/fruit-_of_kweekbomen</a></td>
</tr>
<tr data-md-field="populatie">
<th>Populatie</th>
<td>Het betreft hier de bestaande populatie fysiek voorkomen fruitteelt en boomteelt zoals deze is opgenomen in de basisregistratie grootschalige topografie. En de Boomkwekerij, Fruitkwekerij en Boomgaard zoals deze is opgenomen in de basisregistratie topografie.</td>
</tr>
<tr data-md-field="datumOpname" data-md-detail>
<th>Datum opname</th>
<td>2025-06-30</td>
</tr>
<tbody>
</tbody>
</table>

<section class="notoc">
<h5>Details generalisaties van FruitOfKweekbomen</h5>
<table id="informatiemodel_imibro_conceptueel_domein_groen_objecttype_fruit_of_kweekbomen_generalisatie_begroeiing" data-md-element="b12eaee1-d88e-42a7-a8fb-ee2d23421362" data-md-kind="Generalisatie" style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#FruitOfKweekbomen.generalisatie-Begroeiing</td>
</tr>
<tr data-md-field="subtype">
<th>Subtype</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_groen_objecttype_fruit_of_kweekbomen" data-md-ref="72491afe-0056-4a7b-b7fc-c6950e9ce507">FruitOfKweekbomen</a>
</td>
</tr>
<tr data-md-field="supertype">
<th>Supertype</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_groen_objecttype_begroeiing" data-md-ref="7d98d80f-e4aa-444b-82e4-141bcb8dde27">Begroeiing</a>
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
<h5>Overzicht relaties van FruitOfKweekbomen</h5>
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
FruitOfKweekbomen <a class="link" href="#informatiemodel_imibro_conceptueel_domein_groen_objecttype_fruit_of_kweekbomen_generalisatie_begroeiing" data-md-ref="b12eaee1-d88e-42a7-a8fb-ee2d23421362">is specialisatie van</a>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_groen_objecttype_begroeiing" data-md-ref="7d98d80f-e4aa-444b-82e4-141bcb8dde27">Begroeiing</a>
</td>
<td>
Planten die op natuurlijke wijze zijn ontstaan of door mensen zijn aangeplant.</td>
</tr>
</tbody>
</table>
</section>

<section id="informatiemodel_imibro_conceptueel_domein_groen_objecttype_fruitkwekerij_met_lage_opstand" data-md-element="3f88c7bf-408c-4b9f-964d-9be11ab39d40" data-md-kind="Objecttype">
<h6>FruitkwekerijMetLageOpstand</h6>

<table style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#FruitkwekerijMetLageOpstand</td>
</tr>
<tr data-md-field="naam">
<th>Naam</th>
<td>FruitkwekerijMetLageOpstand</td>
</tr>
<tr data-md-field="alias">
<th>Alias</th>
<td>Fruitkwekerij met lage opstand</td>
</tr>
<tr data-md-field="herkomst" data-md-detail>
<th>Herkomst</th>
<td>EMSO</td>
</tr>
<tr data-md-field="definitie" data-md-definition>
<th>Definitie</th>
<td>Terrein begroeid met laagstamfruitbomen, druivenstokken of begroeid met heesters voor zachtfruit zoals bessen of frambozen.</td>
</tr>
<tr data-md-field="herkomstDefinitie" data-md-detail>
<th>Herkomst definitie</th>
<td>EMSO</td>
</tr>
<tr data-md-field="begrip">
<th>Begrip</th>
<td>
<a href="https://definities.geostandaarden.nl/ibro/id/begrip/fruitkwekerij_met_lage_opstand">https://definities.geostandaarden.nl/ibro/id/begrip/fruitkwekerij_met_lage_opstand</a></td>
</tr>
<tr data-md-field="datumOpname" data-md-detail>
<th>Datum opname</th>
<td>2025-06-30</td>
</tr>
<tbody>
</tbody>
</table>

<section class="notoc">
<h5>Details generalisaties van FruitkwekerijMetLageOpstand</h5>
<table id="informatiemodel_imibro_conceptueel_domein_groen_objecttype_fruitkwekerij_met_lage_opstand_generalisatie_fruit_of_kweekbomen" data-md-element="39bf4494-14b6-4314-96f2-0b3154c798af" data-md-kind="Generalisatie" style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#FruitkwekerijMetLageOpstand.generalisatie-FruitOfKweekbomen</td>
</tr>
<tr data-md-field="subtype">
<th>Subtype</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_groen_objecttype_fruitkwekerij_met_lage_opstand" data-md-ref="3f88c7bf-408c-4b9f-964d-9be11ab39d40">FruitkwekerijMetLageOpstand</a>
</td>
</tr>
<tr data-md-field="supertype">
<th>Supertype</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_groen_objecttype_fruit_of_kweekbomen" data-md-ref="72491afe-0056-4a7b-b7fc-c6950e9ce507">FruitOfKweekbomen</a>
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
<h5>Overzicht relaties van FruitkwekerijMetLageOpstand</h5>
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
FruitkwekerijMetLageOpstand <a class="link" href="#informatiemodel_imibro_conceptueel_domein_groen_objecttype_fruitkwekerij_met_lage_opstand_generalisatie_fruit_of_kweekbomen" data-md-ref="39bf4494-14b6-4314-96f2-0b3154c798af">is specialisatie van</a>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_groen_objecttype_fruit_of_kweekbomen" data-md-ref="72491afe-0056-4a7b-b7fc-c6950e9ce507">FruitOfKweekbomen</a>
</td>
<td>
Begroeiing die het kweken van meerjarige siergewassen en bomen betreft ten behoeve van een later gebruik elders of voor het kweken van fruit.</td>
</tr>
</tbody>
</table>
</section>

</section>

<section id="informatiemodel_imibro_conceptueel_domein_groen_objecttype_boomkwekerij" data-md-element="8a698257-ade6-4add-9326-ed80e1e9222f" data-md-kind="Objecttype">
<h6>Boomkwekerij</h6>

<table style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#Boomkwekerij</td>
</tr>
<tr data-md-field="naam">
<th>Naam</th>
<td>Boomkwekerij</td>
</tr>
<tr data-md-field="herkomst" data-md-detail>
<th>Herkomst</th>
<td>EMSO</td>
</tr>
<tr data-md-field="definitie" data-md-definition>
<th>Definitie</th>
<td>Terrein, overwegend in gebruik t.b.v. het opkweken van bomen (inclusief coniferen en sparren) en struiken, waarbij de hoogte van de aanplant niet van belang is.</td>
</tr>
<tr data-md-field="herkomstDefinitie" data-md-detail>
<th>Herkomst definitie</th>
<td>EMSO</td>
</tr>
<tr data-md-field="begrip">
<th>Begrip</th>
<td>
<a href="https://definities.geostandaarden.nl/ibro/id/begrip/boomkwekerij">https://definities.geostandaarden.nl/ibro/id/begrip/boomkwekerij</a></td>
</tr>
<tr data-md-field="datumOpname" data-md-detail>
<th>Datum opname</th>
<td>2025-06-30</td>
</tr>
<tbody>
</tbody>
</table>

<section class="notoc">
<h5>Details generalisaties van Boomkwekerij</h5>
<table id="informatiemodel_imibro_conceptueel_domein_groen_objecttype_boomkwekerij_generalisatie_fruit_of_kweekbomen" data-md-element="40795b78-00e1-449e-a341-1e9b83bb7282" data-md-kind="Generalisatie" style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#Boomkwekerij.generalisatie-FruitOfKweekbomen</td>
</tr>
<tr data-md-field="subtype">
<th>Subtype</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_groen_objecttype_boomkwekerij" data-md-ref="8a698257-ade6-4add-9326-ed80e1e9222f">Boomkwekerij</a>
</td>
</tr>
<tr data-md-field="supertype">
<th>Supertype</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_groen_objecttype_fruit_of_kweekbomen" data-md-ref="72491afe-0056-4a7b-b7fc-c6950e9ce507">FruitOfKweekbomen</a>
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
<h5>Overzicht relaties van Boomkwekerij</h5>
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
Boomkwekerij <a class="link" href="#informatiemodel_imibro_conceptueel_domein_groen_objecttype_boomkwekerij_generalisatie_fruit_of_kweekbomen" data-md-ref="40795b78-00e1-449e-a341-1e9b83bb7282">is specialisatie van</a>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_groen_objecttype_fruit_of_kweekbomen" data-md-ref="72491afe-0056-4a7b-b7fc-c6950e9ce507">FruitOfKweekbomen</a>
</td>
<td>
Begroeiing die het kweken van meerjarige siergewassen en bomen betreft ten behoeve van een later gebruik elders of voor het kweken van fruit.</td>
</tr>
</tbody>
</table>
</section>

</section>

<section id="informatiemodel_imibro_conceptueel_domein_groen_objecttype_hoogstam_boomgaarden" data-md-element="8b6d159e-aa3d-47ab-a4d4-e21acf5d8f39" data-md-kind="Objecttype">
<h6>HoogstamBoomgaarden</h6>

<table style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#HoogstamBoomgaarden</td>
</tr>
<tr data-md-field="naam">
<th>Naam</th>
<td>HoogstamBoomgaarden</td>
</tr>
<tr data-md-field="alias">
<th>Alias</th>
<td>Hoogstam boomgaarden</td>
</tr>
<tr data-md-field="herkomst" data-md-detail>
<th>Herkomst</th>
<td>EMSO</td>
</tr>
<tr data-md-field="definitie" data-md-definition>
<th>Definitie</th>
<td>Terrein begroeid met hoogstamfruitbomen.</td>
</tr>
<tr data-md-field="herkomstDefinitie" data-md-detail>
<th>Herkomst definitie</th>
<td>EMSO</td>
</tr>
<tr data-md-field="begrip">
<th>Begrip</th>
<td>
<a href="https://definities.geostandaarden.nl/ibro/id/begrip/hoogstam_boomgaarden">https://definities.geostandaarden.nl/ibro/id/begrip/hoogstam_boomgaarden</a></td>
</tr>
<tr data-md-field="datumOpname" data-md-detail>
<th>Datum opname</th>
<td>2025-06-30</td>
</tr>
<tbody>
</tbody>
</table>

<section class="notoc">
<h5>Details generalisaties van HoogstamBoomgaarden</h5>
<table id="informatiemodel_imibro_conceptueel_domein_groen_objecttype_hoogstam_boomgaarden_generalisatie_fruit_of_kweekbomen" data-md-element="11a0e935-52c8-4d58-a6d9-d96cbb95b5d0" data-md-kind="Generalisatie" style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#HoogstamBoomgaarden.generalisatie-FruitOfKweekbomen</td>
</tr>
<tr data-md-field="subtype">
<th>Subtype</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_groen_objecttype_hoogstam_boomgaarden" data-md-ref="8b6d159e-aa3d-47ab-a4d4-e21acf5d8f39">HoogstamBoomgaarden</a>
</td>
</tr>
<tr data-md-field="supertype">
<th>Supertype</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_groen_objecttype_fruit_of_kweekbomen" data-md-ref="72491afe-0056-4a7b-b7fc-c6950e9ce507">FruitOfKweekbomen</a>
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
<h5>Overzicht relaties van HoogstamBoomgaarden</h5>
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
HoogstamBoomgaarden <a class="link" href="#informatiemodel_imibro_conceptueel_domein_groen_objecttype_hoogstam_boomgaarden_generalisatie_fruit_of_kweekbomen" data-md-ref="11a0e935-52c8-4d58-a6d9-d96cbb95b5d0">is specialisatie van</a>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_groen_objecttype_fruit_of_kweekbomen" data-md-ref="72491afe-0056-4a7b-b7fc-c6950e9ce507">FruitOfKweekbomen</a>
</td>
<td>
Begroeiing die het kweken van meerjarige siergewassen en bomen betreft ten behoeve van een later gebruik elders of voor het kweken van fruit.</td>
</tr>
</tbody>
</table>
</section>

</section>
</section>

<section id="informatiemodel_imibro_conceptueel_domein_groen_objecttype_struiken" data-md-element="c1ce2e9e-2b94-40dc-99c8-4bb0ade9681e" data-md-kind="Objecttype">
<h5>Struiken</h5>

<table style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#Struiken</td>
</tr>
<tr data-md-field="naam">
<th>Naam</th>
<td>Struiken</td>
</tr>
<tr data-md-field="herkomst" data-md-detail>
<th>Herkomst</th>
<td>EMSO</td>
</tr>
<tr data-md-field="definitie" data-md-definition>
<th>Definitie</th>
<td>Begroeiing van bodembedekkers en/of houtachtige en/of meerstammige overblijvende planten.</td>
</tr>
<tr data-md-field="herkomstDefinitie" data-md-detail>
<th>Herkomst definitie</th>
<td>EMSO</td>
</tr>
<tr data-md-field="toelichting">
<th>Toelichting</th>
<td>Dit omvat alle begroeiing die niet valt onder de overige reële objecten onder Begroeiing.</td>
</tr>
<tr data-md-field="begrip">
<th>Begrip</th>
<td>
 https://definities.geostandaarden.nl/ibro/id/begrip/struiken</td>
</tr>
<tr data-md-field="populatie">
<th>Populatie</th>
<td>Het betreft hier de bestaande populatie fysiek voorkomen struiken en circa de helft van groenvoorziening (de rest valt onder gras- en kruidachtigen) zoals deze is opgenomen in de basisregistratie grootschalige topografie.</td>
</tr>
<tr data-md-field="datumOpname" data-md-detail>
<th>Datum opname</th>
<td>2025-06-30</td>
</tr>
<tbody>
</tbody>
</table>

<section class="notoc">
<h5>Details generalisaties van Struiken</h5>
<table id="informatiemodel_imibro_conceptueel_domein_groen_objecttype_struiken_generalisatie_begroeiing" data-md-element="837850c3-e035-4da1-a879-a0f835a72a43" data-md-kind="Generalisatie" style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#Struiken.generalisatie-Begroeiing</td>
</tr>
<tr data-md-field="subtype">
<th>Subtype</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_groen_objecttype_struiken" data-md-ref="c1ce2e9e-2b94-40dc-99c8-4bb0ade9681e">Struiken</a>
</td>
</tr>
<tr data-md-field="supertype">
<th>Supertype</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_groen_objecttype_begroeiing" data-md-ref="7d98d80f-e4aa-444b-82e4-141bcb8dde27">Begroeiing</a>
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
<h5>Overzicht relaties van Struiken</h5>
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
Struiken <a class="link" href="#informatiemodel_imibro_conceptueel_domein_groen_objecttype_struiken_generalisatie_begroeiing" data-md-ref="837850c3-e035-4da1-a879-a0f835a72a43">is specialisatie van</a>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_groen_objecttype_begroeiing" data-md-ref="7d98d80f-e4aa-444b-82e4-141bcb8dde27">Begroeiing</a>
</td>
<td>
Planten die op natuurlijke wijze zijn ontstaan of door mensen zijn aangeplant.</td>
</tr>
</tbody>
</table>
</section>

</section>

<section id="informatiemodel_imibro_conceptueel_domein_groen_objecttype_gras_en_kruidachtigen" data-md-element="7337524b-6734-424f-8785-584c8cf13948" data-md-kind="Objecttype">
<h5>GrasEnKruidachtigen</h5>

<table style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#GrasEnKruidachtigen</td>
</tr>
<tr data-md-field="naam">
<th>Naam</th>
<td>GrasEnKruidachtigen</td>
</tr>
<tr data-md-field="alias">
<th>Alias</th>
<td>Gras- en kruidachtigen</td>
</tr>
<tr data-md-field="herkomst" data-md-detail>
<th>Herkomst</th>
<td>EMSO</td>
</tr>
<tr data-md-field="definitie" data-md-definition>
<th>Definitie</th>
<td>Begroeiing die een laagblijvende, aaneengesloten gras- en/of kruidachtige vegetatie betreft.</td>
</tr>
<tr data-md-field="herkomstDefinitie" data-md-detail>
<th>Herkomst definitie</th>
<td>IMBOR</td>
</tr>
<tr data-md-field="toelichting">
<th>Toelichting</th>
<td>Onderscheid in gras voor agrarisch gebruik, dan wel voor natuurlijk gebruik of &#39;overig&#39; gebruik wordt niet gemaakt in dit informatiemodel. In een sectormodel kan onderscheid gemaakt worden op basis van sector specifieke kenmerken. De combinatie van reëel object Gras- en kruidachtigen en functioneel object Park of Sportterrein en/of sectorregistraties (bv IMNA, gewaspercelen, IMBOR) kan voorzien in informatiebehoefte aan specifieke grastypen zoals &#39;gazon&#39;, agrarisch/natuurlijk gras&#39; of &#39;sportveld&#39;.</td>
</tr>
<tr data-md-field="begrip">
<th>Begrip</th>
<td>
<a href="https://definities.geostandaarden.nl/ibro/id/begrip/gras-_en_kruidachtigen">https://definities.geostandaarden.nl/ibro/id/begrip/gras-_en_kruidachtigen</a></td>
</tr>
<tr data-md-field="populatie">
<th>Populatie</th>
<td>Het betreft hier grotendeels de bestaande populatie fysiek voorkomen grasland agrarisch en grasland overig, zoals opgenomen in de basisregistratie grootschalige topografie, en gras- en kruidachtigen, zoals als optionele plus-inhoud opgenomen in de BGT onder groenvoorziening.</td>
</tr>
<tr data-md-field="datumOpname" data-md-detail>
<th>Datum opname</th>
<td>2025-06-30</td>
</tr>
<tbody>
</tbody>
</table>

<section class="notoc">
<h5>Details generalisaties van GrasEnKruidachtigen</h5>
<table id="informatiemodel_imibro_conceptueel_domein_groen_objecttype_gras_en_kruidachtigen_generalisatie_begroeiing" data-md-element="7ac7ff91-e3d4-4373-97a1-26af1ea6590b" data-md-kind="Generalisatie" style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#GrasEnKruidachtigen.generalisatie-Begroeiing</td>
</tr>
<tr data-md-field="subtype">
<th>Subtype</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_groen_objecttype_gras_en_kruidachtigen" data-md-ref="7337524b-6734-424f-8785-584c8cf13948">GrasEnKruidachtigen</a>
</td>
</tr>
<tr data-md-field="supertype">
<th>Supertype</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_groen_objecttype_begroeiing" data-md-ref="7d98d80f-e4aa-444b-82e4-141bcb8dde27">Begroeiing</a>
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
<h5>Overzicht relaties van GrasEnKruidachtigen</h5>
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
GrasEnKruidachtigen <a class="link" href="#informatiemodel_imibro_conceptueel_domein_groen_objecttype_gras_en_kruidachtigen_generalisatie_begroeiing" data-md-ref="7ac7ff91-e3d4-4373-97a1-26af1ea6590b">is specialisatie van</a>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_groen_objecttype_begroeiing" data-md-ref="7d98d80f-e4aa-444b-82e4-141bcb8dde27">Begroeiing</a>
</td>
<td>
Planten die op natuurlijke wijze zijn ontstaan of door mensen zijn aangeplant.</td>
</tr>
</tbody>
</table>
</section>

</section>

<section id="informatiemodel_imibro_conceptueel_domein_groen_objecttype_bouwland" data-md-element="117a9004-31f6-432b-b762-8550c80f6a49" data-md-kind="Objecttype">
<h5>Bouwland</h5>

<table style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#Bouwland</td>
</tr>
<tr data-md-field="naam">
<th>Naam</th>
<td>Bouwland</td>
</tr>
<tr data-md-field="herkomst" data-md-detail>
<th>Herkomst</th>
<td>EMSO</td>
</tr>
<tr data-md-field="definitie" data-md-definition>
<th>Definitie</th>
<td>Terrein in gebruik als akker, met gewassen die in een teelt-roulatieschema zijn opgenomen.</td>
</tr>
<tr data-md-field="herkomstDefinitie" data-md-detail>
<th>Herkomst definitie</th>
<td>EMSO</td>
</tr>
<tr data-md-field="toelichting">
<th>Toelichting</th>
<td>Kan tijdelijk zonder gewas zijn of braak liggen.</td>
</tr>
<tr data-md-field="begrip">
<th>Begrip</th>
<td>
<a href="https://definities.geostandaarden.nl/ibro/id/begrip/bouwland">https://definities.geostandaarden.nl/ibro/id/begrip/bouwland</a></td>
</tr>
<tr data-md-field="populatie">
<th>Populatie</th>
<td>Het betreft hier de bestaande populatie fysiek voorkomen bouwland zoals deze is opgenomen in de basisregistratie grootschalige topografie. BRT-object Braakliggend wordt voor zover het landbouwgrond betreft ook in dit objecttype akkerland opgenomen.</td>
</tr>
<tr data-md-field="datumOpname" data-md-detail>
<th>Datum opname</th>
<td>2025-06-30</td>
</tr>
<tbody>
</tbody>
</table>

<section class="notoc">
<h5>Details generalisaties van Bouwland</h5>
<table id="informatiemodel_imibro_conceptueel_domein_groen_objecttype_bouwland_generalisatie_begroeiing" data-md-element="fba178f8-224c-4593-a981-af665ef5ec48" data-md-kind="Generalisatie" style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#Bouwland.generalisatie-Begroeiing</td>
</tr>
<tr data-md-field="subtype">
<th>Subtype</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_groen_objecttype_bouwland" data-md-ref="117a9004-31f6-432b-b762-8550c80f6a49">Bouwland</a>
</td>
</tr>
<tr data-md-field="supertype">
<th>Supertype</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_groen_objecttype_begroeiing" data-md-ref="7d98d80f-e4aa-444b-82e4-141bcb8dde27">Begroeiing</a>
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
<h5>Overzicht relaties van Bouwland</h5>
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
Bouwland <a class="link" href="#informatiemodel_imibro_conceptueel_domein_groen_objecttype_bouwland_generalisatie_begroeiing" data-md-ref="fba178f8-224c-4593-a981-af665ef5ec48">is specialisatie van</a>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_groen_objecttype_begroeiing" data-md-ref="7d98d80f-e4aa-444b-82e4-141bcb8dde27">Begroeiing</a>
</td>
<td>
Planten die op natuurlijke wijze zijn ontstaan of door mensen zijn aangeplant.</td>
</tr>
</tbody>
</table>
</section>

</section>

<section id="informatiemodel_imibro_conceptueel_domein_groen_objecttype_moeras" data-md-element="de380902-d282-449f-ae22-b117aa3f68c3" data-md-kind="Objecttype">
<h5>Moeras</h5>

<table style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#Moeras</td>
</tr>
<tr data-md-field="naam">
<th>Naam</th>
<td>Moeras</td>
</tr>
<tr data-md-field="herkomst" data-md-detail>
<th>Herkomst</th>
<td>EMSO</td>
</tr>
<tr data-md-field="definitie" data-md-definition>
<th>Definitie</th>
<td>Terrein met moerasvegetatie in stilstaand water van geringe diepte zonder merkbare toe- of afvloeiing.</td>
</tr>
<tr data-md-field="herkomstDefinitie" data-md-detail>
<th>Herkomst definitie</th>
<td>EMSO</td>
</tr>
<tr data-md-field="toelichting">
<th>Toelichting</th>
<td>Het reëel object Moeras is opgenomen om de specifieke combinatie van water en kenmerkende moerasbegroeiing weer te geven ten behoeve van navigatie en toegankelijkheid. Deze gebieden kenmerken zich door een heel eigen verschijningsvorm, waarbinnen de begroeiing plaatselijk en tijdelijk kan veranderen, maar waar onderhoud gericht is op behoud van de typische verschijningsvorm van moerasland.</td>
</tr>
<tr data-md-field="begrip">
<th>Begrip</th>
<td>
<a href="https://definities.geostandaarden.nl/ibro/id/begrip/moeras">https://definities.geostandaarden.nl/ibro/id/begrip/moeras</a></td>
</tr>
<tr data-md-field="populatie">
<th>Populatie</th>
<td>Het betreft hier de bestaande populatie moeras zoals deze is opgenomen in de basisregistratie grootschalige topografie.</td>
</tr>
<tr data-md-field="datumOpname" data-md-detail>
<th>Datum opname</th>
<td>2025-06-30</td>
</tr>
<tbody>
</tbody>
</table>

<section class="notoc">
<h5>Details generalisaties van Moeras</h5>
<table id="informatiemodel_imibro_conceptueel_domein_groen_objecttype_moeras_generalisatie_begroeiing" data-md-element="1630aa41-516e-48a0-b114-1849b7ee62aa" data-md-kind="Generalisatie" style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#Moeras.generalisatie-Begroeiing</td>
</tr>
<tr data-md-field="subtype">
<th>Subtype</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_groen_objecttype_moeras" data-md-ref="de380902-d282-449f-ae22-b117aa3f68c3">Moeras</a>
</td>
</tr>
<tr data-md-field="supertype">
<th>Supertype</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_groen_objecttype_begroeiing" data-md-ref="7d98d80f-e4aa-444b-82e4-141bcb8dde27">Begroeiing</a>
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
<h5>Overzicht relaties van Moeras</h5>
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
Moeras <a class="link" href="#informatiemodel_imibro_conceptueel_domein_groen_objecttype_moeras_generalisatie_begroeiing" data-md-ref="1630aa41-516e-48a0-b114-1849b7ee62aa">is specialisatie van</a>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_groen_objecttype_begroeiing" data-md-ref="7d98d80f-e4aa-444b-82e4-141bcb8dde27">Begroeiing</a>
</td>
<td>
Planten die op natuurlijke wijze zijn ontstaan of door mensen zijn aangeplant.</td>
</tr>
</tbody>
</table>
</section>

</section>

<section id="informatiemodel_imibro_conceptueel_domein_groen_objecttype_rietland" data-md-element="459f8d5d-c980-4591-8813-b6f735db1151" data-md-kind="Objecttype">
<h5>Rietland</h5>

<table style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#Rietland</td>
</tr>
<tr data-md-field="naam">
<th>Naam</th>
<td>Rietland</td>
</tr>
<tr data-md-field="herkomst" data-md-detail>
<th>Herkomst</th>
<td>EMSO</td>
</tr>
<tr data-md-field="definitie" data-md-definition>
<th>Definitie</th>
<td>Terrein overwegend begroeid met rietvegetatie.</td>
</tr>
<tr data-md-field="herkomstDefinitie" data-md-detail>
<th>Herkomst definitie</th>
<td>EMSO</td>
</tr>
<tr data-md-field="toelichting">
<th>Toelichting</th>
<td>Het reëel object Rietland is opgenomen om de specifieke combinatie van water en kenmerkende begroeiing weer te geven ten behoeve van navigatie en toegankelijkheid. Deze gebieden kenmerken zich door een heel eigen verschijningsvorm, waarbinnen de begroeiing plaatselijk en tijdelijk kan veranderen, maar waar onderhoud gericht is op behoud van de typische verschijningsvorm van rietland.</td>
</tr>
<tr data-md-field="begrip">
<th>Begrip</th>
<td>
<a href="https://definities.geostandaarden.nl/ibro/id/begrip/rietland">https://definities.geostandaarden.nl/ibro/id/begrip/rietland</a></td>
</tr>
<tr data-md-field="populatie">
<th>Populatie</th>
<td>Het betreft hier de bestaande populatie rietland zoals deze is opgenomen in de basisregistratie grootschalige topografie.</td>
</tr>
<tr data-md-field="datumOpname" data-md-detail>
<th>Datum opname</th>
<td>2025-06-30</td>
</tr>
<tbody>
</tbody>
</table>

<section class="notoc">
<h5>Details generalisaties van Rietland</h5>
<table id="informatiemodel_imibro_conceptueel_domein_groen_objecttype_rietland_generalisatie_begroeiing" data-md-element="2d586e88-dfc8-4c31-b47a-06d37fdf9395" data-md-kind="Generalisatie" style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#Rietland.generalisatie-Begroeiing</td>
</tr>
<tr data-md-field="subtype">
<th>Subtype</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_groen_objecttype_rietland" data-md-ref="459f8d5d-c980-4591-8813-b6f735db1151">Rietland</a>
</td>
</tr>
<tr data-md-field="supertype">
<th>Supertype</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_groen_objecttype_begroeiing" data-md-ref="7d98d80f-e4aa-444b-82e4-141bcb8dde27">Begroeiing</a>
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
<h5>Overzicht relaties van Rietland</h5>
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
Rietland <a class="link" href="#informatiemodel_imibro_conceptueel_domein_groen_objecttype_rietland_generalisatie_begroeiing" data-md-ref="2d586e88-dfc8-4c31-b47a-06d37fdf9395">is specialisatie van</a>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_groen_objecttype_begroeiing" data-md-ref="7d98d80f-e4aa-444b-82e4-141bcb8dde27">Begroeiing</a>
</td>
<td>
Planten die op natuurlijke wijze zijn ontstaan of door mensen zijn aangeplant.</td>
</tr>
</tbody>
</table>
</section>

</section>

<section id="informatiemodel_imibro_conceptueel_domein_groen_objecttype_heide" data-md-element="daee9edd-e2da-44f1-bf10-f30574771a81" data-md-kind="Objecttype">
<h5>Heide</h5>

<table style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#Heide</td>
</tr>
<tr data-md-field="naam">
<th>Naam</th>
<td>Heide</td>
</tr>
<tr data-md-field="herkomst" data-md-detail>
<th>Herkomst</th>
<td>EMSO</td>
</tr>
<tr data-md-field="definitie" data-md-definition>
<th>Definitie</th>
<td>Terrein begroeid met heide en heideachtige vegetaties.</td>
</tr>
<tr data-md-field="herkomstDefinitie" data-md-detail>
<th>Herkomst definitie</th>
<td>EMSO</td>
</tr>
<tr data-md-field="toelichting">
<th>Toelichting</th>
<td>Het reëel object Heide is opgenomen om de kenmerkende begroeiing weer te geven ten behoeve van navigatie en toegankelijkheid. Deze gebieden kenmerken zich door een heel eigen verschijningsvorm, waarbinnen de begroeiing plaatselijk en tijdelijk kan veranderen, maar waar onderhoud gericht is op behoud van de typische verschijningsvorm van heide.</td>
</tr>
<tr data-md-field="begrip">
<th>Begrip</th>
<td>
<a href="https://definities.geostandaarden.nl/ibro/id/begrip/heide">https://definities.geostandaarden.nl/ibro/id/begrip/heide</a></td>
</tr>
<tr data-md-field="populatie">
<th>Populatie</th>
<td>Het betreft hier de bestaande populatie heide zoals deze is opgenomen in de basisregistratie grootschalige topografie.</td>
</tr>
<tr data-md-field="datumOpname" data-md-detail>
<th>Datum opname</th>
<td>2025-06-30</td>
</tr>
<tbody>
</tbody>
</table>

<section class="notoc">
<h5>Details generalisaties van Heide</h5>
<table id="informatiemodel_imibro_conceptueel_domein_groen_objecttype_heide_generalisatie_begroeiing" data-md-element="b9014286-661f-499b-a046-263bb14e2906" data-md-kind="Generalisatie" style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#Heide.generalisatie-Begroeiing</td>
</tr>
<tr data-md-field="subtype">
<th>Subtype</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_groen_objecttype_heide" data-md-ref="daee9edd-e2da-44f1-bf10-f30574771a81">Heide</a>
</td>
</tr>
<tr data-md-field="supertype">
<th>Supertype</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_groen_objecttype_begroeiing" data-md-ref="7d98d80f-e4aa-444b-82e4-141bcb8dde27">Begroeiing</a>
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
<h5>Overzicht relaties van Heide</h5>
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
Heide <a class="link" href="#informatiemodel_imibro_conceptueel_domein_groen_objecttype_heide_generalisatie_begroeiing" data-md-ref="b9014286-661f-499b-a046-263bb14e2906">is specialisatie van</a>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_groen_objecttype_begroeiing" data-md-ref="7d98d80f-e4aa-444b-82e4-141bcb8dde27">Begroeiing</a>
</td>
<td>
Planten die op natuurlijke wijze zijn ontstaan of door mensen zijn aangeplant.</td>
</tr>
</tbody>
</table>
</section>

</section>

<section id="informatiemodel_imibro_conceptueel_domein_groen_objecttype_haag" data-md-element="64a4f701-0595-4a26-8057-ebd9413414c1" data-md-kind="Objecttype">
<h5>Haag</h5>

<table style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#Haag</td>
</tr>
<tr data-md-field="naam">
<th>Naam</th>
<td>Haag</td>
</tr>
<tr data-md-field="herkomst" data-md-detail>
<th>Herkomst</th>
<td>IMBOR 2025</td>
</tr>
<tr data-md-field="definitie" data-md-definition>
<th>Definitie</th>
<td>Gesloten lijnvormige beplanting, waarvan de hoogte en breedte door middel van knippen in stand wordt gehouden.</td>
</tr>
<tr data-md-field="herkomstDefinitie" data-md-detail>
<th>Herkomst definitie</th>
<td>IMBOR 2025</td>
</tr>
<tr data-md-field="begrip">
<th>Begrip</th>
<td>
<a href="https://definities.geostandaarden.nl/ibro/id/begrip/haag">https://definities.geostandaarden.nl/ibro/id/begrip/haag</a></td>
</tr>
<tr data-md-field="populatie">
<th>Populatie</th>
<td>Het betreft hier de bestaande populatie fysiek voorkomen haag zoals deze is opgenomen in de basisregistratie grootschalige topografie. En de heg, haag zoals deze is opgenomen in de basisregistratie topografie.</td>
</tr>
<tr data-md-field="datumOpname" data-md-detail>
<th>Datum opname</th>
<td>2025-06-30</td>
</tr>
<tbody>
</tbody>
</table>

<section class="notoc">
<h5>Details generalisaties van Haag</h5>
<table id="informatiemodel_imibro_conceptueel_domein_groen_objecttype_haag_generalisatie_begroeiing" data-md-element="4521c03e-1fc2-4c44-a064-6a1ca909a4b8" data-md-kind="Generalisatie" style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#Haag.generalisatie-Begroeiing</td>
</tr>
<tr data-md-field="subtype">
<th>Subtype</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_groen_objecttype_haag" data-md-ref="64a4f701-0595-4a26-8057-ebd9413414c1">Haag</a>
</td>
</tr>
<tr data-md-field="supertype">
<th>Supertype</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_groen_objecttype_begroeiing" data-md-ref="7d98d80f-e4aa-444b-82e4-141bcb8dde27">Begroeiing</a>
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
<h5>Overzicht relaties van Haag</h5>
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
Haag <a class="link" href="#informatiemodel_imibro_conceptueel_domein_groen_objecttype_haag_generalisatie_begroeiing" data-md-ref="4521c03e-1fc2-4c44-a064-6a1ca909a4b8">is specialisatie van</a>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_groen_objecttype_begroeiing" data-md-ref="7d98d80f-e4aa-444b-82e4-141bcb8dde27">Begroeiing</a>
</td>
<td>
Planten die op natuurlijke wijze zijn ontstaan of door mensen zijn aangeplant.</td>
</tr>
</tbody>
</table>
</section>

</section>
</section>
