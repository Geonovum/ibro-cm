<section id="informatiemodel_imibro_conceptueel_domein_kunstwerken_objecttype_kunstwerkdeel" data-md-element="6c1b7680-c060-4647-a19c-eac503e2a6b0" data-md-kind="Objecttype">
<h2>Kunstwerkdeel</h2>

<table style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#Kunstwerkdeel</td>
</tr>
<tr data-md-field="naam">
<th>Naam</th>
<td>Kunstwerkdeel</td>
</tr>
<tr data-md-field="herkomst" data-md-detail>
<th>Herkomst</th>
<td>EMSO</td>
</tr>
<tr data-md-field="definitie" data-md-definition>
<th>Definitie</th>
<td>Onderdeel van een civieltechnisch werk voor de infrastructuur van wegen, water, spoorbanen, waterkeringen en/of leidingen.</td>
</tr>
<tr data-md-field="herkomstDefinitie" data-md-detail>
<th>Herkomst definitie</th>
<td>BGT 1.2</td>
</tr>
<tr data-md-field="begrip">
<th>Begrip</th>
<td>
<a href="https://definities.geostandaarden.nl/ibro/id/begrip/kunstwerkdeel">https://definities.geostandaarden.nl/ibro/id/begrip/kunstwerkdeel</a></td>
</tr>
<tr data-md-field="populatie">
<th>Populatie</th>
<td>Het betreft hier grotendeels de bestaande populatie overbruggingsdelen, Type overbruggingsdeel zoals deze is opgenomen in de basisregistratie grootschalige topografie.</td>
</tr>
<tr data-md-field="datumOpname" data-md-detail>
<th>Datum opname</th>
<td>2025-06-30</td>
</tr>
<tbody>
</tbody>
</table>

<section class="notoc">
<h5>Details generalisaties van Kunstwerkdeel</h5>
<table id="informatiemodel_imibro_conceptueel_domein_kunstwerken_objecttype_kunstwerkdeel_generalisatie_constructie" data-md-element="fca66cc8-c574-4eab-8d25-71666539bf9d" data-md-kind="Generalisatie" style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#Kunstwerkdeel.generalisatie-Constructie</td>
</tr>
<tr data-md-field="subtype">
<th>Subtype</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_kunstwerken_objecttype_kunstwerkdeel" data-md-ref="6c1b7680-c060-4647-a19c-eac503e2a6b0">Kunstwerkdeel</a>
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
<h5>Overzicht relaties van Kunstwerkdeel</h5>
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
Kunstwerkdeel <a class="link" href="#informatiemodel_imibro_conceptueel_domein_kunstwerken_objecttype_kunstwerkdeel_relatiesoort_is_onderdeel_van" data-md-ref="868930f4-1e1c-4e18-bbd7-65532147f0fa">isOnderdeelVan</a>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_kunstwerken_objecttype_kunstwerk" data-md-ref="7442771b-125c-4d3e-81ae-459a6e93cb51">Kunstwerk</a>
[ 1 ]
</td>
<td>
Object waar dit object onderdeel van uit maakt.</td>
</tr>
<tr>
<td>
Kunstwerkdeel <a class="link" href="#informatiemodel_imibro_conceptueel_domein_kunstwerken_objecttype_kunstwerkdeel_generalisatie_constructie" data-md-ref="fca66cc8-c574-4eab-8d25-71666539bf9d">is specialisatie van</a>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_kern_objecttype_constructie" data-md-ref="e7452541-acc2-4cf3-8663-7e7ec3c5a050">Constructie</a>
</td>
<td>
Gebouwd object dat direct of indirect met de bodem is verbonden en bedoeld is om ter plaatse te functioneren.</td>
</tr>
</tbody>
</table>
</section>

<section class="notoc">
<h5>Details Relatiesoorten van Kunstwerkdeel</h5>
<section class="notoc" id="informatiemodel_imibro_conceptueel_domein_kunstwerken_objecttype_kunstwerkdeel_relatiesoort_is_onderdeel_van" data-md-element="868930f4-1e1c-4e18-bbd7-65532147f0fa" data-md-kind="Relatiesoort">
<h6>isOnderdeelVan</h6>
<p><strong>Relatiesoort isOnderdeelVan van <a class="link" href="#informatiemodel_imibro_conceptueel_domein_kunstwerken_objecttype_kunstwerkdeel" data-md-ref="6c1b7680-c060-4647-a19c-eac503e2a6b0">Kunstwerkdeel</a></strong></p><table style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#Kunstwerkdeel.isOnderdeelVan</td>
</tr>
<tr data-md-field="naam">
<th>Naam</th>
<td>isOnderdeelVan</td>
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
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_kunstwerken_objecttype_kunstwerkdeel" data-md-ref="6c1b7680-c060-4647-a19c-eac503e2a6b0">Kunstwerkdeel</a>
</td>
</tr>
<tr data-md-field="doel">
<th>Doel</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_kunstwerken_objecttype_kunstwerk" data-md-ref="7442771b-125c-4d3e-81ae-459a6e93cb51">Kunstwerk</a>
</td>
</tr>
<tbody>
</tbody>
</table>
</section>
</section>

<section id="informatiemodel_imibro_conceptueel_domein_kunstwerken_objecttype_dek" data-md-element="8b0ac6b3-3cba-476e-b087-402e6226ed31" data-md-kind="Objecttype">
<h3>Dek</h3>

<table style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#Dek</td>
</tr>
<tr data-md-field="naam">
<th>Naam</th>
<td>Dek</td>
</tr>
<tr data-md-field="herkomst" data-md-detail>
<th>Herkomst</th>
<td>EMSO</td>
</tr>
<tr data-md-field="definitie" data-md-definition>
<th>Definitie</th>
<td>Direct door het verkeer belaste deel van de bovenbouw van de brug.</td>
</tr>
<tr data-md-field="herkomstDefinitie" data-md-detail>
<th>Herkomst definitie</th>
<td>EMSO</td>
</tr>
<tr data-md-field="begrip">
<th>Begrip</th>
<td>
<a href="https://definities.geostandaarden.nl/ibro/id/begrip/dek">https://definities.geostandaarden.nl/ibro/id/begrip/dek</a></td>
</tr>
<tr data-md-field="datumOpname" data-md-detail>
<th>Datum opname</th>
<td>2025-06-30</td>
</tr>
<tbody>
</tbody>
</table>

<section class="notoc">
<h5>Details generalisaties van Dek</h5>
<table id="informatiemodel_imibro_conceptueel_domein_kunstwerken_objecttype_dek_generalisatie_kunstwerkdeel" data-md-element="d0c0dac9-9ac2-45f7-9357-b26ecaa2a017" data-md-kind="Generalisatie" style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#Dek.generalisatie-Kunstwerkdeel</td>
</tr>
<tr data-md-field="subtype">
<th>Subtype</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_kunstwerken_objecttype_dek" data-md-ref="8b0ac6b3-3cba-476e-b087-402e6226ed31">Dek</a>
</td>
</tr>
<tr data-md-field="supertype">
<th>Supertype</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_kunstwerken_objecttype_kunstwerkdeel" data-md-ref="6c1b7680-c060-4647-a19c-eac503e2a6b0">Kunstwerkdeel</a>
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
<h5>Overzicht relaties van Dek</h5>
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
Dek <a class="link" href="#informatiemodel_imibro_conceptueel_domein_kunstwerken_objecttype_dek_relatiesoort_is_onderdeel_van" data-md-ref="0b706e8b-f2b7-4068-92b4-28f39c56ad2a">isOnderdeelVan</a>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_kunstwerken_objecttype_overbrugging" data-md-ref="a6d1a33c-b02c-42e7-8757-583505638ac0">Overbrugging</a>
[ 1 ]
</td>
<td>
Object waar dit object onderdeel van uit maakt.</td>
</tr>
<tr>
<td>
Dek <a class="link" href="#informatiemodel_imibro_conceptueel_domein_kunstwerken_objecttype_dek_generalisatie_kunstwerkdeel" data-md-ref="d0c0dac9-9ac2-45f7-9357-b26ecaa2a017">is specialisatie van</a>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_kunstwerken_objecttype_kunstwerkdeel" data-md-ref="6c1b7680-c060-4647-a19c-eac503e2a6b0">Kunstwerkdeel</a>
</td>
<td>
Onderdeel van een civieltechnisch werk voor de infrastructuur van wegen, water, spoorbanen, waterkeringen en/of leidingen.</td>
</tr>
</tbody>
</table>
</section>

<section class="notoc">
<h5>Details Relatiesoorten van Dek</h5>
<section class="notoc" id="informatiemodel_imibro_conceptueel_domein_kunstwerken_objecttype_dek_relatiesoort_is_onderdeel_van" data-md-element="0b706e8b-f2b7-4068-92b4-28f39c56ad2a" data-md-kind="Relatiesoort">
<h6>isOnderdeelVan</h6>
<p><strong>Relatiesoort isOnderdeelVan van <a class="link" href="#informatiemodel_imibro_conceptueel_domein_kunstwerken_objecttype_dek" data-md-ref="8b0ac6b3-3cba-476e-b087-402e6226ed31">Dek</a></strong></p><table style="width: 100%">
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
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_kunstwerken_objecttype_dek" data-md-ref="8b0ac6b3-3cba-476e-b087-402e6226ed31">Dek</a>
</td>
</tr>
<tr data-md-field="doel">
<th>Doel</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_kunstwerken_objecttype_overbrugging" data-md-ref="a6d1a33c-b02c-42e7-8757-583505638ac0">Overbrugging</a>
</td>
</tr>
<tbody>
</tbody>
</table>
</section>
</section>

</section>

<section id="informatiemodel_imibro_conceptueel_domein_kunstwerken_objecttype_landhoofd" data-md-element="3a1d6400-c73c-4aa2-bf97-6bd16d54fdff" data-md-kind="Objecttype">
<h3>Landhoofd</h3>

<table style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#Landhoofd</td>
</tr>
<tr data-md-field="naam">
<th>Naam</th>
<td>Landhoofd</td>
</tr>
<tr data-md-field="herkomst" data-md-detail>
<th>Herkomst</th>
<td>EMSO</td>
</tr>
<tr data-md-field="definitie" data-md-definition>
<th>Definitie</th>
<td>Ondersteuningsconstructie ter plaatse van een overgang van de aardebaan naar een kunstwerk.</td>
</tr>
<tr data-md-field="herkomstDefinitie" data-md-detail>
<th>Herkomst definitie</th>
<td>EMSO</td>
</tr>
<tr data-md-field="begrip">
<th>Begrip</th>
<td>
<a href="https://definities.geostandaarden.nl/ibro/id/begrip/landhoofd">https://definities.geostandaarden.nl/ibro/id/begrip/landhoofd</a></td>
</tr>
<tr data-md-field="datumOpname" data-md-detail>
<th>Datum opname</th>
<td>2025-06-30</td>
</tr>
<tbody>
</tbody>
</table>

<section class="notoc">
<h5>Details generalisaties van Landhoofd</h5>
<table id="informatiemodel_imibro_conceptueel_domein_kunstwerken_objecttype_landhoofd_generalisatie_kunstwerkdeel" data-md-element="d22921b2-6e85-4a9d-ac61-6dd1969f0b44" data-md-kind="Generalisatie" style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#Landhoofd.generalisatie-Kunstwerkdeel</td>
</tr>
<tr data-md-field="subtype">
<th>Subtype</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_kunstwerken_objecttype_landhoofd" data-md-ref="3a1d6400-c73c-4aa2-bf97-6bd16d54fdff">Landhoofd</a>
</td>
</tr>
<tr data-md-field="supertype">
<th>Supertype</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_kunstwerken_objecttype_kunstwerkdeel" data-md-ref="6c1b7680-c060-4647-a19c-eac503e2a6b0">Kunstwerkdeel</a>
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
<h5>Overzicht relaties van Landhoofd</h5>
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
Landhoofd <a class="link" href="#informatiemodel_imibro_conceptueel_domein_kunstwerken_objecttype_landhoofd_relatiesoort_is_onderdeel_van" data-md-ref="b2154587-dc3c-408a-9821-2b9b5b6d7e5f">isOnderdeelVan</a>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_kunstwerken_objecttype_overbrugging" data-md-ref="a6d1a33c-b02c-42e7-8757-583505638ac0">Overbrugging</a>
[ 1 ]
</td>
<td>
Object waar dit object onderdeel van uit maakt.</td>
</tr>
<tr>
<td>
Landhoofd <a class="link" href="#informatiemodel_imibro_conceptueel_domein_kunstwerken_objecttype_landhoofd_generalisatie_kunstwerkdeel" data-md-ref="d22921b2-6e85-4a9d-ac61-6dd1969f0b44">is specialisatie van</a>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_kunstwerken_objecttype_kunstwerkdeel" data-md-ref="6c1b7680-c060-4647-a19c-eac503e2a6b0">Kunstwerkdeel</a>
</td>
<td>
Onderdeel van een civieltechnisch werk voor de infrastructuur van wegen, water, spoorbanen, waterkeringen en/of leidingen.</td>
</tr>
</tbody>
</table>
</section>

<section class="notoc">
<h5>Details Relatiesoorten van Landhoofd</h5>
<section class="notoc" id="informatiemodel_imibro_conceptueel_domein_kunstwerken_objecttype_landhoofd_relatiesoort_is_onderdeel_van" data-md-element="b2154587-dc3c-408a-9821-2b9b5b6d7e5f" data-md-kind="Relatiesoort">
<h6>isOnderdeelVan</h6>
<p><strong>Relatiesoort isOnderdeelVan van <a class="link" href="#informatiemodel_imibro_conceptueel_domein_kunstwerken_objecttype_landhoofd" data-md-ref="3a1d6400-c73c-4aa2-bf97-6bd16d54fdff">Landhoofd</a></strong></p><table style="width: 100%">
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
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_kunstwerken_objecttype_landhoofd" data-md-ref="3a1d6400-c73c-4aa2-bf97-6bd16d54fdff">Landhoofd</a>
</td>
</tr>
<tr data-md-field="doel">
<th>Doel</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_kunstwerken_objecttype_overbrugging" data-md-ref="a6d1a33c-b02c-42e7-8757-583505638ac0">Overbrugging</a>
</td>
</tr>
<tbody>
</tbody>
</table>
</section>
</section>

</section>

<section id="informatiemodel_imibro_conceptueel_domein_kunstwerken_objecttype_pijler" data-md-element="f60c98b9-6878-46d2-bdb1-a51a1af39abd" data-md-kind="Objecttype">
<h3>Pijler</h3>

<table style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#Pijler</td>
</tr>
<tr data-md-field="naam">
<th>Naam</th>
<td>Pijler</td>
</tr>
<tr data-md-field="herkomst" data-md-detail>
<th>Herkomst</th>
<td>EMSO</td>
</tr>
<tr data-md-field="definitie" data-md-definition>
<th>Definitie</th>
<td>Ondersteuningsconstructie van overbruggingen.</td>
</tr>
<tr data-md-field="herkomstDefinitie" data-md-detail>
<th>Herkomst definitie</th>
<td>EMSO</td>
</tr>
<tr data-md-field="begrip">
<th>Begrip</th>
<td>
<a href="https://definities.geostandaarden.nl/ibro/id/begrip/pijler">https://definities.geostandaarden.nl/ibro/id/begrip/pijler</a></td>
</tr>
<tr data-md-field="datumOpname" data-md-detail>
<th>Datum opname</th>
<td>2025-06-30</td>
</tr>
<tbody>
</tbody>
</table>

<section class="notoc">
<h5>Details generalisaties van Pijler</h5>
<table id="informatiemodel_imibro_conceptueel_domein_kunstwerken_objecttype_pijler_generalisatie_kunstwerkdeel" data-md-element="36f35702-ecb7-464a-92b3-366523a77abc" data-md-kind="Generalisatie" style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#Pijler.generalisatie-Kunstwerkdeel</td>
</tr>
<tr data-md-field="subtype">
<th>Subtype</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_kunstwerken_objecttype_pijler" data-md-ref="f60c98b9-6878-46d2-bdb1-a51a1af39abd">Pijler</a>
</td>
</tr>
<tr data-md-field="supertype">
<th>Supertype</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_kunstwerken_objecttype_kunstwerkdeel" data-md-ref="6c1b7680-c060-4647-a19c-eac503e2a6b0">Kunstwerkdeel</a>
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
<h5>Overzicht relaties van Pijler</h5>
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
Pijler <a class="link" href="#informatiemodel_imibro_conceptueel_domein_kunstwerken_objecttype_pijler_relatiesoort_is_onderdeel_van" data-md-ref="46e16c69-2e85-4e52-ba14-13ec9505339a">isOnderdeelVan</a>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_kunstwerken_objecttype_overbrugging" data-md-ref="a6d1a33c-b02c-42e7-8757-583505638ac0">Overbrugging</a>
[ 1 ]
</td>
<td>
Object waar dit object onderdeel van uit maakt.</td>
</tr>
<tr>
<td>
Pijler <a class="link" href="#informatiemodel_imibro_conceptueel_domein_kunstwerken_objecttype_pijler_generalisatie_kunstwerkdeel" data-md-ref="36f35702-ecb7-464a-92b3-366523a77abc">is specialisatie van</a>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_kunstwerken_objecttype_kunstwerkdeel" data-md-ref="6c1b7680-c060-4647-a19c-eac503e2a6b0">Kunstwerkdeel</a>
</td>
<td>
Onderdeel van een civieltechnisch werk voor de infrastructuur van wegen, water, spoorbanen, waterkeringen en/of leidingen.</td>
</tr>
</tbody>
</table>
</section>

<section class="notoc">
<h5>Details Relatiesoorten van Pijler</h5>
<section class="notoc" id="informatiemodel_imibro_conceptueel_domein_kunstwerken_objecttype_pijler_relatiesoort_is_onderdeel_van" data-md-element="46e16c69-2e85-4e52-ba14-13ec9505339a" data-md-kind="Relatiesoort">
<h6>isOnderdeelVan</h6>
<p><strong>Relatiesoort isOnderdeelVan van <a class="link" href="#informatiemodel_imibro_conceptueel_domein_kunstwerken_objecttype_pijler" data-md-ref="f60c98b9-6878-46d2-bdb1-a51a1af39abd">Pijler</a></strong></p><table style="width: 100%">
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
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_kunstwerken_objecttype_pijler" data-md-ref="f60c98b9-6878-46d2-bdb1-a51a1af39abd">Pijler</a>
</td>
</tr>
<tr data-md-field="doel">
<th>Doel</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_kunstwerken_objecttype_overbrugging" data-md-ref="a6d1a33c-b02c-42e7-8757-583505638ac0">Overbrugging</a>
</td>
</tr>
<tbody>
</tbody>
</table>
</section>
</section>

</section>

<section id="informatiemodel_imibro_conceptueel_domein_kunstwerken_objecttype_pyloon" data-md-element="fc8f7d47-01f6-499f-9da5-ce9d8b4e363e" data-md-kind="Objecttype">
<h3>Pyloon</h3>

<table style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#Pyloon</td>
</tr>
<tr data-md-field="naam">
<th>Naam</th>
<td>Pyloon</td>
</tr>
<tr data-md-field="herkomst" data-md-detail>
<th>Herkomst</th>
<td>EMSO</td>
</tr>
<tr data-md-field="definitie" data-md-definition>
<th>Definitie</th>
<td>Boven de bovenbouw uitstekende draagconstructie voor tuien (kabels).</td>
</tr>
<tr data-md-field="herkomstDefinitie" data-md-detail>
<th>Herkomst definitie</th>
<td>EMSO</td>
</tr>
<tr data-md-field="begrip">
<th>Begrip</th>
<td>
<a href="https://definities.geostandaarden.nl/ibro/id/begrip/pyloon">https://definities.geostandaarden.nl/ibro/id/begrip/pyloon</a></td>
</tr>
<tr data-md-field="datumOpname" data-md-detail>
<th>Datum opname</th>
<td>2025-06-30</td>
</tr>
<tbody>
</tbody>
</table>

<section class="notoc">
<h5>Details generalisaties van Pyloon</h5>
<table id="informatiemodel_imibro_conceptueel_domein_kunstwerken_objecttype_pyloon_generalisatie_kunstwerkdeel" data-md-element="a1f264d7-67c3-48ab-a8bb-29f42a6198c8" data-md-kind="Generalisatie" style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#Pyloon.generalisatie-Kunstwerkdeel</td>
</tr>
<tr data-md-field="subtype">
<th>Subtype</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_kunstwerken_objecttype_pyloon" data-md-ref="fc8f7d47-01f6-499f-9da5-ce9d8b4e363e">Pyloon</a>
</td>
</tr>
<tr data-md-field="supertype">
<th>Supertype</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_kunstwerken_objecttype_kunstwerkdeel" data-md-ref="6c1b7680-c060-4647-a19c-eac503e2a6b0">Kunstwerkdeel</a>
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
<h5>Overzicht relaties van Pyloon</h5>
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
Pyloon <a class="link" href="#informatiemodel_imibro_conceptueel_domein_kunstwerken_objecttype_pyloon_relatiesoort_is_onderdeel_van" data-md-ref="6ef260f8-fd08-4aaa-8a7a-b7cd4416518d">isOnderdeelVan</a>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_kunstwerken_objecttype_overbrugging" data-md-ref="a6d1a33c-b02c-42e7-8757-583505638ac0">Overbrugging</a>
[ 1 ]
</td>
<td>
Object waar dit object onderdeel van uit maakt.</td>
</tr>
<tr>
<td>
Pyloon <a class="link" href="#informatiemodel_imibro_conceptueel_domein_kunstwerken_objecttype_pyloon_generalisatie_kunstwerkdeel" data-md-ref="a1f264d7-67c3-48ab-a8bb-29f42a6198c8">is specialisatie van</a>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_kunstwerken_objecttype_kunstwerkdeel" data-md-ref="6c1b7680-c060-4647-a19c-eac503e2a6b0">Kunstwerkdeel</a>
</td>
<td>
Onderdeel van een civieltechnisch werk voor de infrastructuur van wegen, water, spoorbanen, waterkeringen en/of leidingen.</td>
</tr>
</tbody>
</table>
</section>

<section class="notoc">
<h5>Details Relatiesoorten van Pyloon</h5>
<section class="notoc" id="informatiemodel_imibro_conceptueel_domein_kunstwerken_objecttype_pyloon_relatiesoort_is_onderdeel_van" data-md-element="6ef260f8-fd08-4aaa-8a7a-b7cd4416518d" data-md-kind="Relatiesoort">
<h6>isOnderdeelVan</h6>
<p><strong>Relatiesoort isOnderdeelVan van <a class="link" href="#informatiemodel_imibro_conceptueel_domein_kunstwerken_objecttype_pyloon" data-md-ref="fc8f7d47-01f6-499f-9da5-ce9d8b4e363e">Pyloon</a></strong></p><table style="width: 100%">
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
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_kunstwerken_objecttype_pyloon" data-md-ref="fc8f7d47-01f6-499f-9da5-ce9d8b4e363e">Pyloon</a>
</td>
</tr>
<tr data-md-field="doel">
<th>Doel</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_kunstwerken_objecttype_overbrugging" data-md-ref="a6d1a33c-b02c-42e7-8757-583505638ac0">Overbrugging</a>
</td>
</tr>
<tbody>
</tbody>
</table>
</section>
</section>

</section>

<section id="informatiemodel_imibro_conceptueel_domein_kunstwerken_objecttype_schutkolk" data-md-element="49a7f6be-744a-436b-bf97-cdbbbdd65acf" data-md-kind="Objecttype">
<h3>Schutkolk</h3>

<table style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#Schutkolk</td>
</tr>
<tr data-md-field="naam">
<th>Naam</th>
<td>Schutkolk</td>
</tr>
<tr data-md-field="herkomst" data-md-detail>
<th>Herkomst</th>
<td>EMSO</td>
</tr>
<tr data-md-field="definitie" data-md-definition>
<th>Definitie</th>
<td>Deel van de sluis waarin de te schutten schepen afmeren en op een hoger of lager niveau worden gebracht.</td>
</tr>
<tr data-md-field="herkomstDefinitie" data-md-detail>
<th>Herkomst definitie</th>
<td>EMSO</td>
</tr>
<tr data-md-field="begrip">
<th>Begrip</th>
<td>
<a href="https://definities.geostandaarden.nl/ibro/id/begrip/schutkolk">https://definities.geostandaarden.nl/ibro/id/begrip/schutkolk</a></td>
</tr>
<tr data-md-field="datumOpname" data-md-detail>
<th>Datum opname</th>
<td>2025-06-30</td>
</tr>
<tbody>
</tbody>
</table>

<section class="notoc">
<h5>Details generalisaties van Schutkolk</h5>
<table id="informatiemodel_imibro_conceptueel_domein_kunstwerken_objecttype_schutkolk_generalisatie_kunstwerkdeel" data-md-element="fe8921dd-731e-41e3-8b7e-76abf2279852" data-md-kind="Generalisatie" style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#Schutkolk.generalisatie-Kunstwerkdeel</td>
</tr>
<tr data-md-field="subtype">
<th>Subtype</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_kunstwerken_objecttype_schutkolk" data-md-ref="49a7f6be-744a-436b-bf97-cdbbbdd65acf">Schutkolk</a>
</td>
</tr>
<tr data-md-field="supertype">
<th>Supertype</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_kunstwerken_objecttype_kunstwerkdeel" data-md-ref="6c1b7680-c060-4647-a19c-eac503e2a6b0">Kunstwerkdeel</a>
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
<h5>Overzicht relaties van Schutkolk</h5>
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
Schutkolk <a class="link" href="#informatiemodel_imibro_conceptueel_domein_kunstwerken_objecttype_schutkolk_relatiesoort_is_onderdeel_van" data-md-ref="69cbd642-a7fe-4333-a688-de56fc004ece">isOnderdeelVan</a>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_kunstwerken_objecttype_sluis" data-md-ref="0bc40a34-2587-4b07-a444-c6c9f493a814">Sluis</a>
[ 1 ]
</td>
<td>
Object waar dit object onderdeel van uit maakt.</td>
</tr>
<tr>
<td>
Schutkolk <a class="link" href="#informatiemodel_imibro_conceptueel_domein_kunstwerken_objecttype_schutkolk_generalisatie_kunstwerkdeel" data-md-ref="fe8921dd-731e-41e3-8b7e-76abf2279852">is specialisatie van</a>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_kunstwerken_objecttype_kunstwerkdeel" data-md-ref="6c1b7680-c060-4647-a19c-eac503e2a6b0">Kunstwerkdeel</a>
</td>
<td>
Onderdeel van een civieltechnisch werk voor de infrastructuur van wegen, water, spoorbanen, waterkeringen en/of leidingen.</td>
</tr>
</tbody>
</table>
</section>

<section class="notoc">
<h5>Details Relatiesoorten van Schutkolk</h5>
<section class="notoc" id="informatiemodel_imibro_conceptueel_domein_kunstwerken_objecttype_schutkolk_relatiesoort_is_onderdeel_van" data-md-element="69cbd642-a7fe-4333-a688-de56fc004ece" data-md-kind="Relatiesoort">
<h6>isOnderdeelVan</h6>
<p><strong>Relatiesoort isOnderdeelVan van <a class="link" href="#informatiemodel_imibro_conceptueel_domein_kunstwerken_objecttype_schutkolk" data-md-ref="49a7f6be-744a-436b-bf97-cdbbbdd65acf">Schutkolk</a></strong></p><table style="width: 100%">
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
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_kunstwerken_objecttype_schutkolk" data-md-ref="49a7f6be-744a-436b-bf97-cdbbbdd65acf">Schutkolk</a>
</td>
</tr>
<tr data-md-field="doel">
<th>Doel</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_kunstwerken_objecttype_sluis" data-md-ref="0bc40a34-2587-4b07-a444-c6c9f493a814">Sluis</a>
</td>
</tr>
<tbody>
</tbody>
</table>
</section>
</section>

</section>

<section id="informatiemodel_imibro_conceptueel_domein_kunstwerken_objecttype_sloof" data-md-element="db20715f-ef14-4dbf-8493-f24b680242c9" data-md-kind="Objecttype">
<h3>Sloof</h3>

<table style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#Sloof</td>
</tr>
<tr data-md-field="naam">
<th>Naam</th>
<td>Sloof</td>
</tr>
<tr data-md-field="herkomst" data-md-detail>
<th>Herkomst</th>
<td>EMSO</td>
</tr>
<tr data-md-field="definitie" data-md-definition>
<th>Definitie</th>
<td>Deel van de pijler voor de overdracht van krachten naar de ondergrond of de fundering.</td>
</tr>
<tr data-md-field="herkomstDefinitie" data-md-detail>
<th>Herkomst definitie</th>
<td>EMSO</td>
</tr>
<tr data-md-field="begrip">
<th>Begrip</th>
<td>
<a href="https://definities.geostandaarden.nl/ibro/id/begrip/sloof">https://definities.geostandaarden.nl/ibro/id/begrip/sloof</a></td>
</tr>
<tr data-md-field="datumOpname" data-md-detail>
<th>Datum opname</th>
<td>2025-06-30</td>
</tr>
<tbody>
</tbody>
</table>

<section class="notoc">
<h5>Details generalisaties van Sloof</h5>
<table id="informatiemodel_imibro_conceptueel_domein_kunstwerken_objecttype_sloof_generalisatie_kunstwerkdeel" data-md-element="e226050a-75f8-4184-9cc7-6a1e65676aec" data-md-kind="Generalisatie" style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#Sloof.generalisatie-Kunstwerkdeel</td>
</tr>
<tr data-md-field="subtype">
<th>Subtype</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_kunstwerken_objecttype_sloof" data-md-ref="db20715f-ef14-4dbf-8493-f24b680242c9">Sloof</a>
</td>
</tr>
<tr data-md-field="supertype">
<th>Supertype</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_kunstwerken_objecttype_kunstwerkdeel" data-md-ref="6c1b7680-c060-4647-a19c-eac503e2a6b0">Kunstwerkdeel</a>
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
<h5>Overzicht relaties van Sloof</h5>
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
Sloof <a class="link" href="#informatiemodel_imibro_conceptueel_domein_kunstwerken_objecttype_sloof_relatiesoort_is_onderdeel_van" data-md-ref="920f8ec5-1f0c-4e5e-aae4-e4e6e86e052f">isOnderdeelVan</a>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_kunstwerken_objecttype_overbrugging" data-md-ref="a6d1a33c-b02c-42e7-8757-583505638ac0">Overbrugging</a>
[ 1 ]
</td>
<td>
Object waar dit object onderdeel van uit maakt.</td>
</tr>
<tr>
<td>
Sloof <a class="link" href="#informatiemodel_imibro_conceptueel_domein_kunstwerken_objecttype_sloof_generalisatie_kunstwerkdeel" data-md-ref="e226050a-75f8-4184-9cc7-6a1e65676aec">is specialisatie van</a>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_kunstwerken_objecttype_kunstwerkdeel" data-md-ref="6c1b7680-c060-4647-a19c-eac503e2a6b0">Kunstwerkdeel</a>
</td>
<td>
Onderdeel van een civieltechnisch werk voor de infrastructuur van wegen, water, spoorbanen, waterkeringen en/of leidingen.</td>
</tr>
</tbody>
</table>
</section>

<section class="notoc">
<h5>Details Relatiesoorten van Sloof</h5>
<section class="notoc" id="informatiemodel_imibro_conceptueel_domein_kunstwerken_objecttype_sloof_relatiesoort_is_onderdeel_van" data-md-element="920f8ec5-1f0c-4e5e-aae4-e4e6e86e052f" data-md-kind="Relatiesoort">
<h6>isOnderdeelVan</h6>
<p><strong>Relatiesoort isOnderdeelVan van <a class="link" href="#informatiemodel_imibro_conceptueel_domein_kunstwerken_objecttype_sloof" data-md-ref="db20715f-ef14-4dbf-8493-f24b680242c9">Sloof</a></strong></p><table style="width: 100%">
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
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_kunstwerken_objecttype_sloof" data-md-ref="db20715f-ef14-4dbf-8493-f24b680242c9">Sloof</a>
</td>
</tr>
<tr data-md-field="doel">
<th>Doel</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_kunstwerken_objecttype_overbrugging" data-md-ref="a6d1a33c-b02c-42e7-8757-583505638ac0">Overbrugging</a>
</td>
</tr>
<tbody>
</tbody>
</table>
</section>
</section>

</section>

<section id="informatiemodel_imibro_conceptueel_domein_kunstwerken_objecttype_sluisdeur" data-md-element="85a45de0-c2f8-440f-b1ce-dfad7428e9e8" data-md-kind="Objecttype">
<h3>Sluisdeur</h3>

<table style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#Sluisdeur</td>
</tr>
<tr data-md-field="naam">
<th>Naam</th>
<td>Sluisdeur</td>
</tr>
<tr data-md-field="herkomst" data-md-detail>
<th>Herkomst</th>
<td>EMSO</td>
</tr>
<tr data-md-field="definitie" data-md-definition>
<th>Definitie</th>
<td>Beweegbare deur die wordt toegepast bij (hoog)waterkeringen en sluizen om het niveauverschil aan beide zijden in stand te houden.</td>
</tr>
<tr data-md-field="herkomstDefinitie" data-md-detail>
<th>Herkomst definitie</th>
<td>EMSO</td>
</tr>
<tr data-md-field="begrip">
<th>Begrip</th>
<td>
<a href="https://definities.geostandaarden.nl/ibro/id/begrip/sluisdeur">https://definities.geostandaarden.nl/ibro/id/begrip/sluisdeur</a></td>
</tr>
<tr data-md-field="datumOpname" data-md-detail>
<th>Datum opname</th>
<td>2025-06-30</td>
</tr>
<tbody>
</tbody>
</table>

<section class="notoc">
<h5>Details generalisaties van Sluisdeur</h5>
<table id="informatiemodel_imibro_conceptueel_domein_kunstwerken_objecttype_sluisdeur_generalisatie_kunstwerkdeel" data-md-element="c63f4ce7-ac68-46a1-b850-5563bce8d411" data-md-kind="Generalisatie" style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#Sluisdeur.generalisatie-Kunstwerkdeel</td>
</tr>
<tr data-md-field="subtype">
<th>Subtype</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_kunstwerken_objecttype_sluisdeur" data-md-ref="85a45de0-c2f8-440f-b1ce-dfad7428e9e8">Sluisdeur</a>
</td>
</tr>
<tr data-md-field="supertype">
<th>Supertype</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_kunstwerken_objecttype_kunstwerkdeel" data-md-ref="6c1b7680-c060-4647-a19c-eac503e2a6b0">Kunstwerkdeel</a>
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
<h5>Overzicht relaties van Sluisdeur</h5>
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
Sluisdeur <a class="link" href="#informatiemodel_imibro_conceptueel_domein_kunstwerken_objecttype_sluisdeur_relatiesoort_is_onderdeel_van" data-md-ref="f01a1831-4cac-4fe7-8bd2-14a6e89e78ee">isOnderdeelVan</a>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_kunstwerken_objecttype_sluis" data-md-ref="0bc40a34-2587-4b07-a444-c6c9f493a814">Sluis</a>
[ 1 ]
</td>
<td>
Object waar dit object onderdeel van uit maakt.</td>
</tr>
<tr>
<td>
Sluisdeur <a class="link" href="#informatiemodel_imibro_conceptueel_domein_kunstwerken_objecttype_sluisdeur_generalisatie_kunstwerkdeel" data-md-ref="c63f4ce7-ac68-46a1-b850-5563bce8d411">is specialisatie van</a>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_kunstwerken_objecttype_kunstwerkdeel" data-md-ref="6c1b7680-c060-4647-a19c-eac503e2a6b0">Kunstwerkdeel</a>
</td>
<td>
Onderdeel van een civieltechnisch werk voor de infrastructuur van wegen, water, spoorbanen, waterkeringen en/of leidingen.</td>
</tr>
</tbody>
</table>
</section>

<section class="notoc">
<h5>Details Relatiesoorten van Sluisdeur</h5>
<section class="notoc" id="informatiemodel_imibro_conceptueel_domein_kunstwerken_objecttype_sluisdeur_relatiesoort_is_onderdeel_van" data-md-element="f01a1831-4cac-4fe7-8bd2-14a6e89e78ee" data-md-kind="Relatiesoort">
<h6>isOnderdeelVan</h6>
<p><strong>Relatiesoort isOnderdeelVan van <a class="link" href="#informatiemodel_imibro_conceptueel_domein_kunstwerken_objecttype_sluisdeur" data-md-ref="85a45de0-c2f8-440f-b1ce-dfad7428e9e8">Sluisdeur</a></strong></p><table style="width: 100%">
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
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_kunstwerken_objecttype_sluisdeur" data-md-ref="85a45de0-c2f8-440f-b1ce-dfad7428e9e8">Sluisdeur</a>
</td>
</tr>
<tr data-md-field="doel">
<th>Doel</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_kunstwerken_objecttype_sluis" data-md-ref="0bc40a34-2587-4b07-a444-c6c9f493a814">Sluis</a>
</td>
</tr>
<tbody>
</tbody>
</table>
</section>
</section>

</section>
</section>
