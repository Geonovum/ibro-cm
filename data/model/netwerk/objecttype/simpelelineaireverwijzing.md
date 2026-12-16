<section id="informatiemodel_imibro_conceptueel_domein_netwerk_objecttype_simpele_lineaire_verwijzing" data-md-element="25c00ebc-8d0b-4c06-ba1e-12eb7ff15a7e" data-md-kind="Objecttype">
<h2>SimpeleLineaireVerwijzing</h2>

<table style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#SimpeleLineaireVerwijzing</td>
</tr>
<tr data-md-field="naam">
<th>Naam</th>
<td>SimpeleLineaireVerwijzing</td>
</tr>
<tr data-md-field="alias">
<th>Alias</th>
<td>Simpele lineaire verwijzing</td>
</tr>
<tr data-md-field="herkomst" data-md-detail>
<th>Herkomst</th>
<td>D2.10.1 INSPIRE Data Specifications – Base Models – Generic Network Model</td>
</tr>
<tr data-md-field="definitie" data-md-definition>
<th>Definitie</th>
<td>Een netwerkverwijzing die beperkt is tot een deel van een verbinding. Het deel is het deel van de verbinding tussen &#39;vanaf positie&#39; en &#39;tot positie&#39; met een eventuele &#39;offset&#39;.</td>
</tr>
<tr data-md-field="herkomstDefinitie" data-md-detail>
<th>Herkomst definitie</th>
<td>D2.10.1 INSPIRE Data Specifications – Base Models – Generic Network Model</td>
</tr>
<tr data-md-field="begrip">
<th>Begrip</th>
<td>
<a href="https://definities.geostandaarden.nl/ibro/id/begrip/simpele_lineaire_verwijzing">https://definities.geostandaarden.nl/ibro/id/begrip/simpele_lineaire_verwijzing</a></td>
</tr>
<tr data-md-field="datumOpname" data-md-detail>
<th>Datum opname</th>
<td>2025-06-30</td>
</tr>
<tbody>
</tbody>
</table>

<section class="notoc">
<h5>Details generalisaties van SimpeleLineaireVerwijzing</h5>
<table id="informatiemodel_imibro_conceptueel_domein_netwerk_objecttype_simpele_lineaire_verwijzing_generalisatie_verbindingsverwijzing" data-md-element="71ea4d30-d0d8-4a3a-85a2-572acb87420b" data-md-kind="Generalisatie" style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#SimpeleLineaireVerwijzing.generalisatie-Verbindingsverwijzing</td>
</tr>
<tr data-md-field="subtype">
<th>Subtype</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_netwerk_objecttype_simpele_lineaire_verwijzing" data-md-ref="25c00ebc-8d0b-4c06-ba1e-12eb7ff15a7e">SimpeleLineaireVerwijzing</a>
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
<h5>Overzicht attribuutsoorten van SimpeleLineaireVerwijzing</h5>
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
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_netwerk_objecttype_simpele_lineaire_verwijzing_attribuutsoort_vanaf_positie" data-md-ref="a67adcc2-b53e-4fa5-b303-bc0adce08855">vanafPositie</a>
</td>
<td>
De startpositie van de verbinding, uitgedrukt als de afstand vanaf het begin van verbinding langs diens curvegeometrie.</td>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_netwerk_primitief_datatype_lengte" data-md-ref="73107044-dc9e-46d5-94c8-45001c290f7f">Lengte</a>
</td>
<td>
1</td>
</tr>
<tr>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_netwerk_objecttype_simpele_lineaire_verwijzing_attribuutsoort_tot_positie" data-md-ref="8f6d0269-f2fb-4733-9576-d565a28f2bb6">totPositie</a>
</td>
<td>
De eindpositie van de verbinding, uitgedrukt als de afstand vanaf het begin van de verbinding langs diens curvegeometrie.</td>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_netwerk_primitief_datatype_lengte" data-md-ref="73107044-dc9e-46d5-94c8-45001c290f7f">Lengte</a>
</td>
<td>
1</td>
</tr>
<tr>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_netwerk_objecttype_simpele_lineaire_verwijzing_attribuutsoort_offset" data-md-ref="5946552d-91a1-4429-9889-5543c281b9f5">offset</a>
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
<h5>Overzicht relaties van SimpeleLineaireVerwijzing</h5>
<table data-md-summary style="width: 100%">
<colgroup style="width: 50%"></colgroup>
<colgroup style="width: 50%"></colgroup>
<tbody>
<tr>
  <th>Relatie</th>
  <th>Definitie</th>
</tr>
<tr>
<td>
SimpeleLineaireVerwijzing <a class="link" href="#informatiemodel_imibro_conceptueel_domein_netwerk_objecttype_simpele_lineaire_verwijzing_generalisatie_verbindingsverwijzing" data-md-ref="71ea4d30-d0d8-4a3a-85a2-572acb87420b">is specialisatie van</a>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_netwerk_objecttype_verbindingsverwijzing" data-md-ref="f94a32c6-024d-4515-b392-1129c91298d0">Verbindingsverwijzing</a>
</td>
<td>
Een verwijzing naar een verbinding in een netwerk.</td>
</tr>
</tbody>
</table>
</section>

<section class="notoc">
<h5>Details attribuutsoorten van SimpeleLineaireVerwijzing</h5>
<section class="notoc" id="informatiemodel_imibro_conceptueel_domein_netwerk_objecttype_simpele_lineaire_verwijzing_attribuutsoort_vanaf_positie" data-md-element="a67adcc2-b53e-4fa5-b303-bc0adce08855" data-md-kind="Attribuutsoort">
<h6>vanafPositie</h6>
<p><strong>Attribuutsoort vanafPositie van <a class="link" href="#informatiemodel_imibro_conceptueel_domein_netwerk_objecttype_simpele_lineaire_verwijzing" data-md-ref="25c00ebc-8d0b-4c06-ba1e-12eb7ff15a7e">SimpeleLineaireVerwijzing</a></strong></p><table style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#vanafPositie</td>
</tr>
<tr data-md-field="naam">
<th>Naam</th>
<td>vanafPositie</td>
</tr>
<tr data-md-field="herkomst" data-md-detail>
<th>Herkomst</th>
<td>D2.10.1 INSPIRE Data Specifications – Base Models – Generic Network Model</td>
</tr>
<tr data-md-field="definitie" data-md-definition>
<th>Definitie</th>
<td>De startpositie van de verbinding, uitgedrukt als de afstand vanaf het begin van verbinding langs diens curvegeometrie.</td>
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
<section class="notoc" id="informatiemodel_imibro_conceptueel_domein_netwerk_objecttype_simpele_lineaire_verwijzing_attribuutsoort_tot_positie" data-md-element="8f6d0269-f2fb-4733-9576-d565a28f2bb6" data-md-kind="Attribuutsoort">
<h6>totPositie</h6>
<p><strong>Attribuutsoort totPositie van <a class="link" href="#informatiemodel_imibro_conceptueel_domein_netwerk_objecttype_simpele_lineaire_verwijzing" data-md-ref="25c00ebc-8d0b-4c06-ba1e-12eb7ff15a7e">SimpeleLineaireVerwijzing</a></strong></p><table style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#totPositie</td>
</tr>
<tr data-md-field="naam">
<th>Naam</th>
<td>totPositie</td>
</tr>
<tr data-md-field="alias">
<th>Alias</th>
<td>tot positie</td>
</tr>
<tr data-md-field="herkomst" data-md-detail>
<th>Herkomst</th>
<td>D2.10.1 INSPIRE Data Specifications – Base Models – Generic Network Model</td>
</tr>
<tr data-md-field="definitie" data-md-definition>
<th>Definitie</th>
<td>De eindpositie van de verbinding, uitgedrukt als de afstand vanaf het begin van de verbinding langs diens curvegeometrie.</td>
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
<section class="notoc" id="informatiemodel_imibro_conceptueel_domein_netwerk_objecttype_simpele_lineaire_verwijzing_attribuutsoort_offset" data-md-element="5946552d-91a1-4429-9889-5543c281b9f5" data-md-kind="Attribuutsoort">
<h6>offset</h6>
<p><strong>Attribuutsoort offset van <a class="link" href="#informatiemodel_imibro_conceptueel_domein_netwerk_objecttype_simpele_lineaire_verwijzing" data-md-ref="25c00ebc-8d0b-4c06-ba1e-12eb7ff15a7e">SimpeleLineaireVerwijzing</a></strong></p><table style="width: 100%">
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
