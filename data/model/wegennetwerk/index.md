<h2 id="informatiemodel_imibro_conceptueel_domein_wegennetwerk" data-md-element="9f24ed98-0adb-445d-8118-7200ca15cd3e" data-md-kind="Domein">Domein Wegennetwerk</h2>

<figure data-md-diagram="c77bc1b3-6870-41d7-b8c4-2a9db7c58c21">
<div data-include="data/model/wegennetwerk/package-view.svg" data-include-format="html"><img src="data/model/wegennetwerk/package-view.png" alt="Domein Wegennetwerk" loading="lazy"></div>
<figcaption>Domein Wegennetwerk</figcaption>
</figure>

### Objecttypen

<section id="informatiemodel_imibro_conceptueel_domein_wegennetwerk_objecttype_wegverkeerruimteverbinding" data-md-element="ce860df5-31e2-4741-9bb7-06cf1204a83f" data-md-kind="Objecttype">
<h4>Wegverkeerruimteverbinding</h4>

<table style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#Wegverkeerruimteverbinding</td>
</tr>
<tr data-md-field="naam">
<th>Naam</th>
<td>Wegverkeerruimteverbinding</td>
</tr>
<tr data-md-field="herkomst" data-md-detail>
<th>Herkomst</th>
<td>EMSO</td>
</tr>
<tr data-md-field="definitie" data-md-definition>
<th>Definitie</th>
<td>Transportverbinding ten behoeve van wegverkeer.</td>
</tr>
<tr data-md-field="herkomstDefinitie" data-md-detail>
<th>Herkomst definitie</th>
<td>IMIBRO</td>
</tr>
<tr data-md-field="begrip">
<th>Begrip</th>
<td>
<a href="https://definities.geostandaarden.nl/ibro/id/begrip/wegverkeerruimteverbinding">https://definities.geostandaarden.nl/ibro/id/begrip/wegverkeerruimteverbinding</a></td>
</tr>
<tr data-md-field="datumOpname" data-md-detail>
<th>Datum opname</th>
<td>2025-06-30</td>
</tr>
<tbody>
</tbody>
</table>

<section class="notoc">
<h5>Details generalisaties van Wegverkeerruimteverbinding</h5>
<table id="informatiemodel_imibro_conceptueel_domein_wegennetwerk_objecttype_wegverkeerruimteverbinding_generalisatie_wegverkeerruimte" data-md-element="97abd522-e9be-4b0a-ac9c-14baa8336d4c" data-md-kind="Generalisatie" style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#Wegverkeerruimteverbinding.generalisatie-Wegverkeerruimte</td>
</tr>
<tr data-md-field="subtype">
<th>Subtype</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_wegennetwerk_objecttype_wegverkeerruimteverbinding" data-md-ref="ce860df5-31e2-4741-9bb7-06cf1204a83f">Wegverkeerruimteverbinding</a>
</td>
</tr>
<tr data-md-field="supertype">
<th>Supertype</th>
<td>
<a class="link" href="#informatiemodel_nen3610_domein_semantisch_model_objecttype_wegverkeerruimte" data-md-ref="077ee695-21c1-4159-a234-a16d4f18cde4">Wegverkeerruimte (NEN 3610:2022 - Basismodel geo-informatie)</a>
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
<table id="informatiemodel_imibro_conceptueel_domein_wegennetwerk_objecttype_wegverkeerruimteverbinding_generalisatie_transportverbinding" data-md-element="1ce52b52-b202-4d20-8c3e-04e6fbd9d444" data-md-kind="Generalisatie" style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#Wegverkeerruimteverbinding.generalisatie-Transportverbinding</td>
</tr>
<tr data-md-field="subtype">
<th>Subtype</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_wegennetwerk_objecttype_wegverkeerruimteverbinding" data-md-ref="ce860df5-31e2-4741-9bb7-06cf1204a83f">Wegverkeerruimteverbinding</a>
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
<h5>Overzicht attribuutsoorten van Wegverkeerruimteverbinding</h5>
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
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_wegennetwerk_objecttype_wegverkeerruimteverbinding_attribuutsoort_rijrichting" data-md-ref="ba8e77e3-b797-4765-9556-84336aa08367">rijrichting</a>
</td>
<td>
De toegestane beweegrichting van de hoofdverkeersgebruiker op een weg/baan/strookverbinding.</td>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_wegennetwerk_enumeratie_rijrichting" data-md-ref="da1e0236-ee31-4a04-9d6b-f3c709b19fa3">Rijrichting</a>
</td>
<td>
1</td>
</tr>
<tr>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_wegennetwerk_objecttype_wegverkeerruimteverbinding_attribuutsoort_vlakgeometrie" data-md-ref="3753d2dd-2b7a-441e-b5c5-5886396a4e0f">vlakgeometrie</a>
</td>
<td>
Vlakgeometrische representatie van een object.</td>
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
<h5>Overzicht relaties van Wegverkeerruimteverbinding</h5>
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
Wegverkeerruimteverbinding <a class="link" href="#informatiemodel_imibro_conceptueel_domein_wegennetwerk_objecttype_wegverkeerruimteverbinding_generalisatie_wegverkeerruimte" data-md-ref="97abd522-e9be-4b0a-ac9c-14baa8336d4c">is specialisatie van</a>
<a class="link" href="#informatiemodel_nen3610_domein_semantisch_model_objecttype_wegverkeerruimte" data-md-ref="077ee695-21c1-4159-a234-a16d4f18cde4">Wegverkeerruimte (NEN 3610:2022 - Basismodel geo-informatie)</a>
</td>
<td>
Verkeerruimte voor weggebruikers die zich over wegen verplaatsen.</td>
</tr>
<tr>
<td>
Wegverkeerruimteverbinding <a class="link" href="#informatiemodel_imibro_conceptueel_domein_wegennetwerk_objecttype_wegverkeerruimteverbinding_generalisatie_transportverbinding" data-md-ref="1ce52b52-b202-4d20-8c3e-04e6fbd9d444">is specialisatie van</a>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_transportnetwerk_objecttype_transportverbinding" data-md-ref="f6bcbdce-b71a-4c7e-9da6-c1ff5e63e401">Transportverbinding</a>
</td>
<td>
Transportruimte die twee knopen met elkaar verbindt.</td>
</tr>
</tbody>
</table>
</section>

<section class="notoc">
<h5>Details attribuutsoorten van Wegverkeerruimteverbinding</h5>
<section class="notoc" id="informatiemodel_imibro_conceptueel_domein_wegennetwerk_objecttype_wegverkeerruimteverbinding_attribuutsoort_rijrichting" data-md-element="ba8e77e3-b797-4765-9556-84336aa08367" data-md-kind="Attribuutsoort">
<h6>rijrichting</h6>
<p><strong>Attribuutsoort rijrichting van <a class="link" href="#informatiemodel_imibro_conceptueel_domein_wegennetwerk_objecttype_wegverkeerruimteverbinding" data-md-ref="ce860df5-31e2-4741-9bb7-06cf1204a83f">Wegverkeerruimteverbinding</a></strong></p><table style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#rijrichting</td>
</tr>
<tr data-md-field="naam">
<th>Naam</th>
<td>rijrichting</td>
</tr>
<tr data-md-field="herkomst" data-md-detail>
<th>Herkomst</th>
<td>EMSO</td>
</tr>
<tr data-md-field="definitie" data-md-definition>
<th>Definitie</th>
<td>De toegestane beweegrichting van de hoofdverkeersgebruiker op een weg/baan/strookverbinding.</td>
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
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_wegennetwerk_enumeratie_rijrichting" data-md-ref="da1e0236-ee31-4a04-9d6b-f3c709b19fa3">Rijrichting</a>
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
<section class="notoc" id="informatiemodel_imibro_conceptueel_domein_wegennetwerk_objecttype_wegverkeerruimteverbinding_attribuutsoort_vlakgeometrie" data-md-element="3753d2dd-2b7a-441e-b5c5-5886396a4e0f" data-md-kind="Attribuutsoort">
<h6>vlakgeometrie</h6>
<p><strong>Attribuutsoort vlakgeometrie van <a class="link" href="#informatiemodel_imibro_conceptueel_domein_wegennetwerk_objecttype_wegverkeerruimteverbinding" data-md-ref="ce860df5-31e2-4741-9bb7-06cf1204a83f">Wegverkeerruimteverbinding</a></strong></p><table style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#vlakgeometrie</td>
</tr>
<tr data-md-field="naam">
<th>Naam</th>
<td>vlakgeometrie</td>
</tr>
<tr data-md-field="herkomst" data-md-detail>
<th>Herkomst</th>
<td>EMSO</td>
</tr>
<tr data-md-field="definitie" data-md-definition>
<th>Definitie</th>
<td>Vlakgeometrische representatie van een object.</td>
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

<section id="informatiemodel_imibro_conceptueel_domein_wegennetwerk_objecttype_wegverbinding" data-md-element="38c4192e-1a1a-4c86-890e-6baee40e4f18" data-md-kind="Objecttype">
<h5>Wegverbinding</h5>

<table style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#Wegverbinding</td>
</tr>
<tr data-md-field="naam">
<th>Naam</th>
<td>Wegverbinding</td>
</tr>
<tr data-md-field="herkomst" data-md-detail>
<th>Herkomst</th>
<td>EMSO</td>
</tr>
<tr data-md-field="definitie" data-md-definition>
<th>Definitie</th>
<td>Een (onverharde/verharde) voorziening die bedoeld is voor het afwikkelen van het verkeer.</td>
</tr>
<tr data-md-field="herkomstDefinitie" data-md-detail>
<th>Herkomst definitie</th>
<td>EMSO</td>
</tr>
<tr data-md-field="begrip">
<th>Begrip</th>
<td>
<a href="https://definities.geostandaarden.nl/ibro/id/begrip/wegverbinding_-_wegverkeerruimte">https://definities.geostandaarden.nl/ibro/id/begrip/wegverbinding_-_wegverkeerruimte</a></td>
</tr>
<tr data-md-field="datumOpname" data-md-detail>
<th>Datum opname</th>
<td>2025-06-30</td>
</tr>
<tbody>
</tbody>
</table>

<section class="notoc">
<h5>Details generalisaties van Wegverbinding</h5>
<table id="informatiemodel_imibro_conceptueel_domein_wegennetwerk_objecttype_wegverbinding_generalisatie_wegverkeerruimteverbinding" data-md-element="c404b59b-dc47-458c-aae6-3962529ef48a" data-md-kind="Generalisatie" style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#Wegverbinding.generalisatie-Wegverkeerruimteverbinding</td>
</tr>
<tr data-md-field="subtype">
<th>Subtype</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_wegennetwerk_objecttype_wegverbinding" data-md-ref="38c4192e-1a1a-4c86-890e-6baee40e4f18">Wegverbinding</a>
</td>
</tr>
<tr data-md-field="supertype">
<th>Supertype</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_wegennetwerk_objecttype_wegverkeerruimteverbinding" data-md-ref="ce860df5-31e2-4741-9bb7-06cf1204a83f">Wegverkeerruimteverbinding</a>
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
<h5>Overzicht attribuutsoorten van Wegverbinding</h5>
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
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_wegennetwerk_objecttype_wegverbinding_attribuutsoort_routenummer" data-md-ref="9ae22d82-84b5-474b-8b54-6a1aec6d202e">routenummer</a>
</td>
<td>
Routenummer die over de wegverbinding loopt. Er zijn meerdere routenummers op een wegverbinding mogelijk.</td>
<td>
<a class="external-link" href="https://docs.geostandaarden.nl/mim/mim/#primitief-datatype-1"> CharacterString</a>
</td>
<td>
1..*</td>
</tr>
<tr>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_wegennetwerk_objecttype_wegverbinding_attribuutsoort_indicatie_openbare_weg" data-md-ref="bec72ca6-01c3-476d-8390-9c93662abf0b">indicatieOpenbareWeg</a>
</td>
<td>
Deze wegverbinding is al dan niet een openbare weg.</td>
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
<h5>Overzicht relaties van Wegverbinding</h5>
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
Wegverbinding <a class="link" href="#informatiemodel_imibro_conceptueel_domein_wegennetwerk_objecttype_wegverbinding_relatiesoort_heeft_openbare_ruimte" data-md-ref="eb03a8fc-4388-45c9-8e16-82c60ca16f95">heeftOpenbareRuimte</a>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_registratieve_ruimten_objecttype_openbare_ruimte" data-md-ref="77196683-ba58-4fb7-9cf5-e323dd689efc">OpenbareRuimte</a>
[ 0..* ]
</td>
<td>
De openbare ruimte dit object heeft.</td>
</tr>
<tr>
<td>
Wegverbinding <a class="link" href="#informatiemodel_imibro_conceptueel_domein_wegennetwerk_objecttype_wegverbinding_generalisatie_wegverkeerruimteverbinding" data-md-ref="c404b59b-dc47-458c-aae6-3962529ef48a">is specialisatie van</a>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_wegennetwerk_objecttype_wegverkeerruimteverbinding" data-md-ref="ce860df5-31e2-4741-9bb7-06cf1204a83f">Wegverkeerruimteverbinding</a>
</td>
<td>
Transportverbinding ten behoeve van wegverkeer.</td>
</tr>
</tbody>
</table>
</section>

<section class="notoc">
<h5>Details attribuutsoorten van Wegverbinding</h5>
<section class="notoc" id="informatiemodel_imibro_conceptueel_domein_wegennetwerk_objecttype_wegverbinding_attribuutsoort_routenummer" data-md-element="9ae22d82-84b5-474b-8b54-6a1aec6d202e" data-md-kind="Attribuutsoort">
<h6>routenummer</h6>
<p><strong>Attribuutsoort routenummer van <a class="link" href="#informatiemodel_imibro_conceptueel_domein_wegennetwerk_objecttype_wegverbinding" data-md-ref="38c4192e-1a1a-4c86-890e-6baee40e4f18">Wegverbinding</a></strong></p><table style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#routenummer</td>
</tr>
<tr data-md-field="naam">
<th>Naam</th>
<td>routenummer</td>
</tr>
<tr data-md-field="herkomst" data-md-detail>
<th>Herkomst</th>
<td>EMSO</td>
</tr>
<tr data-md-field="definitie" data-md-definition>
<th>Definitie</th>
<td>Routenummer die over de wegverbinding loopt. Er zijn meerdere routenummers op een wegverbinding mogelijk.</td>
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
<td>1..*</td>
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
<section class="notoc" id="informatiemodel_imibro_conceptueel_domein_wegennetwerk_objecttype_wegverbinding_attribuutsoort_indicatie_openbare_weg" data-md-element="bec72ca6-01c3-476d-8390-9c93662abf0b" data-md-kind="Attribuutsoort">
<h6>indicatieOpenbareWeg</h6>
<p><strong>Attribuutsoort indicatieOpenbareWeg van <a class="link" href="#informatiemodel_imibro_conceptueel_domein_wegennetwerk_objecttype_wegverbinding" data-md-ref="38c4192e-1a1a-4c86-890e-6baee40e4f18">Wegverbinding</a></strong></p><table style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#indicatieOpenbareWeg</td>
</tr>
<tr data-md-field="naam">
<th>Naam</th>
<td>indicatieOpenbareWeg</td>
</tr>
<tr data-md-field="alias">
<th>Alias</th>
<td>indicatie openbare weg</td>
</tr>
<tr data-md-field="herkomst" data-md-detail>
<th>Herkomst</th>
<td>EMSO</td>
</tr>
<tr data-md-field="definitie" data-md-definition>
<th>Definitie</th>
<td>Deze wegverbinding is al dan niet een openbare weg.</td>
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

<section class="notoc">
<h5>Details Relatiesoorten van Wegverbinding</h5>
<section class="notoc" id="informatiemodel_imibro_conceptueel_domein_wegennetwerk_objecttype_wegverbinding_relatiesoort_heeft_openbare_ruimte" data-md-element="eb03a8fc-4388-45c9-8e16-82c60ca16f95" data-md-kind="Relatiesoort">
<h6>heeftOpenbareRuimte</h6>
<p><strong>Relatiesoort heeftOpenbareRuimte van <a class="link" href="#informatiemodel_imibro_conceptueel_domein_wegennetwerk_objecttype_wegverbinding" data-md-ref="38c4192e-1a1a-4c86-890e-6baee40e4f18">Wegverbinding</a></strong></p><table style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#heeftOpenbareRuimte</td>
</tr>
<tr data-md-field="naam">
<th>Naam</th>
<td>heeftOpenbareRuimte</td>
</tr>
<tr data-md-field="alias">
<th>Alias</th>
<td>heeft openbare ruimte</td>
</tr>
<tr data-md-field="herkomst" data-md-detail>
<th>Herkomst</th>
<td>EMSO</td>
</tr>
<tr data-md-field="definitie" data-md-definition>
<th>Definitie</th>
<td>De openbare ruimte dit object heeft.</td>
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
<td>0..*</td>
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
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_wegennetwerk_objecttype_wegverbinding" data-md-ref="38c4192e-1a1a-4c86-890e-6baee40e4f18">Wegverbinding</a>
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

<section id="informatiemodel_imibro_conceptueel_domein_wegennetwerk_objecttype_autosnelweg" data-md-element="4e5954f0-42a0-403c-b1c6-76cb9ce56561" data-md-kind="Objecttype">
<h6>Autosnelweg</h6>

<table style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#Autosnelweg</td>
</tr>
<tr data-md-field="naam">
<th>Naam</th>
<td>Autosnelweg</td>
</tr>
<tr data-md-field="herkomst" data-md-detail>
<th>Herkomst</th>
<td>EMSO</td>
</tr>
<tr data-md-field="definitie" data-md-definition>
<th>Definitie</th>
<td>Conflictvrije weg (ongelijkvloerse kruisingen) aangeduid bestemd voor snel gemotoriseerd verkeer</td>
</tr>
<tr data-md-field="herkomstDefinitie" data-md-detail>
<th>Herkomst definitie</th>
<td>EMSO</td>
</tr>
<tr data-md-field="toelichting">
<th>Toelichting</th>
<td>RVV-Bordaanduiding: G1</td>
</tr>
<tr data-md-field="begrip">
<th>Begrip</th>
<td>
<a href="https://definities.geostandaarden.nl/ibro/id/begrip/autosnelweg">https://definities.geostandaarden.nl/ibro/id/begrip/autosnelweg</a></td>
</tr>
<tr data-md-field="datumOpname" data-md-detail>
<th>Datum opname</th>
<td>2025-06-30</td>
</tr>
<tbody>
</tbody>
</table>

<section class="notoc">
<h5>Details generalisaties van Autosnelweg</h5>
<table id="informatiemodel_imibro_conceptueel_domein_wegennetwerk_objecttype_autosnelweg_generalisatie_wegverbinding" data-md-element="2db3eaf3-3323-4c79-952a-b1120d164a75" data-md-kind="Generalisatie" style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#Autosnelweg.generalisatie-Wegverbinding</td>
</tr>
<tr data-md-field="subtype">
<th>Subtype</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_wegennetwerk_objecttype_autosnelweg" data-md-ref="4e5954f0-42a0-403c-b1c6-76cb9ce56561">Autosnelweg</a>
</td>
</tr>
<tr data-md-field="supertype">
<th>Supertype</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_wegennetwerk_objecttype_wegverbinding" data-md-ref="38c4192e-1a1a-4c86-890e-6baee40e4f18">Wegverbinding</a>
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
<h5>Overzicht relaties van Autosnelweg</h5>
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
Autosnelweg <a class="link" href="#informatiemodel_imibro_conceptueel_domein_wegennetwerk_objecttype_autosnelweg_generalisatie_wegverbinding" data-md-ref="2db3eaf3-3323-4c79-952a-b1120d164a75">is specialisatie van</a>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_wegennetwerk_objecttype_wegverbinding" data-md-ref="38c4192e-1a1a-4c86-890e-6baee40e4f18">Wegverbinding</a>
</td>
<td>
Een (onverharde/verharde) voorziening die bedoeld is voor het afwikkelen van het verkeer.</td>
</tr>
</tbody>
</table>
</section>

</section>

<section id="informatiemodel_imibro_conceptueel_domein_wegennetwerk_objecttype_autoweg" data-md-element="1972d061-2c9c-4bd0-a6b0-55b36a83d403" data-md-kind="Objecttype">
<h6>Autoweg</h6>

<table style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#Autoweg</td>
</tr>
<tr data-md-field="naam">
<th>Naam</th>
<td>Autoweg</td>
</tr>
<tr data-md-field="herkomst" data-md-detail>
<th>Herkomst</th>
<td>EMSO</td>
</tr>
<tr data-md-field="definitie" data-md-definition>
<th>Definitie</th>
<td>Weg die alleen voor snel gemotoriseerd (min 50km/uur) verkeer toegankelijk is.</td>
</tr>
<tr data-md-field="herkomstDefinitie" data-md-detail>
<th>Herkomst definitie</th>
<td>EMSO</td>
</tr>
<tr data-md-field="toelichting">
<th>Toelichting</th>
<td>RVV-Bordaanduiding: G3</td>
</tr>
<tr data-md-field="begrip">
<th>Begrip</th>
<td>
<a href="https://definities.geostandaarden.nl/ibro/id/begrip/autoweg">https://definities.geostandaarden.nl/ibro/id/begrip/autoweg</a></td>
</tr>
<tr data-md-field="datumOpname" data-md-detail>
<th>Datum opname</th>
<td>2025-06-30</td>
</tr>
<tbody>
</tbody>
</table>

<section class="notoc">
<h5>Details generalisaties van Autoweg</h5>
<table id="informatiemodel_imibro_conceptueel_domein_wegennetwerk_objecttype_autoweg_generalisatie_wegverbinding" data-md-element="1a25b3f8-2609-4425-af39-48e8f9d5bfc2" data-md-kind="Generalisatie" style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#Autoweg.generalisatie-Wegverbinding</td>
</tr>
<tr data-md-field="subtype">
<th>Subtype</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_wegennetwerk_objecttype_autoweg" data-md-ref="1972d061-2c9c-4bd0-a6b0-55b36a83d403">Autoweg</a>
</td>
</tr>
<tr data-md-field="supertype">
<th>Supertype</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_wegennetwerk_objecttype_wegverbinding" data-md-ref="38c4192e-1a1a-4c86-890e-6baee40e4f18">Wegverbinding</a>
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
<h5>Overzicht relaties van Autoweg</h5>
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
Autoweg <a class="link" href="#informatiemodel_imibro_conceptueel_domein_wegennetwerk_objecttype_autoweg_generalisatie_wegverbinding" data-md-ref="1a25b3f8-2609-4425-af39-48e8f9d5bfc2">is specialisatie van</a>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_wegennetwerk_objecttype_wegverbinding" data-md-ref="38c4192e-1a1a-4c86-890e-6baee40e4f18">Wegverbinding</a>
</td>
<td>
Een (onverharde/verharde) voorziening die bedoeld is voor het afwikkelen van het verkeer.</td>
</tr>
</tbody>
</table>
</section>

</section>

<section id="informatiemodel_imibro_conceptueel_domein_wegennetwerk_objecttype_erftoegangsweg" data-md-element="6fc498c8-fee5-4231-896d-2e8e6f933152" data-md-kind="Objecttype">
<h6>Erftoegangsweg</h6>

<table style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#Erftoegangsweg</td>
</tr>
<tr data-md-field="naam">
<th>Naam</th>
<td>Erftoegangsweg</td>
</tr>
<tr data-md-field="herkomst" data-md-detail>
<th>Herkomst</th>
<td>EMSO</td>
</tr>
<tr data-md-field="definitie" data-md-definition>
<th>Definitie</th>
<td>Weg met gemengd langzaam verkeer en gemotoriseerd verkeer, zonder rijrichtingscheiding en zonder gescheiden fietspaden. Weg biedt directe toegang tot verblijfsgebieden op de plaats van herkomst en bestemming. Verblijven staat hier centraal en het autoverkeer dient zich aan te passen (met name door lage rijsnelheden) aan de &#39;verblijvers&#39; zoals fietsers en voetgangers.</td>
</tr>
<tr data-md-field="herkomstDefinitie" data-md-detail>
<th>Herkomst definitie</th>
<td>EMSO</td>
</tr>
<tr data-md-field="begrip">
<th>Begrip</th>
<td>
<a href="https://definities.geostandaarden.nl/ibro/id/begrip/erftoegangsweg">https://definities.geostandaarden.nl/ibro/id/begrip/erftoegangsweg</a></td>
</tr>
<tr data-md-field="datumOpname" data-md-detail>
<th>Datum opname</th>
<td>2025-06-30</td>
</tr>
<tbody>
</tbody>
</table>

<section class="notoc">
<h5>Details generalisaties van Erftoegangsweg</h5>
<table id="informatiemodel_imibro_conceptueel_domein_wegennetwerk_objecttype_erftoegangsweg_generalisatie_wegverbinding" data-md-element="d591341f-0e7b-450d-ac29-170604a2a42d" data-md-kind="Generalisatie" style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#Erftoegangsweg.generalisatie-Wegverbinding</td>
</tr>
<tr data-md-field="subtype">
<th>Subtype</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_wegennetwerk_objecttype_erftoegangsweg" data-md-ref="6fc498c8-fee5-4231-896d-2e8e6f933152">Erftoegangsweg</a>
</td>
</tr>
<tr data-md-field="supertype">
<th>Supertype</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_wegennetwerk_objecttype_wegverbinding" data-md-ref="38c4192e-1a1a-4c86-890e-6baee40e4f18">Wegverbinding</a>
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
<h5>Overzicht relaties van Erftoegangsweg</h5>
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
Erftoegangsweg <a class="link" href="#informatiemodel_imibro_conceptueel_domein_wegennetwerk_objecttype_erftoegangsweg_generalisatie_wegverbinding" data-md-ref="d591341f-0e7b-450d-ac29-170604a2a42d">is specialisatie van</a>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_wegennetwerk_objecttype_wegverbinding" data-md-ref="38c4192e-1a1a-4c86-890e-6baee40e4f18">Wegverbinding</a>
</td>
<td>
Een (onverharde/verharde) voorziening die bedoeld is voor het afwikkelen van het verkeer.</td>
</tr>
</tbody>
</table>
</section>

</section>

<section id="informatiemodel_imibro_conceptueel_domein_wegennetwerk_objecttype_fietspad" data-md-element="1c520003-3b49-4aa6-9c98-9a398a9f7dbf" data-md-kind="Objecttype">
<h6>Fietspad</h6>

<table style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#Fietspad</td>
</tr>
<tr data-md-field="naam">
<th>Naam</th>
<td>Fietspad</td>
</tr>
<tr data-md-field="herkomst" data-md-detail>
<th>Herkomst</th>
<td>EMSO</td>
</tr>
<tr data-md-field="definitie" data-md-definition>
<th>Definitie</th>
<td>Vrij liggend pad (zonder naast/parallel liggende weg) waar fietsers en snorfietsers gebruik van dienen te maken of waar fietsers gebruik van mogen maken.</td>
</tr>
<tr data-md-field="herkomstDefinitie" data-md-detail>
<th>Herkomst definitie</th>
<td>EMSO</td>
</tr>
<tr data-md-field="toelichting">
<th>Toelichting</th>
<td>RVV-Bordaanduiding: G12 of G13</td>
</tr>
<tr data-md-field="begrip">
<th>Begrip</th>
<td>
<a href="https://definities.geostandaarden.nl/ibro/id/begrip/fietspad">https://definities.geostandaarden.nl/ibro/id/begrip/fietspad</a></td>
</tr>
<tr data-md-field="datumOpname" data-md-detail>
<th>Datum opname</th>
<td>2025-06-30</td>
</tr>
<tbody>
</tbody>
</table>

<section class="notoc">
<h5>Details generalisaties van Fietspad</h5>
<table id="informatiemodel_imibro_conceptueel_domein_wegennetwerk_objecttype_fietspad_generalisatie_wegverbinding" data-md-element="0728d339-e7a0-4e81-8597-fa2b8610f8d2" data-md-kind="Generalisatie" style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#Fietspad.generalisatie-Wegverbinding</td>
</tr>
<tr data-md-field="subtype">
<th>Subtype</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_wegennetwerk_objecttype_fietspad" data-md-ref="1c520003-3b49-4aa6-9c98-9a398a9f7dbf">Fietspad</a>
</td>
</tr>
<tr data-md-field="supertype">
<th>Supertype</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_wegennetwerk_objecttype_wegverbinding" data-md-ref="38c4192e-1a1a-4c86-890e-6baee40e4f18">Wegverbinding</a>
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
<h5>Overzicht relaties van Fietspad</h5>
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
Fietspad <a class="link" href="#informatiemodel_imibro_conceptueel_domein_wegennetwerk_objecttype_fietspad_generalisatie_wegverbinding" data-md-ref="0728d339-e7a0-4e81-8597-fa2b8610f8d2">is specialisatie van</a>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_wegennetwerk_objecttype_wegverbinding" data-md-ref="38c4192e-1a1a-4c86-890e-6baee40e4f18">Wegverbinding</a>
</td>
<td>
Een (onverharde/verharde) voorziening die bedoeld is voor het afwikkelen van het verkeer.</td>
</tr>
</tbody>
</table>
</section>

</section>

<section id="informatiemodel_imibro_conceptueel_domein_wegennetwerk_objecttype_fiets_of_bromfietspad" data-md-element="407a0954-2b1f-4377-875d-c912a40033f8" data-md-kind="Objecttype">
<h6>FietsOfBromfietspad</h6>

<table style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#FietsOfBromfietspad</td>
</tr>
<tr data-md-field="naam">
<th>Naam</th>
<td>FietsOfBromfietspad</td>
</tr>
<tr data-md-field="alias">
<th>Alias</th>
<td>Fiets/bromfietspad</td>
</tr>
<tr data-md-field="herkomst" data-md-detail>
<th>Herkomst</th>
<td>EMSO</td>
</tr>
<tr data-md-field="definitie" data-md-definition>
<th>Definitie</th>
<td>Vrij liggend pad (zonder naast/parallel liggende weg) waar fietsers, snorfietsers en bromfietsers gebruik van dienen te maken.</td>
</tr>
<tr data-md-field="herkomstDefinitie" data-md-detail>
<th>Herkomst definitie</th>
<td>EMSO</td>
</tr>
<tr data-md-field="toelichting">
<th>Toelichting</th>
<td>RVV-Bordaanduiding: G12a</td>
</tr>
<tr data-md-field="begrip">
<th>Begrip</th>
<td>
<a href="https://definities.geostandaarden.nl/ibro/id/begrip/fiets-_of_bromfietspad">https://definities.geostandaarden.nl/ibro/id/begrip/fiets-_of_bromfietspad</a></td>
</tr>
<tr data-md-field="datumOpname" data-md-detail>
<th>Datum opname</th>
<td>2025-06-30</td>
</tr>
<tbody>
</tbody>
</table>

<section class="notoc">
<h5>Details generalisaties van FietsOfBromfietspad</h5>
<table id="informatiemodel_imibro_conceptueel_domein_wegennetwerk_objecttype_fiets_of_bromfietspad_generalisatie_wegverbinding" data-md-element="d6c47df9-e515-4c8c-ac47-e6366a498e05" data-md-kind="Generalisatie" style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#FietsOfBromfietspad.generalisatie-Wegverbinding</td>
</tr>
<tr data-md-field="subtype">
<th>Subtype</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_wegennetwerk_objecttype_fiets_of_bromfietspad" data-md-ref="407a0954-2b1f-4377-875d-c912a40033f8">FietsOfBromfietspad</a>
</td>
</tr>
<tr data-md-field="supertype">
<th>Supertype</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_wegennetwerk_objecttype_wegverbinding" data-md-ref="38c4192e-1a1a-4c86-890e-6baee40e4f18">Wegverbinding</a>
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
<h5>Overzicht relaties van FietsOfBromfietspad</h5>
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
FietsOfBromfietspad <a class="link" href="#informatiemodel_imibro_conceptueel_domein_wegennetwerk_objecttype_fiets_of_bromfietspad_generalisatie_wegverbinding" data-md-ref="d6c47df9-e515-4c8c-ac47-e6366a498e05">is specialisatie van</a>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_wegennetwerk_objecttype_wegverbinding" data-md-ref="38c4192e-1a1a-4c86-890e-6baee40e4f18">Wegverbinding</a>
</td>
<td>
Een (onverharde/verharde) voorziening die bedoeld is voor het afwikkelen van het verkeer.</td>
</tr>
</tbody>
</table>
</section>

</section>

<section id="informatiemodel_imibro_conceptueel_domein_wegennetwerk_objecttype_fietsstraat" data-md-element="5372d58e-2458-440b-a351-bd0167b9ee3f" data-md-kind="Objecttype">
<h6>Fietsstraat</h6>

<table style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#Fietsstraat</td>
</tr>
<tr data-md-field="naam">
<th>Naam</th>
<td>Fietsstraat</td>
</tr>
<tr data-md-field="herkomst" data-md-detail>
<th>Herkomst</th>
<td>EMSO</td>
</tr>
<tr data-md-field="definitie" data-md-definition>
<th>Definitie</th>
<td>Straat die ingericht is als fietsroute waar auto’s zijn toegestaan.</td>
</tr>
<tr data-md-field="herkomstDefinitie" data-md-detail>
<th>Herkomst definitie</th>
<td>EMSO</td>
</tr>
<tr data-md-field="begrip">
<th>Begrip</th>
<td>
<a href="https://definities.geostandaarden.nl/ibro/id/begrip/fietsstraat">https://definities.geostandaarden.nl/ibro/id/begrip/fietsstraat</a></td>
</tr>
<tr data-md-field="datumOpname" data-md-detail>
<th>Datum opname</th>
<td>2025-06-30</td>
</tr>
<tbody>
</tbody>
</table>

<section class="notoc">
<h5>Details generalisaties van Fietsstraat</h5>
<table id="informatiemodel_imibro_conceptueel_domein_wegennetwerk_objecttype_fietsstraat_generalisatie_wegverbinding" data-md-element="320a09a2-ac34-418b-957d-c7e0d8a19f55" data-md-kind="Generalisatie" style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#Fietsstraat.generalisatie-Wegverbinding</td>
</tr>
<tr data-md-field="subtype">
<th>Subtype</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_wegennetwerk_objecttype_fietsstraat" data-md-ref="5372d58e-2458-440b-a351-bd0167b9ee3f">Fietsstraat</a>
</td>
</tr>
<tr data-md-field="supertype">
<th>Supertype</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_wegennetwerk_objecttype_wegverbinding" data-md-ref="38c4192e-1a1a-4c86-890e-6baee40e4f18">Wegverbinding</a>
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
<h5>Overzicht relaties van Fietsstraat</h5>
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
Fietsstraat <a class="link" href="#informatiemodel_imibro_conceptueel_domein_wegennetwerk_objecttype_fietsstraat_generalisatie_wegverbinding" data-md-ref="320a09a2-ac34-418b-957d-c7e0d8a19f55">is specialisatie van</a>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_wegennetwerk_objecttype_wegverbinding" data-md-ref="38c4192e-1a1a-4c86-890e-6baee40e4f18">Wegverbinding</a>
</td>
<td>
Een (onverharde/verharde) voorziening die bedoeld is voor het afwikkelen van het verkeer.</td>
</tr>
</tbody>
</table>
</section>

</section>

<section id="informatiemodel_imibro_conceptueel_domein_wegennetwerk_objecttype_gebiedsontsluitingsweg_gesloten" data-md-element="573147e9-4e81-48ef-a4db-d1f4dcc65327" data-md-kind="Objecttype">
<h6>GebiedsontsluitingswegGesloten</h6>

<table style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#GebiedsontsluitingswegGesloten</td>
</tr>
<tr data-md-field="naam">
<th>Naam</th>
<td>GebiedsontsluitingswegGesloten</td>
</tr>
<tr data-md-field="alias">
<th>Alias</th>
<td>Gebiedsontsluitingsweg gesloten</td>
</tr>
<tr data-md-field="herkomst" data-md-detail>
<th>Herkomst</th>
<td>EMSO</td>
</tr>
<tr data-md-field="definitie" data-md-definition>
<th>Definitie</th>
<td>Verbindt een auto(snel)weg met een erftoegangsweg waar geen land- en bosbouwverkeer is toegestaan.</td>
</tr>
<tr data-md-field="herkomstDefinitie" data-md-detail>
<th>Herkomst definitie</th>
<td>EMSO</td>
</tr>
<tr data-md-field="begrip">
<th>Begrip</th>
<td>
<a href="https://definities.geostandaarden.nl/ibro/id/begrip/gebiedsontsluitingsweg_gesloten">https://definities.geostandaarden.nl/ibro/id/begrip/gebiedsontsluitingsweg_gesloten</a></td>
</tr>
<tr data-md-field="datumOpname" data-md-detail>
<th>Datum opname</th>
<td>2025-06-30</td>
</tr>
<tbody>
</tbody>
</table>

<section class="notoc">
<h5>Details generalisaties van GebiedsontsluitingswegGesloten</h5>
<table id="informatiemodel_imibro_conceptueel_domein_wegennetwerk_objecttype_gebiedsontsluitingsweg_gesloten_generalisatie_wegverbinding" data-md-element="450bf71d-33e4-4c6a-9b9e-161dd142f633" data-md-kind="Generalisatie" style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#GebiedsontsluitingswegGesloten.generalisatie-Wegverbinding</td>
</tr>
<tr data-md-field="subtype">
<th>Subtype</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_wegennetwerk_objecttype_gebiedsontsluitingsweg_gesloten" data-md-ref="573147e9-4e81-48ef-a4db-d1f4dcc65327">GebiedsontsluitingswegGesloten</a>
</td>
</tr>
<tr data-md-field="supertype">
<th>Supertype</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_wegennetwerk_objecttype_wegverbinding" data-md-ref="38c4192e-1a1a-4c86-890e-6baee40e4f18">Wegverbinding</a>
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
<h5>Overzicht relaties van GebiedsontsluitingswegGesloten</h5>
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
GebiedsontsluitingswegGesloten <a class="link" href="#informatiemodel_imibro_conceptueel_domein_wegennetwerk_objecttype_gebiedsontsluitingsweg_gesloten_generalisatie_wegverbinding" data-md-ref="450bf71d-33e4-4c6a-9b9e-161dd142f633">is specialisatie van</a>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_wegennetwerk_objecttype_wegverbinding" data-md-ref="38c4192e-1a1a-4c86-890e-6baee40e4f18">Wegverbinding</a>
</td>
<td>
Een (onverharde/verharde) voorziening die bedoeld is voor het afwikkelen van het verkeer.</td>
</tr>
</tbody>
</table>
</section>

</section>

<section id="informatiemodel_imibro_conceptueel_domein_wegennetwerk_objecttype_gebiedsontsluitingsweg_open" data-md-element="57a22073-e4ac-4040-8ae3-b3dd6959b1f9" data-md-kind="Objecttype">
<h6>GebiedsontsluitingswegOpen</h6>

<table style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#GebiedsontsluitingswegOpen</td>
</tr>
<tr data-md-field="naam">
<th>Naam</th>
<td>GebiedsontsluitingswegOpen</td>
</tr>
<tr data-md-field="alias">
<th>Alias</th>
<td>Gebiedsontsluitingsweg open</td>
</tr>
<tr data-md-field="herkomst" data-md-detail>
<th>Herkomst</th>
<td>EMSO</td>
</tr>
<tr data-md-field="definitie" data-md-definition>
<th>Definitie</th>
<td>Verbindt een auto(snel)weg met een erftoegangsweg waar wel land- en bosbouwverkeer is toegestaan.</td>
</tr>
<tr data-md-field="herkomstDefinitie" data-md-detail>
<th>Herkomst definitie</th>
<td>EMSO</td>
</tr>
<tr data-md-field="begrip">
<th>Begrip</th>
<td>
<a href="https://definities.geostandaarden.nl/ibro/id/begrip/gebiedsontsluitingsweg_open">https://definities.geostandaarden.nl/ibro/id/begrip/gebiedsontsluitingsweg_open</a></td>
</tr>
<tr data-md-field="datumOpname" data-md-detail>
<th>Datum opname</th>
<td>2025-06-30</td>
</tr>
<tbody>
</tbody>
</table>

<section class="notoc">
<h5>Details generalisaties van GebiedsontsluitingswegOpen</h5>
<table id="informatiemodel_imibro_conceptueel_domein_wegennetwerk_objecttype_gebiedsontsluitingsweg_open_generalisatie_wegverbinding" data-md-element="c2291674-9397-4d5d-9467-1a2ed4b38cc4" data-md-kind="Generalisatie" style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#GebiedsontsluitingswegOpen.generalisatie-Wegverbinding</td>
</tr>
<tr data-md-field="subtype">
<th>Subtype</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_wegennetwerk_objecttype_gebiedsontsluitingsweg_open" data-md-ref="57a22073-e4ac-4040-8ae3-b3dd6959b1f9">GebiedsontsluitingswegOpen</a>
</td>
</tr>
<tr data-md-field="supertype">
<th>Supertype</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_wegennetwerk_objecttype_wegverbinding" data-md-ref="38c4192e-1a1a-4c86-890e-6baee40e4f18">Wegverbinding</a>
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
<h5>Overzicht relaties van GebiedsontsluitingswegOpen</h5>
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
GebiedsontsluitingswegOpen <a class="link" href="#informatiemodel_imibro_conceptueel_domein_wegennetwerk_objecttype_gebiedsontsluitingsweg_open_generalisatie_wegverbinding" data-md-ref="c2291674-9397-4d5d-9467-1a2ed4b38cc4">is specialisatie van</a>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_wegennetwerk_objecttype_wegverbinding" data-md-ref="38c4192e-1a1a-4c86-890e-6baee40e4f18">Wegverbinding</a>
</td>
<td>
Een (onverharde/verharde) voorziening die bedoeld is voor het afwikkelen van het verkeer.</td>
</tr>
</tbody>
</table>
</section>

</section>

<section id="informatiemodel_imibro_conceptueel_domein_wegennetwerk_objecttype_ruiterpad" data-md-element="ba53947a-2b79-4dd0-8129-9328cffd03d6" data-md-kind="Objecttype">
<h6>Ruiterpad</h6>

<table style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#Ruiterpad</td>
</tr>
<tr data-md-field="naam">
<th>Naam</th>
<td>Ruiterpad</td>
</tr>
<tr data-md-field="herkomst" data-md-detail>
<th>Herkomst</th>
<td>EMSO</td>
</tr>
<tr data-md-field="definitie" data-md-definition>
<th>Definitie</th>
<td>Vrij liggend pad (zonder naast/parallel liggende weg) waarvan ruiters gebruik dienen te maken.</td>
</tr>
<tr data-md-field="herkomstDefinitie" data-md-detail>
<th>Herkomst definitie</th>
<td>EMSO</td>
</tr>
<tr data-md-field="begrip">
<th>Begrip</th>
<td>
<a href="https://definities.geostandaarden.nl/ibro/id/begrip/ruiterpad">https://definities.geostandaarden.nl/ibro/id/begrip/ruiterpad</a></td>
</tr>
<tr data-md-field="datumOpname" data-md-detail>
<th>Datum opname</th>
<td>2025-06-30</td>
</tr>
<tbody>
</tbody>
</table>

<section class="notoc">
<h5>Details generalisaties van Ruiterpad</h5>
<table id="informatiemodel_imibro_conceptueel_domein_wegennetwerk_objecttype_ruiterpad_generalisatie_wegverbinding" data-md-element="d52742ea-08e1-4bf4-879e-75da6f77dd52" data-md-kind="Generalisatie" style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#Ruiterpad.generalisatie-Wegverbinding</td>
</tr>
<tr data-md-field="subtype">
<th>Subtype</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_wegennetwerk_objecttype_ruiterpad" data-md-ref="ba53947a-2b79-4dd0-8129-9328cffd03d6">Ruiterpad</a>
</td>
</tr>
<tr data-md-field="supertype">
<th>Supertype</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_wegennetwerk_objecttype_wegverbinding" data-md-ref="38c4192e-1a1a-4c86-890e-6baee40e4f18">Wegverbinding</a>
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
<h5>Overzicht relaties van Ruiterpad</h5>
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
Ruiterpad <a class="link" href="#informatiemodel_imibro_conceptueel_domein_wegennetwerk_objecttype_ruiterpad_generalisatie_wegverbinding" data-md-ref="d52742ea-08e1-4bf4-879e-75da6f77dd52">is specialisatie van</a>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_wegennetwerk_objecttype_wegverbinding" data-md-ref="38c4192e-1a1a-4c86-890e-6baee40e4f18">Wegverbinding</a>
</td>
<td>
Een (onverharde/verharde) voorziening die bedoeld is voor het afwikkelen van het verkeer.</td>
</tr>
</tbody>
</table>
</section>

</section>

<section id="informatiemodel_imibro_conceptueel_domein_wegennetwerk_objecttype_veerverbinding" data-md-element="babe2ffe-7fc1-441b-93ea-73bab46ec60e" data-md-kind="Objecttype">
<h6>Veerverbinding</h6>

<table style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#Veerverbinding</td>
</tr>
<tr data-md-field="naam">
<th>Naam</th>
<td>Veerverbinding</td>
</tr>
<tr data-md-field="herkomst" data-md-detail>
<th>Herkomst</th>
<td>EMSO</td>
</tr>
<tr data-md-field="definitie" data-md-definition>
<th>Definitie</th>
<td>Geregelde wegverbinding per vaartuig bestemd voor (on)bepaald hoofdverkeersgebruik.</td>
</tr>
<tr data-md-field="herkomstDefinitie" data-md-detail>
<th>Herkomst definitie</th>
<td>EMSO</td>
</tr>
<tr data-md-field="begrip">
<th>Begrip</th>
<td>
<a href="https://definities.geostandaarden.nl/ibro/id/begrip/veerverbinding">https://definities.geostandaarden.nl/ibro/id/begrip/veerverbinding</a></td>
</tr>
<tr data-md-field="datumOpname" data-md-detail>
<th>Datum opname</th>
<td>2025-06-30</td>
</tr>
<tbody>
</tbody>
</table>

<section class="notoc">
<h5>Details generalisaties van Veerverbinding</h5>
<table id="informatiemodel_imibro_conceptueel_domein_wegennetwerk_objecttype_veerverbinding_generalisatie_wegverbinding" data-md-element="8b0c0b28-2a62-4bfb-8efc-af3352de9332" data-md-kind="Generalisatie" style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#Veerverbinding.generalisatie-Wegverbinding</td>
</tr>
<tr data-md-field="subtype">
<th>Subtype</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_wegennetwerk_objecttype_veerverbinding" data-md-ref="babe2ffe-7fc1-441b-93ea-73bab46ec60e">Veerverbinding</a>
</td>
</tr>
<tr data-md-field="supertype">
<th>Supertype</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_wegennetwerk_objecttype_wegverbinding" data-md-ref="38c4192e-1a1a-4c86-890e-6baee40e4f18">Wegverbinding</a>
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
<h5>Overzicht relaties van Veerverbinding</h5>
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
Veerverbinding <a class="link" href="#informatiemodel_imibro_conceptueel_domein_wegennetwerk_objecttype_veerverbinding_generalisatie_wegverbinding" data-md-ref="8b0c0b28-2a62-4bfb-8efc-af3352de9332">is specialisatie van</a>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_wegennetwerk_objecttype_wegverbinding" data-md-ref="38c4192e-1a1a-4c86-890e-6baee40e4f18">Wegverbinding</a>
</td>
<td>
Een (onverharde/verharde) voorziening die bedoeld is voor het afwikkelen van het verkeer.</td>
</tr>
</tbody>
</table>
</section>

</section>

<section id="informatiemodel_imibro_conceptueel_domein_wegennetwerk_objecttype_voetgangerszone" data-md-element="246c381d-a8cf-4b8b-ba75-d21bda5aa4da" data-md-kind="Objecttype">
<h6>Voetgangerszone</h6>

<table style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#Voetgangerszone</td>
</tr>
<tr data-md-field="naam">
<th>Naam</th>
<td>Voetgangerszone</td>
</tr>
<tr data-md-field="herkomst" data-md-detail>
<th>Herkomst</th>
<td>EMSO</td>
</tr>
<tr data-md-field="definitie" data-md-definition>
<th>Definitie</th>
<td>Wegverbinding die bedoeld is voor voetgangers met uitzondering van fietsers en bestemmingsverkeer en, tussen bepaalde tijden, andere verkeersgebruikers.</td>
</tr>
<tr data-md-field="herkomstDefinitie" data-md-detail>
<th>Herkomst definitie</th>
<td>EMSO</td>
</tr>
<tr data-md-field="begrip">
<th>Begrip</th>
<td>
<a href="https://definities.geostandaarden.nl/ibro/id/begrip/voetgangerszone">https://definities.geostandaarden.nl/ibro/id/begrip/voetgangerszone</a></td>
</tr>
<tr data-md-field="datumOpname" data-md-detail>
<th>Datum opname</th>
<td>2025-06-30</td>
</tr>
<tbody>
</tbody>
</table>

<section class="notoc">
<h5>Details generalisaties van Voetgangerszone</h5>
<table id="informatiemodel_imibro_conceptueel_domein_wegennetwerk_objecttype_voetgangerszone_generalisatie_wegverbinding" data-md-element="6a25c561-a15b-4eda-9d16-ee4cdb4e7d5a" data-md-kind="Generalisatie" style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#Voetgangerszone.generalisatie-Wegverbinding</td>
</tr>
<tr data-md-field="subtype">
<th>Subtype</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_wegennetwerk_objecttype_voetgangerszone" data-md-ref="246c381d-a8cf-4b8b-ba75-d21bda5aa4da">Voetgangerszone</a>
</td>
</tr>
<tr data-md-field="supertype">
<th>Supertype</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_wegennetwerk_objecttype_wegverbinding" data-md-ref="38c4192e-1a1a-4c86-890e-6baee40e4f18">Wegverbinding</a>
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
<h5>Overzicht relaties van Voetgangerszone</h5>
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
Voetgangerszone <a class="link" href="#informatiemodel_imibro_conceptueel_domein_wegennetwerk_objecttype_voetgangerszone_generalisatie_wegverbinding" data-md-ref="6a25c561-a15b-4eda-9d16-ee4cdb4e7d5a">is specialisatie van</a>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_wegennetwerk_objecttype_wegverbinding" data-md-ref="38c4192e-1a1a-4c86-890e-6baee40e4f18">Wegverbinding</a>
</td>
<td>
Een (onverharde/verharde) voorziening die bedoeld is voor het afwikkelen van het verkeer.</td>
</tr>
</tbody>
</table>
</section>

</section>

<section id="informatiemodel_imibro_conceptueel_domein_wegennetwerk_objecttype_voetpad" data-md-element="cd2c4046-546c-4a15-a666-1c164380e690" data-md-kind="Objecttype">
<h6>Voetpad</h6>

<table style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#Voetpad</td>
</tr>
<tr data-md-field="naam">
<th>Naam</th>
<td>Voetpad</td>
</tr>
<tr data-md-field="herkomst" data-md-detail>
<th>Herkomst</th>
<td>EMSO</td>
</tr>
<tr data-md-field="definitie" data-md-definition>
<th>Definitie</th>
<td>Vrij liggend pad (zonder naast/parallel liggende weg) waarvan voetgangers gebruik dienen te maken.</td>
</tr>
<tr data-md-field="herkomstDefinitie" data-md-detail>
<th>Herkomst definitie</th>
<td>EMSO</td>
</tr>
<tr data-md-field="toelichting">
<th>Toelichting</th>
<td>RVV-Bordaanduiding: G7</td>
</tr>
<tr data-md-field="begrip">
<th>Begrip</th>
<td>
<a href="https://definities.geostandaarden.nl/ibro/id/begrip/voetpad">https://definities.geostandaarden.nl/ibro/id/begrip/voetpad</a></td>
</tr>
<tr data-md-field="datumOpname" data-md-detail>
<th>Datum opname</th>
<td>2025-06-30</td>
</tr>
<tbody>
</tbody>
</table>

<section class="notoc">
<h5>Details generalisaties van Voetpad</h5>
<table id="informatiemodel_imibro_conceptueel_domein_wegennetwerk_objecttype_voetpad_generalisatie_wegverbinding" data-md-element="bc04683f-b7bd-4f74-bbc4-7c7a86f2f917" data-md-kind="Generalisatie" style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#Voetpad.generalisatie-Wegverbinding</td>
</tr>
<tr data-md-field="subtype">
<th>Subtype</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_wegennetwerk_objecttype_voetpad" data-md-ref="cd2c4046-546c-4a15-a666-1c164380e690">Voetpad</a>
</td>
</tr>
<tr data-md-field="supertype">
<th>Supertype</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_wegennetwerk_objecttype_wegverbinding" data-md-ref="38c4192e-1a1a-4c86-890e-6baee40e4f18">Wegverbinding</a>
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
<h5>Overzicht relaties van Voetpad</h5>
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
Voetpad <a class="link" href="#informatiemodel_imibro_conceptueel_domein_wegennetwerk_objecttype_voetpad_generalisatie_wegverbinding" data-md-ref="bc04683f-b7bd-4f74-bbc4-7c7a86f2f917">is specialisatie van</a>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_wegennetwerk_objecttype_wegverbinding" data-md-ref="38c4192e-1a1a-4c86-890e-6baee40e4f18">Wegverbinding</a>
</td>
<td>
Een (onverharde/verharde) voorziening die bedoeld is voor het afwikkelen van het verkeer.</td>
</tr>
</tbody>
</table>
</section>

</section>

<section id="informatiemodel_imibro_conceptueel_domein_wegennetwerk_objecttype_voetpad_op_trap" data-md-element="05c5472b-6969-4c5f-b1cd-4fcf9fea7556" data-md-kind="Objecttype">
<h6>VoetpadOpTrap</h6>

<table style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#VoetpadOpTrap</td>
</tr>
<tr data-md-field="naam">
<th>Naam</th>
<td>VoetpadOpTrap</td>
</tr>
<tr data-md-field="herkomst" data-md-detail>
<th>Herkomst</th>
<td>BGT</td>
</tr>
<tr data-md-field="definitie" data-md-definition>
<th>Definitie</th>
<td>Voetpad op verkeersinfrastructurele voorziening bestaande uit een constructie van treden, waarop men een hoger of lager gelegen plaats kan bereiken.</td>
</tr>
<tr data-md-field="herkomstDefinitie" data-md-detail>
<th>Herkomst definitie</th>
<td>BGT 1.2</td>
</tr>
<tr data-md-field="begrip">
<th>Begrip</th>
<td>
<a href="https://definities.geostandaarden.nl/ibro/id/begrip/voetpad_op_trap">https://definities.geostandaarden.nl/ibro/id/begrip/voetpad_op_trap</a></td>
</tr>
<tr data-md-field="datumOpname" data-md-detail>
<th>Datum opname</th>
<td>2025-06-30</td>
</tr>
<tbody>
</tbody>
</table>

<section class="notoc">
<h5>Details generalisaties van VoetpadOpTrap</h5>
<table id="informatiemodel_imibro_conceptueel_domein_wegennetwerk_objecttype_voetpad_op_trap_generalisatie_wegverbinding" data-md-element="583f224c-d6d7-437c-adf2-3004025fd6f4" data-md-kind="Generalisatie" style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#VoetpadOpTrap.generalisatie-Wegverbinding</td>
</tr>
<tr data-md-field="subtype">
<th>Subtype</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_wegennetwerk_objecttype_voetpad_op_trap" data-md-ref="05c5472b-6969-4c5f-b1cd-4fcf9fea7556">VoetpadOpTrap</a>
</td>
</tr>
<tr data-md-field="supertype">
<th>Supertype</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_wegennetwerk_objecttype_wegverbinding" data-md-ref="38c4192e-1a1a-4c86-890e-6baee40e4f18">Wegverbinding</a>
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
<h5>Overzicht relaties van VoetpadOpTrap</h5>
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
VoetpadOpTrap <a class="link" href="#informatiemodel_imibro_conceptueel_domein_wegennetwerk_objecttype_voetpad_op_trap_generalisatie_wegverbinding" data-md-ref="583f224c-d6d7-437c-adf2-3004025fd6f4">is specialisatie van</a>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_wegennetwerk_objecttype_wegverbinding" data-md-ref="38c4192e-1a1a-4c86-890e-6baee40e4f18">Wegverbinding</a>
</td>
<td>
Een (onverharde/verharde) voorziening die bedoeld is voor het afwikkelen van het verkeer.</td>
</tr>
</tbody>
</table>
</section>

</section>
</section>

<section id="informatiemodel_imibro_conceptueel_domein_wegennetwerk_objecttype_baanverbinding" data-md-element="ce9b7c3e-92f2-41a0-972e-a308e5b37114" data-md-kind="Objecttype">
<h5>Baanverbinding</h5>

<table style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#Baanverbinding</td>
</tr>
<tr data-md-field="naam">
<th>Naam</th>
<td>Baanverbinding</td>
</tr>
<tr data-md-field="herkomst" data-md-detail>
<th>Herkomst</th>
<td>EMSO</td>
</tr>
<tr data-md-field="definitie" data-md-definition>
<th>Definitie</th>
<td>Aaneengesloten deel van een weg dat bedoeld is voor bepaalde groepen verkeersgebruikers.</td>
</tr>
<tr data-md-field="herkomstDefinitie" data-md-detail>
<th>Herkomst definitie</th>
<td>EMSO</td>
</tr>
<tr data-md-field="begrip">
<th>Begrip</th>
<td>
<a href="https://definities.geostandaarden.nl/ibro/id/begrip/baan">https://definities.geostandaarden.nl/ibro/id/begrip/baan</a></td>
</tr>
<tr data-md-field="datumOpname" data-md-detail>
<th>Datum opname</th>
<td>2025-06-30</td>
</tr>
<tbody>
</tbody>
</table>

<section class="notoc">
<h5>Details generalisaties van Baanverbinding</h5>
<table id="informatiemodel_imibro_conceptueel_domein_wegennetwerk_objecttype_baanverbinding_generalisatie_wegverkeerruimteverbinding" data-md-element="a9bc01c6-0e50-4bec-adcf-ee6546eb6c90" data-md-kind="Generalisatie" style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#Baanverbinding.generalisatie-Wegverkeerruimteverbinding</td>
</tr>
<tr data-md-field="subtype">
<th>Subtype</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_wegennetwerk_objecttype_baanverbinding" data-md-ref="ce9b7c3e-92f2-41a0-972e-a308e5b37114">Baanverbinding</a>
</td>
</tr>
<tr data-md-field="supertype">
<th>Supertype</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_wegennetwerk_objecttype_wegverkeerruimteverbinding" data-md-ref="ce860df5-31e2-4741-9bb7-06cf1204a83f">Wegverkeerruimteverbinding</a>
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
<h5>Overzicht attribuutsoorten van Baanverbinding</h5>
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
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_wegennetwerk_objecttype_baanverbinding_attribuutsoort_afritnummer" data-md-ref="b7590cde-600c-40e0-b100-1f472eed409d">afritnummer</a>
</td>
<td>
Nummer toegekend aan een verbindingsbaan</td>
<td>
<a class="external-link" href="https://docs.geostandaarden.nl/mim/mim/#primitief-datatype-1"> Integer</a>
</td>
<td>
1</td>
</tr>
</tbody>
</table>
</section>

<section class="notoc">
<h5>Overzicht relaties van Baanverbinding</h5>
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
Baanverbinding <a class="link" href="#informatiemodel_imibro_conceptueel_domein_wegennetwerk_objecttype_baanverbinding_relatiesoort_is_onderdeel_van" data-md-ref="f083393a-8378-4c26-87d5-dafd626bfa86">isOnderdeelVan</a>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_wegennetwerk_objecttype_wegverbinding" data-md-ref="38c4192e-1a1a-4c86-890e-6baee40e4f18">Wegverbinding</a>
[ 1 ]
</td>
<td>
Object waar dit object onderdeel van uit maakt.</td>
</tr>
<tr>
<td>
Baanverbinding <a class="link" href="#informatiemodel_imibro_conceptueel_domein_wegennetwerk_objecttype_baanverbinding_relatiesoort_heeft_hectometerpunt" data-md-ref="144ee21c-aaef-4b4c-b6b1-9df28b0e9459">heeftHectometerpunt</a>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_wegennetwerk_objecttype_hectometerpunt" data-md-ref="bf9034fb-350d-4ad4-b8b4-8020091ea036">Hectometerpunt</a>
[ 0..* ]
</td>
<td>
Hectometerpunt dat dit object heeft.</td>
</tr>
<tr>
<td>
Baanverbinding <a class="link" href="#informatiemodel_imibro_conceptueel_domein_wegennetwerk_objecttype_baanverbinding_generalisatie_wegverkeerruimteverbinding" data-md-ref="a9bc01c6-0e50-4bec-adcf-ee6546eb6c90">is specialisatie van</a>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_wegennetwerk_objecttype_wegverkeerruimteverbinding" data-md-ref="ce860df5-31e2-4741-9bb7-06cf1204a83f">Wegverkeerruimteverbinding</a>
</td>
<td>
Transportverbinding ten behoeve van wegverkeer.</td>
</tr>
</tbody>
</table>
</section>

<section class="notoc">
<h5>Details attribuutsoorten van Baanverbinding</h5>
<section class="notoc" id="informatiemodel_imibro_conceptueel_domein_wegennetwerk_objecttype_baanverbinding_attribuutsoort_afritnummer" data-md-element="b7590cde-600c-40e0-b100-1f472eed409d" data-md-kind="Attribuutsoort">
<h6>afritnummer</h6>
<p><strong>Attribuutsoort afritnummer van <a class="link" href="#informatiemodel_imibro_conceptueel_domein_wegennetwerk_objecttype_baanverbinding" data-md-ref="ce9b7c3e-92f2-41a0-972e-a308e5b37114">Baanverbinding</a></strong></p><table style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#afritnummer</td>
</tr>
<tr data-md-field="naam">
<th>Naam</th>
<td>afritnummer</td>
</tr>
<tr data-md-field="herkomst" data-md-detail>
<th>Herkomst</th>
<td>EMSO</td>
</tr>
<tr data-md-field="definitie" data-md-definition>
<th>Definitie</th>
<td>Nummer toegekend aan een verbindingsbaan</td>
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
</section>

<section class="notoc">
<h5>Details Relatiesoorten van Baanverbinding</h5>
<section class="notoc" id="informatiemodel_imibro_conceptueel_domein_wegennetwerk_objecttype_baanverbinding_relatiesoort_is_onderdeel_van" data-md-element="f083393a-8378-4c26-87d5-dafd626bfa86" data-md-kind="Relatiesoort">
<h6>isOnderdeelVan</h6>
<p><strong>Relatiesoort isOnderdeelVan van <a class="link" href="#informatiemodel_imibro_conceptueel_domein_wegennetwerk_objecttype_baanverbinding" data-md-ref="ce9b7c3e-92f2-41a0-972e-a308e5b37114">Baanverbinding</a></strong></p><table style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#isOnderdeelVan</td>
</tr>
<tr data-md-field="naam">
<th>Naam</th>
<td>isOnderdeelVan</td>
</tr>
<tr data-md-field="alias">
<th>Alias</th>
<td>is onderdeel van</td>
</tr>
<tr data-md-field="herkomst" data-md-detail>
<th>Herkomst</th>
<td>EMSO</td>
</tr>
<tr data-md-field="definitie" data-md-definition>
<th>Definitie</th>
<td>Object waar dit object onderdeel van uit maakt.</td>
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
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_wegennetwerk_objecttype_baanverbinding" data-md-ref="ce9b7c3e-92f2-41a0-972e-a308e5b37114">Baanverbinding</a>
</td>
</tr>
<tr data-md-field="doel">
<th>Doel</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_wegennetwerk_objecttype_wegverbinding" data-md-ref="38c4192e-1a1a-4c86-890e-6baee40e4f18">Wegverbinding</a>
</td>
</tr>
<tbody>
</tbody>
</table>
</section>
<section class="notoc" id="informatiemodel_imibro_conceptueel_domein_wegennetwerk_objecttype_baanverbinding_relatiesoort_heeft_hectometerpunt" data-md-element="144ee21c-aaef-4b4c-b6b1-9df28b0e9459" data-md-kind="Relatiesoort">
<h6>heeftHectometerpunt</h6>
<p><strong>Relatiesoort heeftHectometerpunt van <a class="link" href="#informatiemodel_imibro_conceptueel_domein_wegennetwerk_objecttype_baanverbinding" data-md-ref="ce9b7c3e-92f2-41a0-972e-a308e5b37114">Baanverbinding</a></strong></p><table style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#heeftHectometerpunt</td>
</tr>
<tr data-md-field="naam">
<th>Naam</th>
<td>heeftHectometerpunt</td>
</tr>
<tr data-md-field="alias">
<th>Alias</th>
<td>heeft hectometerpunt</td>
</tr>
<tr data-md-field="herkomst" data-md-detail>
<th>Herkomst</th>
<td>EMSO</td>
</tr>
<tr data-md-field="definitie" data-md-definition>
<th>Definitie</th>
<td>Hectometerpunt dat dit object heeft.</td>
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
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_wegennetwerk_objecttype_baanverbinding" data-md-ref="ce9b7c3e-92f2-41a0-972e-a308e5b37114">Baanverbinding</a>
</td>
</tr>
<tr data-md-field="doel">
<th>Doel</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_wegennetwerk_objecttype_hectometerpunt" data-md-ref="bf9034fb-350d-4ad4-b8b4-8020091ea036">Hectometerpunt</a>
</td>
</tr>
<tbody>
</tbody>
</table>
</section>
</section>

<section id="informatiemodel_imibro_conceptueel_domein_wegennetwerk_objecttype_busbaan" data-md-element="f1f33e2f-6a0a-4e84-8b02-a675a7414bc0" data-md-kind="Objecttype">
<h6>Busbaan</h6>

<table style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#Busbaan</td>
</tr>
<tr data-md-field="naam">
<th>Naam</th>
<td>Busbaan</td>
</tr>
<tr data-md-field="herkomst" data-md-detail>
<th>Herkomst</th>
<td>EMSO</td>
</tr>
<tr data-md-field="definitie" data-md-definition>
<th>Definitie</th>
<td>Rijbaan waarop het woord «BUS» of «LIJNBUS» is aangebracht.</td>
</tr>
<tr data-md-field="herkomstDefinitie" data-md-detail>
<th>Herkomst definitie</th>
<td>EMSO</td>
</tr>
<tr data-md-field="begrip">
<th>Begrip</th>
<td>
<a href="https://definities.geostandaarden.nl/ibro/id/begrip/busbaan">https://definities.geostandaarden.nl/ibro/id/begrip/busbaan</a></td>
</tr>
<tr data-md-field="datumOpname" data-md-detail>
<th>Datum opname</th>
<td>2025-06-30</td>
</tr>
<tbody>
</tbody>
</table>

<section class="notoc">
<h5>Details generalisaties van Busbaan</h5>
<table id="informatiemodel_imibro_conceptueel_domein_wegennetwerk_objecttype_busbaan_generalisatie_baanverbinding" data-md-element="86ab4e53-786e-4707-a734-7181ff23ee6a" data-md-kind="Generalisatie" style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#Busbaan.generalisatie-Baanverbinding</td>
</tr>
<tr data-md-field="subtype">
<th>Subtype</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_wegennetwerk_objecttype_busbaan" data-md-ref="f1f33e2f-6a0a-4e84-8b02-a675a7414bc0">Busbaan</a>
</td>
</tr>
<tr data-md-field="supertype">
<th>Supertype</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_wegennetwerk_objecttype_baanverbinding" data-md-ref="ce9b7c3e-92f2-41a0-972e-a308e5b37114">Baanverbinding</a>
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
<h5>Overzicht relaties van Busbaan</h5>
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
Busbaan <a class="link" href="#informatiemodel_imibro_conceptueel_domein_wegennetwerk_objecttype_busbaan_generalisatie_baanverbinding" data-md-ref="86ab4e53-786e-4707-a734-7181ff23ee6a">is specialisatie van</a>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_wegennetwerk_objecttype_baanverbinding" data-md-ref="ce9b7c3e-92f2-41a0-972e-a308e5b37114">Baanverbinding</a>
</td>
<td>
Aaneengesloten deel van een weg dat bedoeld is voor bepaalde groepen verkeersgebruikers.</td>
</tr>
</tbody>
</table>
</section>

</section>

<section id="informatiemodel_imibro_conceptueel_domein_wegennetwerk_objecttype_fietspadbaan" data-md-element="dc9ff20b-bbe3-4adb-8637-6863e2daef03" data-md-kind="Objecttype">
<h6>Fietspadbaan</h6>

<table style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#Fietspadbaan</td>
</tr>
<tr data-md-field="naam">
<th>Naam</th>
<td>Fietspadbaan</td>
</tr>
<tr data-md-field="herkomst" data-md-detail>
<th>Herkomst</th>
<td>EMSO</td>
</tr>
<tr data-md-field="definitie" data-md-definition>
<th>Definitie</th>
<td>Baan aanliggend/parallel aan de hoofdrijbaan, al dan niet gescheiden, waar fietsers, snorfietsers en bromfietsers gebruik van dienen te maken.</td>
</tr>
<tr data-md-field="herkomstDefinitie" data-md-detail>
<th>Herkomst definitie</th>
<td>EMSO</td>
</tr>
<tr data-md-field="toelichting">
<th>Toelichting</th>
<td>RVV-Bordaanduiding: G12a</td>
</tr>
<tr data-md-field="begrip">
<th>Begrip</th>
<td>
<a href="https://definities.geostandaarden.nl/ibro/id/begrip/fietspadbaan">https://definities.geostandaarden.nl/ibro/id/begrip/fietspadbaan</a></td>
</tr>
<tr data-md-field="datumOpname" data-md-detail>
<th>Datum opname</th>
<td>2025-06-30</td>
</tr>
<tbody>
</tbody>
</table>

<section class="notoc">
<h5>Details generalisaties van Fietspadbaan</h5>
<table id="informatiemodel_imibro_conceptueel_domein_wegennetwerk_objecttype_fietspadbaan_generalisatie_baanverbinding" data-md-element="cbedbf5b-c7ef-4ae8-b399-488541050646" data-md-kind="Generalisatie" style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#Fietspadbaan.generalisatie-Baanverbinding</td>
</tr>
<tr data-md-field="subtype">
<th>Subtype</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_wegennetwerk_objecttype_fietspadbaan" data-md-ref="dc9ff20b-bbe3-4adb-8637-6863e2daef03">Fietspadbaan</a>
</td>
</tr>
<tr data-md-field="supertype">
<th>Supertype</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_wegennetwerk_objecttype_baanverbinding" data-md-ref="ce9b7c3e-92f2-41a0-972e-a308e5b37114">Baanverbinding</a>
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
<h5>Overzicht relaties van Fietspadbaan</h5>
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
Fietspadbaan <a class="link" href="#informatiemodel_imibro_conceptueel_domein_wegennetwerk_objecttype_fietspadbaan_generalisatie_baanverbinding" data-md-ref="cbedbf5b-c7ef-4ae8-b399-488541050646">is specialisatie van</a>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_wegennetwerk_objecttype_baanverbinding" data-md-ref="ce9b7c3e-92f2-41a0-972e-a308e5b37114">Baanverbinding</a>
</td>
<td>
Aaneengesloten deel van een weg dat bedoeld is voor bepaalde groepen verkeersgebruikers.</td>
</tr>
</tbody>
</table>
</section>

</section>

<section id="informatiemodel_imibro_conceptueel_domein_wegennetwerk_objecttype_fietsveer" data-md-element="76ac6388-b469-420e-9367-13947b3b470e" data-md-kind="Objecttype">
<h6>Fietsveer</h6>

<table style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#Fietsveer</td>
</tr>
<tr data-md-field="naam">
<th>Naam</th>
<td>Fietsveer</td>
</tr>
<tr data-md-field="herkomst" data-md-detail>
<th>Herkomst</th>
<td>EMSO</td>
</tr>
<tr data-md-field="definitie" data-md-definition>
<th>Definitie</th>
<td>Geregelde verbinding per vaartuig bestemd voor het fietsverkeer en snorfietsen.</td>
</tr>
<tr data-md-field="herkomstDefinitie" data-md-detail>
<th>Herkomst definitie</th>
<td>EMSO</td>
</tr>
<tr data-md-field="begrip">
<th>Begrip</th>
<td>
<a href="https://definities.geostandaarden.nl/ibro/id/begrip/fietsveer">https://definities.geostandaarden.nl/ibro/id/begrip/fietsveer</a></td>
</tr>
<tr data-md-field="datumOpname" data-md-detail>
<th>Datum opname</th>
<td>2025-06-30</td>
</tr>
<tbody>
</tbody>
</table>

<section class="notoc">
<h5>Details generalisaties van Fietsveer</h5>
<table id="informatiemodel_imibro_conceptueel_domein_wegennetwerk_objecttype_fietsveer_generalisatie_baanverbinding" data-md-element="fbd9251c-8ac9-43a7-8540-d31391c3ef52" data-md-kind="Generalisatie" style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#Fietsveer.generalisatie-Baanverbinding</td>
</tr>
<tr data-md-field="subtype">
<th>Subtype</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_wegennetwerk_objecttype_fietsveer" data-md-ref="76ac6388-b469-420e-9367-13947b3b470e">Fietsveer</a>
</td>
</tr>
<tr data-md-field="supertype">
<th>Supertype</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_wegennetwerk_objecttype_baanverbinding" data-md-ref="ce9b7c3e-92f2-41a0-972e-a308e5b37114">Baanverbinding</a>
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
<h5>Overzicht relaties van Fietsveer</h5>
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
Fietsveer <a class="link" href="#informatiemodel_imibro_conceptueel_domein_wegennetwerk_objecttype_fietsveer_generalisatie_baanverbinding" data-md-ref="fbd9251c-8ac9-43a7-8540-d31391c3ef52">is specialisatie van</a>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_wegennetwerk_objecttype_baanverbinding" data-md-ref="ce9b7c3e-92f2-41a0-972e-a308e5b37114">Baanverbinding</a>
</td>
<td>
Aaneengesloten deel van een weg dat bedoeld is voor bepaalde groepen verkeersgebruikers.</td>
</tr>
</tbody>
</table>
</section>

</section>

<section id="informatiemodel_imibro_conceptueel_domein_wegennetwerk_objecttype_hoofdrijbaan" data-md-element="413ff6b5-b960-4114-91bd-8ca98d2c0c7a" data-md-kind="Objecttype">
<h6>Hoofdrijbaan</h6>

<table style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#Hoofdrijbaan</td>
</tr>
<tr data-md-field="naam">
<th>Naam</th>
<td>Hoofdrijbaan</td>
</tr>
<tr data-md-field="herkomst" data-md-detail>
<th>Herkomst</th>
<td>EMSO</td>
</tr>
<tr data-md-field="definitie" data-md-definition>
<th>Definitie</th>
<td>Verkeer dragende baan bestemd voor doorgaand verkeer.</td>
</tr>
<tr data-md-field="herkomstDefinitie" data-md-detail>
<th>Herkomst definitie</th>
<td>EMSO</td>
</tr>
<tr data-md-field="begrip">
<th>Begrip</th>
<td>
<a href="https://definities.geostandaarden.nl/ibro/id/begrip/hoofdrijbaan">https://definities.geostandaarden.nl/ibro/id/begrip/hoofdrijbaan</a></td>
</tr>
<tr data-md-field="datumOpname" data-md-detail>
<th>Datum opname</th>
<td>2025-06-30</td>
</tr>
<tbody>
</tbody>
</table>

<section class="notoc">
<h5>Details generalisaties van Hoofdrijbaan</h5>
<table id="informatiemodel_imibro_conceptueel_domein_wegennetwerk_objecttype_hoofdrijbaan_generalisatie_baanverbinding" data-md-element="5a6d5daf-177c-42fe-a61f-c77b8eff37ed" data-md-kind="Generalisatie" style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#Hoofdrijbaan.generalisatie-Baanverbinding</td>
</tr>
<tr data-md-field="subtype">
<th>Subtype</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_wegennetwerk_objecttype_hoofdrijbaan" data-md-ref="413ff6b5-b960-4114-91bd-8ca98d2c0c7a">Hoofdrijbaan</a>
</td>
</tr>
<tr data-md-field="supertype">
<th>Supertype</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_wegennetwerk_objecttype_baanverbinding" data-md-ref="ce9b7c3e-92f2-41a0-972e-a308e5b37114">Baanverbinding</a>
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
<h5>Overzicht relaties van Hoofdrijbaan</h5>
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
Hoofdrijbaan <a class="link" href="#informatiemodel_imibro_conceptueel_domein_wegennetwerk_objecttype_hoofdrijbaan_generalisatie_baanverbinding" data-md-ref="5a6d5daf-177c-42fe-a61f-c77b8eff37ed">is specialisatie van</a>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_wegennetwerk_objecttype_baanverbinding" data-md-ref="ce9b7c3e-92f2-41a0-972e-a308e5b37114">Baanverbinding</a>
</td>
<td>
Aaneengesloten deel van een weg dat bedoeld is voor bepaalde groepen verkeersgebruikers.</td>
</tr>
</tbody>
</table>
</section>

</section>

<section id="informatiemodel_imibro_conceptueel_domein_wegennetwerk_objecttype_parallelbaan" data-md-element="0376674b-4601-4949-b96f-54289972a1e7" data-md-kind="Objecttype">
<h6>Parallelbaan</h6>

<table style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#Parallelbaan</td>
</tr>
<tr data-md-field="naam">
<th>Naam</th>
<td>Parallelbaan</td>
</tr>
<tr data-md-field="herkomst" data-md-detail>
<th>Herkomst</th>
<td>EMSO</td>
</tr>
<tr data-md-field="definitie" data-md-definition>
<th>Definitie</th>
<td>Een verkeer dragende baan buiten de bebouwde kom die naast een hoofdrijbaan loopt en het lokale verkeer dat die hoofdrijbaan mag en wil kruisen, oprijden of verlaten, kan opvangen, verzamelen of verdelen, of alleen voor lokaal verkeer gebruikt kan worden.</td>
</tr>
<tr data-md-field="herkomstDefinitie" data-md-detail>
<th>Herkomst definitie</th>
<td>EMSO</td>
</tr>
<tr data-md-field="begrip">
<th>Begrip</th>
<td>
<a href="https://definities.geostandaarden.nl/ibro/id/begrip/parallelbaan">https://definities.geostandaarden.nl/ibro/id/begrip/parallelbaan</a></td>
</tr>
<tr data-md-field="datumOpname" data-md-detail>
<th>Datum opname</th>
<td>2025-06-30</td>
</tr>
<tbody>
</tbody>
</table>

<section class="notoc">
<h5>Details generalisaties van Parallelbaan</h5>
<table id="informatiemodel_imibro_conceptueel_domein_wegennetwerk_objecttype_parallelbaan_generalisatie_baanverbinding" data-md-element="b818b33c-7a05-41b7-8072-e4e2bcaebf6e" data-md-kind="Generalisatie" style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#Parallelbaan.generalisatie-Baanverbinding</td>
</tr>
<tr data-md-field="subtype">
<th>Subtype</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_wegennetwerk_objecttype_parallelbaan" data-md-ref="0376674b-4601-4949-b96f-54289972a1e7">Parallelbaan</a>
</td>
</tr>
<tr data-md-field="supertype">
<th>Supertype</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_wegennetwerk_objecttype_baanverbinding" data-md-ref="ce9b7c3e-92f2-41a0-972e-a308e5b37114">Baanverbinding</a>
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
<h5>Overzicht relaties van Parallelbaan</h5>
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
Parallelbaan <a class="link" href="#informatiemodel_imibro_conceptueel_domein_wegennetwerk_objecttype_parallelbaan_generalisatie_baanverbinding" data-md-ref="b818b33c-7a05-41b7-8072-e4e2bcaebf6e">is specialisatie van</a>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_wegennetwerk_objecttype_baanverbinding" data-md-ref="ce9b7c3e-92f2-41a0-972e-a308e5b37114">Baanverbinding</a>
</td>
<td>
Aaneengesloten deel van een weg dat bedoeld is voor bepaalde groepen verkeersgebruikers.</td>
</tr>
</tbody>
</table>
</section>

</section>

<section id="informatiemodel_imibro_conceptueel_domein_wegennetwerk_objecttype_rotondebaan" data-md-element="623f930a-da02-4134-945a-18e8afd2b22e" data-md-kind="Objecttype">
<h6>Rotondebaan</h6>

<table style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#Rotondebaan</td>
</tr>
<tr data-md-field="naam">
<th>Naam</th>
<td>Rotondebaan</td>
</tr>
<tr data-md-field="herkomst" data-md-detail>
<th>Herkomst</th>
<td>EMSO</td>
</tr>
<tr data-md-field="definitie" data-md-definition>
<th>Definitie</th>
<td>Hoofdrijbaan op een rotonde.</td>
</tr>
<tr data-md-field="herkomstDefinitie" data-md-detail>
<th>Herkomst definitie</th>
<td>EMSO</td>
</tr>
<tr data-md-field="begrip">
<th>Begrip</th>
<td>
<a href="https://definities.geostandaarden.nl/ibro/id/begrip/rotondebaan">https://definities.geostandaarden.nl/ibro/id/begrip/rotondebaan</a></td>
</tr>
<tr data-md-field="datumOpname" data-md-detail>
<th>Datum opname</th>
<td>2025-06-30</td>
</tr>
<tbody>
</tbody>
</table>

<section class="notoc">
<h5>Details generalisaties van Rotondebaan</h5>
<table id="informatiemodel_imibro_conceptueel_domein_wegennetwerk_objecttype_rotondebaan_generalisatie_baanverbinding" data-md-element="5409f52e-317b-4bcd-9414-c75316c1cb91" data-md-kind="Generalisatie" style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#Rotondebaan.generalisatie-Baanverbinding</td>
</tr>
<tr data-md-field="subtype">
<th>Subtype</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_wegennetwerk_objecttype_rotondebaan" data-md-ref="623f930a-da02-4134-945a-18e8afd2b22e">Rotondebaan</a>
</td>
</tr>
<tr data-md-field="supertype">
<th>Supertype</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_wegennetwerk_objecttype_baanverbinding" data-md-ref="ce9b7c3e-92f2-41a0-972e-a308e5b37114">Baanverbinding</a>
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
<h5>Overzicht relaties van Rotondebaan</h5>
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
Rotondebaan <a class="link" href="#informatiemodel_imibro_conceptueel_domein_wegennetwerk_objecttype_rotondebaan_generalisatie_baanverbinding" data-md-ref="5409f52e-317b-4bcd-9414-c75316c1cb91">is specialisatie van</a>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_wegennetwerk_objecttype_baanverbinding" data-md-ref="ce9b7c3e-92f2-41a0-972e-a308e5b37114">Baanverbinding</a>
</td>
<td>
Aaneengesloten deel van een weg dat bedoeld is voor bepaalde groepen verkeersgebruikers.</td>
</tr>
</tbody>
</table>
</section>

</section>

<section id="informatiemodel_imibro_conceptueel_domein_wegennetwerk_objecttype_ruiterpadbaan" data-md-element="85f08925-c800-4904-8e06-b4f77031d0c9" data-md-kind="Objecttype">
<h6>Ruiterpadbaan</h6>

<table style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#Ruiterpadbaan</td>
</tr>
<tr data-md-field="naam">
<th>Naam</th>
<td>Ruiterpadbaan</td>
</tr>
<tr data-md-field="herkomst" data-md-detail>
<th>Herkomst</th>
<td>EMSO</td>
</tr>
<tr data-md-field="definitie" data-md-definition>
<th>Definitie</th>
<td>Speciaal zandpad aanliggend/parallel aan de hoofdrijbaan, al dan niet gescheiden, waarover ruiters kunnen rijden.</td>
</tr>
<tr data-md-field="herkomstDefinitie" data-md-detail>
<th>Herkomst definitie</th>
<td>EMSO</td>
</tr>
<tr data-md-field="begrip">
<th>Begrip</th>
<td>
<a href="https://definities.geostandaarden.nl/ibro/id/begrip/ruiterpadbaan">https://definities.geostandaarden.nl/ibro/id/begrip/ruiterpadbaan</a></td>
</tr>
<tr data-md-field="datumOpname" data-md-detail>
<th>Datum opname</th>
<td>2025-06-30</td>
</tr>
<tbody>
</tbody>
</table>

<section class="notoc">
<h5>Details generalisaties van Ruiterpadbaan</h5>
<table id="informatiemodel_imibro_conceptueel_domein_wegennetwerk_objecttype_ruiterpadbaan_generalisatie_baanverbinding" data-md-element="a99d90dd-7438-4238-b6e8-790760601ef7" data-md-kind="Generalisatie" style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#Ruiterpadbaan.generalisatie-Baanverbinding</td>
</tr>
<tr data-md-field="subtype">
<th>Subtype</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_wegennetwerk_objecttype_ruiterpadbaan" data-md-ref="85f08925-c800-4904-8e06-b4f77031d0c9">Ruiterpadbaan</a>
</td>
</tr>
<tr data-md-field="supertype">
<th>Supertype</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_wegennetwerk_objecttype_baanverbinding" data-md-ref="ce9b7c3e-92f2-41a0-972e-a308e5b37114">Baanverbinding</a>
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
<h5>Overzicht relaties van Ruiterpadbaan</h5>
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
Ruiterpadbaan <a class="link" href="#informatiemodel_imibro_conceptueel_domein_wegennetwerk_objecttype_ruiterpadbaan_generalisatie_baanverbinding" data-md-ref="a99d90dd-7438-4238-b6e8-790760601ef7">is specialisatie van</a>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_wegennetwerk_objecttype_baanverbinding" data-md-ref="ce9b7c3e-92f2-41a0-972e-a308e5b37114">Baanverbinding</a>
</td>
<td>
Aaneengesloten deel van een weg dat bedoeld is voor bepaalde groepen verkeersgebruikers.</td>
</tr>
</tbody>
</table>
</section>

</section>

<section id="informatiemodel_imibro_conceptueel_domein_wegennetwerk_objecttype_veerverbindingbaan" data-md-element="c3581f3e-c6c3-4d41-8bda-5b67d8dbf6ee" data-md-kind="Objecttype">
<h6>Veerverbindingbaan</h6>

<table style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#Veerverbindingbaan</td>
</tr>
<tr data-md-field="naam">
<th>Naam</th>
<td>Veerverbindingbaan</td>
</tr>
<tr data-md-field="herkomst" data-md-detail>
<th>Herkomst</th>
<td>EMSO</td>
</tr>
<tr data-md-field="definitie" data-md-definition>
<th>Definitie</th>
<td>Geregelde verbinding per vaartuig bestemd voor onbepaalde hoofdverkeersgebruik.</td>
</tr>
<tr data-md-field="herkomstDefinitie" data-md-detail>
<th>Herkomst definitie</th>
<td>EMSO</td>
</tr>
<tr data-md-field="begrip">
<th>Begrip</th>
<td>
<a href="https://definities.geostandaarden.nl/ibro/id/begrip/veerverbindingbaan">https://definities.geostandaarden.nl/ibro/id/begrip/veerverbindingbaan</a></td>
</tr>
<tr data-md-field="datumOpname" data-md-detail>
<th>Datum opname</th>
<td>2025-06-30</td>
</tr>
<tbody>
</tbody>
</table>

<section class="notoc">
<h5>Details generalisaties van Veerverbindingbaan</h5>
<table id="informatiemodel_imibro_conceptueel_domein_wegennetwerk_objecttype_veerverbindingbaan_generalisatie_baanverbinding" data-md-element="80ebcc3b-5a63-4f26-8743-0b5c1eb4e9af" data-md-kind="Generalisatie" style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#Veerverbindingbaan.generalisatie-Baanverbinding</td>
</tr>
<tr data-md-field="subtype">
<th>Subtype</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_wegennetwerk_objecttype_veerverbindingbaan" data-md-ref="c3581f3e-c6c3-4d41-8bda-5b67d8dbf6ee">Veerverbindingbaan</a>
</td>
</tr>
<tr data-md-field="supertype">
<th>Supertype</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_wegennetwerk_objecttype_baanverbinding" data-md-ref="ce9b7c3e-92f2-41a0-972e-a308e5b37114">Baanverbinding</a>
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
<h5>Overzicht relaties van Veerverbindingbaan</h5>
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
Veerverbindingbaan <a class="link" href="#informatiemodel_imibro_conceptueel_domein_wegennetwerk_objecttype_veerverbindingbaan_generalisatie_baanverbinding" data-md-ref="80ebcc3b-5a63-4f26-8743-0b5c1eb4e9af">is specialisatie van</a>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_wegennetwerk_objecttype_baanverbinding" data-md-ref="ce9b7c3e-92f2-41a0-972e-a308e5b37114">Baanverbinding</a>
</td>
<td>
Aaneengesloten deel van een weg dat bedoeld is voor bepaalde groepen verkeersgebruikers.</td>
</tr>
</tbody>
</table>
</section>

</section>

<section id="informatiemodel_imibro_conceptueel_domein_wegennetwerk_objecttype_ventweg" data-md-element="e925b770-276b-4f4b-81dc-8ee29bfc60e1" data-md-kind="Objecttype">
<h6>Ventweg</h6>

<table style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#Ventweg</td>
</tr>
<tr data-md-field="naam">
<th>Naam</th>
<td>Ventweg</td>
</tr>
<tr data-md-field="herkomst" data-md-detail>
<th>Herkomst</th>
<td>EMSO</td>
</tr>
<tr data-md-field="definitie" data-md-definition>
<th>Definitie</th>
<td>Een verkeer dragende baan binnen de bebouwde kom die naast een hoofdrijbaan loopt en het lokale verkeer dat die hoofdrijbaan mag en wil kruisen, oprijden of verlaten, kan opvangen, verzamelen of verdelen, of alleen voor lokaal verkeer gebruikt kan worden.</td>
</tr>
<tr data-md-field="herkomstDefinitie" data-md-detail>
<th>Herkomst definitie</th>
<td>EMSO</td>
</tr>
<tr data-md-field="begrip">
<th>Begrip</th>
<td>
<a href="https://definities.geostandaarden.nl/ibro/id/begrip/ventweg">https://definities.geostandaarden.nl/ibro/id/begrip/ventweg</a></td>
</tr>
<tr data-md-field="datumOpname" data-md-detail>
<th>Datum opname</th>
<td>2025-06-30</td>
</tr>
<tbody>
</tbody>
</table>

<section class="notoc">
<h5>Details generalisaties van Ventweg</h5>
<table id="informatiemodel_imibro_conceptueel_domein_wegennetwerk_objecttype_ventweg_generalisatie_baanverbinding" data-md-element="ba064de6-633c-447d-aa7e-9ab0db7e2110" data-md-kind="Generalisatie" style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#Ventweg.generalisatie-Baanverbinding</td>
</tr>
<tr data-md-field="subtype">
<th>Subtype</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_wegennetwerk_objecttype_ventweg" data-md-ref="e925b770-276b-4f4b-81dc-8ee29bfc60e1">Ventweg</a>
</td>
</tr>
<tr data-md-field="supertype">
<th>Supertype</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_wegennetwerk_objecttype_baanverbinding" data-md-ref="ce9b7c3e-92f2-41a0-972e-a308e5b37114">Baanverbinding</a>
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
<h5>Overzicht relaties van Ventweg</h5>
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
Ventweg <a class="link" href="#informatiemodel_imibro_conceptueel_domein_wegennetwerk_objecttype_ventweg_generalisatie_baanverbinding" data-md-ref="ba064de6-633c-447d-aa7e-9ab0db7e2110">is specialisatie van</a>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_wegennetwerk_objecttype_baanverbinding" data-md-ref="ce9b7c3e-92f2-41a0-972e-a308e5b37114">Baanverbinding</a>
</td>
<td>
Aaneengesloten deel van een weg dat bedoeld is voor bepaalde groepen verkeersgebruikers.</td>
</tr>
</tbody>
</table>
</section>

</section>

<section id="informatiemodel_imibro_conceptueel_domein_wegennetwerk_objecttype_verbindingsbaan" data-md-element="aa4983eb-6328-42b5-93ae-288fb8d9991a" data-md-kind="Objecttype">
<h6>Verbindingsbaan</h6>

<table style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#Verbindingsbaan</td>
</tr>
<tr data-md-field="naam">
<th>Naam</th>
<td>Verbindingsbaan</td>
</tr>
<tr data-md-field="herkomst" data-md-detail>
<th>Herkomst</th>
<td>EMSO</td>
</tr>
<tr data-md-field="definitie" data-md-definition>
<th>Definitie</th>
<td>Verkeer dragende baan die de verbinding verzorgt tussen ongelijkvloers samenkomende wegen of tussen niet samenkomende wegen, en die voorzien is van hectometerborden.</td>
</tr>
<tr data-md-field="herkomstDefinitie" data-md-detail>
<th>Herkomst definitie</th>
<td>EMSO</td>
</tr>
<tr data-md-field="begrip">
<th>Begrip</th>
<td>
<a href="https://definities.geostandaarden.nl/ibro/id/begrip/verbindingsbaan">https://definities.geostandaarden.nl/ibro/id/begrip/verbindingsbaan</a></td>
</tr>
<tr data-md-field="datumOpname" data-md-detail>
<th>Datum opname</th>
<td>2025-06-30</td>
</tr>
<tbody>
</tbody>
</table>

<section class="notoc">
<h5>Details generalisaties van Verbindingsbaan</h5>
<table id="informatiemodel_imibro_conceptueel_domein_wegennetwerk_objecttype_verbindingsbaan_generalisatie_baanverbinding" data-md-element="707a3ee8-3e11-4f7e-bff1-72e68f0459b2" data-md-kind="Generalisatie" style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#Verbindingsbaan.generalisatie-Baanverbinding</td>
</tr>
<tr data-md-field="subtype">
<th>Subtype</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_wegennetwerk_objecttype_verbindingsbaan" data-md-ref="aa4983eb-6328-42b5-93ae-288fb8d9991a">Verbindingsbaan</a>
</td>
</tr>
<tr data-md-field="supertype">
<th>Supertype</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_wegennetwerk_objecttype_baanverbinding" data-md-ref="ce9b7c3e-92f2-41a0-972e-a308e5b37114">Baanverbinding</a>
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
<h5>Overzicht relaties van Verbindingsbaan</h5>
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
Verbindingsbaan <a class="link" href="#informatiemodel_imibro_conceptueel_domein_wegennetwerk_objecttype_verbindingsbaan_generalisatie_baanverbinding" data-md-ref="707a3ee8-3e11-4f7e-bff1-72e68f0459b2">is specialisatie van</a>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_wegennetwerk_objecttype_baanverbinding" data-md-ref="ce9b7c3e-92f2-41a0-972e-a308e5b37114">Baanverbinding</a>
</td>
<td>
Aaneengesloten deel van een weg dat bedoeld is voor bepaalde groepen verkeersgebruikers.</td>
</tr>
</tbody>
</table>
</section>

</section>

<section id="informatiemodel_imibro_conceptueel_domein_wegennetwerk_objecttype_verkeerspleinbaan" data-md-element="3ef7f5d9-3e09-44be-b65e-f3f9bf2fc0d8" data-md-kind="Objecttype">
<h6>Verkeerspleinbaan</h6>

<table style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#Verkeerspleinbaan</td>
</tr>
<tr data-md-field="naam">
<th>Naam</th>
<td>Verkeerspleinbaan</td>
</tr>
<tr data-md-field="herkomst" data-md-detail>
<th>Herkomst</th>
<td>EMSO</td>
</tr>
<tr data-md-field="definitie" data-md-definition>
<th>Definitie</th>
<td>Hoofdrijbaan op een verkeersplein.</td>
</tr>
<tr data-md-field="herkomstDefinitie" data-md-detail>
<th>Herkomst definitie</th>
<td>EMSO</td>
</tr>
<tr data-md-field="begrip">
<th>Begrip</th>
<td>
<a href="https://definities.geostandaarden.nl/ibro/id/begrip/verkeerspleinbaan">https://definities.geostandaarden.nl/ibro/id/begrip/verkeerspleinbaan</a></td>
</tr>
<tr data-md-field="datumOpname" data-md-detail>
<th>Datum opname</th>
<td>2025-06-30</td>
</tr>
<tbody>
</tbody>
</table>

<section class="notoc">
<h5>Details generalisaties van Verkeerspleinbaan</h5>
<table id="informatiemodel_imibro_conceptueel_domein_wegennetwerk_objecttype_verkeerspleinbaan_generalisatie_baanverbinding" data-md-element="26e6fb61-6f1d-4796-8cc7-79454ad3af16" data-md-kind="Generalisatie" style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#Verkeerspleinbaan.generalisatie-Baanverbinding</td>
</tr>
<tr data-md-field="subtype">
<th>Subtype</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_wegennetwerk_objecttype_verkeerspleinbaan" data-md-ref="3ef7f5d9-3e09-44be-b65e-f3f9bf2fc0d8">Verkeerspleinbaan</a>
</td>
</tr>
<tr data-md-field="supertype">
<th>Supertype</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_wegennetwerk_objecttype_baanverbinding" data-md-ref="ce9b7c3e-92f2-41a0-972e-a308e5b37114">Baanverbinding</a>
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
<h5>Overzicht relaties van Verkeerspleinbaan</h5>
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
Verkeerspleinbaan <a class="link" href="#informatiemodel_imibro_conceptueel_domein_wegennetwerk_objecttype_verkeerspleinbaan_generalisatie_baanverbinding" data-md-ref="26e6fb61-6f1d-4796-8cc7-79454ad3af16">is specialisatie van</a>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_wegennetwerk_objecttype_baanverbinding" data-md-ref="ce9b7c3e-92f2-41a0-972e-a308e5b37114">Baanverbinding</a>
</td>
<td>
Aaneengesloten deel van een weg dat bedoeld is voor bepaalde groepen verkeersgebruikers.</td>
</tr>
</tbody>
</table>
</section>

</section>

<section id="informatiemodel_imibro_conceptueel_domein_wegennetwerk_objecttype_verzorgingsbaan" data-md-element="7ec31229-e9e9-4f9a-97c8-c640be8977ce" data-md-kind="Objecttype">
<h6>Verzorgingsbaan</h6>

<table style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#Verzorgingsbaan</td>
</tr>
<tr data-md-field="naam">
<th>Naam</th>
<td>Verzorgingsbaan</td>
</tr>
<tr data-md-field="herkomst" data-md-detail>
<th>Herkomst</th>
<td>EMSO</td>
</tr>
<tr data-md-field="definitie" data-md-definition>
<th>Definitie</th>
<td>Verkeer dragende baan op een parkeer- of verzorgingsplaats voor rustend verkeer.</td>
</tr>
<tr data-md-field="herkomstDefinitie" data-md-detail>
<th>Herkomst definitie</th>
<td>EMSO</td>
</tr>
<tr data-md-field="begrip">
<th>Begrip</th>
<td>
<a href="https://definities.geostandaarden.nl/ibro/id/begrip/verzorgingsbaan">https://definities.geostandaarden.nl/ibro/id/begrip/verzorgingsbaan</a></td>
</tr>
<tr data-md-field="datumOpname" data-md-detail>
<th>Datum opname</th>
<td>2025-06-30</td>
</tr>
<tbody>
</tbody>
</table>

<section class="notoc">
<h5>Details generalisaties van Verzorgingsbaan</h5>
<table id="informatiemodel_imibro_conceptueel_domein_wegennetwerk_objecttype_verzorgingsbaan_generalisatie_baanverbinding" data-md-element="b09c599a-3dc5-44b2-8cab-5957a715d64c" data-md-kind="Generalisatie" style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#Verzorgingsbaan.generalisatie-Baanverbinding</td>
</tr>
<tr data-md-field="subtype">
<th>Subtype</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_wegennetwerk_objecttype_verzorgingsbaan" data-md-ref="7ec31229-e9e9-4f9a-97c8-c640be8977ce">Verzorgingsbaan</a>
</td>
</tr>
<tr data-md-field="supertype">
<th>Supertype</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_wegennetwerk_objecttype_baanverbinding" data-md-ref="ce9b7c3e-92f2-41a0-972e-a308e5b37114">Baanverbinding</a>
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
<h5>Overzicht relaties van Verzorgingsbaan</h5>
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
Verzorgingsbaan <a class="link" href="#informatiemodel_imibro_conceptueel_domein_wegennetwerk_objecttype_verzorgingsbaan_generalisatie_baanverbinding" data-md-ref="b09c599a-3dc5-44b2-8cab-5957a715d64c">is specialisatie van</a>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_wegennetwerk_objecttype_baanverbinding" data-md-ref="ce9b7c3e-92f2-41a0-972e-a308e5b37114">Baanverbinding</a>
</td>
<td>
Aaneengesloten deel van een weg dat bedoeld is voor bepaalde groepen verkeersgebruikers.</td>
</tr>
</tbody>
</table>
</section>

</section>

<section id="informatiemodel_imibro_conceptueel_domein_wegennetwerk_objecttype_voetpadbaan" data-md-element="95df2efe-ce14-4894-a84f-c93a2eaa454d" data-md-kind="Objecttype">
<h6>Voetpadbaan</h6>

<table style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#Voetpadbaan</td>
</tr>
<tr data-md-field="naam">
<th>Naam</th>
<td>Voetpadbaan</td>
</tr>
<tr data-md-field="herkomst" data-md-detail>
<th>Herkomst</th>
<td>EMSO</td>
</tr>
<tr data-md-field="definitie" data-md-definition>
<th>Definitie</th>
<td>Baan aanliggend/parallel aan de hoofdrijbaan, al dan niet gescheiden die bedoeld is voor voetgangers.</td>
</tr>
<tr data-md-field="herkomstDefinitie" data-md-detail>
<th>Herkomst definitie</th>
<td>EMSO</td>
</tr>
<tr data-md-field="begrip">
<th>Begrip</th>
<td>
<a href="https://definities.geostandaarden.nl/ibro/id/begrip/voetpadbaan">https://definities.geostandaarden.nl/ibro/id/begrip/voetpadbaan</a></td>
</tr>
<tr data-md-field="datumOpname" data-md-detail>
<th>Datum opname</th>
<td>2025-06-30</td>
</tr>
<tbody>
</tbody>
</table>

<section class="notoc">
<h5>Details generalisaties van Voetpadbaan</h5>
<table id="informatiemodel_imibro_conceptueel_domein_wegennetwerk_objecttype_voetpadbaan_generalisatie_baanverbinding" data-md-element="7d78cb9e-3994-4c21-bb87-2685d9b7cc5c" data-md-kind="Generalisatie" style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#Voetpadbaan.generalisatie-Baanverbinding</td>
</tr>
<tr data-md-field="subtype">
<th>Subtype</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_wegennetwerk_objecttype_voetpadbaan" data-md-ref="95df2efe-ce14-4894-a84f-c93a2eaa454d">Voetpadbaan</a>
</td>
</tr>
<tr data-md-field="supertype">
<th>Supertype</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_wegennetwerk_objecttype_baanverbinding" data-md-ref="ce9b7c3e-92f2-41a0-972e-a308e5b37114">Baanverbinding</a>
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
<h5>Overzicht relaties van Voetpadbaan</h5>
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
Voetpadbaan <a class="link" href="#informatiemodel_imibro_conceptueel_domein_wegennetwerk_objecttype_voetpadbaan_generalisatie_baanverbinding" data-md-ref="7d78cb9e-3994-4c21-bb87-2685d9b7cc5c">is specialisatie van</a>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_wegennetwerk_objecttype_baanverbinding" data-md-ref="ce9b7c3e-92f2-41a0-972e-a308e5b37114">Baanverbinding</a>
</td>
<td>
Aaneengesloten deel van een weg dat bedoeld is voor bepaalde groepen verkeersgebruikers.</td>
</tr>
</tbody>
</table>
</section>

</section>

<section id="informatiemodel_imibro_conceptueel_domein_wegennetwerk_objecttype_voetveer" data-md-element="6755e76a-6b5b-4674-9071-f747c8ad6d12" data-md-kind="Objecttype">
<h6>Voetveer</h6>

<table style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#Voetveer</td>
</tr>
<tr data-md-field="naam">
<th>Naam</th>
<td>Voetveer</td>
</tr>
<tr data-md-field="herkomst" data-md-detail>
<th>Herkomst</th>
<td>EMSO</td>
</tr>
<tr data-md-field="definitie" data-md-definition>
<th>Definitie</th>
<td>Geregelde verbinding per vaartuig bestemd voor voetgangers.</td>
</tr>
<tr data-md-field="herkomstDefinitie" data-md-detail>
<th>Herkomst definitie</th>
<td>EMSO</td>
</tr>
<tr data-md-field="begrip">
<th>Begrip</th>
<td>
<a href="https://definities.geostandaarden.nl/ibro/id/begrip/voetveer">https://definities.geostandaarden.nl/ibro/id/begrip/voetveer</a></td>
</tr>
<tr data-md-field="datumOpname" data-md-detail>
<th>Datum opname</th>
<td>2025-06-30</td>
</tr>
<tbody>
</tbody>
</table>

<section class="notoc">
<h5>Details generalisaties van Voetveer</h5>
<table id="informatiemodel_imibro_conceptueel_domein_wegennetwerk_objecttype_voetveer_generalisatie_baanverbinding" data-md-element="6cf5523c-e801-452d-a9f7-7fc00be56505" data-md-kind="Generalisatie" style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#Voetveer.generalisatie-Baanverbinding</td>
</tr>
<tr data-md-field="subtype">
<th>Subtype</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_wegennetwerk_objecttype_voetveer" data-md-ref="6755e76a-6b5b-4674-9071-f747c8ad6d12">Voetveer</a>
</td>
</tr>
<tr data-md-field="supertype">
<th>Supertype</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_wegennetwerk_objecttype_baanverbinding" data-md-ref="ce9b7c3e-92f2-41a0-972e-a308e5b37114">Baanverbinding</a>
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
<h5>Overzicht relaties van Voetveer</h5>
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
Voetveer <a class="link" href="#informatiemodel_imibro_conceptueel_domein_wegennetwerk_objecttype_voetveer_generalisatie_baanverbinding" data-md-ref="6cf5523c-e801-452d-a9f7-7fc00be56505">is specialisatie van</a>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_wegennetwerk_objecttype_baanverbinding" data-md-ref="ce9b7c3e-92f2-41a0-972e-a308e5b37114">Baanverbinding</a>
</td>
<td>
Aaneengesloten deel van een weg dat bedoeld is voor bepaalde groepen verkeersgebruikers.</td>
</tr>
</tbody>
</table>
</section>

</section>
</section>

<section id="informatiemodel_imibro_conceptueel_domein_wegennetwerk_objecttype_strookverbinding" data-md-element="4e26bf16-2506-4e05-b2d7-70c3861f32f5" data-md-kind="Objecttype">
<h5>Strookverbinding</h5>

<table style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#Strookverbinding</td>
</tr>
<tr data-md-field="naam">
<th>Naam</th>
<td>Strookverbinding</td>
</tr>
<tr data-md-field="herkomst" data-md-detail>
<th>Herkomst</th>
<td>EMSO</td>
</tr>
<tr data-md-field="definitie" data-md-definition>
<th>Definitie</th>
<td>Door doorgetrokken of onderbroken strepen gemarkeerd gedeelte van de baan.</td>
</tr>
<tr data-md-field="herkomstDefinitie" data-md-detail>
<th>Herkomst definitie</th>
<td>EMSO</td>
</tr>
<tr data-md-field="begrip">
<th>Begrip</th>
<td>
<a href="https://definities.geostandaarden.nl/ibro/id/begrip/strook">https://definities.geostandaarden.nl/ibro/id/begrip/strook</a></td>
</tr>
<tr data-md-field="datumOpname" data-md-detail>
<th>Datum opname</th>
<td>2025-06-30</td>
</tr>
<tbody>
</tbody>
</table>

<section class="notoc">
<h5>Details generalisaties van Strookverbinding</h5>
<table id="informatiemodel_imibro_conceptueel_domein_wegennetwerk_objecttype_strookverbinding_generalisatie_wegverkeerruimteverbinding" data-md-element="8ecac1b4-b8e6-49fd-9945-089e58080b37" data-md-kind="Generalisatie" style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#Strookverbinding.generalisatie-Wegverkeerruimteverbinding</td>
</tr>
<tr data-md-field="subtype">
<th>Subtype</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_wegennetwerk_objecttype_strookverbinding" data-md-ref="4e26bf16-2506-4e05-b2d7-70c3861f32f5">Strookverbinding</a>
</td>
</tr>
<tr data-md-field="supertype">
<th>Supertype</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_wegennetwerk_objecttype_wegverkeerruimteverbinding" data-md-ref="ce860df5-31e2-4741-9bb7-06cf1204a83f">Wegverkeerruimteverbinding</a>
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
<h5>Overzicht relaties van Strookverbinding</h5>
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
Strookverbinding <a class="link" href="#informatiemodel_imibro_conceptueel_domein_wegennetwerk_objecttype_strookverbinding_relatiesoort_is_onderdeel_van" data-md-ref="d388cd6f-c577-457d-9a7b-cc940257b9d3">isOnderdeelVan</a>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_wegennetwerk_objecttype_baanverbinding" data-md-ref="ce9b7c3e-92f2-41a0-972e-a308e5b37114">Baanverbinding</a>
[ 1 ]
</td>
<td>
Object waar dit object onderdeel van uit maakt.</td>
</tr>
<tr>
<td>
Strookverbinding <a class="link" href="#informatiemodel_imibro_conceptueel_domein_wegennetwerk_objecttype_strookverbinding_generalisatie_wegverkeerruimteverbinding" data-md-ref="8ecac1b4-b8e6-49fd-9945-089e58080b37">is specialisatie van</a>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_wegennetwerk_objecttype_wegverkeerruimteverbinding" data-md-ref="ce860df5-31e2-4741-9bb7-06cf1204a83f">Wegverkeerruimteverbinding</a>
</td>
<td>
Transportverbinding ten behoeve van wegverkeer.</td>
</tr>
</tbody>
</table>
</section>

<section class="notoc">
<h5>Details Relatiesoorten van Strookverbinding</h5>
<section class="notoc" id="informatiemodel_imibro_conceptueel_domein_wegennetwerk_objecttype_strookverbinding_relatiesoort_is_onderdeel_van" data-md-element="d388cd6f-c577-457d-9a7b-cc940257b9d3" data-md-kind="Relatiesoort">
<h6>isOnderdeelVan</h6>
<p><strong>Relatiesoort isOnderdeelVan van <a class="link" href="#informatiemodel_imibro_conceptueel_domein_wegennetwerk_objecttype_strookverbinding" data-md-ref="4e26bf16-2506-4e05-b2d7-70c3861f32f5">Strookverbinding</a></strong></p><table style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#isOnderdeelVan</td>
</tr>
<tr data-md-field="naam">
<th>Naam</th>
<td>isOnderdeelVan</td>
</tr>
<tr data-md-field="alias">
<th>Alias</th>
<td>is onderdeel van</td>
</tr>
<tr data-md-field="herkomst" data-md-detail>
<th>Herkomst</th>
<td>EMSO</td>
</tr>
<tr data-md-field="definitie" data-md-definition>
<th>Definitie</th>
<td>Object waar dit object onderdeel van uit maakt.</td>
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
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_wegennetwerk_objecttype_strookverbinding" data-md-ref="4e26bf16-2506-4e05-b2d7-70c3861f32f5">Strookverbinding</a>
</td>
</tr>
<tr data-md-field="doel">
<th>Doel</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_wegennetwerk_objecttype_baanverbinding" data-md-ref="ce9b7c3e-92f2-41a0-972e-a308e5b37114">Baanverbinding</a>
</td>
</tr>
<tbody>
</tbody>
</table>
</section>
</section>

<section id="informatiemodel_imibro_conceptueel_domein_wegennetwerk_objecttype_bufferstrook" data-md-element="fb03c849-104c-4d04-a30c-ea800e365061" data-md-kind="Objecttype">
<h6>Bufferstrook</h6>

<table style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#Bufferstrook</td>
</tr>
<tr data-md-field="naam">
<th>Naam</th>
<td>Bufferstrook</td>
</tr>
<tr data-md-field="herkomst" data-md-detail>
<th>Herkomst</th>
<td>EMSO</td>
</tr>
<tr data-md-field="definitie" data-md-definition>
<th>Definitie</th>
<td>Extra rijstrook die kan worden opengesteld om te voorkomen dat een file vóór een knelpunt zo lang wordt dat hij andere verkeersstromen gaat blokkeren.</td>
</tr>
<tr data-md-field="herkomstDefinitie" data-md-detail>
<th>Herkomst definitie</th>
<td>EMSO</td>
</tr>
<tr data-md-field="begrip">
<th>Begrip</th>
<td>
<a href="https://definities.geostandaarden.nl/ibro/id/begrip/bufferstrook">https://definities.geostandaarden.nl/ibro/id/begrip/bufferstrook</a></td>
</tr>
<tr data-md-field="datumOpname" data-md-detail>
<th>Datum opname</th>
<td>2025-06-30</td>
</tr>
<tbody>
</tbody>
</table>

<section class="notoc">
<h5>Details generalisaties van Bufferstrook</h5>
<table id="informatiemodel_imibro_conceptueel_domein_wegennetwerk_objecttype_bufferstrook_generalisatie_strookverbinding" data-md-element="2bf0ca5e-db0e-4f52-a8fd-9c3266493453" data-md-kind="Generalisatie" style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#Bufferstrook.generalisatie-Strookverbinding</td>
</tr>
<tr data-md-field="subtype">
<th>Subtype</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_wegennetwerk_objecttype_bufferstrook" data-md-ref="fb03c849-104c-4d04-a30c-ea800e365061">Bufferstrook</a>
</td>
</tr>
<tr data-md-field="supertype">
<th>Supertype</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_wegennetwerk_objecttype_strookverbinding" data-md-ref="4e26bf16-2506-4e05-b2d7-70c3861f32f5">Strookverbinding</a>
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
<h5>Overzicht relaties van Bufferstrook</h5>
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
Bufferstrook <a class="link" href="#informatiemodel_imibro_conceptueel_domein_wegennetwerk_objecttype_bufferstrook_generalisatie_strookverbinding" data-md-ref="2bf0ca5e-db0e-4f52-a8fd-9c3266493453">is specialisatie van</a>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_wegennetwerk_objecttype_strookverbinding" data-md-ref="4e26bf16-2506-4e05-b2d7-70c3861f32f5">Strookverbinding</a>
</td>
<td>
Door doorgetrokken of onderbroken strepen gemarkeerd gedeelte van de baan.</td>
</tr>
</tbody>
</table>
</section>

</section>

<section id="informatiemodel_imibro_conceptueel_domein_wegennetwerk_objecttype_busstrook" data-md-element="712b7443-81e5-4e29-a2ed-e168d0fadc3f" data-md-kind="Objecttype">
<h6>Busstrook</h6>

<table style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#Busstrook</td>
</tr>
<tr data-md-field="naam">
<th>Naam</th>
<td>Busstrook</td>
</tr>
<tr data-md-field="herkomst" data-md-detail>
<th>Herkomst</th>
<td>EMSO</td>
</tr>
<tr data-md-field="definitie" data-md-definition>
<th>Definitie</th>
<td>Door doorgetrokken of onderbroken strepen gemarkeerd gedeelte van de rijbaan waarop het woord «BUS» of «LIJNBUS» is aangebracht.</td>
</tr>
<tr data-md-field="herkomstDefinitie" data-md-detail>
<th>Herkomst definitie</th>
<td>EMSO</td>
</tr>
<tr data-md-field="begrip">
<th>Begrip</th>
<td>
<a href="https://definities.geostandaarden.nl/ibro/id/begrip/busstrook_-_strook">https://definities.geostandaarden.nl/ibro/id/begrip/busstrook_-_strook</a></td>
</tr>
<tr data-md-field="datumOpname" data-md-detail>
<th>Datum opname</th>
<td>2025-06-30</td>
</tr>
<tbody>
</tbody>
</table>

<section class="notoc">
<h5>Details generalisaties van Busstrook</h5>
<table id="informatiemodel_imibro_conceptueel_domein_wegennetwerk_objecttype_busstrook_generalisatie_strookverbinding" data-md-element="0ed87156-34fa-4662-8e6f-5ae2d953005a" data-md-kind="Generalisatie" style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#Busstrook.generalisatie-Strookverbinding</td>
</tr>
<tr data-md-field="subtype">
<th>Subtype</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_wegennetwerk_objecttype_busstrook" data-md-ref="712b7443-81e5-4e29-a2ed-e168d0fadc3f">Busstrook</a>
</td>
</tr>
<tr data-md-field="supertype">
<th>Supertype</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_wegennetwerk_objecttype_strookverbinding" data-md-ref="4e26bf16-2506-4e05-b2d7-70c3861f32f5">Strookverbinding</a>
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
<h5>Overzicht relaties van Busstrook</h5>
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
Busstrook <a class="link" href="#informatiemodel_imibro_conceptueel_domein_wegennetwerk_objecttype_busstrook_generalisatie_strookverbinding" data-md-ref="0ed87156-34fa-4662-8e6f-5ae2d953005a">is specialisatie van</a>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_wegennetwerk_objecttype_strookverbinding" data-md-ref="4e26bf16-2506-4e05-b2d7-70c3861f32f5">Strookverbinding</a>
</td>
<td>
Door doorgetrokken of onderbroken strepen gemarkeerd gedeelte van de baan.</td>
</tr>
</tbody>
</table>
</section>

</section>

<section id="informatiemodel_imibro_conceptueel_domein_wegennetwerk_objecttype_fietsstrook" data-md-element="31d7ae26-9051-4d58-bd30-920836d24520" data-md-kind="Objecttype">
<h6>Fietsstrook</h6>

<table style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#Fietsstrook</td>
</tr>
<tr data-md-field="naam">
<th>Naam</th>
<td>Fietsstrook</td>
</tr>
<tr data-md-field="herkomst" data-md-detail>
<th>Herkomst</th>
<td>EMSO</td>
</tr>
<tr data-md-field="definitie" data-md-definition>
<th>Definitie</th>
<td>Door doorgetrokken of onderbroken strepen gemarkeerd gedeelte van de rijbaan waarop afbeeldingen van een fiets zijn aangebracht.</td>
</tr>
<tr data-md-field="herkomstDefinitie" data-md-detail>
<th>Herkomst definitie</th>
<td>EMSO</td>
</tr>
<tr data-md-field="begrip">
<th>Begrip</th>
<td>
<a href="https://definities.geostandaarden.nl/ibro/id/begrip/fietsstrook">https://definities.geostandaarden.nl/ibro/id/begrip/fietsstrook</a></td>
</tr>
<tr data-md-field="datumOpname" data-md-detail>
<th>Datum opname</th>
<td>2025-06-30</td>
</tr>
<tbody>
</tbody>
</table>

<section class="notoc">
<h5>Details generalisaties van Fietsstrook</h5>
<table id="informatiemodel_imibro_conceptueel_domein_wegennetwerk_objecttype_fietsstrook_generalisatie_strookverbinding" data-md-element="b2289985-2468-44b4-8bbe-54affdaa8b66" data-md-kind="Generalisatie" style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#Fietsstrook.generalisatie-Strookverbinding</td>
</tr>
<tr data-md-field="subtype">
<th>Subtype</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_wegennetwerk_objecttype_fietsstrook" data-md-ref="31d7ae26-9051-4d58-bd30-920836d24520">Fietsstrook</a>
</td>
</tr>
<tr data-md-field="supertype">
<th>Supertype</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_wegennetwerk_objecttype_strookverbinding" data-md-ref="4e26bf16-2506-4e05-b2d7-70c3861f32f5">Strookverbinding</a>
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
<h5>Overzicht relaties van Fietsstrook</h5>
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
Fietsstrook <a class="link" href="#informatiemodel_imibro_conceptueel_domein_wegennetwerk_objecttype_fietsstrook_generalisatie_strookverbinding" data-md-ref="b2289985-2468-44b4-8bbe-54affdaa8b66">is specialisatie van</a>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_wegennetwerk_objecttype_strookverbinding" data-md-ref="4e26bf16-2506-4e05-b2d7-70c3861f32f5">Strookverbinding</a>
</td>
<td>
Door doorgetrokken of onderbroken strepen gemarkeerd gedeelte van de baan.</td>
</tr>
</tbody>
</table>
</section>

</section>

<section id="informatiemodel_imibro_conceptueel_domein_wegennetwerk_objecttype_fietssuggestiestrook" data-md-element="6c5dca64-192d-42c1-b90a-2b8c3adfadc6" data-md-kind="Objecttype">
<h6>Fietssuggestiestrook</h6>

<table style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#Fietssuggestiestrook</td>
</tr>
<tr data-md-field="naam">
<th>Naam</th>
<td>Fietssuggestiestrook</td>
</tr>
<tr data-md-field="herkomst" data-md-detail>
<th>Herkomst</th>
<td>EMSO</td>
</tr>
<tr data-md-field="definitie" data-md-definition>
<th>Definitie</th>
<td>Strook die voor fietsers is gereserveerd zonder fietssymbool.</td>
</tr>
<tr data-md-field="herkomstDefinitie" data-md-detail>
<th>Herkomst definitie</th>
<td>EMSO</td>
</tr>
<tr data-md-field="begrip">
<th>Begrip</th>
<td>
<a href="https://definities.geostandaarden.nl/ibro/id/begrip/fietssuggestiestrook">https://definities.geostandaarden.nl/ibro/id/begrip/fietssuggestiestrook</a></td>
</tr>
<tr data-md-field="datumOpname" data-md-detail>
<th>Datum opname</th>
<td>2025-06-30</td>
</tr>
<tbody>
</tbody>
</table>

<section class="notoc">
<h5>Details generalisaties van Fietssuggestiestrook</h5>
<table id="informatiemodel_imibro_conceptueel_domein_wegennetwerk_objecttype_fietssuggestiestrook_generalisatie_strookverbinding" data-md-element="df9299fa-2901-476a-857d-fed23b994ff1" data-md-kind="Generalisatie" style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#Fietssuggestiestrook.generalisatie-Strookverbinding</td>
</tr>
<tr data-md-field="subtype">
<th>Subtype</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_wegennetwerk_objecttype_fietssuggestiestrook" data-md-ref="6c5dca64-192d-42c1-b90a-2b8c3adfadc6">Fietssuggestiestrook</a>
</td>
</tr>
<tr data-md-field="supertype">
<th>Supertype</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_wegennetwerk_objecttype_strookverbinding" data-md-ref="4e26bf16-2506-4e05-b2d7-70c3861f32f5">Strookverbinding</a>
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
<h5>Overzicht relaties van Fietssuggestiestrook</h5>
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
Fietssuggestiestrook <a class="link" href="#informatiemodel_imibro_conceptueel_domein_wegennetwerk_objecttype_fietssuggestiestrook_generalisatie_strookverbinding" data-md-ref="df9299fa-2901-476a-857d-fed23b994ff1">is specialisatie van</a>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_wegennetwerk_objecttype_strookverbinding" data-md-ref="4e26bf16-2506-4e05-b2d7-70c3861f32f5">Strookverbinding</a>
</td>
<td>
Door doorgetrokken of onderbroken strepen gemarkeerd gedeelte van de baan.</td>
</tr>
</tbody>
</table>
</section>

</section>

<section id="informatiemodel_imibro_conceptueel_domein_wegennetwerk_objecttype_invoegstrook" data-md-element="4b2646e4-9559-4987-93d9-337281cd049c" data-md-kind="Objecttype">
<h6>Invoegstrook</h6>

<table style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#Invoegstrook</td>
</tr>
<tr data-md-field="naam">
<th>Naam</th>
<td>Invoegstrook</td>
</tr>
<tr data-md-field="herkomst" data-md-detail>
<th>Herkomst</th>
<td>EMSO</td>
</tr>
<tr data-md-field="definitie" data-md-definition>
<th>Definitie</th>
<td>Door een blokmarkering van de doorgaande rijbaan afgescheiden weggedeelte dat is bestemd voor bestuurders die de doorgaande rijbaan oprijden.</td>
</tr>
<tr data-md-field="herkomstDefinitie" data-md-detail>
<th>Herkomst definitie</th>
<td>EMSO</td>
</tr>
<tr data-md-field="begrip">
<th>Begrip</th>
<td>
<a href="https://definities.geostandaarden.nl/ibro/id/begrip/invoegstrook">https://definities.geostandaarden.nl/ibro/id/begrip/invoegstrook</a></td>
</tr>
<tr data-md-field="datumOpname" data-md-detail>
<th>Datum opname</th>
<td>2025-06-30</td>
</tr>
<tbody>
</tbody>
</table>

<section class="notoc">
<h5>Details generalisaties van Invoegstrook</h5>
<table id="informatiemodel_imibro_conceptueel_domein_wegennetwerk_objecttype_invoegstrook_generalisatie_strookverbinding" data-md-element="f2f0df6d-70d0-4032-a221-906f28c05311" data-md-kind="Generalisatie" style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#Invoegstrook.generalisatie-Strookverbinding</td>
</tr>
<tr data-md-field="subtype">
<th>Subtype</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_wegennetwerk_objecttype_invoegstrook" data-md-ref="4b2646e4-9559-4987-93d9-337281cd049c">Invoegstrook</a>
</td>
</tr>
<tr data-md-field="supertype">
<th>Supertype</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_wegennetwerk_objecttype_strookverbinding" data-md-ref="4e26bf16-2506-4e05-b2d7-70c3861f32f5">Strookverbinding</a>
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
<h5>Overzicht relaties van Invoegstrook</h5>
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
Invoegstrook <a class="link" href="#informatiemodel_imibro_conceptueel_domein_wegennetwerk_objecttype_invoegstrook_generalisatie_strookverbinding" data-md-ref="f2f0df6d-70d0-4032-a221-906f28c05311">is specialisatie van</a>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_wegennetwerk_objecttype_strookverbinding" data-md-ref="4e26bf16-2506-4e05-b2d7-70c3861f32f5">Strookverbinding</a>
</td>
<td>
Door doorgetrokken of onderbroken strepen gemarkeerd gedeelte van de baan.</td>
</tr>
</tbody>
</table>
</section>

</section>

<section id="informatiemodel_imibro_conceptueel_domein_wegennetwerk_objecttype_klimstrook" data-md-element="0f643be0-29ac-4dae-b79f-0c5ad91811e6" data-md-kind="Objecttype">
<h6>Klimstrook</h6>

<table style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#Klimstrook</td>
</tr>
<tr data-md-field="naam">
<th>Naam</th>
<td>Klimstrook</td>
</tr>
<tr data-md-field="herkomst" data-md-detail>
<th>Herkomst</th>
<td>EMSO</td>
</tr>
<tr data-md-field="definitie" data-md-definition>
<th>Definitie</th>
<td>Strook waarbij trager rijdend verkeer (zoals vrachtwagens) en het overige sneller rijdende verkeer gescheiden wordt bij het beklimmen van een heuvel of berg.</td>
</tr>
<tr data-md-field="herkomstDefinitie" data-md-detail>
<th>Herkomst definitie</th>
<td>EMSO</td>
</tr>
<tr data-md-field="begrip">
<th>Begrip</th>
<td>
<a href="https://definities.geostandaarden.nl/ibro/id/begrip/klimstrook">https://definities.geostandaarden.nl/ibro/id/begrip/klimstrook</a></td>
</tr>
<tr data-md-field="datumOpname" data-md-detail>
<th>Datum opname</th>
<td>2025-06-30</td>
</tr>
<tbody>
</tbody>
</table>

<section class="notoc">
<h5>Details generalisaties van Klimstrook</h5>
<table id="informatiemodel_imibro_conceptueel_domein_wegennetwerk_objecttype_klimstrook_generalisatie_strookverbinding" data-md-element="c116f9d1-3d1a-4937-bb34-8f332156fe4f" data-md-kind="Generalisatie" style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#Klimstrook.generalisatie-Strookverbinding</td>
</tr>
<tr data-md-field="subtype">
<th>Subtype</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_wegennetwerk_objecttype_klimstrook" data-md-ref="0f643be0-29ac-4dae-b79f-0c5ad91811e6">Klimstrook</a>
</td>
</tr>
<tr data-md-field="supertype">
<th>Supertype</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_wegennetwerk_objecttype_strookverbinding" data-md-ref="4e26bf16-2506-4e05-b2d7-70c3861f32f5">Strookverbinding</a>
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
<h5>Overzicht relaties van Klimstrook</h5>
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
Klimstrook <a class="link" href="#informatiemodel_imibro_conceptueel_domein_wegennetwerk_objecttype_klimstrook_generalisatie_strookverbinding" data-md-ref="c116f9d1-3d1a-4937-bb34-8f332156fe4f">is specialisatie van</a>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_wegennetwerk_objecttype_strookverbinding" data-md-ref="4e26bf16-2506-4e05-b2d7-70c3861f32f5">Strookverbinding</a>
</td>
<td>
Door doorgetrokken of onderbroken strepen gemarkeerd gedeelte van de baan.</td>
</tr>
</tbody>
</table>
</section>

</section>

<section id="informatiemodel_imibro_conceptueel_domein_wegennetwerk_objecttype_opstelstrook" data-md-element="3d1d485c-965b-4f16-9d2f-ca4fc0d85fd3" data-md-kind="Objecttype">
<h6>Opstelstrook</h6>

<table style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#Opstelstrook</td>
</tr>
<tr data-md-field="naam">
<th>Naam</th>
<td>Opstelstrook</td>
</tr>
<tr data-md-field="herkomst" data-md-detail>
<th>Herkomst</th>
<td>EMSO</td>
</tr>
<tr data-md-field="definitie" data-md-definition>
<th>Definitie</th>
<td>Infrastructurele voorziening nabij kruisingen waar verkeersdeelnemers zich opstellen om naar de gewenste richting (linksaf, rechtdoor, rechtsaf) af te slaan.</td>
</tr>
<tr data-md-field="herkomstDefinitie" data-md-detail>
<th>Herkomst definitie</th>
<td>EMSO</td>
</tr>
<tr data-md-field="begrip">
<th>Begrip</th>
<td>
<a href="https://definities.geostandaarden.nl/ibro/id/begrip/opstelstrook">https://definities.geostandaarden.nl/ibro/id/begrip/opstelstrook</a></td>
</tr>
<tr data-md-field="datumOpname" data-md-detail>
<th>Datum opname</th>
<td>2025-06-30</td>
</tr>
<tbody>
</tbody>
</table>

<section class="notoc">
<h5>Details generalisaties van Opstelstrook</h5>
<table id="informatiemodel_imibro_conceptueel_domein_wegennetwerk_objecttype_opstelstrook_generalisatie_strookverbinding" data-md-element="5d3ec7aa-30ed-4fba-a796-a0d9aa157d47" data-md-kind="Generalisatie" style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#Opstelstrook.generalisatie-Strookverbinding</td>
</tr>
<tr data-md-field="subtype">
<th>Subtype</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_wegennetwerk_objecttype_opstelstrook" data-md-ref="3d1d485c-965b-4f16-9d2f-ca4fc0d85fd3">Opstelstrook</a>
</td>
</tr>
<tr data-md-field="supertype">
<th>Supertype</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_wegennetwerk_objecttype_strookverbinding" data-md-ref="4e26bf16-2506-4e05-b2d7-70c3861f32f5">Strookverbinding</a>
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
<h5>Overzicht relaties van Opstelstrook</h5>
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
Opstelstrook <a class="link" href="#informatiemodel_imibro_conceptueel_domein_wegennetwerk_objecttype_opstelstrook_generalisatie_strookverbinding" data-md-ref="5d3ec7aa-30ed-4fba-a796-a0d9aa157d47">is specialisatie van</a>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_wegennetwerk_objecttype_strookverbinding" data-md-ref="4e26bf16-2506-4e05-b2d7-70c3861f32f5">Strookverbinding</a>
</td>
<td>
Door doorgetrokken of onderbroken strepen gemarkeerd gedeelte van de baan.</td>
</tr>
</tbody>
</table>
</section>

</section>

<section id="informatiemodel_imibro_conceptueel_domein_wegennetwerk_objecttype_opstelstrook_linksaf" data-md-element="09b64bba-a882-47a1-af25-b8c9571a92ad" data-md-kind="Objecttype">
<h6>OpstelstrookLinksaf</h6>

<table style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#OpstelstrookLinksaf</td>
</tr>
<tr data-md-field="naam">
<th>Naam</th>
<td>OpstelstrookLinksaf</td>
</tr>
<tr data-md-field="alias">
<th>Alias</th>
<td>Opstelstrook linksaf</td>
</tr>
<tr data-md-field="herkomst" data-md-detail>
<th>Herkomst</th>
<td>EMSO</td>
</tr>
<tr data-md-field="definitie" data-md-definition>
<th>Definitie</th>
<td>Infrastructurele voorziening nabij kruisingen waar verkeersdeelnemers zich opstellen om linksaf te slaan.</td>
</tr>
<tr data-md-field="herkomstDefinitie" data-md-detail>
<th>Herkomst definitie</th>
<td>EMSO</td>
</tr>
<tr data-md-field="begrip">
<th>Begrip</th>
<td>
<a href="https://definities.geostandaarden.nl/ibro/id/begrip/opstelstrook_linksaf_-_strookverbinding">https://definities.geostandaarden.nl/ibro/id/begrip/opstelstrook_linksaf_-_strookverbinding</a></td>
</tr>
<tr data-md-field="datumOpname" data-md-detail>
<th>Datum opname</th>
<td>2025-06-30</td>
</tr>
<tbody>
</tbody>
</table>

<section class="notoc">
<h5>Details generalisaties van OpstelstrookLinksaf</h5>
<table id="informatiemodel_imibro_conceptueel_domein_wegennetwerk_objecttype_opstelstrook_linksaf_generalisatie_strookverbinding" data-md-element="298febe0-d8f2-4d4a-88e0-2ab92e131b4a" data-md-kind="Generalisatie" style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#OpstelstrookLinksaf.generalisatie-Strookverbinding</td>
</tr>
<tr data-md-field="subtype">
<th>Subtype</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_wegennetwerk_objecttype_opstelstrook_linksaf" data-md-ref="09b64bba-a882-47a1-af25-b8c9571a92ad">OpstelstrookLinksaf</a>
</td>
</tr>
<tr data-md-field="supertype">
<th>Supertype</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_wegennetwerk_objecttype_strookverbinding" data-md-ref="4e26bf16-2506-4e05-b2d7-70c3861f32f5">Strookverbinding</a>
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
<h5>Overzicht relaties van OpstelstrookLinksaf</h5>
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
OpstelstrookLinksaf <a class="link" href="#informatiemodel_imibro_conceptueel_domein_wegennetwerk_objecttype_opstelstrook_linksaf_generalisatie_strookverbinding" data-md-ref="298febe0-d8f2-4d4a-88e0-2ab92e131b4a">is specialisatie van</a>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_wegennetwerk_objecttype_strookverbinding" data-md-ref="4e26bf16-2506-4e05-b2d7-70c3861f32f5">Strookverbinding</a>
</td>
<td>
Door doorgetrokken of onderbroken strepen gemarkeerd gedeelte van de baan.</td>
</tr>
</tbody>
</table>
</section>

</section>

<section id="informatiemodel_imibro_conceptueel_domein_wegennetwerk_objecttype_opstelstrook_opgeblazen_fietsopstelstrook" data-md-element="754f5a8c-e116-4c6d-be70-84859c6b6c38" data-md-kind="Objecttype">
<h6>OpstelstrookOpgeblazenFietsopstelstrook</h6>

<table style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#OpstelstrookOpgeblazenFietsopstelstrook</td>
</tr>
<tr data-md-field="naam">
<th>Naam</th>
<td>OpstelstrookOpgeblazenFietsopstelstrook</td>
</tr>
<tr data-md-field="alias">
<th>Alias</th>
<td>Opstelstrook opgeblazen fietsopstelstrook</td>
</tr>
<tr data-md-field="herkomst" data-md-detail>
<th>Herkomst</th>
<td>EMSO</td>
</tr>
<tr data-md-field="definitie" data-md-definition>
<th>Definitie</th>
<td>Infrastructurele voorziening nabij kruisingen waar fietsers zich voor het andere verkeer opstellen om linksaf te slaan.</td>
</tr>
<tr data-md-field="herkomstDefinitie" data-md-detail>
<th>Herkomst definitie</th>
<td>EMSO</td>
</tr>
<tr data-md-field="begrip">
<th>Begrip</th>
<td>
<a href="https://definities.geostandaarden.nl/ibro/id/begrip/opstelstrook_opgeblazen_fietsopstelstrook">https://definities.geostandaarden.nl/ibro/id/begrip/opstelstrook_opgeblazen_fietsopstelstrook</a></td>
</tr>
<tr data-md-field="datumOpname" data-md-detail>
<th>Datum opname</th>
<td>2025-06-30</td>
</tr>
<tbody>
</tbody>
</table>

<section class="notoc">
<h5>Details generalisaties van OpstelstrookOpgeblazenFietsopstelstrook</h5>
<table id="informatiemodel_imibro_conceptueel_domein_wegennetwerk_objecttype_opstelstrook_opgeblazen_fietsopstelstrook_generalisatie_strookverbinding" data-md-element="9b11eb97-6395-4cd9-849e-51a32961dd49" data-md-kind="Generalisatie" style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#OpstelstrookOpgeblazenFietsopstelstrook.generalisatie-Strookverbinding</td>
</tr>
<tr data-md-field="subtype">
<th>Subtype</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_wegennetwerk_objecttype_opstelstrook_opgeblazen_fietsopstelstrook" data-md-ref="754f5a8c-e116-4c6d-be70-84859c6b6c38">OpstelstrookOpgeblazenFietsopstelstrook</a>
</td>
</tr>
<tr data-md-field="supertype">
<th>Supertype</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_wegennetwerk_objecttype_strookverbinding" data-md-ref="4e26bf16-2506-4e05-b2d7-70c3861f32f5">Strookverbinding</a>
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
<h5>Overzicht relaties van OpstelstrookOpgeblazenFietsopstelstrook</h5>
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
OpstelstrookOpgeblazenFietsopstelstrook <a class="link" href="#informatiemodel_imibro_conceptueel_domein_wegennetwerk_objecttype_opstelstrook_opgeblazen_fietsopstelstrook_generalisatie_strookverbinding" data-md-ref="9b11eb97-6395-4cd9-849e-51a32961dd49">is specialisatie van</a>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_wegennetwerk_objecttype_strookverbinding" data-md-ref="4e26bf16-2506-4e05-b2d7-70c3861f32f5">Strookverbinding</a>
</td>
<td>
Door doorgetrokken of onderbroken strepen gemarkeerd gedeelte van de baan.</td>
</tr>
</tbody>
</table>
</section>

</section>

<section id="informatiemodel_imibro_conceptueel_domein_wegennetwerk_objecttype_opstelstrook_rechtdoor" data-md-element="eff3d788-3122-40cf-bc23-64dcf000b02e" data-md-kind="Objecttype">
<h6>OpstelstrookRechtdoor</h6>

<table style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#OpstelstrookRechtdoor</td>
</tr>
<tr data-md-field="naam">
<th>Naam</th>
<td>OpstelstrookRechtdoor</td>
</tr>
<tr data-md-field="alias">
<th>Alias</th>
<td>Opstelstrook rechtdoor</td>
</tr>
<tr data-md-field="herkomst" data-md-detail>
<th>Herkomst</th>
<td>EMSO</td>
</tr>
<tr data-md-field="definitie" data-md-definition>
<th>Definitie</th>
<td>Infrastructurele voorziening nabij kruisingen waar verkeersdeelnemers zich opstellen om rechtdoor te gaan.</td>
</tr>
<tr data-md-field="herkomstDefinitie" data-md-detail>
<th>Herkomst definitie</th>
<td>EMSO</td>
</tr>
<tr data-md-field="begrip">
<th>Begrip</th>
<td>
<a href="https://definities.geostandaarden.nl/ibro/id/begrip/opstelstrook_rechtdoor_-_strookverbinding">https://definities.geostandaarden.nl/ibro/id/begrip/opstelstrook_rechtdoor_-_strookverbinding</a></td>
</tr>
<tr data-md-field="datumOpname" data-md-detail>
<th>Datum opname</th>
<td>2025-06-30</td>
</tr>
<tbody>
</tbody>
</table>

<section class="notoc">
<h5>Details generalisaties van OpstelstrookRechtdoor</h5>
<table id="informatiemodel_imibro_conceptueel_domein_wegennetwerk_objecttype_opstelstrook_rechtdoor_generalisatie_strookverbinding" data-md-element="e76e811a-0996-4b36-816c-4946313a241b" data-md-kind="Generalisatie" style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#OpstelstrookRechtdoor.generalisatie-Strookverbinding</td>
</tr>
<tr data-md-field="subtype">
<th>Subtype</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_wegennetwerk_objecttype_opstelstrook_rechtdoor" data-md-ref="eff3d788-3122-40cf-bc23-64dcf000b02e">OpstelstrookRechtdoor</a>
</td>
</tr>
<tr data-md-field="supertype">
<th>Supertype</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_wegennetwerk_objecttype_strookverbinding" data-md-ref="4e26bf16-2506-4e05-b2d7-70c3861f32f5">Strookverbinding</a>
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
<h5>Overzicht relaties van OpstelstrookRechtdoor</h5>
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
OpstelstrookRechtdoor <a class="link" href="#informatiemodel_imibro_conceptueel_domein_wegennetwerk_objecttype_opstelstrook_rechtdoor_generalisatie_strookverbinding" data-md-ref="e76e811a-0996-4b36-816c-4946313a241b">is specialisatie van</a>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_wegennetwerk_objecttype_strookverbinding" data-md-ref="4e26bf16-2506-4e05-b2d7-70c3861f32f5">Strookverbinding</a>
</td>
<td>
Door doorgetrokken of onderbroken strepen gemarkeerd gedeelte van de baan.</td>
</tr>
</tbody>
</table>
</section>

</section>

<section id="informatiemodel_imibro_conceptueel_domein_wegennetwerk_objecttype_opstelstrook_rechtdoor_of_linksaf" data-md-element="7c5acb62-0a7d-4ac7-b8c9-cafa75bc17ff" data-md-kind="Objecttype">
<h6>OpstelstrookRechtdoorOfLinksaf</h6>

<table style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#OpstelstrookRechtdoorOfLinksaf</td>
</tr>
<tr data-md-field="naam">
<th>Naam</th>
<td>OpstelstrookRechtdoorOfLinksaf</td>
</tr>
<tr data-md-field="alias">
<th>Alias</th>
<td>Opstelstrook rechtdoor+linksaf</td>
</tr>
<tr data-md-field="herkomst" data-md-detail>
<th>Herkomst</th>
<td>EMSO</td>
</tr>
<tr data-md-field="definitie" data-md-definition>
<th>Definitie</th>
<td>Infrastructurele voorziening nabij kruisingen waar verkeersdeelnemers zich opstellen om linksaf te slaan of rechtdoor te gaan.</td>
</tr>
<tr data-md-field="herkomstDefinitie" data-md-detail>
<th>Herkomst definitie</th>
<td>EMSO</td>
</tr>
<tr data-md-field="begrip">
<th>Begrip</th>
<td>
<a href="https://definities.geostandaarden.nl/ibro/id/begrip/opstelstrook_rechtdoor%2Blinksaf">https://definities.geostandaarden.nl/ibro/id/begrip/opstelstrook_rechtdoor%2Blinksaf</a></td>
</tr>
<tr data-md-field="datumOpname" data-md-detail>
<th>Datum opname</th>
<td>2025-06-30</td>
</tr>
<tbody>
</tbody>
</table>

<section class="notoc">
<h5>Details generalisaties van OpstelstrookRechtdoorOfLinksaf</h5>
<table id="informatiemodel_imibro_conceptueel_domein_wegennetwerk_objecttype_opstelstrook_rechtdoor_of_linksaf_generalisatie_strookverbinding" data-md-element="a6db9f14-09a3-48b3-9d75-401b3a0bdd65" data-md-kind="Generalisatie" style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#OpstelstrookRechtdoorOfLinksaf.generalisatie-Strookverbinding</td>
</tr>
<tr data-md-field="subtype">
<th>Subtype</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_wegennetwerk_objecttype_opstelstrook_rechtdoor_of_linksaf" data-md-ref="7c5acb62-0a7d-4ac7-b8c9-cafa75bc17ff">OpstelstrookRechtdoorOfLinksaf</a>
</td>
</tr>
<tr data-md-field="supertype">
<th>Supertype</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_wegennetwerk_objecttype_strookverbinding" data-md-ref="4e26bf16-2506-4e05-b2d7-70c3861f32f5">Strookverbinding</a>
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
<h5>Overzicht relaties van OpstelstrookRechtdoorOfLinksaf</h5>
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
OpstelstrookRechtdoorOfLinksaf <a class="link" href="#informatiemodel_imibro_conceptueel_domein_wegennetwerk_objecttype_opstelstrook_rechtdoor_of_linksaf_generalisatie_strookverbinding" data-md-ref="a6db9f14-09a3-48b3-9d75-401b3a0bdd65">is specialisatie van</a>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_wegennetwerk_objecttype_strookverbinding" data-md-ref="4e26bf16-2506-4e05-b2d7-70c3861f32f5">Strookverbinding</a>
</td>
<td>
Door doorgetrokken of onderbroken strepen gemarkeerd gedeelte van de baan.</td>
</tr>
</tbody>
</table>
</section>

</section>

<section id="informatiemodel_imibro_conceptueel_domein_wegennetwerk_objecttype_opstelstrook_rechtdoor_of_rechtsaf" data-md-element="74d2ce79-392a-462a-a0a4-a842abd0f106" data-md-kind="Objecttype">
<h6>OpstelstrookRechtdoorOfRechtsaf</h6>

<table style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#OpstelstrookRechtdoorOfRechtsaf</td>
</tr>
<tr data-md-field="naam">
<th>Naam</th>
<td>OpstelstrookRechtdoorOfRechtsaf</td>
</tr>
<tr data-md-field="alias">
<th>Alias</th>
<td>Opstelstrook rechtdoor+rechtsaf</td>
</tr>
<tr data-md-field="herkomst" data-md-detail>
<th>Herkomst</th>
<td>EMSO</td>
</tr>
<tr data-md-field="definitie" data-md-definition>
<th>Definitie</th>
<td>Infrastructurele voorziening nabij kruisingen waar verkeersdeelnemers zich opstellen om rechtsaf te slaan of rechtdoor te gaan.</td>
</tr>
<tr data-md-field="herkomstDefinitie" data-md-detail>
<th>Herkomst definitie</th>
<td>EMSO</td>
</tr>
<tr data-md-field="begrip">
<th>Begrip</th>
<td>
<a href="https://definities.geostandaarden.nl/ibro/id/begrip/opstelstrook_rechtdoor%2Brechtsaf">https://definities.geostandaarden.nl/ibro/id/begrip/opstelstrook_rechtdoor%2Brechtsaf</a></td>
</tr>
<tr data-md-field="datumOpname" data-md-detail>
<th>Datum opname</th>
<td>2025-06-30</td>
</tr>
<tbody>
</tbody>
</table>

<section class="notoc">
<h5>Details generalisaties van OpstelstrookRechtdoorOfRechtsaf</h5>
<table id="informatiemodel_imibro_conceptueel_domein_wegennetwerk_objecttype_opstelstrook_rechtdoor_of_rechtsaf_generalisatie_strookverbinding" data-md-element="166f00af-ddbe-43a4-8530-1b2886cce004" data-md-kind="Generalisatie" style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#OpstelstrookRechtdoorOfRechtsaf.generalisatie-Strookverbinding</td>
</tr>
<tr data-md-field="subtype">
<th>Subtype</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_wegennetwerk_objecttype_opstelstrook_rechtdoor_of_rechtsaf" data-md-ref="74d2ce79-392a-462a-a0a4-a842abd0f106">OpstelstrookRechtdoorOfRechtsaf</a>
</td>
</tr>
<tr data-md-field="supertype">
<th>Supertype</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_wegennetwerk_objecttype_strookverbinding" data-md-ref="4e26bf16-2506-4e05-b2d7-70c3861f32f5">Strookverbinding</a>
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
<h5>Overzicht relaties van OpstelstrookRechtdoorOfRechtsaf</h5>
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
OpstelstrookRechtdoorOfRechtsaf <a class="link" href="#informatiemodel_imibro_conceptueel_domein_wegennetwerk_objecttype_opstelstrook_rechtdoor_of_rechtsaf_generalisatie_strookverbinding" data-md-ref="166f00af-ddbe-43a4-8530-1b2886cce004">is specialisatie van</a>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_wegennetwerk_objecttype_strookverbinding" data-md-ref="4e26bf16-2506-4e05-b2d7-70c3861f32f5">Strookverbinding</a>
</td>
<td>
Door doorgetrokken of onderbroken strepen gemarkeerd gedeelte van de baan.</td>
</tr>
</tbody>
</table>
</section>

</section>

<section id="informatiemodel_imibro_conceptueel_domein_wegennetwerk_objecttype_opstelstrook_rechtsaf" data-md-element="36985dc5-bbb7-4345-ab27-a934e65514d4" data-md-kind="Objecttype">
<h6>OpstelstrookRechtsaf</h6>

<table style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#OpstelstrookRechtsaf</td>
</tr>
<tr data-md-field="naam">
<th>Naam</th>
<td>OpstelstrookRechtsaf</td>
</tr>
<tr data-md-field="alias">
<th>Alias</th>
<td>Opstelstrook rechtsaf</td>
</tr>
<tr data-md-field="herkomst" data-md-detail>
<th>Herkomst</th>
<td>EMSO</td>
</tr>
<tr data-md-field="definitie" data-md-definition>
<th>Definitie</th>
<td>Infrastructurele voorziening nabij kruisingen waar verkeersdeelnemers zich opstellen om rechtsaf te slaan.</td>
</tr>
<tr data-md-field="herkomstDefinitie" data-md-detail>
<th>Herkomst definitie</th>
<td>EMSO</td>
</tr>
<tr data-md-field="begrip">
<th>Begrip</th>
<td>
<a href="https://definities.geostandaarden.nl/ibro/id/begrip/opstelstrook_rechtsaf_-_strookverbinding">https://definities.geostandaarden.nl/ibro/id/begrip/opstelstrook_rechtsaf_-_strookverbinding</a></td>
</tr>
<tr data-md-field="datumOpname" data-md-detail>
<th>Datum opname</th>
<td>2025-06-30</td>
</tr>
<tbody>
</tbody>
</table>

<section class="notoc">
<h5>Details generalisaties van OpstelstrookRechtsaf</h5>
<table id="informatiemodel_imibro_conceptueel_domein_wegennetwerk_objecttype_opstelstrook_rechtsaf_generalisatie_strookverbinding" data-md-element="95876b8d-22bf-4f8c-88c6-9596b13a7c60" data-md-kind="Generalisatie" style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#OpstelstrookRechtsaf.generalisatie-Strookverbinding</td>
</tr>
<tr data-md-field="subtype">
<th>Subtype</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_wegennetwerk_objecttype_opstelstrook_rechtsaf" data-md-ref="36985dc5-bbb7-4345-ab27-a934e65514d4">OpstelstrookRechtsaf</a>
</td>
</tr>
<tr data-md-field="supertype">
<th>Supertype</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_wegennetwerk_objecttype_strookverbinding" data-md-ref="4e26bf16-2506-4e05-b2d7-70c3861f32f5">Strookverbinding</a>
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
<h5>Overzicht relaties van OpstelstrookRechtsaf</h5>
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
OpstelstrookRechtsaf <a class="link" href="#informatiemodel_imibro_conceptueel_domein_wegennetwerk_objecttype_opstelstrook_rechtsaf_generalisatie_strookverbinding" data-md-ref="95876b8d-22bf-4f8c-88c6-9596b13a7c60">is specialisatie van</a>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_wegennetwerk_objecttype_strookverbinding" data-md-ref="4e26bf16-2506-4e05-b2d7-70c3861f32f5">Strookverbinding</a>
</td>
<td>
Door doorgetrokken of onderbroken strepen gemarkeerd gedeelte van de baan.</td>
</tr>
</tbody>
</table>
</section>

</section>

<section id="informatiemodel_imibro_conceptueel_domein_wegennetwerk_objecttype_passeerstrook" data-md-element="60bc1525-fcd7-4edf-9c6c-9f49f9152725" data-md-kind="Objecttype">
<h6>Passeerstrook</h6>

<table style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#Passeerstrook</td>
</tr>
<tr data-md-field="naam">
<th>Naam</th>
<td>Passeerstrook</td>
</tr>
<tr data-md-field="herkomst" data-md-detail>
<th>Herkomst</th>
<td>EMSO</td>
</tr>
<tr data-md-field="definitie" data-md-definition>
<th>Definitie</th>
<td>Lokale wegverbreding op smalle wegen buiten de bebouwde kom waar langzaam verkeer gepasseerd kan worden.</td>
</tr>
<tr data-md-field="herkomstDefinitie" data-md-detail>
<th>Herkomst definitie</th>
<td>EMSO</td>
</tr>
<tr data-md-field="begrip">
<th>Begrip</th>
<td>
<a href="https://definities.geostandaarden.nl/ibro/id/begrip/passeerstrook">https://definities.geostandaarden.nl/ibro/id/begrip/passeerstrook</a></td>
</tr>
<tr data-md-field="datumOpname" data-md-detail>
<th>Datum opname</th>
<td>2025-06-30</td>
</tr>
<tbody>
</tbody>
</table>

<section class="notoc">
<h5>Details generalisaties van Passeerstrook</h5>
<table id="informatiemodel_imibro_conceptueel_domein_wegennetwerk_objecttype_passeerstrook_generalisatie_strookverbinding" data-md-element="d88d8a84-8e3e-4a51-ad87-54d8f84cfae9" data-md-kind="Generalisatie" style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#Passeerstrook.generalisatie-Strookverbinding</td>
</tr>
<tr data-md-field="subtype">
<th>Subtype</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_wegennetwerk_objecttype_passeerstrook" data-md-ref="60bc1525-fcd7-4edf-9c6c-9f49f9152725">Passeerstrook</a>
</td>
</tr>
<tr data-md-field="supertype">
<th>Supertype</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_wegennetwerk_objecttype_strookverbinding" data-md-ref="4e26bf16-2506-4e05-b2d7-70c3861f32f5">Strookverbinding</a>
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
<h5>Overzicht relaties van Passeerstrook</h5>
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
Passeerstrook <a class="link" href="#informatiemodel_imibro_conceptueel_domein_wegennetwerk_objecttype_passeerstrook_generalisatie_strookverbinding" data-md-ref="d88d8a84-8e3e-4a51-ad87-54d8f84cfae9">is specialisatie van</a>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_wegennetwerk_objecttype_strookverbinding" data-md-ref="4e26bf16-2506-4e05-b2d7-70c3861f32f5">Strookverbinding</a>
</td>
<td>
Door doorgetrokken of onderbroken strepen gemarkeerd gedeelte van de baan.</td>
</tr>
</tbody>
</table>
</section>

</section>

<section id="informatiemodel_imibro_conceptueel_domein_wegennetwerk_objecttype_plusstrook" data-md-element="a1ce2aa3-8bbb-491b-a076-964954d134dc" data-md-kind="Objecttype">
<h6>Plusstrook</h6>

<table style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#Plusstrook</td>
</tr>
<tr data-md-field="naam">
<th>Naam</th>
<td>Plusstrook</td>
</tr>
<tr data-md-field="herkomst" data-md-detail>
<th>Herkomst</th>
<td>EMSO</td>
</tr>
<tr data-md-field="definitie" data-md-definition>
<th>Definitie</th>
<td>Smalle strook aan de linkerzijde van een rijbaan met dynamische openstelling.</td>
</tr>
<tr data-md-field="herkomstDefinitie" data-md-detail>
<th>Herkomst definitie</th>
<td>EMSO</td>
</tr>
<tr data-md-field="begrip">
<th>Begrip</th>
<td>
<a href="https://definities.geostandaarden.nl/ibro/id/begrip/plusstrook">https://definities.geostandaarden.nl/ibro/id/begrip/plusstrook</a></td>
</tr>
<tr data-md-field="datumOpname" data-md-detail>
<th>Datum opname</th>
<td>2025-06-30</td>
</tr>
<tbody>
</tbody>
</table>

<section class="notoc">
<h5>Details generalisaties van Plusstrook</h5>
<table id="informatiemodel_imibro_conceptueel_domein_wegennetwerk_objecttype_plusstrook_generalisatie_strookverbinding" data-md-element="3566cf86-24d2-4a6a-b94a-8e2d46ed15b7" data-md-kind="Generalisatie" style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#Plusstrook.generalisatie-Strookverbinding</td>
</tr>
<tr data-md-field="subtype">
<th>Subtype</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_wegennetwerk_objecttype_plusstrook" data-md-ref="a1ce2aa3-8bbb-491b-a076-964954d134dc">Plusstrook</a>
</td>
</tr>
<tr data-md-field="supertype">
<th>Supertype</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_wegennetwerk_objecttype_strookverbinding" data-md-ref="4e26bf16-2506-4e05-b2d7-70c3861f32f5">Strookverbinding</a>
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
<h5>Overzicht relaties van Plusstrook</h5>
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
Plusstrook <a class="link" href="#informatiemodel_imibro_conceptueel_domein_wegennetwerk_objecttype_plusstrook_generalisatie_strookverbinding" data-md-ref="3566cf86-24d2-4a6a-b94a-8e2d46ed15b7">is specialisatie van</a>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_wegennetwerk_objecttype_strookverbinding" data-md-ref="4e26bf16-2506-4e05-b2d7-70c3861f32f5">Strookverbinding</a>
</td>
<td>
Door doorgetrokken of onderbroken strepen gemarkeerd gedeelte van de baan.</td>
</tr>
</tbody>
</table>
</section>

</section>

<section id="informatiemodel_imibro_conceptueel_domein_wegennetwerk_objecttype_redresseerstrook" data-md-element="c04febf2-ecd1-42c5-a109-eda5a4995030" data-md-kind="Objecttype">
<h6>Redresseerstrook</h6>

<table style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#Redresseerstrook</td>
</tr>
<tr data-md-field="naam">
<th>Naam</th>
<td>Redresseerstrook</td>
</tr>
<tr data-md-field="herkomst" data-md-detail>
<th>Herkomst</th>
<td>EMSO</td>
</tr>
<tr data-md-field="definitie" data-md-definition>
<th>Definitie</th>
<td>Strook langs de buitenste rijstroken van een rijbaan met als doel om uit de koers geraakte voertuigen op te vangen en terug op koers te brengen.</td>
</tr>
<tr data-md-field="herkomstDefinitie" data-md-detail>
<th>Herkomst definitie</th>
<td>EMSO</td>
</tr>
<tr data-md-field="begrip">
<th>Begrip</th>
<td>
<a href="https://definities.geostandaarden.nl/ibro/id/begrip/redresseerstrook">https://definities.geostandaarden.nl/ibro/id/begrip/redresseerstrook</a></td>
</tr>
<tr data-md-field="datumOpname" data-md-detail>
<th>Datum opname</th>
<td>2025-06-30</td>
</tr>
<tbody>
</tbody>
</table>

<section class="notoc">
<h5>Details generalisaties van Redresseerstrook</h5>
<table id="informatiemodel_imibro_conceptueel_domein_wegennetwerk_objecttype_redresseerstrook_generalisatie_strookverbinding" data-md-element="c53138da-34a1-45e5-8dd8-9af593c03242" data-md-kind="Generalisatie" style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#Redresseerstrook.generalisatie-Strookverbinding</td>
</tr>
<tr data-md-field="subtype">
<th>Subtype</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_wegennetwerk_objecttype_redresseerstrook" data-md-ref="c04febf2-ecd1-42c5-a109-eda5a4995030">Redresseerstrook</a>
</td>
</tr>
<tr data-md-field="supertype">
<th>Supertype</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_wegennetwerk_objecttype_strookverbinding" data-md-ref="4e26bf16-2506-4e05-b2d7-70c3861f32f5">Strookverbinding</a>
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
<h5>Overzicht relaties van Redresseerstrook</h5>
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
Redresseerstrook <a class="link" href="#informatiemodel_imibro_conceptueel_domein_wegennetwerk_objecttype_redresseerstrook_generalisatie_strookverbinding" data-md-ref="c53138da-34a1-45e5-8dd8-9af593c03242">is specialisatie van</a>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_wegennetwerk_objecttype_strookverbinding" data-md-ref="4e26bf16-2506-4e05-b2d7-70c3861f32f5">Strookverbinding</a>
</td>
<td>
Door doorgetrokken of onderbroken strepen gemarkeerd gedeelte van de baan.</td>
</tr>
</tbody>
</table>
</section>

</section>

<section id="informatiemodel_imibro_conceptueel_domein_wegennetwerk_objecttype_rijstrook" data-md-element="bd75e081-8153-4715-b75e-e7a3e48d7d93" data-md-kind="Objecttype">
<h6>Rijstrook</h6>

<table style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#Rijstrook</td>
</tr>
<tr data-md-field="naam">
<th>Naam</th>
<td>Rijstrook</td>
</tr>
<tr data-md-field="herkomst" data-md-detail>
<th>Herkomst</th>
<td>EMSO</td>
</tr>
<tr data-md-field="definitie" data-md-definition>
<th>Definitie</th>
<td>Strook waar voertuigen over rijden.</td>
</tr>
<tr data-md-field="herkomstDefinitie" data-md-detail>
<th>Herkomst definitie</th>
<td>EMSO</td>
</tr>
<tr data-md-field="begrip">
<th>Begrip</th>
<td>
<a href="https://definities.geostandaarden.nl/ibro/id/begrip/rijstrook">https://definities.geostandaarden.nl/ibro/id/begrip/rijstrook</a></td>
</tr>
<tr data-md-field="datumOpname" data-md-detail>
<th>Datum opname</th>
<td>2025-06-30</td>
</tr>
<tbody>
</tbody>
</table>

<section class="notoc">
<h5>Details generalisaties van Rijstrook</h5>
<table id="informatiemodel_imibro_conceptueel_domein_wegennetwerk_objecttype_rijstrook_generalisatie_strookverbinding" data-md-element="5da65314-50d8-4e8b-9f9c-10ddb221a9ab" data-md-kind="Generalisatie" style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#Rijstrook.generalisatie-Strookverbinding</td>
</tr>
<tr data-md-field="subtype">
<th>Subtype</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_wegennetwerk_objecttype_rijstrook" data-md-ref="bd75e081-8153-4715-b75e-e7a3e48d7d93">Rijstrook</a>
</td>
</tr>
<tr data-md-field="supertype">
<th>Supertype</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_wegennetwerk_objecttype_strookverbinding" data-md-ref="4e26bf16-2506-4e05-b2d7-70c3861f32f5">Strookverbinding</a>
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
<h5>Overzicht relaties van Rijstrook</h5>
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
Rijstrook <a class="link" href="#informatiemodel_imibro_conceptueel_domein_wegennetwerk_objecttype_rijstrook_generalisatie_strookverbinding" data-md-ref="5da65314-50d8-4e8b-9f9c-10ddb221a9ab">is specialisatie van</a>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_wegennetwerk_objecttype_strookverbinding" data-md-ref="4e26bf16-2506-4e05-b2d7-70c3861f32f5">Strookverbinding</a>
</td>
<td>
Door doorgetrokken of onderbroken strepen gemarkeerd gedeelte van de baan.</td>
</tr>
</tbody>
</table>
</section>

</section>

<section id="informatiemodel_imibro_conceptueel_domein_wegennetwerk_objecttype_spitsstrook" data-md-element="b608acc7-afaf-474b-bcac-1f723337afbd" data-md-kind="Objecttype">
<h6>Spitsstrook</h6>

<table style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#Spitsstrook</td>
</tr>
<tr data-md-field="naam">
<th>Naam</th>
<td>Spitsstrook</td>
</tr>
<tr data-md-field="herkomst" data-md-detail>
<th>Herkomst</th>
<td>EMSO</td>
</tr>
<tr data-md-field="definitie" data-md-definition>
<th>Definitie</th>
<td>Vluchtstrook die als rijstrook is aangewezen met een bord.</td>
</tr>
<tr data-md-field="herkomstDefinitie" data-md-detail>
<th>Herkomst definitie</th>
<td>EMSO</td>
</tr>
<tr data-md-field="toelichting">
<th>Toelichting</th>
<td>RVV-Bordaanduiding: C23-01</td>
</tr>
<tr data-md-field="begrip">
<th>Begrip</th>
<td>
<a href="https://definities.geostandaarden.nl/ibro/id/begrip/spitsstrook">https://definities.geostandaarden.nl/ibro/id/begrip/spitsstrook</a></td>
</tr>
<tr data-md-field="datumOpname" data-md-detail>
<th>Datum opname</th>
<td>2025-06-30</td>
</tr>
<tbody>
</tbody>
</table>

<section class="notoc">
<h5>Details generalisaties van Spitsstrook</h5>
<table id="informatiemodel_imibro_conceptueel_domein_wegennetwerk_objecttype_spitsstrook_generalisatie_strookverbinding" data-md-element="976089c6-06dd-4fc3-b949-ac67fbcdff01" data-md-kind="Generalisatie" style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#Spitsstrook.generalisatie-Strookverbinding</td>
</tr>
<tr data-md-field="subtype">
<th>Subtype</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_wegennetwerk_objecttype_spitsstrook" data-md-ref="b608acc7-afaf-474b-bcac-1f723337afbd">Spitsstrook</a>
</td>
</tr>
<tr data-md-field="supertype">
<th>Supertype</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_wegennetwerk_objecttype_strookverbinding" data-md-ref="4e26bf16-2506-4e05-b2d7-70c3861f32f5">Strookverbinding</a>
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
<h5>Overzicht relaties van Spitsstrook</h5>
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
Spitsstrook <a class="link" href="#informatiemodel_imibro_conceptueel_domein_wegennetwerk_objecttype_spitsstrook_generalisatie_strookverbinding" data-md-ref="976089c6-06dd-4fc3-b949-ac67fbcdff01">is specialisatie van</a>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_wegennetwerk_objecttype_strookverbinding" data-md-ref="4e26bf16-2506-4e05-b2d7-70c3861f32f5">Strookverbinding</a>
</td>
<td>
Door doorgetrokken of onderbroken strepen gemarkeerd gedeelte van de baan.</td>
</tr>
</tbody>
</table>
</section>

</section>

<section id="informatiemodel_imibro_conceptueel_domein_wegennetwerk_objecttype_uitvoegstrook" data-md-element="ea457e62-a616-414b-aa62-b94b462379ef" data-md-kind="Objecttype">
<h6>Uitvoegstrook</h6>

<table style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#Uitvoegstrook</td>
</tr>
<tr data-md-field="naam">
<th>Naam</th>
<td>Uitvoegstrook</td>
</tr>
<tr data-md-field="herkomst" data-md-detail>
<th>Herkomst</th>
<td>EMSO</td>
</tr>
<tr data-md-field="definitie" data-md-definition>
<th>Definitie</th>
<td>Door een blokmarkering van de doorgaande rijbaan afgescheiden weggedeelte dat bestemd is voor bestuurders die de doorgaande rijbaan verlaten.</td>
</tr>
<tr data-md-field="herkomstDefinitie" data-md-detail>
<th>Herkomst definitie</th>
<td>EMSO</td>
</tr>
<tr data-md-field="begrip">
<th>Begrip</th>
<td>
<a href="https://definities.geostandaarden.nl/ibro/id/begrip/uitvoegstrook">https://definities.geostandaarden.nl/ibro/id/begrip/uitvoegstrook</a></td>
</tr>
<tr data-md-field="datumOpname" data-md-detail>
<th>Datum opname</th>
<td>2025-06-30</td>
</tr>
<tbody>
</tbody>
</table>

<section class="notoc">
<h5>Details generalisaties van Uitvoegstrook</h5>
<table id="informatiemodel_imibro_conceptueel_domein_wegennetwerk_objecttype_uitvoegstrook_generalisatie_strookverbinding" data-md-element="2b9c84b0-17dc-469c-9f07-e7300b8821be" data-md-kind="Generalisatie" style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#Uitvoegstrook.generalisatie-Strookverbinding</td>
</tr>
<tr data-md-field="subtype">
<th>Subtype</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_wegennetwerk_objecttype_uitvoegstrook" data-md-ref="ea457e62-a616-414b-aa62-b94b462379ef">Uitvoegstrook</a>
</td>
</tr>
<tr data-md-field="supertype">
<th>Supertype</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_wegennetwerk_objecttype_strookverbinding" data-md-ref="4e26bf16-2506-4e05-b2d7-70c3861f32f5">Strookverbinding</a>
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
<h5>Overzicht relaties van Uitvoegstrook</h5>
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
Uitvoegstrook <a class="link" href="#informatiemodel_imibro_conceptueel_domein_wegennetwerk_objecttype_uitvoegstrook_generalisatie_strookverbinding" data-md-ref="2b9c84b0-17dc-469c-9f07-e7300b8821be">is specialisatie van</a>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_wegennetwerk_objecttype_strookverbinding" data-md-ref="4e26bf16-2506-4e05-b2d7-70c3861f32f5">Strookverbinding</a>
</td>
<td>
Door doorgetrokken of onderbroken strepen gemarkeerd gedeelte van de baan.</td>
</tr>
</tbody>
</table>
</section>

</section>

<section id="informatiemodel_imibro_conceptueel_domein_wegennetwerk_objecttype_vluchtstrook" data-md-element="6906db7a-6df8-462c-90bb-6bd957a2fd88" data-md-kind="Objecttype">
<h6>Vluchtstrook</h6>

<table style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#Vluchtstrook</td>
</tr>
<tr data-md-field="naam">
<th>Naam</th>
<td>Vluchtstrook</td>
</tr>
<tr data-md-field="herkomst" data-md-detail>
<th>Herkomst</th>
<td>EMSO</td>
</tr>
<tr data-md-field="definitie" data-md-definition>
<th>Definitie</th>
<td>Door een doorgetrokken streep van de rijbaan van de autosnelweg of autoweg afgescheiden weggedeelte, dat bestemd is voor gebruik in noodgevallen, behoudens voor de duur van openstelling als spitsstrook.</td>
</tr>
<tr data-md-field="herkomstDefinitie" data-md-detail>
<th>Herkomst definitie</th>
<td>EMSO</td>
</tr>
<tr data-md-field="begrip">
<th>Begrip</th>
<td>
<a href="https://definities.geostandaarden.nl/ibro/id/begrip/vluchtstrook">https://definities.geostandaarden.nl/ibro/id/begrip/vluchtstrook</a></td>
</tr>
<tr data-md-field="datumOpname" data-md-detail>
<th>Datum opname</th>
<td>2025-06-30</td>
</tr>
<tbody>
</tbody>
</table>

<section class="notoc">
<h5>Details generalisaties van Vluchtstrook</h5>
<table id="informatiemodel_imibro_conceptueel_domein_wegennetwerk_objecttype_vluchtstrook_generalisatie_strookverbinding" data-md-element="80432b7f-d950-435f-bd2e-a278b7be45a6" data-md-kind="Generalisatie" style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#Vluchtstrook.generalisatie-Strookverbinding</td>
</tr>
<tr data-md-field="subtype">
<th>Subtype</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_wegennetwerk_objecttype_vluchtstrook" data-md-ref="6906db7a-6df8-462c-90bb-6bd957a2fd88">Vluchtstrook</a>
</td>
</tr>
<tr data-md-field="supertype">
<th>Supertype</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_wegennetwerk_objecttype_strookverbinding" data-md-ref="4e26bf16-2506-4e05-b2d7-70c3861f32f5">Strookverbinding</a>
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
<h5>Overzicht relaties van Vluchtstrook</h5>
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
Vluchtstrook <a class="link" href="#informatiemodel_imibro_conceptueel_domein_wegennetwerk_objecttype_vluchtstrook_generalisatie_strookverbinding" data-md-ref="80432b7f-d950-435f-bd2e-a278b7be45a6">is specialisatie van</a>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_wegennetwerk_objecttype_strookverbinding" data-md-ref="4e26bf16-2506-4e05-b2d7-70c3861f32f5">Strookverbinding</a>
</td>
<td>
Door doorgetrokken of onderbroken strepen gemarkeerd gedeelte van de baan.</td>
</tr>
</tbody>
</table>
</section>

</section>

<section id="informatiemodel_imibro_conceptueel_domein_wegennetwerk_objecttype_voetgangersstrook" data-md-element="f527cd02-59b1-48a0-a4a1-a75f4cf558f0" data-md-kind="Objecttype">
<h6>Voetgangersstrook</h6>

<table style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#Voetgangersstrook</td>
</tr>
<tr data-md-field="naam">
<th>Naam</th>
<td>Voetgangersstrook</td>
</tr>
<tr data-md-field="herkomst" data-md-detail>
<th>Herkomst</th>
<td>EMSO</td>
</tr>
<tr data-md-field="definitie" data-md-definition>
<th>Definitie</th>
<td>Strook bestemd voor voetgangers als onderdeel van een baan.</td>
</tr>
<tr data-md-field="herkomstDefinitie" data-md-detail>
<th>Herkomst definitie</th>
<td>EMSO</td>
</tr>
<tr data-md-field="begrip">
<th>Begrip</th>
<td>
<a href="https://definities.geostandaarden.nl/ibro/id/begrip/voetgangersstrook">https://definities.geostandaarden.nl/ibro/id/begrip/voetgangersstrook</a></td>
</tr>
<tr data-md-field="datumOpname" data-md-detail>
<th>Datum opname</th>
<td>2025-06-30</td>
</tr>
<tbody>
</tbody>
</table>

<section class="notoc">
<h5>Details generalisaties van Voetgangersstrook</h5>
<table id="informatiemodel_imibro_conceptueel_domein_wegennetwerk_objecttype_voetgangersstrook_generalisatie_strookverbinding" data-md-element="4e8608cb-dbf1-486c-9b03-97e7c23d3f55" data-md-kind="Generalisatie" style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#Voetgangersstrook.generalisatie-Strookverbinding</td>
</tr>
<tr data-md-field="subtype">
<th>Subtype</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_wegennetwerk_objecttype_voetgangersstrook" data-md-ref="f527cd02-59b1-48a0-a4a1-a75f4cf558f0">Voetgangersstrook</a>
</td>
</tr>
<tr data-md-field="supertype">
<th>Supertype</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_wegennetwerk_objecttype_strookverbinding" data-md-ref="4e26bf16-2506-4e05-b2d7-70c3861f32f5">Strookverbinding</a>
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
<h5>Overzicht relaties van Voetgangersstrook</h5>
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
Voetgangersstrook <a class="link" href="#informatiemodel_imibro_conceptueel_domein_wegennetwerk_objecttype_voetgangersstrook_generalisatie_strookverbinding" data-md-ref="4e8608cb-dbf1-486c-9b03-97e7c23d3f55">is specialisatie van</a>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_wegennetwerk_objecttype_strookverbinding" data-md-ref="4e26bf16-2506-4e05-b2d7-70c3861f32f5">Strookverbinding</a>
</td>
<td>
Door doorgetrokken of onderbroken strepen gemarkeerd gedeelte van de baan.</td>
</tr>
</tbody>
</table>
</section>

</section>

<section id="informatiemodel_imibro_conceptueel_domein_wegennetwerk_objecttype_vrachtwagenstrook" data-md-element="138f8e77-8b99-4da4-8918-f915bc1c9e05" data-md-kind="Objecttype">
<h6>Vrachtwagenstrook</h6>

<table style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#Vrachtwagenstrook</td>
</tr>
<tr data-md-field="naam">
<th>Naam</th>
<td>Vrachtwagenstrook</td>
</tr>
<tr data-md-field="herkomst" data-md-detail>
<th>Herkomst</th>
<td>EMSO</td>
</tr>
<tr data-md-field="definitie" data-md-definition>
<th>Definitie</th>
<td>Strook specifiek bestemd voor vrachtverkeer en meestal ook bussen.</td>
</tr>
<tr data-md-field="herkomstDefinitie" data-md-detail>
<th>Herkomst definitie</th>
<td>EMSO</td>
</tr>
<tr data-md-field="begrip">
<th>Begrip</th>
<td>
<a href="https://definities.geostandaarden.nl/ibro/id/begrip/vrachtwagenstrook">https://definities.geostandaarden.nl/ibro/id/begrip/vrachtwagenstrook</a></td>
</tr>
<tr data-md-field="datumOpname" data-md-detail>
<th>Datum opname</th>
<td>2025-06-30</td>
</tr>
<tbody>
</tbody>
</table>

<section class="notoc">
<h5>Details generalisaties van Vrachtwagenstrook</h5>
<table id="informatiemodel_imibro_conceptueel_domein_wegennetwerk_objecttype_vrachtwagenstrook_generalisatie_strookverbinding" data-md-element="cea065f6-54ea-4c1f-bb34-03f9763f2dd9" data-md-kind="Generalisatie" style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#Vrachtwagenstrook.generalisatie-Strookverbinding</td>
</tr>
<tr data-md-field="subtype">
<th>Subtype</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_wegennetwerk_objecttype_vrachtwagenstrook" data-md-ref="138f8e77-8b99-4da4-8918-f915bc1c9e05">Vrachtwagenstrook</a>
</td>
</tr>
<tr data-md-field="supertype">
<th>Supertype</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_wegennetwerk_objecttype_strookverbinding" data-md-ref="4e26bf16-2506-4e05-b2d7-70c3861f32f5">Strookverbinding</a>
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
<h5>Overzicht relaties van Vrachtwagenstrook</h5>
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
Vrachtwagenstrook <a class="link" href="#informatiemodel_imibro_conceptueel_domein_wegennetwerk_objecttype_vrachtwagenstrook_generalisatie_strookverbinding" data-md-ref="cea065f6-54ea-4c1f-bb34-03f9763f2dd9">is specialisatie van</a>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_wegennetwerk_objecttype_strookverbinding" data-md-ref="4e26bf16-2506-4e05-b2d7-70c3861f32f5">Strookverbinding</a>
</td>
<td>
Door doorgetrokken of onderbroken strepen gemarkeerd gedeelte van de baan.</td>
</tr>
</tbody>
</table>
</section>

</section>

<section id="informatiemodel_imibro_conceptueel_domein_wegennetwerk_objecttype_weefstrook" data-md-element="6ebf0dc1-f193-432f-bf5d-620a860dc215" data-md-kind="Objecttype">
<h6>Weefstrook</h6>

<table style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#Weefstrook</td>
</tr>
<tr data-md-field="naam">
<th>Naam</th>
<td>Weefstrook</td>
</tr>
<tr data-md-field="herkomst" data-md-detail>
<th>Herkomst</th>
<td>EMSO</td>
</tr>
<tr data-md-field="definitie" data-md-definition>
<th>Definitie</th>
<td>Strook bedoeld voor het afwikkelen en uitwisselen van rijdend verkeer afkomstig van verschillende rijbanen en gaande naar verschillende rijbanen.</td>
</tr>
<tr data-md-field="herkomstDefinitie" data-md-detail>
<th>Herkomst definitie</th>
<td>EMSO</td>
</tr>
<tr data-md-field="begrip">
<th>Begrip</th>
<td>
<a href="https://definities.geostandaarden.nl/ibro/id/begrip/weefstrook">https://definities.geostandaarden.nl/ibro/id/begrip/weefstrook</a></td>
</tr>
<tr data-md-field="datumOpname" data-md-detail>
<th>Datum opname</th>
<td>2025-06-30</td>
</tr>
<tbody>
</tbody>
</table>

<section class="notoc">
<h5>Details generalisaties van Weefstrook</h5>
<table id="informatiemodel_imibro_conceptueel_domein_wegennetwerk_objecttype_weefstrook_generalisatie_strookverbinding" data-md-element="47d4cb87-ca6a-4c00-986a-6ea95ee86a8f" data-md-kind="Generalisatie" style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#Weefstrook.generalisatie-Strookverbinding</td>
</tr>
<tr data-md-field="subtype">
<th>Subtype</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_wegennetwerk_objecttype_weefstrook" data-md-ref="6ebf0dc1-f193-432f-bf5d-620a860dc215">Weefstrook</a>
</td>
</tr>
<tr data-md-field="supertype">
<th>Supertype</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_wegennetwerk_objecttype_strookverbinding" data-md-ref="4e26bf16-2506-4e05-b2d7-70c3861f32f5">Strookverbinding</a>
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
<h5>Overzicht relaties van Weefstrook</h5>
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
Weefstrook <a class="link" href="#informatiemodel_imibro_conceptueel_domein_wegennetwerk_objecttype_weefstrook_generalisatie_strookverbinding" data-md-ref="47d4cb87-ca6a-4c00-986a-6ea95ee86a8f">is specialisatie van</a>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_wegennetwerk_objecttype_strookverbinding" data-md-ref="4e26bf16-2506-4e05-b2d7-70c3861f32f5">Strookverbinding</a>
</td>
<td>
Door doorgetrokken of onderbroken strepen gemarkeerd gedeelte van de baan.</td>
</tr>
</tbody>
</table>
</section>

</section>

<section id="informatiemodel_imibro_conceptueel_domein_wegennetwerk_objecttype_wisselstrook" data-md-element="14b604a3-8dc8-4d26-8acf-19e357cf2145" data-md-kind="Objecttype">
<h6>Wisselstrook</h6>

<table style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#Wisselstrook</td>
</tr>
<tr data-md-field="naam">
<th>Naam</th>
<td>Wisselstrook</td>
</tr>
<tr data-md-field="herkomst" data-md-detail>
<th>Herkomst</th>
<td>EMSO</td>
</tr>
<tr data-md-field="definitie" data-md-definition>
<th>Definitie</th>
<td>Rijstrook die afhankelijk van de drukte geopend wordt voor een bepaalde rijrichting.</td>
</tr>
<tr data-md-field="herkomstDefinitie" data-md-detail>
<th>Herkomst definitie</th>
<td>EMSO</td>
</tr>
<tr data-md-field="begrip">
<th>Begrip</th>
<td>
<a href="https://definities.geostandaarden.nl/ibro/id/begrip/wisselstrook">https://definities.geostandaarden.nl/ibro/id/begrip/wisselstrook</a></td>
</tr>
<tr data-md-field="datumOpname" data-md-detail>
<th>Datum opname</th>
<td>2025-06-30</td>
</tr>
<tbody>
</tbody>
</table>

<section class="notoc">
<h5>Details generalisaties van Wisselstrook</h5>
<table id="informatiemodel_imibro_conceptueel_domein_wegennetwerk_objecttype_wisselstrook_generalisatie_strookverbinding" data-md-element="c5ae15c5-0184-4a48-b581-2955109e1e06" data-md-kind="Generalisatie" style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#Wisselstrook.generalisatie-Strookverbinding</td>
</tr>
<tr data-md-field="subtype">
<th>Subtype</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_wegennetwerk_objecttype_wisselstrook" data-md-ref="14b604a3-8dc8-4d26-8acf-19e357cf2145">Wisselstrook</a>
</td>
</tr>
<tr data-md-field="supertype">
<th>Supertype</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_wegennetwerk_objecttype_strookverbinding" data-md-ref="4e26bf16-2506-4e05-b2d7-70c3861f32f5">Strookverbinding</a>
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
<h5>Overzicht relaties van Wisselstrook</h5>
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
Wisselstrook <a class="link" href="#informatiemodel_imibro_conceptueel_domein_wegennetwerk_objecttype_wisselstrook_generalisatie_strookverbinding" data-md-ref="c5ae15c5-0184-4a48-b581-2955109e1e06">is specialisatie van</a>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_wegennetwerk_objecttype_strookverbinding" data-md-ref="4e26bf16-2506-4e05-b2d7-70c3861f32f5">Strookverbinding</a>
</td>
<td>
Door doorgetrokken of onderbroken strepen gemarkeerd gedeelte van de baan.</td>
</tr>
</tbody>
</table>
</section>

</section>
</section>
</section>

<section id="informatiemodel_imibro_conceptueel_domein_wegennetwerk_objecttype_wegverkeerruimteknoop" data-md-element="697280fe-b61d-4c29-a7a0-a26f4edb8767" data-md-kind="Objecttype">
<h4>Wegverkeerruimteknoop</h4>

<table style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#Wegverkeerruimteknoop</td>
</tr>
<tr data-md-field="naam">
<th>Naam</th>
<td>Wegverkeerruimteknoop</td>
</tr>
<tr data-md-field="herkomst" data-md-detail>
<th>Herkomst</th>
<td>EMSO</td>
</tr>
<tr data-md-field="definitie" data-md-definition>
<th>Definitie</th>
<td>Transportknoop ten behoeve van wegverkeer.</td>
</tr>
<tr data-md-field="herkomstDefinitie" data-md-detail>
<th>Herkomst definitie</th>
<td>IMIBRO</td>
</tr>
<tr data-md-field="begrip">
<th>Begrip</th>
<td>
<a href="https://definities.geostandaarden.nl/ibro/id/begrip/wegverkeerruimteknoop">https://definities.geostandaarden.nl/ibro/id/begrip/wegverkeerruimteknoop</a></td>
</tr>
<tr data-md-field="datumOpname" data-md-detail>
<th>Datum opname</th>
<td>2025-06-30</td>
</tr>
<tbody>
</tbody>
</table>

<section class="notoc">
<h5>Details generalisaties van Wegverkeerruimteknoop</h5>
<table id="informatiemodel_imibro_conceptueel_domein_wegennetwerk_objecttype_wegverkeerruimteknoop_generalisatie_wegverkeerruimte" data-md-element="db7ace68-8e4f-4f92-b7be-9e85f0475bb5" data-md-kind="Generalisatie" style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#Wegverkeerruimteknoop.generalisatie-Wegverkeerruimte</td>
</tr>
<tr data-md-field="subtype">
<th>Subtype</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_wegennetwerk_objecttype_wegverkeerruimteknoop" data-md-ref="697280fe-b61d-4c29-a7a0-a26f4edb8767">Wegverkeerruimteknoop</a>
</td>
</tr>
<tr data-md-field="supertype">
<th>Supertype</th>
<td>
<a class="link" href="#informatiemodel_nen3610_domein_semantisch_model_objecttype_wegverkeerruimte" data-md-ref="077ee695-21c1-4159-a234-a16d4f18cde4">Wegverkeerruimte (NEN 3610:2022 - Basismodel geo-informatie)</a>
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
<table id="informatiemodel_imibro_conceptueel_domein_wegennetwerk_objecttype_wegverkeerruimteknoop_generalisatie_transportknoop" data-md-element="3ea3fa73-5aba-4af9-b9c0-408fa687e322" data-md-kind="Generalisatie" style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#Wegverkeerruimteknoop.generalisatie-Transportknoop</td>
</tr>
<tr data-md-field="subtype">
<th>Subtype</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_wegennetwerk_objecttype_wegverkeerruimteknoop" data-md-ref="697280fe-b61d-4c29-a7a0-a26f4edb8767">Wegverkeerruimteknoop</a>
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
<h5>Overzicht relaties van Wegverkeerruimteknoop</h5>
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
Wegverkeerruimteknoop <a class="link" href="#informatiemodel_imibro_conceptueel_domein_wegennetwerk_objecttype_wegverkeerruimteknoop_generalisatie_wegverkeerruimte" data-md-ref="db7ace68-8e4f-4f92-b7be-9e85f0475bb5">is specialisatie van</a>
<a class="link" href="#informatiemodel_nen3610_domein_semantisch_model_objecttype_wegverkeerruimte" data-md-ref="077ee695-21c1-4159-a234-a16d4f18cde4">Wegverkeerruimte (NEN 3610:2022 - Basismodel geo-informatie)</a>
</td>
<td>
Verkeerruimte voor weggebruikers die zich over wegen verplaatsen.</td>
</tr>
<tr>
<td>
Wegverkeerruimteknoop <a class="link" href="#informatiemodel_imibro_conceptueel_domein_wegennetwerk_objecttype_wegverkeerruimteknoop_generalisatie_transportknoop" data-md-ref="3ea3fa73-5aba-4af9-b9c0-408fa687e322">is specialisatie van</a>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_transportnetwerk_objecttype_transportknoop" data-md-ref="0c364a0c-75cb-435d-a7df-75ba2546dc65">Transportknoop</a>
</td>
<td>
Transportruimte die een begin-, eind- of keuzepunt voor de gebruiker is.</td>
</tr>
</tbody>
</table>
</section>

<section id="informatiemodel_imibro_conceptueel_domein_wegennetwerk_objecttype_wegknoop" data-md-element="15608ed7-3abd-4fd3-8022-2556800e65bc" data-md-kind="Objecttype">
<h5>Wegknoop</h5>

<table style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#Wegknoop</td>
</tr>
<tr data-md-field="naam">
<th>Naam</th>
<td>Wegknoop</td>
</tr>
<tr data-md-field="herkomst" data-md-detail>
<th>Herkomst</th>
<td>EMSO</td>
</tr>
<tr data-md-field="definitie" data-md-definition>
<th>Definitie</th>
<td>Wegverkeerruimte die een begin-, eind- of keuzepunt is voor de weggebruiker/voertuig.</td>
</tr>
<tr data-md-field="herkomstDefinitie" data-md-detail>
<th>Herkomst definitie</th>
<td>EMSO</td>
</tr>
<tr data-md-field="begrip">
<th>Begrip</th>
<td>
<a href="https://definities.geostandaarden.nl/ibro/id/begrip/wegknoop">https://definities.geostandaarden.nl/ibro/id/begrip/wegknoop</a></td>
</tr>
<tr data-md-field="datumOpname" data-md-detail>
<th>Datum opname</th>
<td>2025-06-30</td>
</tr>
<tbody>
</tbody>
</table>

<section class="notoc">
<h5>Details generalisaties van Wegknoop</h5>
<table id="informatiemodel_imibro_conceptueel_domein_wegennetwerk_objecttype_wegknoop_generalisatie_wegverkeerruimteknoop" data-md-element="fcc0ebfe-8ab2-4e4b-912f-4996b454f32a" data-md-kind="Generalisatie" style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#Wegknoop.generalisatie-Wegverkeerruimteknoop</td>
</tr>
<tr data-md-field="subtype">
<th>Subtype</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_wegennetwerk_objecttype_wegknoop" data-md-ref="15608ed7-3abd-4fd3-8022-2556800e65bc">Wegknoop</a>
</td>
</tr>
<tr data-md-field="supertype">
<th>Supertype</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_wegennetwerk_objecttype_wegverkeerruimteknoop" data-md-ref="697280fe-b61d-4c29-a7a0-a26f4edb8767">Wegverkeerruimteknoop</a>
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
<h5>Overzicht attribuutsoorten van Wegknoop</h5>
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
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_wegennetwerk_objecttype_wegknoop_attribuutsoort_vlakgeometrie" data-md-ref="7fa8292b-8fb3-4cae-a0d3-208957c40c59">vlakgeometrie</a>
</td>
<td>
Vlakgeometrische representatie van een object.</td>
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
<h5>Overzicht relaties van Wegknoop</h5>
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
Wegknoop <a class="link" href="#informatiemodel_imibro_conceptueel_domein_wegennetwerk_objecttype_wegknoop_relatiesoort_heeft_openbare_ruimte" data-md-ref="6e074a7e-e01e-44cb-a01e-f1a3a67e2d92">heeftOpenbareRuimte</a>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_registratieve_ruimten_objecttype_openbare_ruimte" data-md-ref="77196683-ba58-4fb7-9cf5-e323dd689efc">OpenbareRuimte</a>
[ 0..1 ]
</td>
<td>
De openbare ruimte dit object heeft.</td>
</tr>
<tr>
<td>
Wegknoop <a class="link" href="#informatiemodel_imibro_conceptueel_domein_wegennetwerk_objecttype_wegknoop_generalisatie_wegverkeerruimteknoop" data-md-ref="fcc0ebfe-8ab2-4e4b-912f-4996b454f32a">is specialisatie van</a>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_wegennetwerk_objecttype_wegverkeerruimteknoop" data-md-ref="697280fe-b61d-4c29-a7a0-a26f4edb8767">Wegverkeerruimteknoop</a>
</td>
<td>
Transportknoop ten behoeve van wegverkeer.</td>
</tr>
</tbody>
</table>
</section>

<section class="notoc">
<h5>Details attribuutsoorten van Wegknoop</h5>
<section class="notoc" id="informatiemodel_imibro_conceptueel_domein_wegennetwerk_objecttype_wegknoop_attribuutsoort_vlakgeometrie" data-md-element="7fa8292b-8fb3-4cae-a0d3-208957c40c59" data-md-kind="Attribuutsoort">
<h6>vlakgeometrie</h6>
<p><strong>Attribuutsoort vlakgeometrie van <a class="link" href="#informatiemodel_imibro_conceptueel_domein_wegennetwerk_objecttype_wegknoop" data-md-ref="15608ed7-3abd-4fd3-8022-2556800e65bc">Wegknoop</a></strong></p><table style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#vlakgeometrie</td>
</tr>
<tr data-md-field="naam">
<th>Naam</th>
<td>vlakgeometrie</td>
</tr>
<tr data-md-field="herkomst" data-md-detail>
<th>Herkomst</th>
<td>EMSO</td>
</tr>
<tr data-md-field="definitie" data-md-definition>
<th>Definitie</th>
<td>Vlakgeometrische representatie van een object.</td>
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
<h5>Details Relatiesoorten van Wegknoop</h5>
<section class="notoc" id="informatiemodel_imibro_conceptueel_domein_wegennetwerk_objecttype_wegknoop_relatiesoort_heeft_openbare_ruimte" data-md-element="6e074a7e-e01e-44cb-a01e-f1a3a67e2d92" data-md-kind="Relatiesoort">
<h6>heeftOpenbareRuimte</h6>
<p><strong>Relatiesoort heeftOpenbareRuimte van <a class="link" href="#informatiemodel_imibro_conceptueel_domein_wegennetwerk_objecttype_wegknoop" data-md-ref="15608ed7-3abd-4fd3-8022-2556800e65bc">Wegknoop</a></strong></p><table style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#heeftOpenbareRuimte</td>
</tr>
<tr data-md-field="naam">
<th>Naam</th>
<td>heeftOpenbareRuimte</td>
</tr>
<tr data-md-field="alias">
<th>Alias</th>
<td>heeft openbare ruimte</td>
</tr>
<tr data-md-field="herkomst" data-md-detail>
<th>Herkomst</th>
<td>EMSO</td>
</tr>
<tr data-md-field="definitie" data-md-definition>
<th>Definitie</th>
<td>De openbare ruimte dit object heeft.</td>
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
<td>0..1</td>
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
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_wegennetwerk_objecttype_wegknoop" data-md-ref="15608ed7-3abd-4fd3-8022-2556800e65bc">Wegknoop</a>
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

<section id="informatiemodel_imibro_conceptueel_domein_wegennetwerk_objecttype_eindknoop" data-md-element="f73b4c01-b7ea-49c5-882a-4f1fd48a721f" data-md-kind="Objecttype">
<h6>Eindknoop</h6>

<table style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#Eindknoop</td>
</tr>
<tr data-md-field="naam">
<th>Naam</th>
<td>Eindknoop</td>
</tr>
<tr data-md-field="herkomst" data-md-detail>
<th>Herkomst</th>
<td>EMSO</td>
</tr>
<tr data-md-field="definitie" data-md-definition>
<th>Definitie</th>
<td>Wegknoop met 1 verbinding en is het einde van een doodlopende weg.</td>
</tr>
<tr data-md-field="herkomstDefinitie" data-md-detail>
<th>Herkomst definitie</th>
<td>EMSO</td>
</tr>
<tr data-md-field="begrip">
<th>Begrip</th>
<td>
<a href="https://definities.geostandaarden.nl/ibro/id/begrip/eindknoop">https://definities.geostandaarden.nl/ibro/id/begrip/eindknoop</a></td>
</tr>
<tr data-md-field="datumOpname" data-md-detail>
<th>Datum opname</th>
<td>2025-06-30</td>
</tr>
<tbody>
</tbody>
</table>

<section class="notoc">
<h5>Details generalisaties van Eindknoop</h5>
<table id="informatiemodel_imibro_conceptueel_domein_wegennetwerk_objecttype_eindknoop_generalisatie_wegknoop" data-md-element="6fb65489-dedc-4cea-804b-0adb74ef5847" data-md-kind="Generalisatie" style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#Eindknoop.generalisatie-Wegknoop</td>
</tr>
<tr data-md-field="subtype">
<th>Subtype</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_wegennetwerk_objecttype_eindknoop" data-md-ref="f73b4c01-b7ea-49c5-882a-4f1fd48a721f">Eindknoop</a>
</td>
</tr>
<tr data-md-field="supertype">
<th>Supertype</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_wegennetwerk_objecttype_wegknoop" data-md-ref="15608ed7-3abd-4fd3-8022-2556800e65bc">Wegknoop</a>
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
<h5>Overzicht relaties van Eindknoop</h5>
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
Eindknoop <a class="link" href="#informatiemodel_imibro_conceptueel_domein_wegennetwerk_objecttype_eindknoop_generalisatie_wegknoop" data-md-ref="6fb65489-dedc-4cea-804b-0adb74ef5847">is specialisatie van</a>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_wegennetwerk_objecttype_wegknoop" data-md-ref="15608ed7-3abd-4fd3-8022-2556800e65bc">Wegknoop</a>
</td>
<td>
Wegverkeerruimte die een begin-, eind- of keuzepunt is voor de weggebruiker/voertuig.</td>
</tr>
</tbody>
</table>
</section>

</section>

<section id="informatiemodel_imibro_conceptueel_domein_wegennetwerk_objecttype_grensknoop" data-md-element="d8c7d816-eb7a-46f0-a929-f61872ee30c0" data-md-kind="Objecttype">
<h6>Grensknoop</h6>

<table style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#Grensknoop</td>
</tr>
<tr data-md-field="naam">
<th>Naam</th>
<td>Grensknoop</td>
</tr>
<tr data-md-field="herkomst" data-md-detail>
<th>Herkomst</th>
<td>EMSO</td>
</tr>
<tr data-md-field="definitie" data-md-definition>
<th>Definitie</th>
<td>Wegknoop met 1 verbinding en betreft een doorgaande verbinding met het wegennetwerk van een buurland.</td>
</tr>
<tr data-md-field="herkomstDefinitie" data-md-detail>
<th>Herkomst definitie</th>
<td>EMSO</td>
</tr>
<tr data-md-field="begrip">
<th>Begrip</th>
<td>
<a href="https://definities.geostandaarden.nl/ibro/id/begrip/grensknoop">https://definities.geostandaarden.nl/ibro/id/begrip/grensknoop</a></td>
</tr>
<tr data-md-field="datumOpname" data-md-detail>
<th>Datum opname</th>
<td>2025-06-30</td>
</tr>
<tbody>
</tbody>
</table>

<section class="notoc">
<h5>Details generalisaties van Grensknoop</h5>
<table id="informatiemodel_imibro_conceptueel_domein_wegennetwerk_objecttype_grensknoop_generalisatie_wegknoop" data-md-element="ace8aa2a-98b0-4ff4-a6c0-0c5fe046aa52" data-md-kind="Generalisatie" style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#Grensknoop.generalisatie-Wegknoop</td>
</tr>
<tr data-md-field="subtype">
<th>Subtype</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_wegennetwerk_objecttype_grensknoop" data-md-ref="d8c7d816-eb7a-46f0-a929-f61872ee30c0">Grensknoop</a>
</td>
</tr>
<tr data-md-field="supertype">
<th>Supertype</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_wegennetwerk_objecttype_wegknoop" data-md-ref="15608ed7-3abd-4fd3-8022-2556800e65bc">Wegknoop</a>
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
<h5>Overzicht relaties van Grensknoop</h5>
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
Grensknoop <a class="link" href="#informatiemodel_imibro_conceptueel_domein_wegennetwerk_objecttype_grensknoop_generalisatie_wegknoop" data-md-ref="ace8aa2a-98b0-4ff4-a6c0-0c5fe046aa52">is specialisatie van</a>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_wegennetwerk_objecttype_wegknoop" data-md-ref="15608ed7-3abd-4fd3-8022-2556800e65bc">Wegknoop</a>
</td>
<td>
Wegverkeerruimte die een begin-, eind- of keuzepunt is voor de weggebruiker/voertuig.</td>
</tr>
</tbody>
</table>
</section>

</section>

<section id="informatiemodel_imibro_conceptueel_domein_wegennetwerk_objecttype_koppelknoop" data-md-element="de4322af-0caa-463e-9ea8-a20541174fcb" data-md-kind="Objecttype">
<h6>Koppelknoop</h6>

<table style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#Koppelknoop</td>
</tr>
<tr data-md-field="naam">
<th>Naam</th>
<td>Koppelknoop</td>
</tr>
<tr data-md-field="herkomst" data-md-detail>
<th>Herkomst</th>
<td>EMSO</td>
</tr>
<tr data-md-field="definitie" data-md-definition>
<th>Definitie</th>
<td>Wegknoop waar twee verschillende type wegverbindingen aan elkaar verbonden zijn.</td>
</tr>
<tr data-md-field="herkomstDefinitie" data-md-detail>
<th>Herkomst definitie</th>
<td>EMSO</td>
</tr>
<tr data-md-field="begrip">
<th>Begrip</th>
<td>
<a href="https://definities.geostandaarden.nl/ibro/id/begrip/koppelknoop">https://definities.geostandaarden.nl/ibro/id/begrip/koppelknoop</a></td>
</tr>
<tr data-md-field="datumOpname" data-md-detail>
<th>Datum opname</th>
<td>2025-06-30</td>
</tr>
<tbody>
</tbody>
</table>

<section class="notoc">
<h5>Details generalisaties van Koppelknoop</h5>
<table id="informatiemodel_imibro_conceptueel_domein_wegennetwerk_objecttype_koppelknoop_generalisatie_wegknoop" data-md-element="ec9df270-e093-424a-ad97-0167eccdbdb5" data-md-kind="Generalisatie" style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#Koppelknoop.generalisatie-Wegknoop</td>
</tr>
<tr data-md-field="subtype">
<th>Subtype</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_wegennetwerk_objecttype_koppelknoop" data-md-ref="de4322af-0caa-463e-9ea8-a20541174fcb">Koppelknoop</a>
</td>
</tr>
<tr data-md-field="supertype">
<th>Supertype</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_wegennetwerk_objecttype_wegknoop" data-md-ref="15608ed7-3abd-4fd3-8022-2556800e65bc">Wegknoop</a>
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
<h5>Overzicht relaties van Koppelknoop</h5>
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
Koppelknoop <a class="link" href="#informatiemodel_imibro_conceptueel_domein_wegennetwerk_objecttype_koppelknoop_generalisatie_wegknoop" data-md-ref="ec9df270-e093-424a-ad97-0167eccdbdb5">is specialisatie van</a>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_wegennetwerk_objecttype_wegknoop" data-md-ref="15608ed7-3abd-4fd3-8022-2556800e65bc">Wegknoop</a>
</td>
<td>
Wegverkeerruimte die een begin-, eind- of keuzepunt is voor de weggebruiker/voertuig.</td>
</tr>
</tbody>
</table>
</section>

</section>

<section id="informatiemodel_imibro_conceptueel_domein_wegennetwerk_objecttype_kruising" data-md-element="7babe503-30c4-41f6-86af-b1c00b602be3" data-md-kind="Objecttype">
<h6>Kruising</h6>

<table style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#Kruising</td>
</tr>
<tr data-md-field="naam">
<th>Naam</th>
<td>Kruising</td>
</tr>
<tr data-md-field="herkomst" data-md-detail>
<th>Herkomst</th>
<td>EMSO</td>
</tr>
<tr data-md-field="definitie" data-md-definition>
<th>Definitie</th>
<td>Wegknoop waar tenminste drie verbindingen samenkomen in de vorm van een Y,T of +.</td>
</tr>
<tr data-md-field="herkomstDefinitie" data-md-detail>
<th>Herkomst definitie</th>
<td>EMSO</td>
</tr>
<tr data-md-field="begrip">
<th>Begrip</th>
<td>
<a href="https://definities.geostandaarden.nl/ibro/id/begrip/kruising">https://definities.geostandaarden.nl/ibro/id/begrip/kruising</a></td>
</tr>
<tr data-md-field="datumOpname" data-md-detail>
<th>Datum opname</th>
<td>2025-06-30</td>
</tr>
<tbody>
</tbody>
</table>

<section class="notoc">
<h5>Details generalisaties van Kruising</h5>
<table id="informatiemodel_imibro_conceptueel_domein_wegennetwerk_objecttype_kruising_generalisatie_wegknoop" data-md-element="705399d9-8e9e-41ac-a2b5-f2dcf732ab16" data-md-kind="Generalisatie" style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#Kruising.generalisatie-Wegknoop</td>
</tr>
<tr data-md-field="subtype">
<th>Subtype</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_wegennetwerk_objecttype_kruising" data-md-ref="7babe503-30c4-41f6-86af-b1c00b602be3">Kruising</a>
</td>
</tr>
<tr data-md-field="supertype">
<th>Supertype</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_wegennetwerk_objecttype_wegknoop" data-md-ref="15608ed7-3abd-4fd3-8022-2556800e65bc">Wegknoop</a>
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
<h5>Overzicht relaties van Kruising</h5>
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
Kruising <a class="link" href="#informatiemodel_imibro_conceptueel_domein_wegennetwerk_objecttype_kruising_generalisatie_wegknoop" data-md-ref="705399d9-8e9e-41ac-a2b5-f2dcf732ab16">is specialisatie van</a>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_wegennetwerk_objecttype_wegknoop" data-md-ref="15608ed7-3abd-4fd3-8022-2556800e65bc">Wegknoop</a>
</td>
<td>
Wegverkeerruimte die een begin-, eind- of keuzepunt is voor de weggebruiker/voertuig.</td>
</tr>
</tbody>
</table>
</section>

</section>

<section id="informatiemodel_imibro_conceptueel_domein_wegennetwerk_objecttype_rotonde" data-md-element="46767359-9662-4e17-937e-d96590c4f999" data-md-kind="Objecttype">
<h6>Rotonde</h6>

<table style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#Rotonde</td>
</tr>
<tr data-md-field="naam">
<th>Naam</th>
<td>Rotonde</td>
</tr>
<tr data-md-field="herkomst" data-md-detail>
<th>Herkomst</th>
<td>EMSO</td>
</tr>
<tr data-md-field="definitie" data-md-definition>
<th>Definitie</th>
<td>Wegknoop waarop het verkeer voorrang heeft en waarop de wegen radiaal aansluiten.</td>
</tr>
<tr data-md-field="herkomstDefinitie" data-md-detail>
<th>Herkomst definitie</th>
<td>EMSO</td>
</tr>
<tr data-md-field="begrip">
<th>Begrip</th>
<td>
<a href="https://definities.geostandaarden.nl/ibro/id/begrip/kruising">https://definities.geostandaarden.nl/ibro/id/begrip/kruising</a></td>
</tr>
<tr data-md-field="datumOpname" data-md-detail>
<th>Datum opname</th>
<td>2025-06-30</td>
</tr>
<tbody>
</tbody>
</table>

<section class="notoc">
<h5>Details generalisaties van Rotonde</h5>
<table id="informatiemodel_imibro_conceptueel_domein_wegennetwerk_objecttype_rotonde_generalisatie_wegknoop" data-md-element="559dc7bd-7dfc-4562-8cde-1f968a9b81c2" data-md-kind="Generalisatie" style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#Rotonde.generalisatie-Wegknoop</td>
</tr>
<tr data-md-field="subtype">
<th>Subtype</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_wegennetwerk_objecttype_rotonde" data-md-ref="46767359-9662-4e17-937e-d96590c4f999">Rotonde</a>
</td>
</tr>
<tr data-md-field="supertype">
<th>Supertype</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_wegennetwerk_objecttype_wegknoop" data-md-ref="15608ed7-3abd-4fd3-8022-2556800e65bc">Wegknoop</a>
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
<h5>Overzicht relaties van Rotonde</h5>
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
Rotonde <a class="link" href="#informatiemodel_imibro_conceptueel_domein_wegennetwerk_objecttype_rotonde_generalisatie_wegknoop" data-md-ref="559dc7bd-7dfc-4562-8cde-1f968a9b81c2">is specialisatie van</a>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_wegennetwerk_objecttype_wegknoop" data-md-ref="15608ed7-3abd-4fd3-8022-2556800e65bc">Wegknoop</a>
</td>
<td>
Wegverkeerruimte die een begin-, eind- of keuzepunt is voor de weggebruiker/voertuig.</td>
</tr>
</tbody>
</table>
</section>

</section>

<section id="informatiemodel_imibro_conceptueel_domein_wegennetwerk_objecttype_verkeersplein" data-md-element="b3cf32d7-78ca-4f6e-a4fb-e4937db8c335" data-md-kind="Objecttype">
<h6>Verkeersplein</h6>

<table style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#Verkeersplein</td>
</tr>
<tr data-md-field="naam">
<th>Naam</th>
<td>Verkeersplein</td>
</tr>
<tr data-md-field="herkomst" data-md-detail>
<th>Herkomst</th>
<td>EMSO</td>
</tr>
<tr data-md-field="definitie" data-md-definition>
<th>Definitie</th>
<td>Wegknoop waar wegen samenkomen in de vorm van een rond plein, waar het rijverkeer met een verplichte, rondgaande rijrichting wordt afgewikkeld waarbij het verkeer op het plein geen voorrang heeft.</td>
</tr>
<tr data-md-field="herkomstDefinitie" data-md-detail>
<th>Herkomst definitie</th>
<td>EMSO</td>
</tr>
<tr data-md-field="begrip">
<th>Begrip</th>
<td>
<a href="https://definities.geostandaarden.nl/ibro/id/begrip/verkeersplein">https://definities.geostandaarden.nl/ibro/id/begrip/verkeersplein</a></td>
</tr>
<tr data-md-field="datumOpname" data-md-detail>
<th>Datum opname</th>
<td>2025-06-30</td>
</tr>
<tbody>
</tbody>
</table>

<section class="notoc">
<h5>Details generalisaties van Verkeersplein</h5>
<table id="informatiemodel_imibro_conceptueel_domein_wegennetwerk_objecttype_verkeersplein_generalisatie_wegknoop" data-md-element="62967cd8-7519-4ccb-a449-237376debf7b" data-md-kind="Generalisatie" style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#Verkeersplein.generalisatie-Wegknoop</td>
</tr>
<tr data-md-field="subtype">
<th>Subtype</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_wegennetwerk_objecttype_verkeersplein" data-md-ref="b3cf32d7-78ca-4f6e-a4fb-e4937db8c335">Verkeersplein</a>
</td>
</tr>
<tr data-md-field="supertype">
<th>Supertype</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_wegennetwerk_objecttype_wegknoop" data-md-ref="15608ed7-3abd-4fd3-8022-2556800e65bc">Wegknoop</a>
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
<h5>Overzicht relaties van Verkeersplein</h5>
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
Verkeersplein <a class="link" href="#informatiemodel_imibro_conceptueel_domein_wegennetwerk_objecttype_verkeersplein_generalisatie_wegknoop" data-md-ref="62967cd8-7519-4ccb-a449-237376debf7b">is specialisatie van</a>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_wegennetwerk_objecttype_wegknoop" data-md-ref="15608ed7-3abd-4fd3-8022-2556800e65bc">Wegknoop</a>
</td>
<td>
Wegverkeerruimte die een begin-, eind- of keuzepunt is voor de weggebruiker/voertuig.</td>
</tr>
</tbody>
</table>
</section>

</section>
</section>

<section id="informatiemodel_imibro_conceptueel_domein_wegennetwerk_objecttype_baanknoop" data-md-element="a52bfb90-4ed2-4079-b0ec-d1aad7e9f3b3" data-md-kind="Objecttype">
<h5>Baanknoop</h5>

<table style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#Baanknoop</td>
</tr>
<tr data-md-field="naam">
<th>Naam</th>
<td>Baanknoop</td>
</tr>
<tr data-md-field="herkomst" data-md-detail>
<th>Herkomst</th>
<td>EMSO</td>
</tr>
<tr data-md-field="definitie" data-md-definition>
<th>Definitie</th>
<td>Transportknoop die een begin- of eindpunt is van een baanverbinding.</td>
</tr>
<tr data-md-field="herkomstDefinitie" data-md-detail>
<th>Herkomst definitie</th>
<td>EMSO</td>
</tr>
<tr data-md-field="begrip">
<th>Begrip</th>
<td>
<a href="https://definities.geostandaarden.nl/ibro/id/begrip/baanknoop">https://definities.geostandaarden.nl/ibro/id/begrip/baanknoop</a></td>
</tr>
<tr data-md-field="datumOpname" data-md-detail>
<th>Datum opname</th>
<td>2025-06-30</td>
</tr>
<tbody>
</tbody>
</table>

<section class="notoc">
<h5>Details generalisaties van Baanknoop</h5>
<table id="informatiemodel_imibro_conceptueel_domein_wegennetwerk_objecttype_baanknoop_generalisatie_wegverkeerruimteknoop" data-md-element="801fa666-20f5-42c5-82b0-e503a50ff671" data-md-kind="Generalisatie" style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#Baanknoop.generalisatie-Wegverkeerruimteknoop</td>
</tr>
<tr data-md-field="subtype">
<th>Subtype</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_wegennetwerk_objecttype_baanknoop" data-md-ref="a52bfb90-4ed2-4079-b0ec-d1aad7e9f3b3">Baanknoop</a>
</td>
</tr>
<tr data-md-field="supertype">
<th>Supertype</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_wegennetwerk_objecttype_wegverkeerruimteknoop" data-md-ref="697280fe-b61d-4c29-a7a0-a26f4edb8767">Wegverkeerruimteknoop</a>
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
<h5>Overzicht relaties van Baanknoop</h5>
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
Baanknoop <a class="link" href="#informatiemodel_imibro_conceptueel_domein_wegennetwerk_objecttype_baanknoop_generalisatie_wegverkeerruimteknoop" data-md-ref="801fa666-20f5-42c5-82b0-e503a50ff671">is specialisatie van</a>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_wegennetwerk_objecttype_wegverkeerruimteknoop" data-md-ref="697280fe-b61d-4c29-a7a0-a26f4edb8767">Wegverkeerruimteknoop</a>
</td>
<td>
Transportknoop ten behoeve van wegverkeer.</td>
</tr>
</tbody>
</table>
</section>

</section>

<section id="informatiemodel_imibro_conceptueel_domein_wegennetwerk_objecttype_strookknoop" data-md-element="999e7fca-a98a-430d-ac82-7cb6aed05c86" data-md-kind="Objecttype">
<h5>Strookknoop</h5>

<table style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#Strookknoop</td>
</tr>
<tr data-md-field="naam">
<th>Naam</th>
<td>Strookknoop</td>
</tr>
<tr data-md-field="herkomst" data-md-detail>
<th>Herkomst</th>
<td>EMSO</td>
</tr>
<tr data-md-field="definitie" data-md-definition>
<th>Definitie</th>
<td>Transportknoop die een begin- of eindpunt is van een strookverbinding.</td>
</tr>
<tr data-md-field="herkomstDefinitie" data-md-detail>
<th>Herkomst definitie</th>
<td>EMSO</td>
</tr>
<tr data-md-field="begrip">
<th>Begrip</th>
<td>
<a href="https://definities.geostandaarden.nl/ibro/id/begrip/strookknoop">https://definities.geostandaarden.nl/ibro/id/begrip/strookknoop</a></td>
</tr>
<tr data-md-field="datumOpname" data-md-detail>
<th>Datum opname</th>
<td>2025-06-30</td>
</tr>
<tbody>
</tbody>
</table>

<section class="notoc">
<h5>Details generalisaties van Strookknoop</h5>
<table id="informatiemodel_imibro_conceptueel_domein_wegennetwerk_objecttype_strookknoop_generalisatie_wegverkeerruimteknoop" data-md-element="cf68aa93-3502-4b95-84e6-4e408b223ddc" data-md-kind="Generalisatie" style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#Strookknoop.generalisatie-Wegverkeerruimteknoop</td>
</tr>
<tr data-md-field="subtype">
<th>Subtype</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_wegennetwerk_objecttype_strookknoop" data-md-ref="999e7fca-a98a-430d-ac82-7cb6aed05c86">Strookknoop</a>
</td>
</tr>
<tr data-md-field="supertype">
<th>Supertype</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_wegennetwerk_objecttype_wegverkeerruimteknoop" data-md-ref="697280fe-b61d-4c29-a7a0-a26f4edb8767">Wegverkeerruimteknoop</a>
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
<h5>Overzicht relaties van Strookknoop</h5>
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
Strookknoop <a class="link" href="#informatiemodel_imibro_conceptueel_domein_wegennetwerk_objecttype_strookknoop_generalisatie_wegverkeerruimteknoop" data-md-ref="cf68aa93-3502-4b95-84e6-4e408b223ddc">is specialisatie van</a>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_wegennetwerk_objecttype_wegverkeerruimteknoop" data-md-ref="697280fe-b61d-4c29-a7a0-a26f4edb8767">Wegverkeerruimteknoop</a>
</td>
<td>
Transportknoop ten behoeve van wegverkeer.</td>
</tr>
</tbody>
</table>
</section>

</section>
</section>

<section id="informatiemodel_imibro_conceptueel_domein_wegennetwerk_objecttype_hectometerpunt" data-md-element="bf9034fb-350d-4ad4-b8b4-8020091ea036" data-md-kind="Objecttype">
<h4>Hectometerpunt</h4>

<table style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#Hectometerpunt</td>
</tr>
<tr data-md-field="naam">
<th>Naam</th>
<td>Hectometerpunt</td>
</tr>
<tr data-md-field="herkomst" data-md-detail>
<th>Herkomst</th>
<td>EMSO</td>
</tr>
<tr data-md-field="definitie" data-md-definition>
<th>Definitie</th>
<td>Locatieaanduiding op regelmatige afstand langs de wegverbinding.</td>
</tr>
<tr data-md-field="herkomstDefinitie" data-md-detail>
<th>Herkomst definitie</th>
<td>EMSO</td>
</tr>
<tr data-md-field="begrip">
<th>Begrip</th>
<td>
<a href="https://definities.geostandaarden.nl/ibro/id/begrip/hectormeterpunt">https://definities.geostandaarden.nl/ibro/id/begrip/hectormeterpunt</a></td>
</tr>
<tr data-md-field="datumOpname" data-md-detail>
<th>Datum opname</th>
<td>2025-06-30</td>
</tr>
<tbody>
</tbody>
</table>

<section class="notoc">
<h5>Details generalisaties van Hectometerpunt</h5>
<table id="informatiemodel_imibro_conceptueel_domein_wegennetwerk_objecttype_hectometerpunt_generalisatie_netwerkeigenschap" data-md-element="f4252598-9987-4626-bcd0-f05a098171b1" data-md-kind="Generalisatie" style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#Hectometerpunt.generalisatie-Netwerkeigenschap</td>
</tr>
<tr data-md-field="subtype">
<th>Subtype</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_wegennetwerk_objecttype_hectometerpunt" data-md-ref="bf9034fb-350d-4ad4-b8b4-8020091ea036">Hectometerpunt</a>
</td>
</tr>
<tr data-md-field="supertype">
<th>Supertype</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_netwerk_objecttype_netwerkeigenschap" data-md-ref="b4482ff5-8317-4374-a41d-af8d6e5e8acd">Netwerkeigenschap</a>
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
<h5>Overzicht relaties van Hectometerpunt</h5>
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
Hectometerpunt <a class="link" href="#informatiemodel_imibro_conceptueel_domein_wegennetwerk_objecttype_hectometerpunt_generalisatie_netwerkeigenschap" data-md-ref="f4252598-9987-4626-bcd0-f05a098171b1">is specialisatie van</a>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_netwerk_objecttype_netwerkeigenschap" data-md-ref="b4482ff5-8317-4374-a41d-af8d6e5e8acd">Netwerkeigenschap</a>
</td>
<td>
Type dat verschijnselen voorstelt die zich op of langs een netwerkelement bevinden. Dit type verschaft algemene eigenschappen om netwerkgerelateerde verschijnselen (netwerkeigenschappen) te associëren met de netwerkelementen.</td>
</tr>
</tbody>
</table>
</section>

</section>

### Enumeraties

<h4 id="informatiemodel_imibro_conceptueel_domein_wegennetwerk_enumeratie_rijrichting" data-md-element="da1e0236-ee31-4a04-9d6b-f3c709b19fa3" data-md-kind="Enumeratie">Rijrichting</h4>

<table style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#Rijrichting</td>
</tr>
<tr data-md-field="naam">
<th>Naam</th>
<td>Rijrichting</td>
</tr>
<tr data-md-field="herkomst" data-md-detail>
<th>Herkomst</th>
<td>EMSO</td>
</tr>
<tr data-md-field="definitie" data-md-definition>
<th>Definitie</th>
<td>De toegestane beweegrichting van de hoofdverkeersgebruiker op een weg/baan/strookverbinding.</td>
</tr>
<tr data-md-field="herkomstDefinitie" data-md-detail>
<th>Herkomst definitie</th>
<td>EMSO</td>
</tr>
<tr data-md-field="begrip">
<th>Begrip</th>
<td>
<a href="https://definities.geostandaarden.nl/ibro/id/begrip/rijrichting">https://definities.geostandaarden.nl/ibro/id/begrip/rijrichting</a></td>
</tr>
<tr data-md-field="datumOpname" data-md-detail>
<th>Datum opname</th>
<td>2025-06-30</td>
</tr>
<tbody>
</tbody>
</table>

<section class="notoc">
<h5>Overzicht waarden van Rijrichting</h5>    
<table style="width: 100%">
<colgroup style="width: 25%"></colgroup>
<colgroup style="width: 75%"></colgroup>
<tbody>
<tr>
  <th>Waarde</th>
  <th>Definitie</th>
</tr>
<tr id="informatiemodel_imibro_conceptueel_domein_wegennetwerk_enumeratie_rijrichting_enumeratiewaarde_beide" data-md-element="e6d1f004-ca54-4ea0-8b27-b22caeeeee60" data-md-kind="Enumeratiewaarde">
<td>
Beide</td>
<td>
Beide rijrichtingen zijn op de verbinding toegestaan.</td>
</tr>
<tr id="informatiemodel_imibro_conceptueel_domein_wegennetwerk_enumeratie_rijrichting_enumeratiewaarde_eenrichting" data-md-element="a8fd0e8c-4d49-4ae2-b8a4-70650ff84c02" data-md-kind="Enumeratiewaarde">
<td>
Eenrichting</td>
<td>
Eén rijrichting is toegestaan in de richting van de verbinding.</td>
</tr>
<tr id="informatiemodel_imibro_conceptueel_domein_wegennetwerk_enumeratie_rijrichting_enumeratiewaarde_tegenovergesteld_eenrichting" data-md-element="0db71a7e-5165-49cd-a92a-a5b981a7b7f5" data-md-kind="Enumeratiewaarde">
<td>
Tegenovergesteld eenrichting</td>
<td>
Eén rijrichting is toegestaan in de tegenovergestelde richting van de verbinding.</td>
</tr>
</tbody>
</table>

</section>
