<section id="informatiemodel_imibro_conceptueel_domein_gebouwen_objecttype_panddeel" data-md-element="e73c8d31-cbcf-43fa-93e7-7f17fe8188fd" data-md-kind="Objecttype">
<h2>Panddeel</h2>

<table style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#Panddeel</td>
</tr>
<tr data-md-field="naam">
<th>Naam</th>
<td>Panddeel</td>
</tr>
<tr data-md-field="herkomst" data-md-detail>
<th>Herkomst</th>
<td>IMIBRO</td>
</tr>
<tr data-md-field="definitie" data-md-definition>
<th>Definitie</th>
<td>Een Panddeel is een niet vrijstaand deel van (de constructie) van een Pand dat wordt onderscheiden omdat het op een ander moment onderdeel is geworden van dat Pand dan andere panddelen of omdat de aard van de bouwkundige constructie voldoet aan bepaalde criteria.</td>
</tr>
<tr data-md-field="herkomstDefinitie" data-md-detail>
<th>Herkomst definitie</th>
<td>IMIBRO</td>
</tr>
<tr data-md-field="toelichting">
<th>Toelichting</th>
<td>Een Panddeel kan intern (inpandig) of extern (aan de buitenzijde van een Pand) zijn.
Interne Panddelen zijn later aangebouwde delen (afwijkend bouwjaar) of fysiek onderscheidend.
Een Pand kent altijd een verplicht Panddeel type Basisconstructie (zie bij Pand).</td>
</tr>
<tr data-md-field="begrip">
<th>Begrip</th>
<td>
<a href="https://definities.geostandaarden.nl/ibro/id/begrip/panddeel">https://definities.geostandaarden.nl/ibro/id/begrip/panddeel</a></td>
</tr>
<tr data-md-field="populatie">
<th>Populatie</th>
<td>Het betreft hier grotendeels de bestaande populatie van gebouwinstallatie zoals deze is opgenomen in de basisregistratie grootschalige topografie, plus delen van panden die apart worden afgebakend omdat ze een later bouwjaar hebben. </td>
</tr>
<tr data-md-field="datumOpname" data-md-detail>
<th>Datum opname</th>
<td>2025-06-30</td>
</tr>
<tbody>
</tbody>
</table>

<section class="notoc">
<h5>Details generalisaties van Panddeel</h5>
<table id="informatiemodel_imibro_conceptueel_domein_gebouwen_objecttype_panddeel_generalisatie_constructie" data-md-element="4b746f36-b519-42a9-8f71-d4eb456d38a2" data-md-kind="Generalisatie" style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#Panddeel.generalisatie-Constructie</td>
</tr>
<tr data-md-field="subtype">
<th>Subtype</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_gebouwen_objecttype_panddeel" data-md-ref="e73c8d31-cbcf-43fa-93e7-7f17fe8188fd">Panddeel</a>
</td>
</tr>
<tr data-md-field="supertype">
<th>Supertype</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_kern_objecttype_constructie" data-md-ref="e7452541-acc2-4cf3-8663-7e7ec3c5a050">Constructie</a>
</td>
</tr>
<tr data-md-field="datumOpname" data-md-detail>
<th>Datum opname</th>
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
<h5>Overzicht attribuutsoorten van Panddeel</h5>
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
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_gebouwen_objecttype_panddeel_attribuutsoort_oorspronkelijk_bouwjaar" data-md-ref="94be172e-418d-44a6-8a89-01351383bd6b">oorspronkelijkBouwjaar</a>
</td>
<td>
Aanduiding van het jaar waarin een constructie oorspronkelijk als bouwkundig gereed is of zal worden opgeleverd.</td>
<td>
<a class="external-link" href="https://docs.geostandaarden.nl/mim/mim/#primitief-datatype-1"> Year</a>
</td>
<td>
1</td>
</tr>
</tbody>
</table>
</section>

<section class="notoc">
<h5>Overzicht relaties van Panddeel</h5>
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
Panddeel <a class="link" href="#informatiemodel_imibro_conceptueel_domein_gebouwen_objecttype_panddeel_relatiesoort_is_onderdeel_van" data-md-ref="63653abd-4251-43a9-a91d-8d95114eac69">isOnderdeelVan</a>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_gebouwen_objecttype_pand" data-md-ref="44edc5f6-a832-45d9-8bdc-4693b58d5c42">Pand</a>
[ 1 ]
</td>
<td>
Object waar dit object onderdeel van uit maakt.</td>
</tr>
<tr>
<td>
Panddeel <a class="link" href="#informatiemodel_imibro_conceptueel_domein_gebouwen_objecttype_panddeel_generalisatie_constructie" data-md-ref="4b746f36-b519-42a9-8f71-d4eb456d38a2">is specialisatie van</a>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_kern_objecttype_constructie" data-md-ref="e7452541-acc2-4cf3-8663-7e7ec3c5a050">Constructie</a>
</td>
<td>
Gebouwd object dat direct of indirect met de bodem is verbonden en bedoeld is om ter plaatse te functioneren.</td>
</tr>
</tbody>
</table>
</section>

<section class="notoc">
<h5>Details attribuutsoorten van Panddeel</h5>
<section class="notoc" id="informatiemodel_imibro_conceptueel_domein_gebouwen_objecttype_panddeel_attribuutsoort_oorspronkelijk_bouwjaar" data-md-element="94be172e-418d-44a6-8a89-01351383bd6b" data-md-kind="Attribuutsoort">
<h6>oorspronkelijkBouwjaar</h6>
<p><strong>Attribuutsoort oorspronkelijkBouwjaar van <a class="link" href="#informatiemodel_imibro_conceptueel_domein_gebouwen_objecttype_panddeel" data-md-ref="e73c8d31-cbcf-43fa-93e7-7f17fe8188fd">Panddeel</a></strong></p><table style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#oorspronkelijkBouwjaar</td>
</tr>
<tr data-md-field="naam">
<th>Naam</th>
<td>oorspronkelijkBouwjaar</td>
</tr>
<tr data-md-field="herkomst" data-md-detail>
<th>Herkomst</th>
<td>IMIBRO</td>
</tr>
<tr data-md-field="definitie" data-md-definition>
<th>Definitie</th>
<td>Aanduiding van het jaar waarin een constructie oorspronkelijk als bouwkundig gereed is of zal worden opgeleverd.</td>
</tr>
<tr data-md-field="herkomstDefinitie" data-md-detail>
<th>Herkomst definitie</th>
<td>IMIBRO</td>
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
<a class="external-link" href="https://docs.geostandaarden.nl/mim/mim/#primitief-datatype-1"> Year</a>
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
<h5>Details Relatiesoorten van Panddeel</h5>
<section class="notoc" id="informatiemodel_imibro_conceptueel_domein_gebouwen_objecttype_panddeel_relatiesoort_is_onderdeel_van" data-md-element="63653abd-4251-43a9-a91d-8d95114eac69" data-md-kind="Relatiesoort">
<h6>isOnderdeelVan</h6>
<p><strong>Relatiesoort isOnderdeelVan van <a class="link" href="#informatiemodel_imibro_conceptueel_domein_gebouwen_objecttype_panddeel" data-md-ref="e73c8d31-cbcf-43fa-93e7-7f17fe8188fd">Panddeel</a></strong></p><table style="width: 100%">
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
<td>IMIBRO</td>
</tr>
<tr data-md-field="definitie" data-md-definition>
<th>Definitie</th>
<td>Object waar dit object onderdeel van uit maakt.</td>
</tr>
<tr data-md-field="herkomstDefinitie" data-md-detail>
<th>Herkomst definitie</th>
<td>IMIBRO</td>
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
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_gebouwen_objecttype_panddeel" data-md-ref="e73c8d31-cbcf-43fa-93e7-7f17fe8188fd">Panddeel</a>
</td>
</tr>
<tr data-md-field="doel">
<th>Doel</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_gebouwen_objecttype_pand" data-md-ref="44edc5f6-a832-45d9-8bdc-4693b58d5c42">Pand</a>
</td>
</tr>
<tbody>
</tbody>
</table>
</section>
</section>

</section>
