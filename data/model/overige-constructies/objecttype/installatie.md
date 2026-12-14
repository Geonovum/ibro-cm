<section id="informatiemodel_imibro_conceptueel_domein_overige_constructies_objecttype_installatie" data-md-element="8dac3644-237d-4d3a-9058-427252e6edc5" data-md-kind="Objecttype">
<h2>Installatie</h2>

<table style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#Installatie</td>
</tr>
<tr data-md-field="naam">
<th>Naam</th>
<td>Installatie</td>
</tr>
<tr data-md-field="herkomst" data-md-detail>
<th>Herkomst</th>
<td>EMSO</td>
</tr>
<tr data-md-field="definitie" data-md-definition>
<th>Definitie</th>
<td>Constructie die een technisch samenhangend systeem betreft dat een bepaald doel dient.</td>
</tr>
<tr data-md-field="herkomstDefinitie" data-md-detail>
<th>Herkomst definitie</th>
<td>Gebaseerd op installatie in IMGeo 2.2</td>
</tr>
<tr data-md-field="begrip">
<th>Begrip</th>
<td>
<a href="https://definities.geostandaarden.nl/ibro/id/begrip/installatie">https://definities.geostandaarden.nl/ibro/id/begrip/installatie</a></td>
</tr>
<tr data-md-field="populatie">
<th>Populatie</th>
<td>Het betreft hier de bestaande populatie installatie en onderdelen van de bestaande populaties paal, kast en overig bouwwerk zoals deze zijn opgenomen in de basisregistratie grootschalige topografie.</td>
</tr>
<tr data-md-field="datumOpname" data-md-detail>
<th>Datum opname</th>
<td>2025-06-30</td>
</tr>
<tbody>
</tbody>
</table>

<section class="notoc">
<h5>Details generalisaties van Installatie</h5>
<table id="informatiemodel_imibro_conceptueel_domein_overige_constructies_objecttype_installatie_generalisatie_constructie" data-md-element="8630e171-e7ed-40a6-bbe4-7e56521c6735" data-md-kind="Generalisatie" style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#Installatie.generalisatie-Constructie</td>
</tr>
<tr data-md-field="subtype">
<th>Subtype</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_overige_constructies_objecttype_installatie" data-md-ref="8dac3644-237d-4d3a-9058-427252e6edc5">Installatie</a>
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
<h5>Overzicht relaties van Installatie</h5>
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
Installatie <a class="link" href="#informatiemodel_imibro_conceptueel_domein_overige_constructies_objecttype_installatie_relatiesoort_hoort_bij" data-md-ref="bd28e72d-a84b-4a07-8389-dc61685e3647">hoortBij</a>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_kern_objecttype_constructie" data-md-ref="e7452541-acc2-4cf3-8663-7e7ec3c5a050">Constructie</a>
[ 0..* ]
</td>
<td>
Object waar dit object bijhoort.</td>
</tr>
<tr>
<td>
Installatie <a class="link" href="#informatiemodel_imibro_conceptueel_domein_overige_constructies_objecttype_installatie_generalisatie_constructie" data-md-ref="8630e171-e7ed-40a6-bbe4-7e56521c6735">is specialisatie van</a>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_kern_objecttype_constructie" data-md-ref="e7452541-acc2-4cf3-8663-7e7ec3c5a050">Constructie</a>
</td>
<td>
Gebouwd object dat direct of indirect met de bodem is verbonden en bedoeld is om ter plaatse te functioneren.</td>
</tr>
</tbody>
</table>
</section>

<section class="notoc">
<h5>Details Relatiesoorten van Installatie</h5>
<section class="notoc" id="informatiemodel_imibro_conceptueel_domein_overige_constructies_objecttype_installatie_relatiesoort_hoort_bij" data-md-element="bd28e72d-a84b-4a07-8389-dc61685e3647" data-md-kind="Relatiesoort">
<h6>hoortBij</h6>
<p><strong>Relatiesoort hoortBij van <a class="link" href="#informatiemodel_imibro_conceptueel_domein_overige_constructies_objecttype_installatie" data-md-ref="8dac3644-237d-4d3a-9058-427252e6edc5">Installatie</a></strong></p><table style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#hoortBij</td>
</tr>
<tr data-md-field="naam">
<th>Naam</th>
<td>hoortBij</td>
</tr>
<tr data-md-field="alias">
<th>Alias</th>
<td>hoort bij</td>
</tr>
<tr data-md-field="herkomst" data-md-detail>
<th>Herkomst</th>
<td>EMSO</td>
</tr>
<tr data-md-field="definitie" data-md-definition>
<th>Definitie</th>
<td>Object waar dit object bijhoort.</td>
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
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_overige_constructies_objecttype_installatie" data-md-ref="8dac3644-237d-4d3a-9058-427252e6edc5">Installatie</a>
</td>
</tr>
<tr data-md-field="doel">
<th>Doel</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_kern_objecttype_constructie" data-md-ref="e7452541-acc2-4cf3-8663-7e7ec3c5a050">Constructie</a>
</td>
</tr>
<tbody>
</tbody>
</table>
</section>
</section>

<section id="informatiemodel_imibro_conceptueel_domein_overige_constructies_objecttype_kast" data-md-element="fd15ef46-4798-4c90-900b-6301ad369d8b" data-md-kind="Objecttype">
<h3>Kast</h3>

<table style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#Kast</td>
</tr>
<tr data-md-field="naam">
<th>Naam</th>
<td>Kast</td>
</tr>
<tr data-md-field="herkomst" data-md-detail>
<th>Herkomst</th>
<td>EMSO</td>
</tr>
<tr data-md-field="definitie" data-md-definition>
<th>Definitie</th>
<td>Constructie met een permanent karakter dat dient om iets in te bergen en te beschermen.</td>
</tr>
<tr data-md-field="herkomstDefinitie" data-md-detail>
<th>Herkomst definitie</th>
<td>EMSO</td>
</tr>
<tr data-md-field="begrip">
<th>Begrip</th>
<td>
<a href="https://definities.geostandaarden.nl/ibro/id/begrip/kast">https://definities.geostandaarden.nl/ibro/id/begrip/kast</a></td>
</tr>
<tr data-md-field="datumOpname" data-md-detail>
<th>Datum opname</th>
<td>2025-06-30</td>
</tr>
<tbody>
</tbody>
</table>

<section class="notoc">
<h5>Details generalisaties van Kast</h5>
<table id="informatiemodel_imibro_conceptueel_domein_overige_constructies_objecttype_kast_generalisatie_installatie" data-md-element="b9634673-d21e-4e29-a375-9a2295e9a186" data-md-kind="Generalisatie" style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#Kast.generalisatie-Installatie</td>
</tr>
<tr data-md-field="subtype">
<th>Subtype</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_overige_constructies_objecttype_kast" data-md-ref="fd15ef46-4798-4c90-900b-6301ad369d8b">Kast</a>
</td>
</tr>
<tr data-md-field="supertype">
<th>Supertype</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_overige_constructies_objecttype_installatie" data-md-ref="8dac3644-237d-4d3a-9058-427252e6edc5">Installatie</a>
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
<h5>Overzicht relaties van Kast</h5>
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
Kast <a class="link" href="#informatiemodel_imibro_conceptueel_domein_overige_constructies_objecttype_kast_generalisatie_installatie" data-md-ref="b9634673-d21e-4e29-a375-9a2295e9a186">is specialisatie van</a>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_overige_constructies_objecttype_installatie" data-md-ref="8dac3644-237d-4d3a-9058-427252e6edc5">Installatie</a>
</td>
<td>
Constructie die een technisch samenhangend systeem betreft dat een bepaald doel dient.</td>
</tr>
</tbody>
</table>
</section>

</section>

<section id="informatiemodel_imibro_conceptueel_domein_overige_constructies_objecttype_lift" data-md-element="592f8630-437d-4e97-bd91-f76dc0a7fde1" data-md-kind="Objecttype">
<h3>Lift</h3>

<table style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#Lift</td>
</tr>
<tr data-md-field="naam">
<th>Naam</th>
<td>Lift</td>
</tr>
<tr data-md-field="herkomst" data-md-detail>
<th>Herkomst</th>
<td>EMSO</td>
</tr>
<tr data-md-field="definitie" data-md-definition>
<th>Definitie</th>
<td>Installatie gericht op het verticaal vervoeren van personen en goederen.</td>
</tr>
<tr data-md-field="herkomstDefinitie" data-md-detail>
<th>Herkomst definitie</th>
<td>EMSO</td>
</tr>
<tr data-md-field="begrip">
<th>Begrip</th>
<td>
<a href="https://definities.geostandaarden.nl/ibro/id/begrip/lift">https://definities.geostandaarden.nl/ibro/id/begrip/lift</a></td>
</tr>
<tr data-md-field="datumOpname" data-md-detail>
<th>Datum opname</th>
<td>2025-06-30</td>
</tr>
<tbody>
</tbody>
</table>

<section class="notoc">
<h5>Details generalisaties van Lift</h5>
<table id="informatiemodel_imibro_conceptueel_domein_overige_constructies_objecttype_lift_generalisatie_installatie" data-md-element="69436da9-9897-4b0f-a3f9-1971c23f31da" data-md-kind="Generalisatie" style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#Lift.generalisatie-Installatie</td>
</tr>
<tr data-md-field="subtype">
<th>Subtype</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_overige_constructies_objecttype_lift" data-md-ref="592f8630-437d-4e97-bd91-f76dc0a7fde1">Lift</a>
</td>
</tr>
<tr data-md-field="supertype">
<th>Supertype</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_overige_constructies_objecttype_installatie" data-md-ref="8dac3644-237d-4d3a-9058-427252e6edc5">Installatie</a>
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
<h5>Overzicht relaties van Lift</h5>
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
Lift <a class="link" href="#informatiemodel_imibro_conceptueel_domein_overige_constructies_objecttype_lift_generalisatie_installatie" data-md-ref="69436da9-9897-4b0f-a3f9-1971c23f31da">is specialisatie van</a>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_overige_constructies_objecttype_installatie" data-md-ref="8dac3644-237d-4d3a-9058-427252e6edc5">Installatie</a>
</td>
<td>
Constructie die een technisch samenhangend systeem betreft dat een bepaald doel dient.</td>
</tr>
</tbody>
</table>
</section>

</section>

<section id="informatiemodel_imibro_conceptueel_domein_overige_constructies_objecttype_oplaadpunt" data-md-element="405776be-f2f7-460a-a59f-863952f960c0" data-md-kind="Objecttype">
<h3>Oplaadpunt</h3>

<table style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#Oplaadpunt</td>
</tr>
<tr data-md-field="naam">
<th>Naam</th>
<td>Oplaadpunt</td>
</tr>
<tr data-md-field="herkomst" data-md-detail>
<th>Herkomst</th>
<td>EMSO</td>
</tr>
<tr data-md-field="definitie" data-md-definition>
<th>Definitie</th>
<td>Systeem voor opladen van elektrische auto&#39;s.</td>
</tr>
<tr data-md-field="herkomstDefinitie" data-md-detail>
<th>Herkomst definitie</th>
<td>EMSO</td>
</tr>
<tr data-md-field="begrip">
<th>Begrip</th>
<td>
<a href="https://definities.geostandaarden.nl/ibro/id/begrip/oplaadpunt">https://definities.geostandaarden.nl/ibro/id/begrip/oplaadpunt</a></td>
</tr>
<tr data-md-field="datumOpname" data-md-detail>
<th>Datum opname</th>
<td>2025-06-30</td>
</tr>
<tbody>
</tbody>
</table>

<section class="notoc">
<h5>Details generalisaties van Oplaadpunt</h5>
<table id="informatiemodel_imibro_conceptueel_domein_overige_constructies_objecttype_oplaadpunt_generalisatie_installatie" data-md-element="e5662b98-eabd-42de-a7aa-173574f3399c" data-md-kind="Generalisatie" style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#Oplaadpunt.generalisatie-Installatie</td>
</tr>
<tr data-md-field="subtype">
<th>Subtype</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_overige_constructies_objecttype_oplaadpunt" data-md-ref="405776be-f2f7-460a-a59f-863952f960c0">Oplaadpunt</a>
</td>
</tr>
<tr data-md-field="supertype">
<th>Supertype</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_overige_constructies_objecttype_installatie" data-md-ref="8dac3644-237d-4d3a-9058-427252e6edc5">Installatie</a>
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
<h5>Overzicht relaties van Oplaadpunt</h5>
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
Oplaadpunt <a class="link" href="#informatiemodel_imibro_conceptueel_domein_overige_constructies_objecttype_oplaadpunt_generalisatie_installatie" data-md-ref="e5662b98-eabd-42de-a7aa-173574f3399c">is specialisatie van</a>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_overige_constructies_objecttype_installatie" data-md-ref="8dac3644-237d-4d3a-9058-427252e6edc5">Installatie</a>
</td>
<td>
Constructie die een technisch samenhangend systeem betreft dat een bepaald doel dient.</td>
</tr>
</tbody>
</table>
</section>

</section>

<section id="informatiemodel_imibro_conceptueel_domein_overige_constructies_objecttype_pomp" data-md-element="a15ab630-f75f-41d3-ba5b-1217d2287f13" data-md-kind="Objecttype">
<h3>Pomp</h3>

<table style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#Pomp</td>
</tr>
<tr data-md-field="naam">
<th>Naam</th>
<td>Pomp</td>
</tr>
<tr data-md-field="herkomst" data-md-detail>
<th>Herkomst</th>
<td>EMSO</td>
</tr>
<tr data-md-field="definitie" data-md-definition>
<th>Definitie</th>
<td>Technische inrichting om vloeistoffen en/of gassen te verplaatsen.</td>
</tr>
<tr data-md-field="herkomstDefinitie" data-md-detail>
<th>Herkomst definitie</th>
<td>EMSO</td>
</tr>
<tr data-md-field="toelichting">
<th>Toelichting</th>
<td>Als het een werkende pomp is, wordt deze als Pomp opgenomen; in andere gevallen (bv historische, niet-werkende pomp) als straatmeubilair zijnde kunstobject.</td>
</tr>
<tr data-md-field="begrip">
<th>Begrip</th>
<td>
<a href="https://definities.geostandaarden.nl/ibro/id/begrip/pomp">https://definities.geostandaarden.nl/ibro/id/begrip/pomp</a></td>
</tr>
<tr data-md-field="datumOpname" data-md-detail>
<th>Datum opname</th>
<td>2025-06-30</td>
</tr>
<tbody>
</tbody>
</table>

<section class="notoc">
<h5>Details generalisaties van Pomp</h5>
<table id="informatiemodel_imibro_conceptueel_domein_overige_constructies_objecttype_pomp_generalisatie_installatie" data-md-element="8ee5a093-bccd-4440-8043-876a068d93c3" data-md-kind="Generalisatie" style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#Pomp.generalisatie-Installatie</td>
</tr>
<tr data-md-field="subtype">
<th>Subtype</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_overige_constructies_objecttype_pomp" data-md-ref="a15ab630-f75f-41d3-ba5b-1217d2287f13">Pomp</a>
</td>
</tr>
<tr data-md-field="supertype">
<th>Supertype</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_overige_constructies_objecttype_installatie" data-md-ref="8dac3644-237d-4d3a-9058-427252e6edc5">Installatie</a>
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
<h5>Overzicht relaties van Pomp</h5>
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
Pomp <a class="link" href="#informatiemodel_imibro_conceptueel_domein_overige_constructies_objecttype_pomp_generalisatie_installatie" data-md-ref="8ee5a093-bccd-4440-8043-876a068d93c3">is specialisatie van</a>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_overige_constructies_objecttype_installatie" data-md-ref="8dac3644-237d-4d3a-9058-427252e6edc5">Installatie</a>
</td>
<td>
Constructie die een technisch samenhangend systeem betreft dat een bepaald doel dient.</td>
</tr>
</tbody>
</table>
</section>

</section>

<section id="informatiemodel_imibro_conceptueel_domein_overige_constructies_objecttype_sirene" data-md-element="989bfe84-675c-405f-bd41-5817bbb92494" data-md-kind="Objecttype">
<h3>Sirene</h3>

<table style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#Sirene</td>
</tr>
<tr data-md-field="naam">
<th>Naam</th>
<td>Sirene</td>
</tr>
<tr data-md-field="herkomst" data-md-detail>
<th>Herkomst</th>
<td>EMSO</td>
</tr>
<tr data-md-field="definitie" data-md-definition>
<th>Definitie</th>
<td>Installatie welke geluiden van variabele toonhoogte kan voortbrengen om de bevolking te waarschuwen voor gevaarlijke situaties.</td>
</tr>
<tr data-md-field="herkomstDefinitie" data-md-detail>
<th>Herkomst definitie</th>
<td>EMSO</td>
</tr>
<tr data-md-field="begrip">
<th>Begrip</th>
<td>
<a href="https://definities.geostandaarden.nl/ibro/id/begrip/sirene">https://definities.geostandaarden.nl/ibro/id/begrip/sirene</a></td>
</tr>
<tr data-md-field="datumOpname" data-md-detail>
<th>Datum opname</th>
<td>2025-06-30</td>
</tr>
<tbody>
</tbody>
</table>

<section class="notoc">
<h5>Details generalisaties van Sirene</h5>
<table id="informatiemodel_imibro_conceptueel_domein_overige_constructies_objecttype_sirene_generalisatie_installatie" data-md-element="b1c533d6-8baf-4588-a8db-0b1248541501" data-md-kind="Generalisatie" style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#Sirene.generalisatie-Installatie</td>
</tr>
<tr data-md-field="subtype">
<th>Subtype</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_overige_constructies_objecttype_sirene" data-md-ref="989bfe84-675c-405f-bd41-5817bbb92494">Sirene</a>
</td>
</tr>
<tr data-md-field="supertype">
<th>Supertype</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_overige_constructies_objecttype_installatie" data-md-ref="8dac3644-237d-4d3a-9058-427252e6edc5">Installatie</a>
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
<h5>Overzicht relaties van Sirene</h5>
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
Sirene <a class="link" href="#informatiemodel_imibro_conceptueel_domein_overige_constructies_objecttype_sirene_generalisatie_installatie" data-md-ref="b1c533d6-8baf-4588-a8db-0b1248541501">is specialisatie van</a>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_overige_constructies_objecttype_installatie" data-md-ref="8dac3644-237d-4d3a-9058-427252e6edc5">Installatie</a>
</td>
<td>
Constructie die een technisch samenhangend systeem betreft dat een bepaald doel dient.</td>
</tr>
</tbody>
</table>
</section>

</section>

<section id="informatiemodel_imibro_conceptueel_domein_overige_constructies_objecttype_transformator" data-md-element="86975235-f1da-44a5-a203-7a0b6c85405c" data-md-kind="Objecttype">
<h3>Transformator</h3>

<table style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#Transformator</td>
</tr>
<tr data-md-field="naam">
<th>Naam</th>
<td>Transformator</td>
</tr>
<tr data-md-field="herkomst" data-md-detail>
<th>Herkomst</th>
<td>IMIBRO</td>
</tr>
<tr data-md-field="definitie" data-md-definition>
<th>Definitie</th>
<td>Installatie voor het transformeren van elektrische wisselspanning van hoge naar lage spanning en andersom.</td>
</tr>
<tr data-md-field="herkomstDefinitie" data-md-detail>
<th>Herkomst definitie</th>
<td>IMBOR</td>
</tr>
<tr data-md-field="begrip">
<th>Begrip</th>
<td>
<a href="https://definities.geostandaarden.nl/ibro/id/begrip/transformator">https://definities.geostandaarden.nl/ibro/id/begrip/transformator</a></td>
</tr>
<tr data-md-field="datumOpname" data-md-detail>
<th>Datum opname</th>
<td>2025-06-30</td>
</tr>
<tbody>
</tbody>
</table>

<section class="notoc">
<h5>Details generalisaties van Transformator</h5>
<table id="informatiemodel_imibro_conceptueel_domein_overige_constructies_objecttype_transformator_generalisatie_installatie" data-md-element="7e785c9b-4029-4bdf-9177-ba49e1c4309d" data-md-kind="Generalisatie" style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#Transformator.generalisatie-Installatie</td>
</tr>
<tr data-md-field="subtype">
<th>Subtype</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_overige_constructies_objecttype_transformator" data-md-ref="86975235-f1da-44a5-a203-7a0b6c85405c">Transformator</a>
</td>
</tr>
<tr data-md-field="supertype">
<th>Supertype</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_overige_constructies_objecttype_installatie" data-md-ref="8dac3644-237d-4d3a-9058-427252e6edc5">Installatie</a>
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
<h5>Overzicht relaties van Transformator</h5>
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
Transformator <a class="link" href="#informatiemodel_imibro_conceptueel_domein_overige_constructies_objecttype_transformator_generalisatie_installatie" data-md-ref="7e785c9b-4029-4bdf-9177-ba49e1c4309d">is specialisatie van</a>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_overige_constructies_objecttype_installatie" data-md-ref="8dac3644-237d-4d3a-9058-427252e6edc5">Installatie</a>
</td>
<td>
Constructie die een technisch samenhangend systeem betreft dat een bepaald doel dient.</td>
</tr>
</tbody>
</table>
</section>

</section>

<section id="informatiemodel_imibro_conceptueel_domein_overige_constructies_objecttype_verlichtingsarmatuur" data-md-element="f6e666b9-d41c-491a-8ae5-8e5f88caad92" data-md-kind="Objecttype">
<h3>Verlichtingsarmatuur</h3>

<table style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#Verlichtingsarmatuur</td>
</tr>
<tr data-md-field="naam">
<th>Naam</th>
<td>Verlichtingsarmatuur</td>
</tr>
<tr data-md-field="herkomst" data-md-detail>
<th>Herkomst</th>
<td>EMSO</td>
</tr>
<tr data-md-field="definitie" data-md-definition>
<th>Definitie</th>
<td>Installatie bedoeld voor verlichten van de openbare ruimte.</td>
</tr>
<tr data-md-field="herkomstDefinitie" data-md-detail>
<th>Herkomst definitie</th>
<td>EMSO</td>
</tr>
<tr data-md-field="begrip">
<th>Begrip</th>
<td>
<a href="https://definities.geostandaarden.nl/ibro/id/begrip/verlichtingsarmatuur">https://definities.geostandaarden.nl/ibro/id/begrip/verlichtingsarmatuur</a></td>
</tr>
<tr data-md-field="datumOpname" data-md-detail>
<th>Datum opname</th>
<td>2025-06-30</td>
</tr>
<tbody>
</tbody>
</table>

<section class="notoc">
<h5>Details generalisaties van Verlichtingsarmatuur</h5>
<table id="informatiemodel_imibro_conceptueel_domein_overige_constructies_objecttype_verlichtingsarmatuur_generalisatie_installatie" data-md-element="53493fcc-0064-4cd2-8008-4d159ab5bf16" data-md-kind="Generalisatie" style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#Verlichtingsarmatuur.generalisatie-Installatie</td>
</tr>
<tr data-md-field="subtype">
<th>Subtype</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_overige_constructies_objecttype_verlichtingsarmatuur" data-md-ref="f6e666b9-d41c-491a-8ae5-8e5f88caad92">Verlichtingsarmatuur</a>
</td>
</tr>
<tr data-md-field="supertype">
<th>Supertype</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_overige_constructies_objecttype_installatie" data-md-ref="8dac3644-237d-4d3a-9058-427252e6edc5">Installatie</a>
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
<h5>Overzicht relaties van Verlichtingsarmatuur</h5>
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
Verlichtingsarmatuur <a class="link" href="#informatiemodel_imibro_conceptueel_domein_overige_constructies_objecttype_verlichtingsarmatuur_generalisatie_installatie" data-md-ref="53493fcc-0064-4cd2-8008-4d159ab5bf16">is specialisatie van</a>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_overige_constructies_objecttype_installatie" data-md-ref="8dac3644-237d-4d3a-9058-427252e6edc5">Installatie</a>
</td>
<td>
Constructie die een technisch samenhangend systeem betreft dat een bepaald doel dient.</td>
</tr>
</tbody>
</table>
</section>

</section>

<section id="informatiemodel_imibro_conceptueel_domein_overige_constructies_objecttype_windturbine" data-md-element="4afb45f2-8e85-49da-8fed-8cb56185bca5" data-md-kind="Objecttype">
<h3>Windturbine</h3>

<table style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#Windturbine</td>
</tr>
<tr data-md-field="naam">
<th>Naam</th>
<td>Windturbine</td>
</tr>
<tr data-md-field="herkomst" data-md-detail>
<th>Herkomst</th>
<td>EMSO</td>
</tr>
<tr data-md-field="definitie" data-md-definition>
<th>Definitie</th>
<td>Turbine waarin winddruk omgezet wordt in mechanische energie.</td>
</tr>
<tr data-md-field="herkomstDefinitie" data-md-detail>
<th>Herkomst definitie</th>
<td>EMSO</td>
</tr>
<tr data-md-field="begrip">
<th>Begrip</th>
<td>
<a href="https://definities.geostandaarden.nl/ibro/id/begrip/windturbine">https://definities.geostandaarden.nl/ibro/id/begrip/windturbine</a></td>
</tr>
<tr data-md-field="datumOpname" data-md-detail>
<th>Datum opname</th>
<td>2025-06-30</td>
</tr>
<tbody>
</tbody>
</table>

<section class="notoc">
<h5>Details generalisaties van Windturbine</h5>
<table id="informatiemodel_imibro_conceptueel_domein_overige_constructies_objecttype_windturbine_generalisatie_installatie" data-md-element="3aa05603-b0d1-494f-9687-f05cd0d3d48f" data-md-kind="Generalisatie" style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#Windturbine.generalisatie-Installatie</td>
</tr>
<tr data-md-field="subtype">
<th>Subtype</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_overige_constructies_objecttype_windturbine" data-md-ref="4afb45f2-8e85-49da-8fed-8cb56185bca5">Windturbine</a>
</td>
</tr>
<tr data-md-field="supertype">
<th>Supertype</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_overige_constructies_objecttype_installatie" data-md-ref="8dac3644-237d-4d3a-9058-427252e6edc5">Installatie</a>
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
<h5>Overzicht relaties van Windturbine</h5>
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
Windturbine <a class="link" href="#informatiemodel_imibro_conceptueel_domein_overige_constructies_objecttype_windturbine_generalisatie_installatie" data-md-ref="3aa05603-b0d1-494f-9687-f05cd0d3d48f">is specialisatie van</a>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_overige_constructies_objecttype_installatie" data-md-ref="8dac3644-237d-4d3a-9058-427252e6edc5">Installatie</a>
</td>
<td>
Constructie die een technisch samenhangend systeem betreft dat een bepaald doel dient.</td>
</tr>
</tbody>
</table>
</section>

</section>

<section id="informatiemodel_imibro_conceptueel_domein_overige_constructies_objecttype_zonnepanelen" data-md-element="db5cf385-a193-4e99-82e7-a81dee92094f" data-md-kind="Objecttype">
<h3>Zonnepanelen</h3>

<table style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#Zonnepanelen</td>
</tr>
<tr data-md-field="naam">
<th>Naam</th>
<td>Zonnepanelen</td>
</tr>
<tr data-md-field="herkomst" data-md-detail>
<th>Herkomst</th>
<td>EMSO</td>
</tr>
<tr data-md-field="definitie" data-md-definition>
<th>Definitie</th>
<td>Installatie om zonne-energie om te zetten in energie.</td>
</tr>
<tr data-md-field="herkomstDefinitie" data-md-detail>
<th>Herkomst definitie</th>
<td>EMSO</td>
</tr>
<tr data-md-field="begrip">
<th>Begrip</th>
<td>
<a href="https://definities.geostandaarden.nl/ibro/id/begrip/zonnepanelen">https://definities.geostandaarden.nl/ibro/id/begrip/zonnepanelen</a></td>
</tr>
<tr data-md-field="datumOpname" data-md-detail>
<th>Datum opname</th>
<td>2025-06-30</td>
</tr>
<tbody>
</tbody>
</table>

<section class="notoc">
<h5>Details generalisaties van Zonnepanelen</h5>
<table id="informatiemodel_imibro_conceptueel_domein_overige_constructies_objecttype_zonnepanelen_generalisatie_installatie" data-md-element="b07d735d-924f-4d61-bf00-385a6976c97b" data-md-kind="Generalisatie" style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#Zonnepanelen.generalisatie-Installatie</td>
</tr>
<tr data-md-field="subtype">
<th>Subtype</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_overige_constructies_objecttype_zonnepanelen" data-md-ref="db5cf385-a193-4e99-82e7-a81dee92094f">Zonnepanelen</a>
</td>
</tr>
<tr data-md-field="supertype">
<th>Supertype</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_overige_constructies_objecttype_installatie" data-md-ref="8dac3644-237d-4d3a-9058-427252e6edc5">Installatie</a>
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
<h5>Overzicht relaties van Zonnepanelen</h5>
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
Zonnepanelen <a class="link" href="#informatiemodel_imibro_conceptueel_domein_overige_constructies_objecttype_zonnepanelen_generalisatie_installatie" data-md-ref="b07d735d-924f-4d61-bf00-385a6976c97b">is specialisatie van</a>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_overige_constructies_objecttype_installatie" data-md-ref="8dac3644-237d-4d3a-9058-427252e6edc5">Installatie</a>
</td>
<td>
Constructie die een technisch samenhangend systeem betreft dat een bepaald doel dient.</td>
</tr>
</tbody>
</table>
</section>

</section>
</section>
