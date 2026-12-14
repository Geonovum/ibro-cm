<h2 id="informatiemodel_imibro_conceptueel_domein_transportnetwerk" data-md-element="8b8752cf-a731-4e7b-916f-c237a40c8666" data-md-kind="Domein">Domein Transportnetwerk</h2>

<figure data-md-diagram="ef62265f-ba17-37ec-a1ee-edfc164c100f">
<div data-include="data/model/transportnetwerk/package-view.svg" data-include-format="html"><img src="data/model/transportnetwerk/package-view.png" alt="Domein Transportnetwerk" loading="lazy"></div>
<figcaption>Domein Transportnetwerk</figcaption>
</figure>

### Objecttypen

<section id="informatiemodel_imibro_conceptueel_domein_transportnetwerk_objecttype_transportruimte" data-md-element="c1208086-ac46-4585-871c-47e01e66160f" data-md-kind="Objecttype">
<h4>Transportruimte</h4>

<table style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#Transportruimte</td>
</tr>
<tr data-md-field="naam">
<th>Naam</th>
<td>Transportruimte</td>
</tr>
<tr data-md-field="herkomst" data-md-detail>
<th>Herkomst</th>
<td>EMSO</td>
</tr>
<tr data-md-field="definitie" data-md-definition>
<th>Definitie</th>
<td>Natuurlijke of aangelegde transportlijnen of verbindingen met knooppunten waarlangs stromen zich kunnen verplaatsen.</td>
</tr>
<tr data-md-field="herkomstDefinitie" data-md-detail>
<th>Herkomst definitie</th>
<td>NEN 3610:2022 nl</td>
</tr>
<tr data-md-field="toelichting">
<th>Toelichting</th>
<td>Dit objecttype is gelijk aan het objecttype Transportruimte uit NEN 3610, maar is opgenomen als specialisatie daarvan omdat er specifieke kenmerken voor zijn gedefinieerd.</td>
</tr>
<tr data-md-field="begrip">
<th>Begrip</th>
<td>
<a href="https://definities.geostandaarden.nl/ibro/id/begrip/transportruimte">https://definities.geostandaarden.nl/ibro/id/begrip/transportruimte</a></td>
</tr>
<tr data-md-field="datumOpname" data-md-detail>
<th>Datum opname</th>
<td>2025-06-30</td>
</tr>
<tbody>
</tbody>
</table>

<section class="notoc">
<h5>Details generalisaties van Transportruimte</h5>
<table id="informatiemodel_imibro_conceptueel_domein_transportnetwerk_objecttype_transportruimte_generalisatie_transportruimte" data-md-element="09e2a22d-372f-4362-998d-4d0756943e01" data-md-kind="Generalisatie" style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#Transportruimte.generalisatie-Transportruimte</td>
</tr>
<tr data-md-field="subtype">
<th>Subtype</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_transportnetwerk_objecttype_transportruimte" data-md-ref="c1208086-ac46-4585-871c-47e01e66160f">Transportruimte</a>
</td>
</tr>
<tr data-md-field="supertype">
<th>Supertype</th>
<td>
<a class="link" href="#informatiemodel_nen3610_domein_semantisch_model_objecttype_transportruimte" data-md-ref="597b9d59-add3-499d-85e5-1d79424acf4b">Transportruimte (NEN 3610:2022 - Basismodel geo-informatie)</a>
</td>
</tr>
<tr data-md-field="datumOpname" data-md-detail>
<th>Datum opname</th>
<td>2025-06-30</td>
</tr>
<tr data-md-field="mixin">
<th>Mixin</th>
<td>Nee</td>
</tr>
<tbody>
</tbody>
</table>
<table id="informatiemodel_imibro_conceptueel_domein_transportnetwerk_objecttype_transportruimte_generalisatie_functionele_ruimte" data-md-element="2efb4322-9fc6-400b-9eea-7bebc98c42e7" data-md-kind="Generalisatie" style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#Transportruimte.generalisatie-FunctioneleRuimte</td>
</tr>
<tr data-md-field="subtype">
<th>Subtype</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_transportnetwerk_objecttype_transportruimte" data-md-ref="c1208086-ac46-4585-871c-47e01e66160f">Transportruimte</a>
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
<h5>Overzicht relaties van Transportruimte</h5>
<table data-md-summary style="width: 100%">
<colgroup style="width: 50%"></colgroup>
<colgroup style="width: 50%"></colgroup>
<tbody>
<tr>
  <th>Relatie</th>
  <th>Definitie</th>
</tr>
<tr>
<td>
Transportruimte <a class="link" href="#informatiemodel_imibro_conceptueel_domein_transportnetwerk_objecttype_transportruimte_relatiesoort_ligt_op" data-md-ref="568d4707-0544-4726-bfed-1196bbb5bff8">ligtOp</a>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_kern_objecttype_reeel_object" data-md-ref="eb4e8b35-9c7d-47ed-80b7-526f428d64b8">ReeelObject</a>
[ 1..* ]
</td>
<td>
Object waar dit object op ligt.</td>
</tr>
<tr>
<td>
Transportruimte <a class="link" href="#informatiemodel_imibro_conceptueel_domein_transportnetwerk_objecttype_transportruimte_relatiesoort_hyperverbinding" data-md-ref="e7bebbb1-2c23-4e6c-9a30-065a98784265">hyperverbinding</a>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_kern_objecttype_functionele_ruimte" data-md-ref="ce0b2b12-0d4b-42d7-9301-26d771e0620d">FunctioneleRuimte</a>
[ 0..* ]
</td>
<td>
Een relatie vanuit een netwerk naar een functionele ruimte waarmee functionele samenhang bestaat.</td>
</tr>
<tr>
<td>
Transportruimte <a class="link" href="#informatiemodel_imibro_conceptueel_domein_transportnetwerk_objecttype_transportruimte_generalisatie_transportruimte" data-md-ref="09e2a22d-372f-4362-998d-4d0756943e01">is specialisatie van</a>
<a class="link" href="#informatiemodel_nen3610_domein_semantisch_model_objecttype_transportruimte" data-md-ref="597b9d59-add3-499d-85e5-1d79424acf4b">Transportruimte (NEN 3610:2022 - Basismodel geo-informatie)</a>
</td>
<td>
Natuurlijke of aangelegde transportlijnen of verbindingen met knooppunten waarlangs stromen zich kunnen verplaatsen.</td>
</tr>
<tr>
<td>
Transportruimte <a class="link" href="#informatiemodel_imibro_conceptueel_domein_transportnetwerk_objecttype_transportruimte_generalisatie_functionele_ruimte" data-md-ref="2efb4322-9fc6-400b-9eea-7bebc98c42e7">is specialisatie van</a>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_kern_objecttype_functionele_ruimte" data-md-ref="ce0b2b12-0d4b-42d7-9301-26d771e0620d">FunctioneleRuimte</a>
</td>
<td>
Ruimte met een specifieke functie.</td>
</tr>
</tbody>
</table>
</section>

<section class="notoc">
<h5>Details Relatiesoorten van Transportruimte</h5>
<section class="notoc" id="informatiemodel_imibro_conceptueel_domein_transportnetwerk_objecttype_transportruimte_relatiesoort_ligt_op" data-md-element="568d4707-0544-4726-bfed-1196bbb5bff8" data-md-kind="Relatiesoort">
<h6>ligtOp</h6>
<p><strong>Relatiesoort ligtOp van <a class="link" href="#informatiemodel_imibro_conceptueel_domein_transportnetwerk_objecttype_transportruimte" data-md-ref="c1208086-ac46-4585-871c-47e01e66160f">Transportruimte</a></strong></p><table style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#ligtOp</td>
</tr>
<tr data-md-field="naam">
<th>Naam</th>
<td>ligtOp</td>
</tr>
<tr data-md-field="alias">
<th>Alias</th>
<td>ligt op</td>
</tr>
<tr data-md-field="herkomst" data-md-detail>
<th>Herkomst</th>
<td>EMSO</td>
</tr>
<tr data-md-field="definitie" data-md-definition>
<th>Definitie</th>
<td>Object waar dit object op ligt.</td>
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
<td>1..*</td>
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
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_transportnetwerk_objecttype_transportruimte" data-md-ref="c1208086-ac46-4585-871c-47e01e66160f">Transportruimte</a>
</td>
</tr>
<tr data-md-field="doel">
<th>Doel</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_kern_objecttype_reeel_object" data-md-ref="eb4e8b35-9c7d-47ed-80b7-526f428d64b8">ReeelObject</a>
</td>
</tr>
<tbody>
</tbody>
</table>
</section>
<section class="notoc" id="informatiemodel_imibro_conceptueel_domein_transportnetwerk_objecttype_transportruimte_relatiesoort_hyperverbinding" data-md-element="e7bebbb1-2c23-4e6c-9a30-065a98784265" data-md-kind="Relatiesoort">
<h6>hyperverbinding</h6>
<p><strong>Relatiesoort hyperverbinding van <a class="link" href="#informatiemodel_imibro_conceptueel_domein_transportnetwerk_objecttype_transportruimte" data-md-ref="c1208086-ac46-4585-871c-47e01e66160f">Transportruimte</a></strong></p><table style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#hyperverbinding</td>
</tr>
<tr data-md-field="naam">
<th>Naam</th>
<td>hyperverbinding</td>
</tr>
<tr data-md-field="herkomst" data-md-detail>
<th>Herkomst</th>
<td>EMSO</td>
</tr>
<tr data-md-field="definitie" data-md-definition>
<th>Definitie</th>
<td>Een relatie vanuit een netwerk naar een functionele ruimte waarmee functionele samenhang bestaat.</td>
</tr>
<tr data-md-field="herkomstDefinitie" data-md-detail>
<th>Herkomst definitie</th>
<td>Conceptueel model netwerken - Ministerie van Infrastructuur enWaterstaat</td>
</tr>
<tr data-md-field="toelichting">
<th>Toelichting</th>
<td>Bijvoorbeeld een voetpad en een fietspad die parallel aan elkaar liggen.</td>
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
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_transportnetwerk_objecttype_transportruimte" data-md-ref="c1208086-ac46-4585-871c-47e01e66160f">Transportruimte</a>
</td>
</tr>
<tr data-md-field="doel">
<th>Doel</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_kern_objecttype_functionele_ruimte" data-md-ref="ce0b2b12-0d4b-42d7-9301-26d771e0620d">FunctioneleRuimte</a>
</td>
</tr>
<tbody>
</tbody>
</table>
</section>
</section>

<section id="informatiemodel_imibro_conceptueel_domein_transportnetwerk_objecttype_transportverbinding" data-md-element="f6bcbdce-b71a-4c7e-9da6-c1ff5e63e401" data-md-kind="Objecttype">
<h5>Transportverbinding</h5>

<table style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#Transportverbinding</td>
</tr>
<tr data-md-field="naam">
<th>Naam</th>
<td>Transportverbinding</td>
</tr>
<tr data-md-field="herkomst" data-md-detail>
<th>Herkomst</th>
<td>EMSO</td>
</tr>
<tr data-md-field="definitie" data-md-definition>
<th>Definitie</th>
<td>Transportruimte die twee knopen met elkaar verbindt.</td>
</tr>
<tr data-md-field="herkomstDefinitie" data-md-detail>
<th>Herkomst definitie</th>
<td>EMSO</td>
</tr>
<tr data-md-field="begrip">
<th>Begrip</th>
<td>
<a href="https://definities.geostandaarden.nl/ibro/id/begrip/transportverbinding">https://definities.geostandaarden.nl/ibro/id/begrip/transportverbinding</a></td>
</tr>
<tr data-md-field="datumOpname" data-md-detail>
<th>Datum opname</th>
<td>2025-06-30</td>
</tr>
<tbody>
</tbody>
</table>

<section class="notoc">
<h5>Details generalisaties van Transportverbinding</h5>
<table id="informatiemodel_imibro_conceptueel_domein_transportnetwerk_objecttype_transportverbinding_generalisatie_verbinding" data-md-element="1fba021d-0a59-4903-b9fd-9abafa4f6068" data-md-kind="Generalisatie" style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#Transportverbinding.generalisatie-Verbinding</td>
</tr>
<tr data-md-field="subtype">
<th>Subtype</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_transportnetwerk_objecttype_transportverbinding" data-md-ref="f6bcbdce-b71a-4c7e-9da6-c1ff5e63e401">Transportverbinding</a>
</td>
</tr>
<tr data-md-field="supertype">
<th>Supertype</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_netwerk_objecttype_verbinding" data-md-ref="04e8069a-2dfb-4a07-8fd0-e7f98be065f2">Verbinding</a>
</td>
</tr>
<tr data-md-field="datumOpname" data-md-detail>
<th>Datum opname</th>
<td>2025-06-30</td>
</tr>
<tr data-md-field="mixin">
<th>Mixin</th>
<td>Nee</td>
</tr>
<tbody>
</tbody>
</table>
<table id="informatiemodel_imibro_conceptueel_domein_transportnetwerk_objecttype_transportverbinding_generalisatie_transportruimte" data-md-element="fb26a5b6-2d1b-41c9-82c2-15d2f390935f" data-md-kind="Generalisatie" style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#Transportverbinding.generalisatie-Transportruimte</td>
</tr>
<tr data-md-field="subtype">
<th>Subtype</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_transportnetwerk_objecttype_transportverbinding" data-md-ref="f6bcbdce-b71a-4c7e-9da6-c1ff5e63e401">Transportverbinding</a>
</td>
</tr>
<tr data-md-field="supertype">
<th>Supertype</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_transportnetwerk_objecttype_transportruimte" data-md-ref="c1208086-ac46-4585-871c-47e01e66160f">Transportruimte</a>
</td>
</tr>
<tr data-md-field="datumOpname" data-md-detail>
<th>Datum opname</th>
<td>2025-06-30</td>
</tr>
<tr data-md-field="mixin">
<th>Mixin</th>
<td>Nee</td>
</tr>
<tbody>
</tbody>
</table>
</section>

<section class="notoc">
<h5>Overzicht relaties van Transportverbinding</h5>
<table data-md-summary style="width: 100%">
<colgroup style="width: 50%"></colgroup>
<colgroup style="width: 50%"></colgroup>
<tbody>
<tr>
  <th>Relatie</th>
  <th>Definitie</th>
</tr>
<tr>
<td>
Transportverbinding <a class="link" href="#informatiemodel_imibro_conceptueel_domein_transportnetwerk_objecttype_transportverbinding_generalisatie_verbinding" data-md-ref="1fba021d-0a59-4903-b9fd-9abafa4f6068">is specialisatie van</a>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_netwerk_objecttype_verbinding" data-md-ref="04e8069a-2dfb-4a07-8fd0-e7f98be065f2">Verbinding</a>
</td>
<td>
Netwerkelement dat twee posities met elkaar verbindt en een homogeen pad in het netwerk voorstelt. De verbonden posities kunnen worden voorgesteld als knopen.</td>
</tr>
<tr>
<td>
Transportverbinding <a class="link" href="#informatiemodel_imibro_conceptueel_domein_transportnetwerk_objecttype_transportverbinding_generalisatie_transportruimte" data-md-ref="fb26a5b6-2d1b-41c9-82c2-15d2f390935f">is specialisatie van</a>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_transportnetwerk_objecttype_transportruimte" data-md-ref="c1208086-ac46-4585-871c-47e01e66160f">Transportruimte</a>
</td>
<td>
Natuurlijke of aangelegde transportlijnen of verbindingen met knooppunten waarlangs stromen zich kunnen verplaatsen.</td>
</tr>
</tbody>
</table>
</section>

</section>

<section id="informatiemodel_imibro_conceptueel_domein_transportnetwerk_objecttype_transportknoop" data-md-element="0c364a0c-75cb-435d-a7df-75ba2546dc65" data-md-kind="Objecttype">
<h5>Transportknoop</h5>

<table style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#Transportknoop</td>
</tr>
<tr data-md-field="naam">
<th>Naam</th>
<td>Transportknoop</td>
</tr>
<tr data-md-field="herkomst" data-md-detail>
<th>Herkomst</th>
<td>EMSO</td>
</tr>
<tr data-md-field="definitie" data-md-definition>
<th>Definitie</th>
<td>Transportruimte die een begin-, eind- of keuzepunt voor de gebruiker is.</td>
</tr>
<tr data-md-field="herkomstDefinitie" data-md-detail>
<th>Herkomst definitie</th>
<td>EMSO</td>
</tr>
<tr data-md-field="begrip">
<th>Begrip</th>
<td>
<a href="https://definities.geostandaarden.nl/ibro/id/begrip/transportknoop">https://definities.geostandaarden.nl/ibro/id/begrip/transportknoop</a></td>
</tr>
<tr data-md-field="datumOpname" data-md-detail>
<th>Datum opname</th>
<td>2025-06-30</td>
</tr>
<tbody>
</tbody>
</table>

<section class="notoc">
<h5>Details generalisaties van Transportknoop</h5>
<table id="informatiemodel_imibro_conceptueel_domein_transportnetwerk_objecttype_transportknoop_generalisatie_transportruimte" data-md-element="63c4d872-78a1-4609-9ed7-1a9989eefe76" data-md-kind="Generalisatie" style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#Transportknoop.generalisatie-Transportruimte</td>
</tr>
<tr data-md-field="subtype">
<th>Subtype</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_transportnetwerk_objecttype_transportknoop" data-md-ref="0c364a0c-75cb-435d-a7df-75ba2546dc65">Transportknoop</a>
</td>
</tr>
<tr data-md-field="supertype">
<th>Supertype</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_transportnetwerk_objecttype_transportruimte" data-md-ref="c1208086-ac46-4585-871c-47e01e66160f">Transportruimte</a>
</td>
</tr>
<tr data-md-field="datumOpname" data-md-detail>
<th>Datum opname</th>
<td>2025-06-30</td>
</tr>
<tr data-md-field="mixin">
<th>Mixin</th>
<td>Nee</td>
</tr>
<tbody>
</tbody>
</table>
<table id="informatiemodel_imibro_conceptueel_domein_transportnetwerk_objecttype_transportknoop_generalisatie_knoop" data-md-element="e77b6018-d99d-44dc-bac7-f6cdf42de490" data-md-kind="Generalisatie" style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#Transportknoop.generalisatie-Knoop</td>
</tr>
<tr data-md-field="subtype">
<th>Subtype</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_transportnetwerk_objecttype_transportknoop" data-md-ref="0c364a0c-75cb-435d-a7df-75ba2546dc65">Transportknoop</a>
</td>
</tr>
<tr data-md-field="supertype">
<th>Supertype</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_netwerk_objecttype_knoop" data-md-ref="f3a6c8a3-cdfd-46e4-89e5-2d86b44e1a42">Knoop</a>
</td>
</tr>
<tr data-md-field="datumOpname" data-md-detail>
<th>Datum opname</th>
<td>2025-06-30</td>
</tr>
<tr data-md-field="mixin">
<th>Mixin</th>
<td>Nee</td>
</tr>
<tbody>
</tbody>
</table>
</section>

<section class="notoc">
<h5>Overzicht relaties van Transportknoop</h5>
<table data-md-summary style="width: 100%">
<colgroup style="width: 50%"></colgroup>
<colgroup style="width: 50%"></colgroup>
<tbody>
<tr>
  <th>Relatie</th>
  <th>Definitie</th>
</tr>
<tr>
<td>
Transportknoop <a class="link" href="#informatiemodel_imibro_conceptueel_domein_transportnetwerk_objecttype_transportknoop_generalisatie_transportruimte" data-md-ref="63c4d872-78a1-4609-9ed7-1a9989eefe76">is specialisatie van</a>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_transportnetwerk_objecttype_transportruimte" data-md-ref="c1208086-ac46-4585-871c-47e01e66160f">Transportruimte</a>
</td>
<td>
Natuurlijke of aangelegde transportlijnen of verbindingen met knooppunten waarlangs stromen zich kunnen verplaatsen.</td>
</tr>
<tr>
<td>
Transportknoop <a class="link" href="#informatiemodel_imibro_conceptueel_domein_transportnetwerk_objecttype_transportknoop_generalisatie_knoop" data-md-ref="e77b6018-d99d-44dc-bac7-f6cdf42de490">is specialisatie van</a>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_netwerk_objecttype_knoop" data-md-ref="f3a6c8a3-cdfd-46e4-89e5-2d86b44e1a42">Knoop</a>
</td>
<td>
Vertegenwoordigt een belangrijke positie in het netwerk die altijd voorkomt aan het begin of het einde van een verbinding.</td>
</tr>
</tbody>
</table>
</section>

</section>
</section>
