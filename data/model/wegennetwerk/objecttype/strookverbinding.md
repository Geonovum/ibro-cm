<section id="informatiemodel_imibro_conceptueel_domein_wegennetwerk_objecttype_strookverbinding" data-md-element="4e26bf16-2506-4e05-b2d7-70c3861f32f5" data-md-kind="Objecttype">
<h2>Strookverbinding</h2>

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
<h3>Bufferstrook</h3>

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
<h3>Busstrook</h3>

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
<h3>Fietsstrook</h3>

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
<h3>Fietssuggestiestrook</h3>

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
<h3>Invoegstrook</h3>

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
<h3>Klimstrook</h3>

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
<h3>Opstelstrook</h3>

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
<h3>OpstelstrookLinksaf</h3>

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
<h3>OpstelstrookOpgeblazenFietsopstelstrook</h3>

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
<h3>OpstelstrookRechtdoor</h3>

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
<h3>OpstelstrookRechtdoorOfLinksaf</h3>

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
<h3>OpstelstrookRechtdoorOfRechtsaf</h3>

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
<h3>OpstelstrookRechtsaf</h3>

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
<h3>Passeerstrook</h3>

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
<h3>Plusstrook</h3>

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
<h3>Redresseerstrook</h3>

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
<h3>Rijstrook</h3>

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
<h3>Spitsstrook</h3>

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
<h3>Uitvoegstrook</h3>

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
<h3>Vluchtstrook</h3>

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
<h3>Voetgangersstrook</h3>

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
<h3>Vrachtwagenstrook</h3>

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
<h3>Weefstrook</h3>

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
<h3>Wisselstrook</h3>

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
