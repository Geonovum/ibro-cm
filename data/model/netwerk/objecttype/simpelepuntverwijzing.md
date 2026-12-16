<section id="informatiemodel_imibro_conceptueel_domein_netwerk_objecttype_simpele_puntverwijzing" data-md-element="c76594d9-dfee-450c-895e-0896d01ad854" data-md-kind="Objecttype">
<h2>SimpelePuntverwijzing</h2>

<table style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#SimpelePuntverwijzing</td>
</tr>
<tr data-md-field="naam">
<th>Naam</th>
<td>SimpelePuntverwijzing</td>
</tr>
<tr data-md-field="alias">
<th>Alias</th>
<td>Simpele puntverwijzing</td>
</tr>
<tr data-md-field="herkomst" data-md-detail>
<th>Herkomst</th>
<td>D2.10.1 INSPIRE Data Specifications – Base Models – Generic Network Model</td>
</tr>
<tr data-md-field="definitie" data-md-definition>
<th>Definitie</th>
<td>Een netwerkreferentie die beperkt is tot een punt op een verbinding. Het punt is de locatie op het netwerkelement op de positie &#39;op positie&#39; langs het netwerk, met een eventuele offset.</td>
</tr>
<tr data-md-field="herkomstDefinitie" data-md-detail>
<th>Herkomst definitie</th>
<td>D2.10.1 INSPIRE Data Specifications – Base Models – Generic Network Model</td>
</tr>
<tr data-md-field="begrip">
<th>Begrip</th>
<td>
<a href="https://definities.geostandaarden.nl/ibro/id/begrip/simpele_puntverwijzing">https://definities.geostandaarden.nl/ibro/id/begrip/simpele_puntverwijzing</a></td>
</tr>
<tr data-md-field="datumOpname" data-md-detail>
<th>Datum opname</th>
<td>2025-06-30</td>
</tr>
<tbody>
</tbody>
</table>

<section class="notoc">
<h5>Details generalisaties van SimpelePuntverwijzing</h5>
<table id="informatiemodel_imibro_conceptueel_domein_netwerk_objecttype_simpele_puntverwijzing_generalisatie_verbindingsverwijzing" data-md-element="e2dd0831-d144-4a1b-8c0e-61dd06ee8ee2" data-md-kind="Generalisatie" style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#SimpelePuntverwijzing.generalisatie-Verbindingsverwijzing</td>
</tr>
<tr data-md-field="subtype">
<th>Subtype</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_netwerk_objecttype_simpele_puntverwijzing" data-md-ref="c76594d9-dfee-450c-895e-0896d01ad854">SimpelePuntverwijzing</a>
</td>
</tr>
<tr data-md-field="supertype">
<th>Supertype</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_netwerk_objecttype_verbindingsverwijzing" data-md-ref="f94a32c6-024d-4515-b392-1129c91298d0">Verbindingsverwijzing</a>
</td>
</tr>
<tr data-md-field="datumOpname" data-md-detail>
<th>Datum opname</th>
<td>2025-06-30</td>
</tr>
<tr data-md-field="mixin">
<th>Mixin</th>
<td>Nee</td>
</tr>
<tbody>
</tbody>
</table>
</section>

<section class="notoc">
<h5>Overzicht attribuutsoorten van SimpelePuntverwijzing</h5>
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
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_netwerk_objecttype_simpele_puntverwijzing_attribuutsoort_op_positie" data-md-ref="7cced716-b368-45b2-8c92-45d137cf181c">opPositie</a>
</td>
<td>
Positie van het punt, uitgedrukt als de afstand vanaf het begin van de verbinding langs diens curvegeometrie.</td>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_netwerk_primitief_datatype_lengte" data-md-ref="73107044-dc9e-46d5-94c8-45001c290f7f">Lengte</a>
</td>
<td>
1</td>
</tr>
<tr>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_netwerk_objecttype_simpele_puntverwijzing_attribuutsoort_offset" data-md-ref="6b1c44ef-4259-4815-a812-bbb8bf1037a9">offset</a>
</td>
<td>
Een verschuiving ten opzichte van de middellijngeometrie van de verbinding, indien van toepassing. Een positieve offset is een verschuiving naar rechts in de richting van de verbinding, een negatieve offset is een verschuiving naar links.</td>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_netwerk_primitief_datatype_lengte" data-md-ref="73107044-dc9e-46d5-94c8-45001c290f7f">Lengte</a>
</td>
<td>
0..1</td>
</tr>
</tbody>
</table>
</section>

<section class="notoc">
<h5>Overzicht relaties van SimpelePuntverwijzing</h5>
<table data-md-summary style="width: 100%">
<colgroup style="width: 50%"></colgroup>
<colgroup style="width: 50%"></colgroup>
<tbody>
<tr>
  <th>Relatie</th>
  <th>Definitie</th>
</tr>
<tr>
<td>
SimpelePuntverwijzing <a class="link" href="#informatiemodel_imibro_conceptueel_domein_netwerk_objecttype_simpele_puntverwijzing_generalisatie_verbindingsverwijzing" data-md-ref="e2dd0831-d144-4a1b-8c0e-61dd06ee8ee2">is specialisatie van</a>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_netwerk_objecttype_verbindingsverwijzing" data-md-ref="f94a32c6-024d-4515-b392-1129c91298d0">Verbindingsverwijzing</a>
</td>
<td>
Een verwijzing naar een verbinding in een netwerk.</td>
</tr>
</tbody>
</table>
</section>

<section class="notoc">
<h5>Details attribuutsoorten van SimpelePuntverwijzing</h5>
<section class="notoc" id="informatiemodel_imibro_conceptueel_domein_netwerk_objecttype_simpele_puntverwijzing_attribuutsoort_op_positie" data-md-element="7cced716-b368-45b2-8c92-45d137cf181c" data-md-kind="Attribuutsoort">
<h6>opPositie</h6>
<p><strong>Attribuutsoort opPositie van <a class="link" href="#informatiemodel_imibro_conceptueel_domein_netwerk_objecttype_simpele_puntverwijzing" data-md-ref="c76594d9-dfee-450c-895e-0896d01ad854">SimpelePuntverwijzing</a></strong></p><table style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#opPositie</td>
</tr>
<tr data-md-field="naam">
<th>Naam</th>
<td>opPositie</td>
</tr>
<tr data-md-field="herkomst" data-md-detail>
<th>Herkomst</th>
<td>D2.10.1 INSPIRE Data Specifications – Base Models – Generic Network Model</td>
</tr>
<tr data-md-field="definitie" data-md-definition>
<th>Definitie</th>
<td>Positie van het punt, uitgedrukt als de afstand vanaf het begin van de verbinding langs diens curvegeometrie.</td>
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
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_netwerk_primitief_datatype_lengte" data-md-ref="73107044-dc9e-46d5-94c8-45001c290f7f">Lengte</a>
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
<section class="notoc" id="informatiemodel_imibro_conceptueel_domein_netwerk_objecttype_simpele_puntverwijzing_attribuutsoort_offset" data-md-element="6b1c44ef-4259-4815-a812-bbb8bf1037a9" data-md-kind="Attribuutsoort">
<h6>offset</h6>
<p><strong>Attribuutsoort offset van <a class="link" href="#informatiemodel_imibro_conceptueel_domein_netwerk_objecttype_simpele_puntverwijzing" data-md-ref="c76594d9-dfee-450c-895e-0896d01ad854">SimpelePuntverwijzing</a></strong></p><table style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#offset</td>
</tr>
<tr data-md-field="naam">
<th>Naam</th>
<td>offset</td>
</tr>
<tr data-md-field="herkomst" data-md-detail>
<th>Herkomst</th>
<td>D2.10.1 INSPIRE Data Specifications – Base Models – Generic Network Model</td>
</tr>
<tr data-md-field="definitie" data-md-definition>
<th>Definitie</th>
<td>Een verschuiving ten opzichte van de middellijngeometrie van de verbinding, indien van toepassing. Een positieve offset is een verschuiving naar rechts in de richting van de verbinding, een negatieve offset is een verschuiving naar links.</td>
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
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_netwerk_primitief_datatype_lengte" data-md-ref="73107044-dc9e-46d5-94c8-45001c290f7f">Lengte</a>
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

</section>
