<section id="informatiemodel_imibro_conceptueel_domein_wegennetwerk_objecttype_baanverbinding" data-md-element="ce9b7c3e-92f2-41a0-972e-a308e5b37114" data-md-kind="Objecttype">
<h2>Baanverbinding</h2>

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
<h3>Busbaan</h3>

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
<h3>Fietspadbaan</h3>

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
<h3>Fietsveer</h3>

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
<h3>Hoofdrijbaan</h3>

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
<h3>Parallelbaan</h3>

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
<h3>Rotondebaan</h3>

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
<h3>Ruiterpadbaan</h3>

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
<h3>Veerverbindingbaan</h3>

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
<h3>Ventweg</h3>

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
<h3>Verbindingsbaan</h3>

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
<h3>Verkeerspleinbaan</h3>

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
<h3>Verzorgingsbaan</h3>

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
<h3>Voetpadbaan</h3>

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
<h3>Voetveer</h3>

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
