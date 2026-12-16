<h2 id="informatiemodel_imibro_conceptueel_domein_registratieve_ruimten" data-md-element="da9d7fc0-7a08-44af-a5a1-471521c8482d" data-md-kind="Domein">Domein Registratieve ruimten</h2>

<figure data-md-diagram="0ec0d8f2-0568-3061-8496-e261f7bc8d97">
<div data-include="data/model/registratieve-ruimten/package-view.svg" data-include-format="html"><img src="data/model/registratieve-ruimten/package-view.png" alt="Domein Registratieve ruimten" loading="lazy"></div>
<figcaption>Domein Registratieve ruimten</figcaption>
</figure>

### Objecttypen

<section id="informatiemodel_imibro_conceptueel_domein_registratieve_ruimten_objecttype_woonplaats" data-md-element="ded439d9-defe-4940-8ae8-c02aa29c19b4" data-md-kind="Objecttype">
<h4>Woonplaats</h4>

<table style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#Woonplaats</td>
</tr>
<tr data-md-field="naam">
<th>Naam</th>
<td>Woonplaats</td>
</tr>
<tr data-md-field="herkomst" data-md-detail>
<th>Herkomst</th>
<td>EMSO</td>
</tr>
<tr data-md-field="definitie" data-md-definition>
<th>Definitie</th>
<td>Door het bevoegde gemeentelijke orgaan als zodanig aangewezen en van een naam voorzien gedeelte van het grondgebied van de gemeente.</td>
</tr>
<tr data-md-field="herkomstDefinitie" data-md-detail>
<th>Herkomst definitie</th>
<td>Artikel 1 Wet basisregistratie adressen en gebouwen</td>
</tr>
<tr data-md-field="toelichting">
<th>Toelichting</th>
<td>Een woonplaats valt altijd volledig binnen een gemeente. De geometrie van alle woonplaatsen moeten het Europese deel van het grondgebied van Nederland op land volledig bedekken. Woonplaatsen mogen niet overlappen.</td>
</tr>
<tr data-md-field="begrip">
<th>Begrip</th>
<td>
<a href="https://definities.geostandaarden.nl/ibro/id/begrip/woonplaats">https://definities.geostandaarden.nl/ibro/id/begrip/woonplaats</a></td>
</tr>
<tr data-md-field="populatie">
<th>Populatie</th>
<td>Het betreft hier de bestaande populatie zoals opgenomen in de basisregistratie adressen en gebouwen.</td>
</tr>
<tr data-md-field="datumOpname" data-md-detail>
<th>Datum opname</th>
<td>2025-06-30</td>
</tr>
<tbody>
</tbody>
</table>

<section class="notoc">
<h5>Details generalisaties van Woonplaats</h5>
<table id="informatiemodel_imibro_conceptueel_domein_registratieve_ruimten_objecttype_woonplaats_generalisatie_registratieve_ruimte" data-md-element="94e1c067-1a00-4acf-a6a2-3928efdf7ac7" data-md-kind="Generalisatie" style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#Woonplaats.generalisatie-RegistratieveRuimte</td>
</tr>
<tr data-md-field="subtype">
<th>Subtype</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_registratieve_ruimten_objecttype_woonplaats" data-md-ref="ded439d9-defe-4940-8ae8-c02aa29c19b4">Woonplaats</a>
</td>
</tr>
<tr data-md-field="supertype">
<th>Supertype</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_kern_objecttype_registratieve_ruimte" data-md-ref="9899a2ae-bc29-4580-b22a-f8f63bf53d83">RegistratieveRuimte</a>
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
<h5>Overzicht attribuutsoorten van Woonplaats</h5>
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
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_registratieve_ruimten_objecttype_woonplaats_attribuutsoort_formele_naam" data-md-ref="b386bed5-a5e2-44e4-b6e1-0feddbe08d44">formeleNaam</a>
</td>
<td>
Naam van een object zoals formeel benoemd.</td>
<td>
<a class="external-link" href="https://docs.geostandaarden.nl/mim/mim/#primitief-datatype-1"> CharacterString</a>
</td>
<td>
1</td>
</tr>
<tr>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_registratieve_ruimten_objecttype_woonplaats_attribuutsoort_alternatieve_naam" data-md-ref="9498f05c-3fc0-4dc7-a4a1-6e9799d1c504">alternatieveNaam</a>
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
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_registratieve_ruimten_objecttype_woonplaats_attribuutsoort_geometrie" data-md-ref="a87a24ea-6b0d-4f40-b8cf-1451368f05c8">geometrie</a>
</td>
<td>
Geometrische representatie van een object.</td>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_kern_keuze_datatype__vlak_of_multivlak" data-md-ref="526d67b6-eab8-4cbc-9272-e7a10be4512d">VlakOfMultivlak</a>
</td>
<td>
1</td>
</tr>
</tbody>
</table>
</section>

<section class="notoc">
<h5>Overzicht relaties van Woonplaats</h5>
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
Woonplaats <a class="link" href="#informatiemodel_imibro_conceptueel_domein_registratieve_ruimten_objecttype_woonplaats_relatiesoort_ligt_in" data-md-ref="546cb34e-d9d0-406c-a97b-609ca3c6104b">ligtIn</a>
<a class="link" href="#informatiemodel_cim_bg_domein_bestuurlijk_gebied_objecttype_gemeentegebied" data-md-ref="dafddbaf-9e2a-4eda-88f7-9fae3a47362f">Gemeentegebied (Informatiemodel Samenhangende Objecten - Bestuurlijke gebieden)</a>
[ 1 ]
</td>
<td>
Object waarin dit object ligt.
</td>
</tr>
<tr>
<td>
Woonplaats <a class="link" href="#informatiemodel_imibro_conceptueel_domein_registratieve_ruimten_objecttype_woonplaats_generalisatie_registratieve_ruimte" data-md-ref="94e1c067-1a00-4acf-a6a2-3928efdf7ac7">is specialisatie van</a>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_kern_objecttype_registratieve_ruimte" data-md-ref="9899a2ae-bc29-4580-b22a-f8f63bf53d83">RegistratieveRuimte</a>
</td>
<td>
Op basis van wet- of regelgeving afgebakende ruimte die als eenheid geldt van politiek-bestuurlijke verantwoordelijkheid of voor bedrijfsvoering.</td>
</tr>
</tbody>
</table>
</section>

<section class="notoc">
<h5>Details attribuutsoorten van Woonplaats</h5>
<section class="notoc" id="informatiemodel_imibro_conceptueel_domein_registratieve_ruimten_objecttype_woonplaats_attribuutsoort_formele_naam" data-md-element="b386bed5-a5e2-44e4-b6e1-0feddbe08d44" data-md-kind="Attribuutsoort">
<h6>formeleNaam</h6>
<p><strong>Attribuutsoort formeleNaam van <a class="link" href="#informatiemodel_imibro_conceptueel_domein_registratieve_ruimten_objecttype_woonplaats" data-md-ref="ded439d9-defe-4940-8ae8-c02aa29c19b4">Woonplaats</a></strong></p><table style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#formeleNaam</td>
</tr>
<tr data-md-field="naam">
<th>Naam</th>
<td>formeleNaam</td>
</tr>
<tr data-md-field="alias">
<th>Alias</th>
<td>formele naam</td>
</tr>
<tr data-md-field="herkomst" data-md-detail>
<th>Herkomst</th>
<td>EMSO</td>
</tr>
<tr data-md-field="definitie" data-md-definition>
<th>Definitie</th>
<td>Naam van een object zoals formeel benoemd.</td>
</tr>
<tr data-md-field="herkomstDefinitie" data-md-detail>
<th>Herkomst definitie</th>
<td>EMSO</td>
</tr>
<tr data-md-field="toelichting">
<th>Toelichting</th>
<td>Benaming van een door het gemeentebestuur aangewezen woonplaats.</td>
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
<section class="notoc" id="informatiemodel_imibro_conceptueel_domein_registratieve_ruimten_objecttype_woonplaats_attribuutsoort_alternatieve_naam" data-md-element="9498f05c-3fc0-4dc7-a4a1-6e9799d1c504" data-md-kind="Attribuutsoort">
<h6>alternatieveNaam</h6>
<p><strong>Attribuutsoort alternatieveNaam van <a class="link" href="#informatiemodel_imibro_conceptueel_domein_registratieve_ruimten_objecttype_woonplaats" data-md-ref="ded439d9-defe-4940-8ae8-c02aa29c19b4">Woonplaats</a></strong></p><table style="width: 100%">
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
<td>Alternatieve benaming van een woonplaats zoals deze bekend staat in het Fries (bij een formele benaming in het Nederlands) of in het Nederlands (bij een formele benaming in het Fries).</td>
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
<section class="notoc" id="informatiemodel_imibro_conceptueel_domein_registratieve_ruimten_objecttype_woonplaats_attribuutsoort_geometrie" data-md-element="a87a24ea-6b0d-4f40-b8cf-1451368f05c8" data-md-kind="Attribuutsoort">
<h6>geometrie</h6>
<p><strong>Attribuutsoort geometrie van <a class="link" href="#informatiemodel_imibro_conceptueel_domein_registratieve_ruimten_objecttype_woonplaats" data-md-ref="ded439d9-defe-4940-8ae8-c02aa29c19b4">Woonplaats</a></strong></p><table style="width: 100%">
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
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_kern_keuze_datatype__vlak_of_multivlak" data-md-ref="526d67b6-eab8-4cbc-9272-e7a10be4512d">VlakOfMultivlak</a>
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
<h5>Details Relatiesoorten van Woonplaats</h5>
<section class="notoc" id="informatiemodel_imibro_conceptueel_domein_registratieve_ruimten_objecttype_woonplaats_relatiesoort_ligt_in" data-md-element="546cb34e-d9d0-406c-a97b-609ca3c6104b" data-md-kind="Relatiesoort">
<h6>ligtIn</h6>
<p><strong>Relatiesoort ligtIn van <a class="link" href="#informatiemodel_imibro_conceptueel_domein_registratieve_ruimten_objecttype_woonplaats" data-md-ref="ded439d9-defe-4940-8ae8-c02aa29c19b4">Woonplaats</a></strong></p><table style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#ligtIn</td>
</tr>
<tr data-md-field="naam">
<th>Naam</th>
<td>ligtIn</td>
</tr>
<tr data-md-field="alias">
<th>Alias</th>
<td>ligt in</td>
</tr>
<tr data-md-field="herkomst" data-md-detail>
<th>Herkomst</th>
<td>EMSO</td>
</tr>
<tr data-md-field="definitie" data-md-definition>
<th>Definitie</th>
<td>Object waarin dit object ligt.
</td>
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
<td>1</td>
</tr>
<tr data-md-field="kardinaliteitRelatieBron">
<th>Kardinaliteit relatie bron</th>
<td>1..*</td>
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
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_registratieve_ruimten_objecttype_woonplaats" data-md-ref="ded439d9-defe-4940-8ae8-c02aa29c19b4">Woonplaats</a>
</td>
</tr>
<tr data-md-field="doel">
<th>Doel</th>
<td>
<a class="link" href="#informatiemodel_cim_bg_domein_bestuurlijk_gebied_objecttype_gemeentegebied" data-md-ref="dafddbaf-9e2a-4eda-88f7-9fae3a47362f">Gemeentegebied (Informatiemodel Samenhangende Objecten - Bestuurlijke gebieden)</a>
</td>
</tr>
<tbody>
</tbody>
</table>
</section>
</section>

</section>

<section id="informatiemodel_imibro_conceptueel_domein_registratieve_ruimten_objecttype_wijk" data-md-element="3f32d250-61a2-4c84-9039-47d56dc03c48" data-md-kind="Objecttype">
<h4>Wijk</h4>

<table style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#Wijk</td>
</tr>
<tr data-md-field="naam">
<th>Naam</th>
<td>Wijk</td>
</tr>
<tr data-md-field="herkomst" data-md-detail>
<th>Herkomst</th>
<td>EMSO</td>
</tr>
<tr data-md-field="definitie" data-md-definition>
<th>Definitie</th>
<td>Aaneengesloten gedeelte van het grondgebied van een gemeente, waarvan de grenzen zo veel mogelijk zijn gebaseerd op sociaalgeografische kenmerken.</td>
</tr>
<tr data-md-field="herkomstDefinitie" data-md-detail>
<th>Herkomst definitie</th>
<td>GFO Basisgegevens</td>
</tr>
<tr data-md-field="toelichting">
<th>Toelichting</th>
<td>Een wijk valt altijd volledig binnen een gemeente. De geometrie van alle wijken moeten het Europese deel van het grondgebied van Nederland op land volledig bedekken. Wijken mogen niet overlappen.</td>
</tr>
<tr data-md-field="begrip">
<th>Begrip</th>
<td>
<a href="https://definities.geostandaarden.nl/ibro/id/begrip/wijk">https://definities.geostandaarden.nl/ibro/id/begrip/wijk</a></td>
</tr>
<tr data-md-field="populatie">
<th>Populatie</th>
<td>Wijken zijn op dit moment nog geen onderdeel van een basisregistratie. Wel zijn ze onderdeel van het optionele deel van IMGeo en hebben alle gemeenten (in overleg met het CBS) wijken vastgesteld. Deze zijn landelijk opgenomen in de WBI (wijk- en buurtindeling) die momenteel wordt beheerd door het CBS. Door de opname van wijken in de objectenregistratie ontstaat een formele vastlegging van wijken.</td>
</tr>
<tr data-md-field="datumOpname" data-md-detail>
<th>Datum opname</th>
<td>2025-06-30</td>
</tr>
<tbody>
</tbody>
</table>

<section class="notoc">
<h5>Details generalisaties van Wijk</h5>
<table id="informatiemodel_imibro_conceptueel_domein_registratieve_ruimten_objecttype_wijk_generalisatie_registratieve_ruimte" data-md-element="8ecfdcb7-3fa5-414e-948f-04c0a88cceb4" data-md-kind="Generalisatie" style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#Wijk.generalisatie-RegistratieveRuimte</td>
</tr>
<tr data-md-field="subtype">
<th>Subtype</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_registratieve_ruimten_objecttype_wijk" data-md-ref="3f32d250-61a2-4c84-9039-47d56dc03c48">Wijk</a>
</td>
</tr>
<tr data-md-field="supertype">
<th>Supertype</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_kern_objecttype_registratieve_ruimte" data-md-ref="9899a2ae-bc29-4580-b22a-f8f63bf53d83">RegistratieveRuimte</a>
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
<h5>Overzicht attribuutsoorten van Wijk</h5>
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
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_registratieve_ruimten_objecttype_wijk_attribuutsoort_wijkcode" data-md-ref="e8a2e5ee-7dac-4eb5-b98e-8002068f1448">wijkcode</a>
</td>
<td>
Codering van een wijk zoals deze door het CBS wordt gebruikt.</td>
<td>
<a class="external-link" href="https://docs.geostandaarden.nl/mim/mim/#primitief-datatype-1"> CharacterString</a>
</td>
<td>
1</td>
</tr>
<tr>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_registratieve_ruimten_objecttype_wijk_attribuutsoort_wijknaam" data-md-ref="08ccd697-54e4-43d7-a332-063e8409c7dc">wijknaam</a>
</td>
<td>
Naam die aan een wijk is toegekend in een daartoe strekkend formeel gemeentelijk besluit.</td>
<td>
<a class="external-link" href="https://docs.geostandaarden.nl/mim/mim/#primitief-datatype-1"> CharacterString</a>
</td>
<td>
1</td>
</tr>
<tr>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_registratieve_ruimten_objecttype_wijk_attribuutsoort_geometrie" data-md-ref="4c47c4ec-1985-4e9d-8284-1dd2cb3db167">geometrie</a>
</td>
<td>
Geometrische representatie van een object.</td>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_kern_keuze_datatype__vlak_of_multivlak" data-md-ref="526d67b6-eab8-4cbc-9272-e7a10be4512d">VlakOfMultivlak</a>
</td>
<td>
1</td>
</tr>
</tbody>
</table>
</section>

<section class="notoc">
<h5>Overzicht relaties van Wijk</h5>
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
Wijk <a class="link" href="#informatiemodel_imibro_conceptueel_domein_registratieve_ruimten_objecttype_wijk_relatiesoort_ligt_in" data-md-ref="94e6f63f-02a3-4ba3-ba4f-021949687862">ligtIn</a>
<a class="link" href="#informatiemodel_cim_bg_domein_bestuurlijk_gebied_objecttype_gemeentegebied" data-md-ref="dafddbaf-9e2a-4eda-88f7-9fae3a47362f">Gemeentegebied (Informatiemodel Samenhangende Objecten - Bestuurlijke gebieden)</a>
[ 1 ]
</td>
<td>
Object waarin dit object ligt.</td>
</tr>
<tr>
<td>
Wijk <a class="link" href="#informatiemodel_imibro_conceptueel_domein_registratieve_ruimten_objecttype_wijk_generalisatie_registratieve_ruimte" data-md-ref="8ecfdcb7-3fa5-414e-948f-04c0a88cceb4">is specialisatie van</a>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_kern_objecttype_registratieve_ruimte" data-md-ref="9899a2ae-bc29-4580-b22a-f8f63bf53d83">RegistratieveRuimte</a>
</td>
<td>
Op basis van wet- of regelgeving afgebakende ruimte die als eenheid geldt van politiek-bestuurlijke verantwoordelijkheid of voor bedrijfsvoering.</td>
</tr>
</tbody>
</table>
</section>

<section class="notoc">
<h5>Details attribuutsoorten van Wijk</h5>
<section class="notoc" id="informatiemodel_imibro_conceptueel_domein_registratieve_ruimten_objecttype_wijk_attribuutsoort_wijkcode" data-md-element="e8a2e5ee-7dac-4eb5-b98e-8002068f1448" data-md-kind="Attribuutsoort">
<h6>wijkcode</h6>
<p><strong>Attribuutsoort wijkcode van <a class="link" href="#informatiemodel_imibro_conceptueel_domein_registratieve_ruimten_objecttype_wijk" data-md-ref="3f32d250-61a2-4c84-9039-47d56dc03c48">Wijk</a></strong></p><table style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#wijkcode</td>
</tr>
<tr data-md-field="naam">
<th>Naam</th>
<td>wijkcode</td>
</tr>
<tr data-md-field="herkomst" data-md-detail>
<th>Herkomst</th>
<td>EMSO</td>
</tr>
<tr data-md-field="definitie" data-md-definition>
<th>Definitie</th>
<td>Codering van een wijk zoals deze door het CBS wordt gebruikt.</td>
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
<section class="notoc" id="informatiemodel_imibro_conceptueel_domein_registratieve_ruimten_objecttype_wijk_attribuutsoort_wijknaam" data-md-element="08ccd697-54e4-43d7-a332-063e8409c7dc" data-md-kind="Attribuutsoort">
<h6>wijknaam</h6>
<p><strong>Attribuutsoort wijknaam van <a class="link" href="#informatiemodel_imibro_conceptueel_domein_registratieve_ruimten_objecttype_wijk" data-md-ref="3f32d250-61a2-4c84-9039-47d56dc03c48">Wijk</a></strong></p><table style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#wijknaam</td>
</tr>
<tr data-md-field="naam">
<th>Naam</th>
<td>wijknaam</td>
</tr>
<tr data-md-field="herkomst" data-md-detail>
<th>Herkomst</th>
<td>EMSO</td>
</tr>
<tr data-md-field="definitie" data-md-definition>
<th>Definitie</th>
<td>Naam die aan een wijk is toegekend in een daartoe strekkend formeel gemeentelijk besluit.</td>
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
<section class="notoc" id="informatiemodel_imibro_conceptueel_domein_registratieve_ruimten_objecttype_wijk_attribuutsoort_geometrie" data-md-element="4c47c4ec-1985-4e9d-8284-1dd2cb3db167" data-md-kind="Attribuutsoort">
<h6>geometrie</h6>
<p><strong>Attribuutsoort geometrie van <a class="link" href="#informatiemodel_imibro_conceptueel_domein_registratieve_ruimten_objecttype_wijk" data-md-ref="3f32d250-61a2-4c84-9039-47d56dc03c48">Wijk</a></strong></p><table style="width: 100%">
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
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_kern_keuze_datatype__vlak_of_multivlak" data-md-ref="526d67b6-eab8-4cbc-9272-e7a10be4512d">VlakOfMultivlak</a>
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
<h5>Details Relatiesoorten van Wijk</h5>
<section class="notoc" id="informatiemodel_imibro_conceptueel_domein_registratieve_ruimten_objecttype_wijk_relatiesoort_ligt_in" data-md-element="94e6f63f-02a3-4ba3-ba4f-021949687862" data-md-kind="Relatiesoort">
<h6>ligtIn</h6>
<p><strong>Relatiesoort ligtIn van <a class="link" href="#informatiemodel_imibro_conceptueel_domein_registratieve_ruimten_objecttype_wijk" data-md-ref="3f32d250-61a2-4c84-9039-47d56dc03c48">Wijk</a></strong></p><table style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#ligtIn</td>
</tr>
<tr data-md-field="naam">
<th>Naam</th>
<td>ligtIn</td>
</tr>
<tr data-md-field="alias">
<th>Alias</th>
<td>ligt in</td>
</tr>
<tr data-md-field="herkomst" data-md-detail>
<th>Herkomst</th>
<td>EMSO</td>
</tr>
<tr data-md-field="definitie" data-md-definition>
<th>Definitie</th>
<td>Object waarin dit object ligt.</td>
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
<td>1</td>
</tr>
<tr data-md-field="kardinaliteitRelatieBron">
<th>Kardinaliteit relatie bron</th>
<td>1..*</td>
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
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_registratieve_ruimten_objecttype_wijk" data-md-ref="3f32d250-61a2-4c84-9039-47d56dc03c48">Wijk</a>
</td>
</tr>
<tr data-md-field="doel">
<th>Doel</th>
<td>
<a class="link" href="#informatiemodel_cim_bg_domein_bestuurlijk_gebied_objecttype_gemeentegebied" data-md-ref="dafddbaf-9e2a-4eda-88f7-9fae3a47362f">Gemeentegebied (Informatiemodel Samenhangende Objecten - Bestuurlijke gebieden)</a>
</td>
</tr>
<tbody>
</tbody>
</table>
</section>
</section>

</section>

<section id="informatiemodel_imibro_conceptueel_domein_registratieve_ruimten_objecttype_buurt" data-md-element="455e4a45-4c8b-4967-9354-4c708e96e12c" data-md-kind="Objecttype">
<h4>Buurt</h4>

<table style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#Buurt</td>
</tr>
<tr data-md-field="naam">
<th>Naam</th>
<td>Buurt</td>
</tr>
<tr data-md-field="herkomst" data-md-detail>
<th>Herkomst</th>
<td>EMSO</td>
</tr>
<tr data-md-field="definitie" data-md-definition>
<th>Definitie</th>
<td>Aaneengesloten gedeelte van een wijk, waarvan de grenzen zo veel mogelijk gebaseerd zijn op topografische elementen.</td>
</tr>
<tr data-md-field="herkomstDefinitie" data-md-detail>
<th>Herkomst definitie</th>
<td>GFO Basisgegevens</td>
</tr>
<tr data-md-field="toelichting">
<th>Toelichting</th>
<td>Een buurt valt altijd volledig binnen een wijk. De geometrie van alle buurten moeten het Europese deel van het grondgebied van Nederland op land volledig bedekken. Buurten mogen niet overlappen.</td>
</tr>
<tr data-md-field="begrip">
<th>Begrip</th>
<td>
<a href="https://definities.geostandaarden.nl/ibro/id/begrip/buurt">https://definities.geostandaarden.nl/ibro/id/begrip/buurt</a></td>
</tr>
<tr data-md-field="populatie">
<th>Populatie</th>
<td>Buurten zijn op dit moment nog geen onderdeel van een basisregistratie. Wel zijn ze onderdeel van het optionele deel van IMGeo en hebben alle gemeenten (in overleg met het CBS) buurten vastgesteld. Deze zijn landelijk opgenomen in de WBI (wijk- en buurtindeling) die momenteel wordt beheerd door het CBS. Door de opname van buurten in de objectenregistratie ontstaat een formele vastlegging van buurten.</td>
</tr>
<tr data-md-field="datumOpname" data-md-detail>
<th>Datum opname</th>
<td>2025-06-30</td>
</tr>
<tbody>
</tbody>
</table>

<section class="notoc">
<h5>Details generalisaties van Buurt</h5>
<table id="informatiemodel_imibro_conceptueel_domein_registratieve_ruimten_objecttype_buurt_generalisatie_registratieve_ruimte" data-md-element="4c0c9f8b-0d1b-4133-bf55-e64ce842b664" data-md-kind="Generalisatie" style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#Buurt.generalisatie-RegistratieveRuimte</td>
</tr>
<tr data-md-field="subtype">
<th>Subtype</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_registratieve_ruimten_objecttype_buurt" data-md-ref="455e4a45-4c8b-4967-9354-4c708e96e12c">Buurt</a>
</td>
</tr>
<tr data-md-field="supertype">
<th>Supertype</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_kern_objecttype_registratieve_ruimte" data-md-ref="9899a2ae-bc29-4580-b22a-f8f63bf53d83">RegistratieveRuimte</a>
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
<h5>Overzicht attribuutsoorten van Buurt</h5>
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
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_registratieve_ruimten_objecttype_buurt_attribuutsoort_buurtcode" data-md-ref="bec7fdd4-67e7-4668-9aac-d0ce42306d6a">buurtcode</a>
</td>
<td>
Codering van een buurt zoals deze door het CBS wordt gebruikt.</td>
<td>
<a class="external-link" href="https://docs.geostandaarden.nl/mim/mim/#primitief-datatype-1"> CharacterString</a>
</td>
<td>
1</td>
</tr>
<tr>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_registratieve_ruimten_objecttype_buurt_attribuutsoort_buurtnaam" data-md-ref="edf06048-7b47-4c45-aa41-cfda1a520a23">buurtnaam</a>
</td>
<td>
Naam die aan een buurt is toegekend in een daartoe strekkend formeel gemeentelijk besluit.</td>
<td>
<a class="external-link" href="https://docs.geostandaarden.nl/mim/mim/#primitief-datatype-1"> CharacterString</a>
</td>
<td>
1</td>
</tr>
<tr>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_registratieve_ruimten_objecttype_buurt_attribuutsoort_geometrie" data-md-ref="f8d072d7-6240-40e5-bbb0-b01ad86443ba">geometrie</a>
</td>
<td>
Geometrische representatie van een object.</td>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_kern_keuze_datatype__vlak_of_multivlak" data-md-ref="526d67b6-eab8-4cbc-9272-e7a10be4512d">VlakOfMultivlak</a>
</td>
<td>
1</td>
</tr>
</tbody>
</table>
</section>

<section class="notoc">
<h5>Overzicht relaties van Buurt</h5>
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
Buurt <a class="link" href="#informatiemodel_imibro_conceptueel_domein_registratieve_ruimten_objecttype_buurt_relatiesoort_ligt_in" data-md-ref="3d473156-ca5e-4fe0-97dc-68e12afe0361">ligtIn</a>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_registratieve_ruimten_objecttype_wijk" data-md-ref="3f32d250-61a2-4c84-9039-47d56dc03c48">Wijk</a>
[ 1 ]
</td>
<td>
Object waarin dit object ligt.</td>
</tr>
<tr>
<td>
Buurt <a class="link" href="#informatiemodel_imibro_conceptueel_domein_registratieve_ruimten_objecttype_buurt_generalisatie_registratieve_ruimte" data-md-ref="4c0c9f8b-0d1b-4133-bf55-e64ce842b664">is specialisatie van</a>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_kern_objecttype_registratieve_ruimte" data-md-ref="9899a2ae-bc29-4580-b22a-f8f63bf53d83">RegistratieveRuimte</a>
</td>
<td>
Op basis van wet- of regelgeving afgebakende ruimte die als eenheid geldt van politiek-bestuurlijke verantwoordelijkheid of voor bedrijfsvoering.</td>
</tr>
</tbody>
</table>
</section>

<section class="notoc">
<h5>Details attribuutsoorten van Buurt</h5>
<section class="notoc" id="informatiemodel_imibro_conceptueel_domein_registratieve_ruimten_objecttype_buurt_attribuutsoort_buurtcode" data-md-element="bec7fdd4-67e7-4668-9aac-d0ce42306d6a" data-md-kind="Attribuutsoort">
<h6>buurtcode</h6>
<p><strong>Attribuutsoort buurtcode van <a class="link" href="#informatiemodel_imibro_conceptueel_domein_registratieve_ruimten_objecttype_buurt" data-md-ref="455e4a45-4c8b-4967-9354-4c708e96e12c">Buurt</a></strong></p><table style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#buurtcode</td>
</tr>
<tr data-md-field="naam">
<th>Naam</th>
<td>buurtcode</td>
</tr>
<tr data-md-field="herkomst" data-md-detail>
<th>Herkomst</th>
<td>EMSO</td>
</tr>
<tr data-md-field="definitie" data-md-definition>
<th>Definitie</th>
<td>Codering van een buurt zoals deze door het CBS wordt gebruikt.</td>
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
<section class="notoc" id="informatiemodel_imibro_conceptueel_domein_registratieve_ruimten_objecttype_buurt_attribuutsoort_buurtnaam" data-md-element="edf06048-7b47-4c45-aa41-cfda1a520a23" data-md-kind="Attribuutsoort">
<h6>buurtnaam</h6>
<p><strong>Attribuutsoort buurtnaam van <a class="link" href="#informatiemodel_imibro_conceptueel_domein_registratieve_ruimten_objecttype_buurt" data-md-ref="455e4a45-4c8b-4967-9354-4c708e96e12c">Buurt</a></strong></p><table style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#buurtnaam</td>
</tr>
<tr data-md-field="naam">
<th>Naam</th>
<td>buurtnaam</td>
</tr>
<tr data-md-field="herkomst" data-md-detail>
<th>Herkomst</th>
<td>EMSO</td>
</tr>
<tr data-md-field="definitie" data-md-definition>
<th>Definitie</th>
<td>Naam die aan een buurt is toegekend in een daartoe strekkend formeel gemeentelijk besluit.</td>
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
<section class="notoc" id="informatiemodel_imibro_conceptueel_domein_registratieve_ruimten_objecttype_buurt_attribuutsoort_geometrie" data-md-element="f8d072d7-6240-40e5-bbb0-b01ad86443ba" data-md-kind="Attribuutsoort">
<h6>geometrie</h6>
<p><strong>Attribuutsoort geometrie van <a class="link" href="#informatiemodel_imibro_conceptueel_domein_registratieve_ruimten_objecttype_buurt" data-md-ref="455e4a45-4c8b-4967-9354-4c708e96e12c">Buurt</a></strong></p><table style="width: 100%">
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
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_kern_keuze_datatype__vlak_of_multivlak" data-md-ref="526d67b6-eab8-4cbc-9272-e7a10be4512d">VlakOfMultivlak</a>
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
<h5>Details Relatiesoorten van Buurt</h5>
<section class="notoc" id="informatiemodel_imibro_conceptueel_domein_registratieve_ruimten_objecttype_buurt_relatiesoort_ligt_in" data-md-element="3d473156-ca5e-4fe0-97dc-68e12afe0361" data-md-kind="Relatiesoort">
<h6>ligtIn</h6>
<p><strong>Relatiesoort ligtIn van <a class="link" href="#informatiemodel_imibro_conceptueel_domein_registratieve_ruimten_objecttype_buurt" data-md-ref="455e4a45-4c8b-4967-9354-4c708e96e12c">Buurt</a></strong></p><table style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#ligtIn</td>
</tr>
<tr data-md-field="naam">
<th>Naam</th>
<td>ligtIn</td>
</tr>
<tr data-md-field="alias">
<th>Alias</th>
<td>ligt in</td>
</tr>
<tr data-md-field="herkomst" data-md-detail>
<th>Herkomst</th>
<td>EMSO</td>
</tr>
<tr data-md-field="definitie" data-md-definition>
<th>Definitie</th>
<td>Object waarin dit object ligt.</td>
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
<td>1</td>
</tr>
<tr data-md-field="kardinaliteitRelatieBron">
<th>Kardinaliteit relatie bron</th>
<td>1..*</td>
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
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_registratieve_ruimten_objecttype_buurt" data-md-ref="455e4a45-4c8b-4967-9354-4c708e96e12c">Buurt</a>
</td>
</tr>
<tr data-md-field="doel">
<th>Doel</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_registratieve_ruimten_objecttype_wijk" data-md-ref="3f32d250-61a2-4c84-9039-47d56dc03c48">Wijk</a>
</td>
</tr>
<tbody>
</tbody>
</table>
</section>
</section>

</section>

<section id="informatiemodel_imibro_conceptueel_domein_registratieve_ruimten_objecttype_subbuurt" data-md-element="f3c74376-7e84-4a84-bcc9-a75ebefc8eaf" data-md-kind="Objecttype">
<h4>Subbuurt</h4>

<table style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#Subbuurt</td>
</tr>
<tr data-md-field="naam">
<th>Naam</th>
<td>Subbuurt</td>
</tr>
<tr data-md-field="herkomst" data-md-detail>
<th>Herkomst</th>
<td>Handboek Territoriale Indeling Rotterdam v8.0</td>
</tr>
<tr data-md-field="definitie" data-md-definition>
<th>Definitie</th>
<td>Een subbuurt is, zo mogelijk, een samenhangend sociaal geheel, omsloten door natuurlijke grenzen (zoals brede wegen en waterlopen). Samen vormen zij een Buurt.</td>
</tr>
<tr data-md-field="herkomstDefinitie" data-md-detail>
<th>Herkomst definitie</th>
<td>Handboek Territoriale Indeling Rotterdam v8.0</td>
</tr>
<tr data-md-field="begrip">
<th>Begrip</th>
<td>
<a href="https://definities.geostandaarden.nl/ibro/id/begrip/subbuurt">https://definities.geostandaarden.nl/ibro/id/begrip/subbuurt</a></td>
</tr>
<tr data-md-field="datumOpname" data-md-detail>
<th>Datum opname</th>
<td>2025-06-30</td>
</tr>
<tbody>
</tbody>
</table>

<section class="notoc">
<h5>Details generalisaties van Subbuurt</h5>
<table id="informatiemodel_imibro_conceptueel_domein_registratieve_ruimten_objecttype_subbuurt_generalisatie_registratieve_ruimte" data-md-element="7c4c4f31-bebd-406a-b3cd-eac0efe44899" data-md-kind="Generalisatie" style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#Subbuurt.generalisatie-RegistratieveRuimte</td>
</tr>
<tr data-md-field="subtype">
<th>Subtype</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_registratieve_ruimten_objecttype_subbuurt" data-md-ref="f3c74376-7e84-4a84-bcc9-a75ebefc8eaf">Subbuurt</a>
</td>
</tr>
<tr data-md-field="supertype">
<th>Supertype</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_kern_objecttype_registratieve_ruimte" data-md-ref="9899a2ae-bc29-4580-b22a-f8f63bf53d83">RegistratieveRuimte</a>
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
<h5>Overzicht attribuutsoorten van Subbuurt</h5>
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
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_registratieve_ruimten_objecttype_subbuurt_attribuutsoort_subbuurtcode" data-md-ref="e00b83f0-1b35-4344-96a5-e7058296aaa8">subbuurtcode</a>
</td>
<td>
Codering van een subbuurt.</td>
<td>
<a class="external-link" href="https://docs.geostandaarden.nl/mim/mim/#primitief-datatype-1"> CharacterString</a>
</td>
<td>
1</td>
</tr>
<tr>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_registratieve_ruimten_objecttype_subbuurt_attribuutsoort_subbuurtnaam" data-md-ref="f0d98bcb-6da5-4ae4-9689-7187309a89d2">subbuurtnaam</a>
</td>
<td>
Naam die aan een subbuurt is toegekend in een daartoe strekkend formeel gemeentelijk besluit.</td>
<td>
<a class="external-link" href="https://docs.geostandaarden.nl/mim/mim/#primitief-datatype-1"> CharacterString</a>
</td>
<td>
1</td>
</tr>
<tr>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_registratieve_ruimten_objecttype_subbuurt_attribuutsoort_geometrie" data-md-ref="340ba9f0-039f-4685-ae4e-a4a661583136">geometrie</a>
</td>
<td>
Geometrische representatie van een object.</td>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_kern_keuze_datatype__vlak_of_multivlak" data-md-ref="526d67b6-eab8-4cbc-9272-e7a10be4512d">VlakOfMultivlak</a>
</td>
<td>
1</td>
</tr>
</tbody>
</table>
</section>

<section class="notoc">
<h5>Overzicht relaties van Subbuurt</h5>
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
Subbuurt <a class="link" href="#informatiemodel_imibro_conceptueel_domein_registratieve_ruimten_objecttype_subbuurt_relatiesoort_ligt_in" data-md-ref="4eea8a44-09a0-4b01-bb25-69ecb097b77a">ligtIn</a>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_registratieve_ruimten_objecttype_buurt" data-md-ref="455e4a45-4c8b-4967-9354-4c708e96e12c">Buurt</a>
[ 1 ]
</td>
<td>
Object waarin dit object ligt.</td>
</tr>
<tr>
<td>
Subbuurt <a class="link" href="#informatiemodel_imibro_conceptueel_domein_registratieve_ruimten_objecttype_subbuurt_generalisatie_registratieve_ruimte" data-md-ref="7c4c4f31-bebd-406a-b3cd-eac0efe44899">is specialisatie van</a>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_kern_objecttype_registratieve_ruimte" data-md-ref="9899a2ae-bc29-4580-b22a-f8f63bf53d83">RegistratieveRuimte</a>
</td>
<td>
Op basis van wet- of regelgeving afgebakende ruimte die als eenheid geldt van politiek-bestuurlijke verantwoordelijkheid of voor bedrijfsvoering.</td>
</tr>
</tbody>
</table>
</section>

<section class="notoc">
<h5>Details attribuutsoorten van Subbuurt</h5>
<section class="notoc" id="informatiemodel_imibro_conceptueel_domein_registratieve_ruimten_objecttype_subbuurt_attribuutsoort_subbuurtcode" data-md-element="e00b83f0-1b35-4344-96a5-e7058296aaa8" data-md-kind="Attribuutsoort">
<h6>subbuurtcode</h6>
<p><strong>Attribuutsoort subbuurtcode van <a class="link" href="#informatiemodel_imibro_conceptueel_domein_registratieve_ruimten_objecttype_subbuurt" data-md-ref="f3c74376-7e84-4a84-bcc9-a75ebefc8eaf">Subbuurt</a></strong></p><table style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#subbuurtcode</td>
</tr>
<tr data-md-field="naam">
<th>Naam</th>
<td>subbuurtcode</td>
</tr>
<tr data-md-field="herkomst" data-md-detail>
<th>Herkomst</th>
<td>Handboek Territoriale Indeling Rotterdam v8.0</td>
</tr>
<tr data-md-field="definitie" data-md-definition>
<th>Definitie</th>
<td>Codering van een subbuurt.</td>
</tr>
<tr data-md-field="herkomstDefinitie" data-md-detail>
<th>Herkomst definitie</th>
<td>Handboek Territoriale Indeling Rotterdam v8.0</td>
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
<section class="notoc" id="informatiemodel_imibro_conceptueel_domein_registratieve_ruimten_objecttype_subbuurt_attribuutsoort_subbuurtnaam" data-md-element="f0d98bcb-6da5-4ae4-9689-7187309a89d2" data-md-kind="Attribuutsoort">
<h6>subbuurtnaam</h6>
<p><strong>Attribuutsoort subbuurtnaam van <a class="link" href="#informatiemodel_imibro_conceptueel_domein_registratieve_ruimten_objecttype_subbuurt" data-md-ref="f3c74376-7e84-4a84-bcc9-a75ebefc8eaf">Subbuurt</a></strong></p><table style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#subbuurtnaam</td>
</tr>
<tr data-md-field="naam">
<th>Naam</th>
<td>subbuurtnaam</td>
</tr>
<tr data-md-field="herkomst" data-md-detail>
<th>Herkomst</th>
<td>Handboek Territoriale Indeling Rotterdam v8.0</td>
</tr>
<tr data-md-field="definitie" data-md-definition>
<th>Definitie</th>
<td>Naam die aan een subbuurt is toegekend in een daartoe strekkend formeel gemeentelijk besluit.</td>
</tr>
<tr data-md-field="herkomstDefinitie" data-md-detail>
<th>Herkomst definitie</th>
<td>Handboek Territoriale Indeling Rotterdam v8.0</td>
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
<section class="notoc" id="informatiemodel_imibro_conceptueel_domein_registratieve_ruimten_objecttype_subbuurt_attribuutsoort_geometrie" data-md-element="340ba9f0-039f-4685-ae4e-a4a661583136" data-md-kind="Attribuutsoort">
<h6>geometrie</h6>
<p><strong>Attribuutsoort geometrie van <a class="link" href="#informatiemodel_imibro_conceptueel_domein_registratieve_ruimten_objecttype_subbuurt" data-md-ref="f3c74376-7e84-4a84-bcc9-a75ebefc8eaf">Subbuurt</a></strong></p><table style="width: 100%">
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
<td>Handboek Territoriale Indeling Rotterdam v8.0</td>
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
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_kern_keuze_datatype__vlak_of_multivlak" data-md-ref="526d67b6-eab8-4cbc-9272-e7a10be4512d">VlakOfMultivlak</a>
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
<h5>Details Relatiesoorten van Subbuurt</h5>
<section class="notoc" id="informatiemodel_imibro_conceptueel_domein_registratieve_ruimten_objecttype_subbuurt_relatiesoort_ligt_in" data-md-element="4eea8a44-09a0-4b01-bb25-69ecb097b77a" data-md-kind="Relatiesoort">
<h6>ligtIn</h6>
<p><strong>Relatiesoort ligtIn van <a class="link" href="#informatiemodel_imibro_conceptueel_domein_registratieve_ruimten_objecttype_subbuurt" data-md-ref="f3c74376-7e84-4a84-bcc9-a75ebefc8eaf">Subbuurt</a></strong></p><table style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#ligtIn</td>
</tr>
<tr data-md-field="naam">
<th>Naam</th>
<td>ligtIn</td>
</tr>
<tr data-md-field="alias">
<th>Alias</th>
<td>ligt in</td>
</tr>
<tr data-md-field="herkomst" data-md-detail>
<th>Herkomst</th>
<td>Handboek Territoriale Indeling Rotterdam v8.0</td>
</tr>
<tr data-md-field="definitie" data-md-definition>
<th>Definitie</th>
<td>Object waarin dit object ligt.</td>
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
<td>1</td>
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
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_registratieve_ruimten_objecttype_subbuurt" data-md-ref="f3c74376-7e84-4a84-bcc9-a75ebefc8eaf">Subbuurt</a>
</td>
</tr>
<tr data-md-field="doel">
<th>Doel</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_registratieve_ruimten_objecttype_buurt" data-md-ref="455e4a45-4c8b-4967-9354-4c708e96e12c">Buurt</a>
</td>
</tr>
<tbody>
</tbody>
</table>
</section>
</section>

</section>

<section id="informatiemodel_imibro_conceptueel_domein_registratieve_ruimten_objecttype_subbuurtdeel" data-md-element="6bd34cfe-0c01-4a65-a799-5f28c98b67ef" data-md-kind="Objecttype">
<h4>Subbuurtdeel</h4>

<table style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#Subbuurtdeel</td>
</tr>
<tr data-md-field="naam">
<th>Naam</th>
<td>Subbuurtdeel</td>
</tr>
<tr data-md-field="herkomst" data-md-detail>
<th>Herkomst</th>
<td>Handboek Territoriale Indeling Rotterdam v8.0</td>
</tr>
<tr data-md-field="definitie" data-md-definition>
<th>Definitie</th>
<td>Subbuurtdeel ontstaat als subbuurten te groot zijn voor technisch en administratief beheer. Een subbuurtdeel is, zo mogelijk, een samenhangend sociaal geheel, omsloten door natuurlijke grenzen (zoals brede wegen en waterlopen). Samen vormen zij een Subbuurt.</td>
</tr>
<tr data-md-field="herkomstDefinitie" data-md-detail>
<th>Herkomst definitie</th>
<td>Handboek Territoriale Indeling Rotterdam v8.0</td>
</tr>
<tr data-md-field="begrip">
<th>Begrip</th>
<td>
<a href="https://definities.geostandaarden.nl/ibro/id/begrip/subbuurtdeel">https://definities.geostandaarden.nl/ibro/id/begrip/subbuurtdeel</a></td>
</tr>
<tr data-md-field="datumOpname" data-md-detail>
<th>Datum opname</th>
<td>2025-06-30</td>
</tr>
<tbody>
</tbody>
</table>

<section class="notoc">
<h5>Details generalisaties van Subbuurtdeel</h5>
<table id="informatiemodel_imibro_conceptueel_domein_registratieve_ruimten_objecttype_subbuurtdeel_generalisatie_registratieve_ruimte" data-md-element="f2e53ac5-3fd3-4d40-ac22-832d890f2e0c" data-md-kind="Generalisatie" style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#Subbuurtdeel.generalisatie-RegistratieveRuimte</td>
</tr>
<tr data-md-field="subtype">
<th>Subtype</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_registratieve_ruimten_objecttype_subbuurtdeel" data-md-ref="6bd34cfe-0c01-4a65-a799-5f28c98b67ef">Subbuurtdeel</a>
</td>
</tr>
<tr data-md-field="supertype">
<th>Supertype</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_kern_objecttype_registratieve_ruimte" data-md-ref="9899a2ae-bc29-4580-b22a-f8f63bf53d83">RegistratieveRuimte</a>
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
<h5>Overzicht attribuutsoorten van Subbuurtdeel</h5>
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
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_registratieve_ruimten_objecttype_subbuurtdeel_attribuutsoort_subbuurtdeelcode" data-md-ref="0671940b-4f60-4017-b0d6-2c96aa597ec0">subbuurtdeelcode</a>
</td>
<td>
Codering van een subbuurtdeel.</td>
<td>
<a class="external-link" href="https://docs.geostandaarden.nl/mim/mim/#primitief-datatype-1"> CharacterString</a>
</td>
<td>
1</td>
</tr>
<tr>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_registratieve_ruimten_objecttype_subbuurtdeel_attribuutsoort_subbuurtdeelnaam" data-md-ref="61689ab1-34fc-467f-82f8-ce13328c77c3">subbuurtdeelnaam</a>
</td>
<td>
Naam die aan een subbuurtdeel is toegekend in een daartoe strekkend formeel gemeentelijk besluit.</td>
<td>
<a class="external-link" href="https://docs.geostandaarden.nl/mim/mim/#primitief-datatype-1"> CharacterString</a>
</td>
<td>
1</td>
</tr>
<tr>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_registratieve_ruimten_objecttype_subbuurtdeel_attribuutsoort_geometrie" data-md-ref="a490e21e-c932-45a2-97d8-020666e09e60">geometrie</a>
</td>
<td>
Geometrische representatie van een object.</td>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_kern_keuze_datatype__vlak_of_multivlak" data-md-ref="526d67b6-eab8-4cbc-9272-e7a10be4512d">VlakOfMultivlak</a>
</td>
<td>
1</td>
</tr>
</tbody>
</table>
</section>

<section class="notoc">
<h5>Overzicht relaties van Subbuurtdeel</h5>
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
Subbuurtdeel <a class="link" href="#informatiemodel_imibro_conceptueel_domein_registratieve_ruimten_objecttype_subbuurtdeel_relatiesoort_ligt_in" data-md-ref="aaff695d-895e-4e9f-a6c5-a51ca514401a">ligtIn</a>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_registratieve_ruimten_objecttype_subbuurt" data-md-ref="f3c74376-7e84-4a84-bcc9-a75ebefc8eaf">Subbuurt</a>
[ 1 ]
</td>
<td>
Object waarin dit object ligt.</td>
</tr>
<tr>
<td>
Subbuurtdeel <a class="link" href="#informatiemodel_imibro_conceptueel_domein_registratieve_ruimten_objecttype_subbuurtdeel_generalisatie_registratieve_ruimte" data-md-ref="f2e53ac5-3fd3-4d40-ac22-832d890f2e0c">is specialisatie van</a>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_kern_objecttype_registratieve_ruimte" data-md-ref="9899a2ae-bc29-4580-b22a-f8f63bf53d83">RegistratieveRuimte</a>
</td>
<td>
Op basis van wet- of regelgeving afgebakende ruimte die als eenheid geldt van politiek-bestuurlijke verantwoordelijkheid of voor bedrijfsvoering.</td>
</tr>
</tbody>
</table>
</section>

<section class="notoc">
<h5>Details attribuutsoorten van Subbuurtdeel</h5>
<section class="notoc" id="informatiemodel_imibro_conceptueel_domein_registratieve_ruimten_objecttype_subbuurtdeel_attribuutsoort_subbuurtdeelcode" data-md-element="0671940b-4f60-4017-b0d6-2c96aa597ec0" data-md-kind="Attribuutsoort">
<h6>subbuurtdeelcode</h6>
<p><strong>Attribuutsoort subbuurtdeelcode van <a class="link" href="#informatiemodel_imibro_conceptueel_domein_registratieve_ruimten_objecttype_subbuurtdeel" data-md-ref="6bd34cfe-0c01-4a65-a799-5f28c98b67ef">Subbuurtdeel</a></strong></p><table style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#subbuurtdeelcode</td>
</tr>
<tr data-md-field="naam">
<th>Naam</th>
<td>subbuurtdeelcode</td>
</tr>
<tr data-md-field="herkomst" data-md-detail>
<th>Herkomst</th>
<td>Handboek Territoriale Indeling Rotterdam v8.0</td>
</tr>
<tr data-md-field="definitie" data-md-definition>
<th>Definitie</th>
<td>Codering van een subbuurtdeel.</td>
</tr>
<tr data-md-field="herkomstDefinitie" data-md-detail>
<th>Herkomst definitie</th>
<td>Handboek Territoriale Indeling Rotterdam v8.0</td>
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
<section class="notoc" id="informatiemodel_imibro_conceptueel_domein_registratieve_ruimten_objecttype_subbuurtdeel_attribuutsoort_subbuurtdeelnaam" data-md-element="61689ab1-34fc-467f-82f8-ce13328c77c3" data-md-kind="Attribuutsoort">
<h6>subbuurtdeelnaam</h6>
<p><strong>Attribuutsoort subbuurtdeelnaam van <a class="link" href="#informatiemodel_imibro_conceptueel_domein_registratieve_ruimten_objecttype_subbuurtdeel" data-md-ref="6bd34cfe-0c01-4a65-a799-5f28c98b67ef">Subbuurtdeel</a></strong></p><table style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#subbuurtdeelnaam</td>
</tr>
<tr data-md-field="naam">
<th>Naam</th>
<td>subbuurtdeelnaam</td>
</tr>
<tr data-md-field="herkomst" data-md-detail>
<th>Herkomst</th>
<td>Handboek Territoriale Indeling Rotterdam v8.0</td>
</tr>
<tr data-md-field="definitie" data-md-definition>
<th>Definitie</th>
<td>Naam die aan een subbuurtdeel is toegekend in een daartoe strekkend formeel gemeentelijk besluit.</td>
</tr>
<tr data-md-field="herkomstDefinitie" data-md-detail>
<th>Herkomst definitie</th>
<td>Handboek Territoriale Indeling Rotterdam v8.0</td>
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
<section class="notoc" id="informatiemodel_imibro_conceptueel_domein_registratieve_ruimten_objecttype_subbuurtdeel_attribuutsoort_geometrie" data-md-element="a490e21e-c932-45a2-97d8-020666e09e60" data-md-kind="Attribuutsoort">
<h6>geometrie</h6>
<p><strong>Attribuutsoort geometrie van <a class="link" href="#informatiemodel_imibro_conceptueel_domein_registratieve_ruimten_objecttype_subbuurtdeel" data-md-ref="6bd34cfe-0c01-4a65-a799-5f28c98b67ef">Subbuurtdeel</a></strong></p><table style="width: 100%">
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
<td>Handboek Territoriale Indeling Rotterdam v8.0</td>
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
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_kern_keuze_datatype__vlak_of_multivlak" data-md-ref="526d67b6-eab8-4cbc-9272-e7a10be4512d">VlakOfMultivlak</a>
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
<h5>Details Relatiesoorten van Subbuurtdeel</h5>
<section class="notoc" id="informatiemodel_imibro_conceptueel_domein_registratieve_ruimten_objecttype_subbuurtdeel_relatiesoort_ligt_in" data-md-element="aaff695d-895e-4e9f-a6c5-a51ca514401a" data-md-kind="Relatiesoort">
<h6>ligtIn</h6>
<p><strong>Relatiesoort ligtIn van <a class="link" href="#informatiemodel_imibro_conceptueel_domein_registratieve_ruimten_objecttype_subbuurtdeel" data-md-ref="6bd34cfe-0c01-4a65-a799-5f28c98b67ef">Subbuurtdeel</a></strong></p><table style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#ligtIn</td>
</tr>
<tr data-md-field="naam">
<th>Naam</th>
<td>ligtIn</td>
</tr>
<tr data-md-field="alias">
<th>Alias</th>
<td>ligt in</td>
</tr>
<tr data-md-field="herkomst" data-md-detail>
<th>Herkomst</th>
<td>Handboek Territoriale Indeling Rotterdam v8.0</td>
</tr>
<tr data-md-field="definitie" data-md-definition>
<th>Definitie</th>
<td>Object waarin dit object ligt.</td>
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
<td>1</td>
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
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_registratieve_ruimten_objecttype_subbuurtdeel" data-md-ref="6bd34cfe-0c01-4a65-a799-5f28c98b67ef">Subbuurtdeel</a>
</td>
</tr>
<tr data-md-field="doel">
<th>Doel</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_registratieve_ruimten_objecttype_subbuurt" data-md-ref="f3c74376-7e84-4a84-bcc9-a75ebefc8eaf">Subbuurt</a>
</td>
</tr>
<tbody>
</tbody>
</table>
</section>
</section>

</section>

<section id="informatiemodel_imibro_conceptueel_domein_registratieve_ruimten_objecttype_openbare_ruimte" data-md-element="77196683-ba58-4fb7-9cf5-e323dd689efc" data-md-kind="Objecttype">
<h4>OpenbareRuimte</h4>

<table style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#OpenbareRuimte</td>
</tr>
<tr data-md-field="naam">
<th>Naam</th>
<td>OpenbareRuimte</td>
</tr>
<tr data-md-field="alias">
<th>Alias</th>
<td>Openbare ruimte</td>
</tr>
<tr data-md-field="herkomst" data-md-detail>
<th>Herkomst</th>
<td>EMSO</td>
</tr>
<tr data-md-field="definitie" data-md-definition>
<th>Definitie</th>
<td>Door het bevoegde gemeentelijke orgaan als zodanig aangewezen en van een naam voorziene buitenruimte die binnen één woonplaats is gelegen.</td>
</tr>
<tr data-md-field="herkomstDefinitie" data-md-detail>
<th>Herkomst definitie</th>
<td>Artikel 1 Wet basisregistratie adressen en gebouwen</td>
</tr>
<tr data-md-field="toelichting">
<th>Toelichting</th>
<td>Openbare ruimten worden uitsluitend gekoppeld aan wegverbindingen en waterverbindingen door het bij deze verbindingen opnemen van een verwijzing naar de identificatiecode van de openbare ruimte waarbinnen deze verbinding is gelegen. De naamgeving van de andere objecttypen die momenteel nog van een formele openbare ruimte naam kunnen worden voorzien, wordt geregistreerd door het op vrijwillige basis bij deze objecttypen opnemen van een eigenschap “naam”. Het gaat daarbij om spoorverbindingen, kunstwerken, geografische gebieden en functionele gebieden. Door deze wijze van koppeling aan wegverbindingen en waterverbindingen worden openbare ruimten ook geometrisch vindbaar. Naam van een openbare ruimte wordt in de dagelijkse praktijk vaak straatnaam genoemd.</td>
</tr>
<tr data-md-field="begrip">
<th>Begrip</th>
<td>
<a href="https://definities.geostandaarden.nl/ibro/id/begrip/openbare_ruimte">https://definities.geostandaarden.nl/ibro/id/begrip/openbare_ruimte</a></td>
</tr>
<tr data-md-field="populatie">
<th>Populatie</th>
<td>De populatie van openbare ruimten, zoals deze momenteel is opgenomen in de basisregistratie adressen en gebouwen, wijzigt als gevolg van de inperking van het aantal typen objecten waaraan een formele benaming van een openbare ruimte kan worden gekoppeld.</td>
</tr>
<tr data-md-field="datumOpname" data-md-detail>
<th>Datum opname</th>
<td>2025-06-30</td>
</tr>
<tbody>
</tbody>
</table>

<section class="notoc">
<h5>Details generalisaties van OpenbareRuimte</h5>
<table id="informatiemodel_imibro_conceptueel_domein_registratieve_ruimten_objecttype_openbare_ruimte_generalisatie_registratieve_ruimte" data-md-element="7617fbda-3e2f-41a7-902e-7715411b86ea" data-md-kind="Generalisatie" style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#OpenbareRuimte.generalisatie-RegistratieveRuimte</td>
</tr>
<tr data-md-field="subtype">
<th>Subtype</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_registratieve_ruimten_objecttype_openbare_ruimte" data-md-ref="77196683-ba58-4fb7-9cf5-e323dd689efc">OpenbareRuimte</a>
</td>
</tr>
<tr data-md-field="supertype">
<th>Supertype</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_kern_objecttype_registratieve_ruimte" data-md-ref="9899a2ae-bc29-4580-b22a-f8f63bf53d83">RegistratieveRuimte</a>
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
<h5>Overzicht attribuutsoorten van OpenbareRuimte</h5>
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
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_registratieve_ruimten_objecttype_openbare_ruimte_attribuutsoort_formele_naam" data-md-ref="4ca05f7f-02a2-466d-a54d-982aae949538">formeleNaam</a>
</td>
<td>
Naam van een object zoals formeel benoemd.</td>
<td>
<a class="external-link" href="https://docs.geostandaarden.nl/mim/mim/#primitief-datatype-1"> CharacterString</a>
</td>
<td>
1</td>
</tr>
<tr>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_registratieve_ruimten_objecttype_openbare_ruimte_attribuutsoort_alternatieve_naam" data-md-ref="276d3f94-6420-4488-aa69-97beee66646b">alternatieveNaam</a>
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
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_registratieve_ruimten_objecttype_openbare_ruimte_attribuutsoort_geometrie" data-md-ref="bf81bd04-637b-40f7-9f90-f71bbb11f85f">geometrie</a>
</td>
<td>
Geometrische representatie van een object.</td>
<td>
<a class="external-link" href="https://geonovum.github.io/iso-19107-datatypen/#global_class_ISO191072003Spatialschema_GM_Surface"> GM_Surface</a>
</td>
<td>
0..1</td>
</tr>
</tbody>
</table>
</section>

<section class="notoc">
<h5>Overzicht relaties van OpenbareRuimte</h5>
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
OpenbareRuimte <a class="link" href="#informatiemodel_imibro_conceptueel_domein_registratieve_ruimten_objecttype_openbare_ruimte_relatiesoort_ligt_in" data-md-ref="37e6b445-a491-4b49-b4d2-da04cd676edb">ligtIn</a>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_registratieve_ruimten_objecttype_woonplaats" data-md-ref="ded439d9-defe-4940-8ae8-c02aa29c19b4">Woonplaats</a>
[ 1 ]
</td>
<td>
Object waarin dit object ligt.</td>
</tr>
<tr>
<td>
OpenbareRuimte <a class="link" href="#informatiemodel_imibro_conceptueel_domein_registratieve_ruimten_objecttype_openbare_ruimte_generalisatie_registratieve_ruimte" data-md-ref="7617fbda-3e2f-41a7-902e-7715411b86ea">is specialisatie van</a>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_kern_objecttype_registratieve_ruimte" data-md-ref="9899a2ae-bc29-4580-b22a-f8f63bf53d83">RegistratieveRuimte</a>
</td>
<td>
Op basis van wet- of regelgeving afgebakende ruimte die als eenheid geldt van politiek-bestuurlijke verantwoordelijkheid of voor bedrijfsvoering.</td>
</tr>
</tbody>
</table>
</section>

<section class="notoc">
<h5>Details attribuutsoorten van OpenbareRuimte</h5>
<section class="notoc" id="informatiemodel_imibro_conceptueel_domein_registratieve_ruimten_objecttype_openbare_ruimte_attribuutsoort_formele_naam" data-md-element="4ca05f7f-02a2-466d-a54d-982aae949538" data-md-kind="Attribuutsoort">
<h6>formeleNaam</h6>
<p><strong>Attribuutsoort formeleNaam van <a class="link" href="#informatiemodel_imibro_conceptueel_domein_registratieve_ruimten_objecttype_openbare_ruimte" data-md-ref="77196683-ba58-4fb7-9cf5-e323dd689efc">OpenbareRuimte</a></strong></p><table style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#formeleNaam</td>
</tr>
<tr data-md-field="naam">
<th>Naam</th>
<td>formeleNaam</td>
</tr>
<tr data-md-field="alias">
<th>Alias</th>
<td>formele naam</td>
</tr>
<tr data-md-field="herkomst" data-md-detail>
<th>Herkomst</th>
<td>EMSO</td>
</tr>
<tr data-md-field="definitie" data-md-definition>
<th>Definitie</th>
<td>Naam van een object zoals formeel benoemd.</td>
</tr>
<tr data-md-field="herkomstDefinitie" data-md-detail>
<th>Herkomst definitie</th>
<td>EMSO</td>
</tr>
<tr data-md-field="toelichting">
<th>Toelichting</th>
<td>Naam die aan een openbare ruimte is toegekend in een daartoe strekkend formeel gemeentelijk besluit.</td>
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
<section class="notoc" id="informatiemodel_imibro_conceptueel_domein_registratieve_ruimten_objecttype_openbare_ruimte_attribuutsoort_alternatieve_naam" data-md-element="276d3f94-6420-4488-aa69-97beee66646b" data-md-kind="Attribuutsoort">
<h6>alternatieveNaam</h6>
<p><strong>Attribuutsoort alternatieveNaam van <a class="link" href="#informatiemodel_imibro_conceptueel_domein_registratieve_ruimten_objecttype_openbare_ruimte" data-md-ref="77196683-ba58-4fb7-9cf5-e323dd689efc">OpenbareRuimte</a></strong></p><table style="width: 100%">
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
<td>Alternatieve benaming van een openbare ruimte zoals deze breed is geaccepteerd in de volksmond of zoals deze bekend staat in het Fries (bij een formele benaming in het Nederlands) of in het Nederlands (bij een formele benaming in het Fries).</td>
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
<section class="notoc" id="informatiemodel_imibro_conceptueel_domein_registratieve_ruimten_objecttype_openbare_ruimte_attribuutsoort_geometrie" data-md-element="bf81bd04-637b-40f7-9f90-f71bbb11f85f" data-md-kind="Attribuutsoort">
<h6>geometrie</h6>
<p><strong>Attribuutsoort geometrie van <a class="link" href="#informatiemodel_imibro_conceptueel_domein_registratieve_ruimten_objecttype_openbare_ruimte" data-md-ref="77196683-ba58-4fb7-9cf5-e323dd689efc">OpenbareRuimte</a></strong></p><table style="width: 100%">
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

<section class="notoc">
<h5>Details Relatiesoorten van OpenbareRuimte</h5>
<section class="notoc" id="informatiemodel_imibro_conceptueel_domein_registratieve_ruimten_objecttype_openbare_ruimte_relatiesoort_ligt_in" data-md-element="37e6b445-a491-4b49-b4d2-da04cd676edb" data-md-kind="Relatiesoort">
<h6>ligtIn</h6>
<p><strong>Relatiesoort ligtIn van <a class="link" href="#informatiemodel_imibro_conceptueel_domein_registratieve_ruimten_objecttype_openbare_ruimte" data-md-ref="77196683-ba58-4fb7-9cf5-e323dd689efc">OpenbareRuimte</a></strong></p><table style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#ligtIn</td>
</tr>
<tr data-md-field="naam">
<th>Naam</th>
<td>ligtIn</td>
</tr>
<tr data-md-field="alias">
<th>Alias</th>
<td>ligt in</td>
</tr>
<tr data-md-field="herkomst" data-md-detail>
<th>Herkomst</th>
<td>EMSO</td>
</tr>
<tr data-md-field="definitie" data-md-definition>
<th>Definitie</th>
<td>Object waarin dit object ligt.</td>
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
<td>1</td>
</tr>
<tr data-md-field="kardinaliteitRelatieBron">
<th>Kardinaliteit relatie bron</th>
<td>1..*</td>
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
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_registratieve_ruimten_objecttype_openbare_ruimte" data-md-ref="77196683-ba58-4fb7-9cf5-e323dd689efc">OpenbareRuimte</a>
</td>
</tr>
<tr data-md-field="doel">
<th>Doel</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_registratieve_ruimten_objecttype_woonplaats" data-md-ref="ded439d9-defe-4940-8ae8-c02aa29c19b4">Woonplaats</a>
</td>
</tr>
<tbody>
</tbody>
</table>
</section>
</section>

</section>

<section id="informatiemodel_imibro_conceptueel_domein_registratieve_ruimten_objecttype_nummeraanduiding" data-md-element="1c46e5be-5c36-4799-886a-2c4393b15e9d" data-md-kind="Objecttype">
<h4>Nummeraanduiding</h4>

<table style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#Nummeraanduiding</td>
</tr>
<tr data-md-field="naam">
<th>Naam</th>
<td>Nummeraanduiding</td>
</tr>
<tr data-md-field="herkomst" data-md-detail>
<th>Herkomst</th>
<td>EMSO</td>
</tr>
<tr data-md-field="definitie" data-md-definition>
<th>Definitie</th>
<td>Door het bevoegde gemeentelijke orgaan als zodanig toegekende aanduiding van een verblijfsobject of een benoemde plaats.</td>
</tr>
<tr data-md-field="herkomstDefinitie" data-md-detail>
<th>Herkomst definitie</th>
<td>Artikel 1 Wet basisregistraties adressen en gebouwen, Catalogus BAG 2018</td>
</tr>
<tr data-md-field="toelichting">
<th>Toelichting</th>
<td>Nummeraanduiding maakt samen met woonplaats en openbare ruimte het officiële adres. Een nummeraanduiding is gelegen aan een openbare ruimte en heeft daartoe een verwijzing naar deze gerelateerde openbare ruimte.</td>
</tr>
<tr data-md-field="begrip">
<th>Begrip</th>
<td>
<a href="https://definities.geostandaarden.nl/ibro/id/begrip/nummeraanduiding">https://definities.geostandaarden.nl/ibro/id/begrip/nummeraanduiding</a></td>
</tr>
<tr data-md-field="populatie">
<th>Populatie</th>
<td>Het betreft hier de bestaande populatie zoals opgenomen in de basisregistratie adressen en gebouwen.</td>
</tr>
<tr data-md-field="datumOpname" data-md-detail>
<th>Datum opname</th>
<td>2025-06-30</td>
</tr>
<tbody>
</tbody>
</table>

<section class="notoc">
<h5>Details generalisaties van Nummeraanduiding</h5>
<table id="informatiemodel_imibro_conceptueel_domein_registratieve_ruimten_objecttype_nummeraanduiding_generalisatie_registratieve_ruimte" data-md-element="c80c42ee-fda9-4dde-8701-a84820ff4c1d" data-md-kind="Generalisatie" style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#Nummeraanduiding.generalisatie-RegistratieveRuimte</td>
</tr>
<tr data-md-field="subtype">
<th>Subtype</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_registratieve_ruimten_objecttype_nummeraanduiding" data-md-ref="1c46e5be-5c36-4799-886a-2c4393b15e9d">Nummeraanduiding</a>
</td>
</tr>
<tr data-md-field="supertype">
<th>Supertype</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_kern_objecttype_registratieve_ruimte" data-md-ref="9899a2ae-bc29-4580-b22a-f8f63bf53d83">RegistratieveRuimte</a>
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
<h5>Overzicht attribuutsoorten van Nummeraanduiding</h5>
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
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_registratieve_ruimten_objecttype_nummeraanduiding_attribuutsoort_huisnummer" data-md-ref="61bc09a8-72c3-45e6-a742-a62bbc5ea713">huisnummer</a>
</td>
<td>
Een huisnummer is een door of namens het gemeentebestuur ten aanzien van een adresseerbaar object toegekende nummering.</td>
<td>
<a class="external-link" href="https://docs.geostandaarden.nl/mim/mim/#primitief-datatype-1"> Integer</a>
</td>
<td>
1</td>
</tr>
<tr>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_registratieve_ruimten_objecttype_nummeraanduiding_attribuutsoort_huisletter" data-md-ref="daa3ca08-3e66-411b-abed-ccdba05c7eb1">huisletter</a>
</td>
<td>
Een huisletter is een door of namens het gemeentebestuur ten aanzien van een adresseerbaar object toegekende toevoeging aan een huisnummer in de vorm van een alfanumeriek teken.</td>
<td>
<a class="external-link" href="https://docs.geostandaarden.nl/mim/mim/#primitief-datatype-1"> CharacterString</a>
</td>
<td>
0..1</td>
</tr>
<tr>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_registratieve_ruimten_objecttype_nummeraanduiding_attribuutsoort_huisnummertoevoeging" data-md-ref="556b647b-c59f-4fcc-9488-8bf1a476577a">huisnummertoevoeging</a>
</td>
<td>
Een huisnummertoevoeging is een door of namens het gemeentebestuur ten aanzien van een adresseerbaar object toegekende nadere toevoeging aan een huisnummer of een combinatie van huisnummer en huisletter.</td>
<td>
<a class="external-link" href="https://docs.geostandaarden.nl/mim/mim/#primitief-datatype-1"> CharacterString</a>
</td>
<td>
0..1</td>
</tr>
<tr>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_registratieve_ruimten_objecttype_nummeraanduiding_attribuutsoort_postcode" data-md-ref="c98473b9-1a71-47b0-8e4c-05d1f7e9140d">postcode</a>
</td>
<td>
De postcode is een door PostNL vastgestelde code behorende bij een bepaalde combinatie van een straatnaam en een huisnummer.</td>
<td>
<a class="external-link" href="https://docs.geostandaarden.nl/mim/mim/#primitief-datatype-1"> CharacterString</a>
</td>
<td>
1</td>
</tr>
</tbody>
</table>
</section>

<section class="notoc">
<h5>Overzicht relaties van Nummeraanduiding</h5>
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
Nummeraanduiding <a class="link" href="#informatiemodel_imibro_conceptueel_domein_registratieve_ruimten_objecttype_nummeraanduiding_relatiesoort_ligt_in" data-md-ref="c73f116e-1da6-4440-b18c-66d36e8764ff">ligtIn</a>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_registratieve_ruimten_objecttype_woonplaats" data-md-ref="ded439d9-defe-4940-8ae8-c02aa29c19b4">Woonplaats</a>
[ 1 ]
</td>
<td>
Object waarin dit object ligt.</td>
</tr>
<tr>
<td>
Nummeraanduiding <a class="link" href="#informatiemodel_imibro_conceptueel_domein_registratieve_ruimten_objecttype_nummeraanduiding_relatiesoort_ligt_aan" data-md-ref="c73fa3d4-6695-4008-8100-30b49a42f575">ligtAan</a>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_registratieve_ruimten_objecttype_openbare_ruimte" data-md-ref="77196683-ba58-4fb7-9cf5-e323dd689efc">OpenbareRuimte</a>
[ 1 ]
</td>
<td>
Object waaraan dit object ligt.</td>
</tr>
<tr>
<td>
Nummeraanduiding <a class="link" href="#informatiemodel_imibro_conceptueel_domein_registratieve_ruimten_objecttype_nummeraanduiding_generalisatie_registratieve_ruimte" data-md-ref="c80c42ee-fda9-4dde-8701-a84820ff4c1d">is specialisatie van</a>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_kern_objecttype_registratieve_ruimte" data-md-ref="9899a2ae-bc29-4580-b22a-f8f63bf53d83">RegistratieveRuimte</a>
</td>
<td>
Op basis van wet- of regelgeving afgebakende ruimte die als eenheid geldt van politiek-bestuurlijke verantwoordelijkheid of voor bedrijfsvoering.</td>
</tr>
</tbody>
</table>
</section>

<section class="notoc">
<h5>Details attribuutsoorten van Nummeraanduiding</h5>
<section class="notoc" id="informatiemodel_imibro_conceptueel_domein_registratieve_ruimten_objecttype_nummeraanduiding_attribuutsoort_huisnummer" data-md-element="61bc09a8-72c3-45e6-a742-a62bbc5ea713" data-md-kind="Attribuutsoort">
<h6>huisnummer</h6>
<p><strong>Attribuutsoort huisnummer van <a class="link" href="#informatiemodel_imibro_conceptueel_domein_registratieve_ruimten_objecttype_nummeraanduiding" data-md-ref="1c46e5be-5c36-4799-886a-2c4393b15e9d">Nummeraanduiding</a></strong></p><table style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#huisnummer</td>
</tr>
<tr data-md-field="naam">
<th>Naam</th>
<td>huisnummer</td>
</tr>
<tr data-md-field="herkomst" data-md-detail>
<th>Herkomst</th>
<td>EMSO</td>
</tr>
<tr data-md-field="definitie" data-md-definition>
<th>Definitie</th>
<td>Een huisnummer is een door of namens het gemeentebestuur ten aanzien van een adresseerbaar object toegekende nummering.</td>
</tr>
<tr data-md-field="herkomstDefinitie" data-md-detail>
<th>Herkomst definitie</th>
<td>Catalogus BAG 2018</td>
</tr>
<tr data-md-field="toelichting">
<th>Toelichting</th>
<td>De gemeente voegt een huisnummer toe aan een adresseerbaar object. Een huisnummer is altijd een getal tussen 1 en 99999.</td>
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
<a class="external-link" href="https://docs.geostandaarden.nl/mim/mim/#primitief-datatype-1"> Integer</a>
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
<section class="notoc" id="informatiemodel_imibro_conceptueel_domein_registratieve_ruimten_objecttype_nummeraanduiding_attribuutsoort_huisletter" data-md-element="daa3ca08-3e66-411b-abed-ccdba05c7eb1" data-md-kind="Attribuutsoort">
<h6>huisletter</h6>
<p><strong>Attribuutsoort huisletter van <a class="link" href="#informatiemodel_imibro_conceptueel_domein_registratieve_ruimten_objecttype_nummeraanduiding" data-md-ref="1c46e5be-5c36-4799-886a-2c4393b15e9d">Nummeraanduiding</a></strong></p><table style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#huisletter</td>
</tr>
<tr data-md-field="naam">
<th>Naam</th>
<td>huisletter</td>
</tr>
<tr data-md-field="herkomst" data-md-detail>
<th>Herkomst</th>
<td>EMSO</td>
</tr>
<tr data-md-field="definitie" data-md-definition>
<th>Definitie</th>
<td>Een huisletter is een door of namens het gemeentebestuur ten aanzien van een adresseerbaar object toegekende toevoeging aan een huisnummer in de vorm van een alfanumeriek teken.</td>
</tr>
<tr data-md-field="herkomstDefinitie" data-md-detail>
<th>Herkomst definitie</th>
<td>Catalogus BAG 2018</td>
</tr>
<tr data-md-field="toelichting">
<th>Toelichting</th>
<td>De gemeente kan een huisletter toevoegen aan een huisnummer. Een huisletter mag een hoofdletter of een kleine letter zijn.</td>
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
<section class="notoc" id="informatiemodel_imibro_conceptueel_domein_registratieve_ruimten_objecttype_nummeraanduiding_attribuutsoort_huisnummertoevoeging" data-md-element="556b647b-c59f-4fcc-9488-8bf1a476577a" data-md-kind="Attribuutsoort">
<h6>huisnummertoevoeging</h6>
<p><strong>Attribuutsoort huisnummertoevoeging van <a class="link" href="#informatiemodel_imibro_conceptueel_domein_registratieve_ruimten_objecttype_nummeraanduiding" data-md-ref="1c46e5be-5c36-4799-886a-2c4393b15e9d">Nummeraanduiding</a></strong></p><table style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#huisnummertoevoeging</td>
</tr>
<tr data-md-field="naam">
<th>Naam</th>
<td>huisnummertoevoeging</td>
</tr>
<tr data-md-field="herkomst" data-md-detail>
<th>Herkomst</th>
<td>EMSO</td>
</tr>
<tr data-md-field="definitie" data-md-definition>
<th>Definitie</th>
<td>Een huisnummertoevoeging is een door of namens het gemeentebestuur ten aanzien van een adresseerbaar object toegekende nadere toevoeging aan een huisnummer of een combinatie van huisnummer en huisletter.</td>
</tr>
<tr data-md-field="herkomstDefinitie" data-md-detail>
<th>Herkomst definitie</th>
<td>Catalogus BAG 2018</td>
</tr>
<tr data-md-field="toelichting">
<th>Toelichting</th>
<td>De gemeente kan een huisnummertoevoeging toevoegen aan een huisnummer en een eventuele huisletter. Een huisnummertoevoeging bestaat uit 4 tekens en kan een combinatie zijn van hoofdletters, kleine letters en/of cijfers.</td>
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
<section class="notoc" id="informatiemodel_imibro_conceptueel_domein_registratieve_ruimten_objecttype_nummeraanduiding_attribuutsoort_postcode" data-md-element="c98473b9-1a71-47b0-8e4c-05d1f7e9140d" data-md-kind="Attribuutsoort">
<h6>postcode</h6>
<p><strong>Attribuutsoort postcode van <a class="link" href="#informatiemodel_imibro_conceptueel_domein_registratieve_ruimten_objecttype_nummeraanduiding" data-md-ref="1c46e5be-5c36-4799-886a-2c4393b15e9d">Nummeraanduiding</a></strong></p><table style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#postcode</td>
</tr>
<tr data-md-field="naam">
<th>Naam</th>
<td>postcode</td>
</tr>
<tr data-md-field="herkomst" data-md-detail>
<th>Herkomst</th>
<td>EMSO</td>
</tr>
<tr data-md-field="definitie" data-md-definition>
<th>Definitie</th>
<td>De postcode is een door PostNL vastgestelde code behorende bij een bepaalde combinatie van een straatnaam en een huisnummer.</td>
</tr>
<tr data-md-field="herkomstDefinitie" data-md-detail>
<th>Herkomst definitie</th>
<td>Catalogus BAG 2018</td>
</tr>
<tr data-md-field="toelichting">
<th>Toelichting</th>
<td>De postcode is een door PostNL bepaalde code, die hoort bij een combinatie van een straatnaam en een huisnummer. Een postcode bestaat uit 4 cijfers en 2 letters. </td>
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
</section>

<section class="notoc">
<h5>Details Relatiesoorten van Nummeraanduiding</h5>
<section class="notoc" id="informatiemodel_imibro_conceptueel_domein_registratieve_ruimten_objecttype_nummeraanduiding_relatiesoort_ligt_in" data-md-element="c73f116e-1da6-4440-b18c-66d36e8764ff" data-md-kind="Relatiesoort">
<h6>ligtIn</h6>
<p><strong>Relatiesoort ligtIn van <a class="link" href="#informatiemodel_imibro_conceptueel_domein_registratieve_ruimten_objecttype_nummeraanduiding" data-md-ref="1c46e5be-5c36-4799-886a-2c4393b15e9d">Nummeraanduiding</a></strong></p><table style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#ligtIn</td>
</tr>
<tr data-md-field="naam">
<th>Naam</th>
<td>ligtIn</td>
</tr>
<tr data-md-field="alias">
<th>Alias</th>
<td>ligt in</td>
</tr>
<tr data-md-field="herkomst" data-md-detail>
<th>Herkomst</th>
<td>EMSO</td>
</tr>
<tr data-md-field="definitie" data-md-definition>
<th>Definitie</th>
<td>Object waarin dit object ligt.</td>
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
<td>1</td>
</tr>
<tr data-md-field="kardinaliteitRelatieBron">
<th>Kardinaliteit relatie bron</th>
<td>1..*</td>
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
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_registratieve_ruimten_objecttype_nummeraanduiding" data-md-ref="1c46e5be-5c36-4799-886a-2c4393b15e9d">Nummeraanduiding</a>
</td>
</tr>
<tr data-md-field="doel">
<th>Doel</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_registratieve_ruimten_objecttype_woonplaats" data-md-ref="ded439d9-defe-4940-8ae8-c02aa29c19b4">Woonplaats</a>
</td>
</tr>
<tbody>
</tbody>
</table>
</section>
<section class="notoc" id="informatiemodel_imibro_conceptueel_domein_registratieve_ruimten_objecttype_nummeraanduiding_relatiesoort_ligt_aan" data-md-element="c73fa3d4-6695-4008-8100-30b49a42f575" data-md-kind="Relatiesoort">
<h6>ligtAan</h6>
<p><strong>Relatiesoort ligtAan van <a class="link" href="#informatiemodel_imibro_conceptueel_domein_registratieve_ruimten_objecttype_nummeraanduiding" data-md-ref="1c46e5be-5c36-4799-886a-2c4393b15e9d">Nummeraanduiding</a></strong></p><table style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#ligtAan</td>
</tr>
<tr data-md-field="naam">
<th>Naam</th>
<td>ligtAan</td>
</tr>
<tr data-md-field="alias">
<th>Alias</th>
<td>ligt aan</td>
</tr>
<tr data-md-field="herkomst" data-md-detail>
<th>Herkomst</th>
<td>EMSO</td>
</tr>
<tr data-md-field="definitie" data-md-definition>
<th>Definitie</th>
<td>Object waaraan dit object ligt.</td>
</tr>
<tr data-md-field="herkomstDefinitie" data-md-detail>
<th>Herkomst definitie</th>
<td>Catalogus BAG 2018</td>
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
<td>1</td>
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
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_registratieve_ruimten_objecttype_nummeraanduiding" data-md-ref="1c46e5be-5c36-4799-886a-2c4393b15e9d">Nummeraanduiding</a>
</td>
</tr>
<tr data-md-field="doel">
<th>Doel</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_registratieve_ruimten_objecttype_openbare_ruimte" data-md-ref="77196683-ba58-4fb7-9cf5-e323dd689efc">OpenbareRuimte</a>
</td>
</tr>
<tbody>
</tbody>
</table>
</section>
</section>

</section>

<section id="informatiemodel_imibro_conceptueel_domein_registratieve_ruimten_objecttype_adresseerbaar_object" data-md-element="a5f258a9-acff-4408-8f5a-05a71c09a475" data-md-kind="Objecttype">
<h4>AdresseerbaarObject</h4>

<table style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#AdresseerbaarObject</td>
</tr>
<tr data-md-field="naam">
<th>Naam</th>
<td>AdresseerbaarObject</td>
</tr>
<tr data-md-field="alias">
<th>Alias</th>
<td>Adresseerbaar object</td>
</tr>
<tr data-md-field="herkomst" data-md-detail>
<th>Herkomst</th>
<td>EMSO</td>
</tr>
<tr data-md-field="definitie" data-md-definition>
<th>Definitie</th>
<td>Een adresseerbaar object is een object waaraan formeel adressen kunnen en moeten worden toegekend.</td>
</tr>
<tr data-md-field="herkomstDefinitie" data-md-detail>
<th>Herkomst definitie</th>
<td>Gebaseerd op artikel 1 Wet basisregistratie adressen en gebouwen</td>
</tr>
<tr data-md-field="begrip">
<th>Begrip</th>
<td>
<a href="https://definities.geostandaarden.nl/ibro/id/begrip/adresseerbaar_object">https://definities.geostandaarden.nl/ibro/id/begrip/adresseerbaar_object</a></td>
</tr>
<tr data-md-field="datumOpname" data-md-detail>
<th>Datum opname</th>
<td>2025-06-30</td>
</tr>
<tbody>
</tbody>
</table>

<section class="notoc">
<h5>Details generalisaties van AdresseerbaarObject</h5>
<table id="informatiemodel_imibro_conceptueel_domein_registratieve_ruimten_objecttype_adresseerbaar_object_generalisatie_registratieve_ruimte" data-md-element="1199ac15-bec4-4f14-91b9-b81da4c476da" data-md-kind="Generalisatie" style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#AdresseerbaarObject.generalisatie-RegistratieveRuimte</td>
</tr>
<tr data-md-field="subtype">
<th>Subtype</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_registratieve_ruimten_objecttype_adresseerbaar_object" data-md-ref="a5f258a9-acff-4408-8f5a-05a71c09a475">AdresseerbaarObject</a>
</td>
</tr>
<tr data-md-field="supertype">
<th>Supertype</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_kern_objecttype_registratieve_ruimte" data-md-ref="9899a2ae-bc29-4580-b22a-f8f63bf53d83">RegistratieveRuimte</a>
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
<h5>Overzicht relaties van AdresseerbaarObject</h5>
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
AdresseerbaarObject <a class="link" href="#informatiemodel_imibro_conceptueel_domein_registratieve_ruimten_objecttype_adresseerbaar_object_relatiesoort_heeft_als_hoofdadres" data-md-ref="bf3d884b-616c-410f-ab72-4af52a23ae8c">heeftAlsHoofdadres</a>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_registratieve_ruimten_objecttype_nummeraanduiding" data-md-ref="1c46e5be-5c36-4799-886a-2c4393b15e9d">Nummeraanduiding</a>
[ 1 ]
</td>
<td>
Een hoofdadres is het primaire adres van een adresseerbaar object.</td>
</tr>
<tr>
<td>
AdresseerbaarObject <a class="link" href="#informatiemodel_imibro_conceptueel_domein_registratieve_ruimten_objecttype_adresseerbaar_object_relatiesoort_heeft_als_nevenadres" data-md-ref="d6023c6a-8549-4dee-ad5d-f9ab71fad2c1">heeftAlsNevenadres</a>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_registratieve_ruimten_objecttype_nummeraanduiding" data-md-ref="1c46e5be-5c36-4799-886a-2c4393b15e9d">Nummeraanduiding</a>
[ 0..* ]
</td>
<td>
Een nevenadres is een aanvullend adres voor een adresseerbaar object. Een nevenadres mag alleen worden toegekend wanneer er meerdere relevante toegangen zijn en een toegang een wezenlijke betekenis heeft bij het aanduiden van het object, zoals een leveranciersingang. Met het nevenadres wordt expliciet niet een bepaald gedeelte van een adresseerbaar object aangeduid.</td>
</tr>
<tr>
<td>
AdresseerbaarObject <a class="link" href="#informatiemodel_imibro_conceptueel_domein_registratieve_ruimten_objecttype_adresseerbaar_object_generalisatie_registratieve_ruimte" data-md-ref="1199ac15-bec4-4f14-91b9-b81da4c476da">is specialisatie van</a>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_kern_objecttype_registratieve_ruimte" data-md-ref="9899a2ae-bc29-4580-b22a-f8f63bf53d83">RegistratieveRuimte</a>
</td>
<td>
Op basis van wet- of regelgeving afgebakende ruimte die als eenheid geldt van politiek-bestuurlijke verantwoordelijkheid of voor bedrijfsvoering.</td>
</tr>
</tbody>
</table>
</section>

<section class="notoc">
<h5>Details Relatiesoorten van AdresseerbaarObject</h5>
<section class="notoc" id="informatiemodel_imibro_conceptueel_domein_registratieve_ruimten_objecttype_adresseerbaar_object_relatiesoort_heeft_als_hoofdadres" data-md-element="bf3d884b-616c-410f-ab72-4af52a23ae8c" data-md-kind="Relatiesoort">
<h6>heeftAlsHoofdadres</h6>
<p><strong>Relatiesoort heeftAlsHoofdadres van <a class="link" href="#informatiemodel_imibro_conceptueel_domein_registratieve_ruimten_objecttype_adresseerbaar_object" data-md-ref="a5f258a9-acff-4408-8f5a-05a71c09a475">AdresseerbaarObject</a></strong></p><table style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#heeftAlsHoofdadres</td>
</tr>
<tr data-md-field="naam">
<th>Naam</th>
<td>heeftAlsHoofdadres</td>
</tr>
<tr data-md-field="alias">
<th>Alias</th>
<td>heeft als hoofdadres</td>
</tr>
<tr data-md-field="herkomst" data-md-detail>
<th>Herkomst</th>
<td>EMSO</td>
</tr>
<tr data-md-field="definitie" data-md-definition>
<th>Definitie</th>
<td>Een hoofdadres is het primaire adres van een adresseerbaar object.</td>
</tr>
<tr data-md-field="herkomstDefinitie" data-md-detail>
<th>Herkomst definitie</th>
<td>Catalogus BAG 2018</td>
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
<td>1</td>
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
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_registratieve_ruimten_objecttype_adresseerbaar_object" data-md-ref="a5f258a9-acff-4408-8f5a-05a71c09a475">AdresseerbaarObject</a>
</td>
</tr>
<tr data-md-field="doel">
<th>Doel</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_registratieve_ruimten_objecttype_nummeraanduiding" data-md-ref="1c46e5be-5c36-4799-886a-2c4393b15e9d">Nummeraanduiding</a>
</td>
</tr>
<tbody>
</tbody>
</table>
</section>
<section class="notoc" id="informatiemodel_imibro_conceptueel_domein_registratieve_ruimten_objecttype_adresseerbaar_object_relatiesoort_heeft_als_nevenadres" data-md-element="d6023c6a-8549-4dee-ad5d-f9ab71fad2c1" data-md-kind="Relatiesoort">
<h6>heeftAlsNevenadres</h6>
<p><strong>Relatiesoort heeftAlsNevenadres van <a class="link" href="#informatiemodel_imibro_conceptueel_domein_registratieve_ruimten_objecttype_adresseerbaar_object" data-md-ref="a5f258a9-acff-4408-8f5a-05a71c09a475">AdresseerbaarObject</a></strong></p><table style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#heeftAlsNevenadres</td>
</tr>
<tr data-md-field="naam">
<th>Naam</th>
<td>heeftAlsNevenadres</td>
</tr>
<tr data-md-field="alias">
<th>Alias</th>
<td>heeft als nevenadres</td>
</tr>
<tr data-md-field="herkomst" data-md-detail>
<th>Herkomst</th>
<td>EMSO</td>
</tr>
<tr data-md-field="definitie" data-md-definition>
<th>Definitie</th>
<td>Een nevenadres is een aanvullend adres voor een adresseerbaar object. Een nevenadres mag alleen worden toegekend wanneer er meerdere relevante toegangen zijn en een toegang een wezenlijke betekenis heeft bij het aanduiden van het object, zoals een leveranciersingang. Met het nevenadres wordt expliciet niet een bepaald gedeelte van een adresseerbaar object aangeduid.</td>
</tr>
<tr data-md-field="herkomstDefinitie" data-md-detail>
<th>Herkomst definitie</th>
<td>Catalogus BAG 2018</td>
</tr>
<tr data-md-field="toelichting">
<th>Toelichting</th>
<td>Een extra adres. Een nevenadres mag alleen worden gegeven als er meer belangrijke toegangen zijn en een toegang een echte betekenis heeft, zoals een leveranciersingang. Een nevenadres is een eigenschap van het hele adresseerbare object en niet van alleen een deel hiervan. Een nevenadres is dus op dezelfde plek als het hoofdadres. Meestal wordt aan elk adresseerbaar object maar 1 adres gegeven.</td>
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
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_registratieve_ruimten_objecttype_adresseerbaar_object" data-md-ref="a5f258a9-acff-4408-8f5a-05a71c09a475">AdresseerbaarObject</a>
</td>
</tr>
<tr data-md-field="doel">
<th>Doel</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_registratieve_ruimten_objecttype_nummeraanduiding" data-md-ref="1c46e5be-5c36-4799-886a-2c4393b15e9d">Nummeraanduiding</a>
</td>
</tr>
<tbody>
</tbody>
</table>
</section>
</section>

<section id="informatiemodel_imibro_conceptueel_domein_registratieve_ruimten_objecttype_benoemde_plaats" data-md-element="2ccaf07d-4bf4-479e-bd54-6317519e0f71" data-md-kind="Objecttype">
<h5>BenoemdePlaats</h5>

<table style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#BenoemdePlaats</td>
</tr>
<tr data-md-field="naam">
<th>Naam</th>
<td>BenoemdePlaats</td>
</tr>
<tr data-md-field="alias">
<th>Alias</th>
<td>Benoemde plaats</td>
</tr>
<tr data-md-field="herkomst" data-md-detail>
<th>Herkomst</th>
<td>EMSO</td>
</tr>
<tr data-md-field="definitie" data-md-definition>
<th>Definitie</th>
<td>Door het bevoegde gemeentelijk orgaan als zodanig aangewezen delen van een terrein en/of water waarvan het belang is daaraan een adres toe te kennen en dat bedoeld is voor het permanent plaatsen van een niet direct en niet duurzaam met de aarde verbonden object, het permanent afmeren van een drijvend object of het permanent aanwezig zijn van publiek toegankelijke technische voorzieningen.</td>
</tr>
<tr data-md-field="herkomstDefinitie" data-md-detail>
<th>Herkomst definitie</th>
<td>Gebaseerd op artikel 1 Wet basisregistratie adressen en gebouwen</td>
</tr>
<tr data-md-field="toelichting">
<th>Toelichting</th>
<td>Door het hanteren van een generiek begrip benoemde plaats in plaats van standplaats en ligplaats, wordt het mogelijk ook andere objecten onder dit begrip te laten vallen. Van deze mogelijkheid is in eerste instantie gebruik gemaakt om ook onbemenste tankstations van een adres te kunnen voorzien. Door de wijziging van Benaming wordt ook de in de uitvoeringspraktijk bestaande verwarring met vergelijkbare begrippen in het kader van onder meer de Omgevingswet tegengegaan.</td>
</tr>
<tr data-md-field="begrip">
<th>Begrip</th>
<td>
<a href="https://definities.geostandaarden.nl/ibro/id/begrip/benoemde_plaats">https://definities.geostandaarden.nl/ibro/id/begrip/benoemde_plaats</a></td>
</tr>
<tr data-md-field="populatie">
<th>Populatie</th>
<td>De populatie van standplaatsen en ligplaatsen, zoals deze momenteel is opgenomen in de basisregistratie adressen en gebouwen, wordt met de juiste typering opgenomen als benoemde plaats.</td>
</tr>
<tr data-md-field="datumOpname" data-md-detail>
<th>Datum opname</th>
<td>2025-06-30</td>
</tr>
<tbody>
</tbody>
</table>

<section class="notoc">
<h5>Details generalisaties van BenoemdePlaats</h5>
<table id="informatiemodel_imibro_conceptueel_domein_registratieve_ruimten_objecttype_benoemde_plaats_generalisatie_adresseerbaar_object" data-md-element="0b083f2a-fa1a-41d3-a42e-f16f06406a47" data-md-kind="Generalisatie" style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#BenoemdePlaats.generalisatie-AdresseerbaarObject</td>
</tr>
<tr data-md-field="subtype">
<th>Subtype</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_registratieve_ruimten_objecttype_benoemde_plaats" data-md-ref="2ccaf07d-4bf4-479e-bd54-6317519e0f71">BenoemdePlaats</a>
</td>
</tr>
<tr data-md-field="supertype">
<th>Supertype</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_registratieve_ruimten_objecttype_adresseerbaar_object" data-md-ref="a5f258a9-acff-4408-8f5a-05a71c09a475">AdresseerbaarObject</a>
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
<h5>Overzicht attribuutsoorten van BenoemdePlaats</h5>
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
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_registratieve_ruimten_objecttype_benoemde_plaats_attribuutsoort_geometrie" data-md-ref="de8c1649-3fd5-462f-a0b2-6be20f58b5c9">geometrie</a>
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
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_registratieve_ruimten_objecttype_benoemde_plaats_attribuutsoort_type_te_plaatsen_object" data-md-ref="30a60a11-4b1a-432a-97c0-8cb7e89b4d7f">typeTePlaatsenObject</a>
</td>
<td>
Type van het object dat op de benoemde plaats is of kan worden geplaatst.</td>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_registratieve_ruimten_enumeratie_type_te_plaatsen_object" data-md-ref="43d1cb5f-3c88-4141-b194-bd6b2b3620f8">TypeTePlaatsenObject</a>
</td>
<td>
1</td>
</tr>
</tbody>
</table>
</section>

<section class="notoc">
<h5>Overzicht relaties van BenoemdePlaats</h5>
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
BenoemdePlaats <a class="link" href="#informatiemodel_imibro_conceptueel_domein_registratieve_ruimten_objecttype_benoemde_plaats_generalisatie_adresseerbaar_object" data-md-ref="0b083f2a-fa1a-41d3-a42e-f16f06406a47">is specialisatie van</a>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_registratieve_ruimten_objecttype_adresseerbaar_object" data-md-ref="a5f258a9-acff-4408-8f5a-05a71c09a475">AdresseerbaarObject</a>
</td>
<td>
Een adresseerbaar object is een object waaraan formeel adressen kunnen en moeten worden toegekend.</td>
</tr>
</tbody>
</table>
</section>

<section class="notoc">
<h5>Details attribuutsoorten van BenoemdePlaats</h5>
<section class="notoc" id="informatiemodel_imibro_conceptueel_domein_registratieve_ruimten_objecttype_benoemde_plaats_attribuutsoort_geometrie" data-md-element="de8c1649-3fd5-462f-a0b2-6be20f58b5c9" data-md-kind="Attribuutsoort">
<h6>geometrie</h6>
<p><strong>Attribuutsoort geometrie van <a class="link" href="#informatiemodel_imibro_conceptueel_domein_registratieve_ruimten_objecttype_benoemde_plaats" data-md-ref="2ccaf07d-4bf4-479e-bd54-6317519e0f71">BenoemdePlaats</a></strong></p><table style="width: 100%">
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
<section class="notoc" id="informatiemodel_imibro_conceptueel_domein_registratieve_ruimten_objecttype_benoemde_plaats_attribuutsoort_type_te_plaatsen_object" data-md-element="30a60a11-4b1a-432a-97c0-8cb7e89b4d7f" data-md-kind="Attribuutsoort">
<h6>typeTePlaatsenObject</h6>
<p><strong>Attribuutsoort typeTePlaatsenObject van <a class="link" href="#informatiemodel_imibro_conceptueel_domein_registratieve_ruimten_objecttype_benoemde_plaats" data-md-ref="2ccaf07d-4bf4-479e-bd54-6317519e0f71">BenoemdePlaats</a></strong></p><table style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#typeTePlaatsenObject</td>
</tr>
<tr data-md-field="naam">
<th>Naam</th>
<td>typeTePlaatsenObject</td>
</tr>
<tr data-md-field="alias">
<th>Alias</th>
<td>type te plaatsen object</td>
</tr>
<tr data-md-field="herkomst" data-md-detail>
<th>Herkomst</th>
<td>EMSO</td>
</tr>
<tr data-md-field="definitie" data-md-definition>
<th>Definitie</th>
<td>Type van het object dat op de benoemde plaats is of kan worden geplaatst.</td>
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
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_registratieve_ruimten_enumeratie_type_te_plaatsen_object" data-md-ref="43d1cb5f-3c88-4141-b194-bd6b2b3620f8">TypeTePlaatsenObject</a>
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

### Enumeraties

<h4 id="informatiemodel_imibro_conceptueel_domein_registratieve_ruimten_enumeratie_type_te_plaatsen_object" data-md-element="43d1cb5f-3c88-4141-b194-bd6b2b3620f8" data-md-kind="Enumeratie">TypeTePlaatsenObject</h4>

<table style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#TypeTePlaatsenObject</td>
</tr>
<tr data-md-field="naam">
<th>Naam</th>
<td>TypeTePlaatsenObject</td>
</tr>
<tr data-md-field="alias">
<th>Alias</th>
<td>Type te plaatsen object</td>
</tr>
<tr data-md-field="herkomst" data-md-detail>
<th>Herkomst</th>
<td>EMSO</td>
</tr>
<tr data-md-field="definitie" data-md-definition>
<th>Definitie</th>
<td>Type van het object dat op de benoemde plaats is of kan worden geplaatst.</td>
</tr>
<tr data-md-field="herkomstDefinitie" data-md-detail>
<th>Herkomst definitie</th>
<td>IMIBRO</td>
</tr>
<tr data-md-field="datumOpname" data-md-detail>
<th>Datum opname</th>
<td>2025-06-30</td>
</tr>
<tbody>
</tbody>
</table>

<section class="notoc">
<h5>Overzicht waarden van TypeTePlaatsenObject</h5>    
<table style="width: 100%">
<colgroup style="width: 25%"></colgroup>
<colgroup style="width: 75%"></colgroup>
<tbody>
<tr>
  <th>Waarde</th>
  <th>Definitie</th>
</tr>
<tr id="informatiemodel_imibro_conceptueel_domein_registratieve_ruimten_enumeratie_type_te_plaatsen_object_enumeratiewaarde_drijvend_object" data-md-element="bcf46f49-077d-4e56-9b3f-07dfa03e4640" data-md-kind="Enumeratiewaarde">
<td>
Drijvend object</td>
<td>
Constructief zelfstandig object dat met het water kan meebewegen.</td>
</tr>
<tr id="informatiemodel_imibro_conceptueel_domein_registratieve_ruimten_enumeratie_type_te_plaatsen_object_enumeratiewaarde_mobiel_object" data-md-element="b65af3ad-b3e4-4887-ad64-b12e9d8cbda6" data-md-kind="Enumeratiewaarde">
<td>
Mobiel object</td>
<td>
Constructief zelfstandig object dat in zijn geheel kan worden verplaatst.</td>
</tr>
<tr id="informatiemodel_imibro_conceptueel_domein_registratieve_ruimten_enumeratie_type_te_plaatsen_object_enumeratiewaarde_onbemensd_tankstation" data-md-element="17c439b0-8807-450e-afd2-b75853be1076" data-md-kind="Enumeratiewaarde">
<td>
Onbemensd tankstation</td>
<td>
Geheel van installaties bedoeld voor de verkoop van brandstoffen of energie voor voertuigen, waarbij zich geen bij deze installaties betrokken gebouw bevindt.</td>
</tr>
</tbody>
</table>

</section>
