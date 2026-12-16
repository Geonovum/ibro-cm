<h2 id="informatiemodel_imibro_conceptueel_domein_overige_constructies" data-md-element="f3f591d1-4044-48ad-968b-90536d2ca3fe" data-md-kind="Domein">Domein Overige constructies</h2>

<figure data-md-diagram="49a672f0-aaf3-400f-8e71-9c0530bbaa63">
<div data-include="data/model/overige-constructies/package-view.svg" data-include-format="html"><img src="data/model/overige-constructies/package-view.png" alt="Domein Overige constructies" loading="lazy"></div>
<figcaption>Domein Overige constructies</figcaption>
</figure>

### Objecttypen

<section id="informatiemodel_imibro_conceptueel_domein_overige_constructies_objecttype_afvalcontainer" data-md-element="252ce576-3e5d-4171-a59a-084994c7d7fc" data-md-kind="Objecttype">
<h4>Afvalcontainer</h4>

<table style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#Afvalcontainer</td>
</tr>
<tr data-md-field="naam">
<th>Naam</th>
<td>Afvalcontainer</td>
</tr>
<tr data-md-field="herkomst" data-md-detail>
<th>Herkomst</th>
<td>EMSO</td>
</tr>
<tr data-md-field="definitie" data-md-definition>
<th>Definitie</th>
<td>Constructie met een permanent karakter voor het inzamelen van afval.</td>
</tr>
<tr data-md-field="herkomstDefinitie" data-md-detail>
<th>Herkomst definitie</th>
<td>Gebaseerd op IMGeo 2.2</td>
</tr>
<tr data-md-field="begrip">
<th>Begrip</th>
<td>
<a href="https://definities.geostandaarden.nl/ibro/id/begrip/afvalcontainer">https://definities.geostandaarden.nl/ibro/id/begrip/afvalcontainer</a></td>
</tr>
<tr data-md-field="populatie">
<th>Populatie</th>
<td>Het betreft hier een subset van de bestaande populatie bak zoals deze is opgenomen in de basisregistratie grootschalige topografie.</td>
</tr>
<tr data-md-field="datumOpname" data-md-detail>
<th>Datum opname</th>
<td>2025-06-30</td>
</tr>
<tbody>
</tbody>
</table>

<section class="notoc">
<h5>Details generalisaties van Afvalcontainer</h5>
<table id="informatiemodel_imibro_conceptueel_domein_overige_constructies_objecttype_afvalcontainer_generalisatie_constructie" data-md-element="d77d0926-f997-43a4-979c-f0b03425b19f" data-md-kind="Generalisatie" style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#Afvalcontainer.generalisatie-Constructie</td>
</tr>
<tr data-md-field="subtype">
<th>Subtype</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_overige_constructies_objecttype_afvalcontainer" data-md-ref="252ce576-3e5d-4171-a59a-084994c7d7fc">Afvalcontainer</a>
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
<h5>Overzicht relaties van Afvalcontainer</h5>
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
Afvalcontainer <a class="link" href="#informatiemodel_imibro_conceptueel_domein_overige_constructies_objecttype_afvalcontainer_generalisatie_constructie" data-md-ref="d77d0926-f997-43a4-979c-f0b03425b19f">is specialisatie van</a>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_kern_objecttype_constructie" data-md-ref="e7452541-acc2-4cf3-8663-7e7ec3c5a050">Constructie</a>
</td>
<td>
Gebouwd object dat direct of indirect met de bodem is verbonden en bedoeld is om ter plaatse te functioneren.</td>
</tr>
</tbody>
</table>
</section>

</section>

<section id="informatiemodel_imibro_conceptueel_domein_overige_constructies_objecttype_dok" data-md-element="d611fed1-3df2-4d1e-83ac-2b12786ebc54" data-md-kind="Objecttype">
<h4>Dok</h4>

<table style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#Dok</td>
</tr>
<tr data-md-field="naam">
<th>Naam</th>
<td>Dok</td>
</tr>
<tr data-md-field="herkomst" data-md-detail>
<th>Herkomst</th>
<td>EMSO</td>
</tr>
<tr data-md-field="definitie" data-md-definition>
<th>Definitie</th>
<td>Constructie bedoeld om schepen uit het water te halen en vervolgens weer in het water te laten.</td>
</tr>
<tr data-md-field="herkomstDefinitie" data-md-detail>
<th>Herkomst definitie</th>
<td>EMSO</td>
</tr>
<tr data-md-field="begrip">
<th>Begrip</th>
<td>
<a href="https://definities.geostandaarden.nl/ibro/id/begrip/dok">https://definities.geostandaarden.nl/ibro/id/begrip/dok</a></td>
</tr>
<tr data-md-field="populatie">
<th>Populatie</th>
<td>Het betreft hier deels de bestaande populatie overig bouwwerk type bassin zoals deze is opgenomen in de basisregistratie grootschalige topografie.</td>
</tr>
<tr data-md-field="datumOpname" data-md-detail>
<th>Datum opname</th>
<td>2025-06-30</td>
</tr>
<tbody>
</tbody>
</table>

<section class="notoc">
<h5>Details generalisaties van Dok</h5>
<table id="informatiemodel_imibro_conceptueel_domein_overige_constructies_objecttype_dok_generalisatie_constructie" data-md-element="0d6aae35-504b-4245-a632-177612a7603d" data-md-kind="Generalisatie" style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#Dok.generalisatie-Constructie</td>
</tr>
<tr data-md-field="subtype">
<th>Subtype</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_overige_constructies_objecttype_dok" data-md-ref="d611fed1-3df2-4d1e-83ac-2b12786ebc54">Dok</a>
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
<h5>Overzicht relaties van Dok</h5>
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
Dok <a class="link" href="#informatiemodel_imibro_conceptueel_domein_overige_constructies_objecttype_dok_generalisatie_constructie" data-md-ref="0d6aae35-504b-4245-a632-177612a7603d">is specialisatie van</a>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_kern_objecttype_constructie" data-md-ref="e7452541-acc2-4cf3-8663-7e7ec3c5a050">Constructie</a>
</td>
<td>
Gebouwd object dat direct of indirect met de bodem is verbonden en bedoeld is om ter plaatse te functioneren.</td>
</tr>
</tbody>
</table>
</section>

</section>

<section id="informatiemodel_imibro_conceptueel_domein_overige_constructies_objecttype_erfconstructie" data-md-element="6a5ac20d-6456-4e8b-88e0-509d6e1b5658" data-md-kind="Objecttype">
<h4>Erfconstructie</h4>

<table style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#Erfconstructie</td>
</tr>
<tr data-md-field="naam">
<th>Naam</th>
<td>Erfconstructie</td>
</tr>
<tr data-md-field="herkomst" data-md-detail>
<th>Herkomst</th>
<td>IMIBRO</td>
</tr>
<tr data-md-field="definitie" data-md-definition>
<th>Definitie</th>
<td>Een met de aarde verbonden duurzaam en vrijstaand bouwwerk (op het achtererf), waarvan de grondoppervlakte op basis van de maaiveld geometrie kleiner is dan 5 m².</td>
</tr>
<tr data-md-field="herkomstDefinitie" data-md-detail>
<th>Herkomst definitie</th>
<td>IMIBRO</td>
</tr>
<tr data-md-field="begrip">
<th>Begrip</th>
<td>
<a href="https://definities.geostandaarden.nl/ibro/id/begrip/erfconstructie">https://definities.geostandaarden.nl/ibro/id/begrip/erfconstructie</a></td>
</tr>
<tr data-md-field="populatie">
<th>Populatie</th>
<td>Dit betreft deels een nieuw begrip en is bedoeld voor vereenvoudigen van het bijhoudingsproces. Is onderdeel van NEN3610 Constructies en een uitbreiding op EMSO Overige constructies. Het betreft deels de overige bouwwerken (type schuur) in de BGT.</td>
</tr>
<tr data-md-field="datumOpname" data-md-detail>
<th>Datum opname</th>
<td>2025-06-30</td>
</tr>
<tbody>
</tbody>
</table>

<section class="notoc">
<h5>Details generalisaties van Erfconstructie</h5>
<table id="informatiemodel_imibro_conceptueel_domein_overige_constructies_objecttype_erfconstructie_generalisatie_constructie" data-md-element="44ec09da-4346-456c-97dd-85944a29a2d0" data-md-kind="Generalisatie" style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#Erfconstructie.generalisatie-Constructie</td>
</tr>
<tr data-md-field="subtype">
<th>Subtype</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_overige_constructies_objecttype_erfconstructie" data-md-ref="6a5ac20d-6456-4e8b-88e0-509d6e1b5658">Erfconstructie</a>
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
<h5>Overzicht attribuutsoorten van Erfconstructie</h5>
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
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_overige_constructies_objecttype_erfconstructie_attribuutsoort_naam" data-md-ref="b616c5b6-07d2-4139-91b5-25ac2193252c">naam</a>
</td>
<td>
Breed geaccepteerde benaming van een erfconstructie zoals deze door de eigenaar is toegekend of zoals deze in de volksmond bekend staat.</td>
<td>
<a class="external-link" href="https://docs.geostandaarden.nl/mim/mim/#primitief-datatype-1"> CharacterString</a>
</td>
<td>
0..1</td>
</tr>
</tbody>
</table>
</section>

<section class="notoc">
<h5>Overzicht relaties van Erfconstructie</h5>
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
Erfconstructie <a class="link" href="#informatiemodel_imibro_conceptueel_domein_overige_constructies_objecttype_erfconstructie_generalisatie_constructie" data-md-ref="44ec09da-4346-456c-97dd-85944a29a2d0">is specialisatie van</a>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_kern_objecttype_constructie" data-md-ref="e7452541-acc2-4cf3-8663-7e7ec3c5a050">Constructie</a>
</td>
<td>
Gebouwd object dat direct of indirect met de bodem is verbonden en bedoeld is om ter plaatse te functioneren.</td>
</tr>
</tbody>
</table>
</section>

<section class="notoc">
<h5>Details attribuutsoorten van Erfconstructie</h5>
<section class="notoc" id="informatiemodel_imibro_conceptueel_domein_overige_constructies_objecttype_erfconstructie_attribuutsoort_naam" data-md-element="b616c5b6-07d2-4139-91b5-25ac2193252c" data-md-kind="Attribuutsoort">
<h6>naam</h6>
<p><strong>Attribuutsoort naam van <a class="link" href="#informatiemodel_imibro_conceptueel_domein_overige_constructies_objecttype_erfconstructie" data-md-ref="6a5ac20d-6456-4e8b-88e0-509d6e1b5658">Erfconstructie</a></strong></p><table style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#naam</td>
</tr>
<tr data-md-field="naam">
<th>Naam</th>
<td>naam</td>
</tr>
<tr data-md-field="herkomst" data-md-detail>
<th>Herkomst</th>
<td>EMSO</td>
</tr>
<tr data-md-field="definitie" data-md-definition>
<th>Definitie</th>
<td>Breed geaccepteerde benaming van een erfconstructie zoals deze door de eigenaar is toegekend of zoals deze in de volksmond bekend staat.</td>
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

<section id="informatiemodel_imibro_conceptueel_domein_overige_constructies_objecttype_geleideconstructie" data-md-element="478e7c34-5ca7-4f1c-93ec-0138c943c82f" data-md-kind="Objecttype">
<h4>Geleideconstructie</h4>

<table style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#Geleideconstructie</td>
</tr>
<tr data-md-field="naam">
<th>Naam</th>
<td>Geleideconstructie</td>
</tr>
<tr data-md-field="herkomst" data-md-detail>
<th>Herkomst</th>
<td>EMSO</td>
</tr>
<tr data-md-field="definitie" data-md-definition>
<th>Definitie</th>
<td>Constructie bedoeld voor de fysieke (be-)geleiding van voer- of vaartuigen.</td>
</tr>
<tr data-md-field="herkomstDefinitie" data-md-detail>
<th>Herkomst definitie</th>
<td>EMSO</td>
</tr>
<tr data-md-field="toelichting">
<th>Toelichting</th>
<td>Het IBRO-begrip geleideconstructie omvat meer dan het gelijknamige BGT/IMGeo objecttype weginrichtingselement; geleideconstructie.</td>
</tr>
<tr data-md-field="begrip">
<th>Begrip</th>
<td>
<a href="https://definities.geostandaarden.nl/ibro/id/begrip/geleideconstructie">https://definities.geostandaarden.nl/ibro/id/begrip/geleideconstructie</a></td>
</tr>
<tr data-md-field="datumOpname" data-md-detail>
<th>Datum opname</th>
<td>2025-06-30</td>
</tr>
<tbody>
</tbody>
</table>

<section class="notoc">
<h5>Details generalisaties van Geleideconstructie</h5>
<table id="informatiemodel_imibro_conceptueel_domein_overige_constructies_objecttype_geleideconstructie_generalisatie_constructie" data-md-element="cd067696-111b-4232-8fe3-e3e3c2bde5f2" data-md-kind="Generalisatie" style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#Geleideconstructie.generalisatie-Constructie</td>
</tr>
<tr data-md-field="subtype">
<th>Subtype</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_overige_constructies_objecttype_geleideconstructie" data-md-ref="478e7c34-5ca7-4f1c-93ec-0138c943c82f">Geleideconstructie</a>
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
<h5>Overzicht relaties van Geleideconstructie</h5>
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
Geleideconstructie <a class="link" href="#informatiemodel_imibro_conceptueel_domein_overige_constructies_objecttype_geleideconstructie_generalisatie_constructie" data-md-ref="cd067696-111b-4232-8fe3-e3e3c2bde5f2">is specialisatie van</a>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_kern_objecttype_constructie" data-md-ref="e7452541-acc2-4cf3-8663-7e7ec3c5a050">Constructie</a>
</td>
<td>
Gebouwd object dat direct of indirect met de bodem is verbonden en bedoeld is om ter plaatse te functioneren.</td>
</tr>
</tbody>
</table>
</section>

</section>

<section id="informatiemodel_imibro_conceptueel_domein_overige_constructies_objecttype_installatie" data-md-element="8dac3644-237d-4d3a-9058-427252e6edc5" data-md-kind="Objecttype">
<h4>Installatie</h4>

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
<h5>Kast</h5>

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
<h5>Lift</h5>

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
<h5>Oplaadpunt</h5>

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
<h5>Pomp</h5>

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
<h5>Sirene</h5>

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
<h5>Transformator</h5>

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
<h5>Verlichtingsarmatuur</h5>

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
<h5>Windturbine</h5>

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
<h5>Zonnepanelen</h5>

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

<section id="informatiemodel_imibro_conceptueel_domein_overige_constructies_objecttype_mast" data-md-element="1a0c185a-8934-44d9-828d-d7e68e7b6ade" data-md-kind="Objecttype">
<h4>Mast</h4>

<table style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#Mast</td>
</tr>
<tr data-md-field="naam">
<th>Naam</th>
<td>Mast</td>
</tr>
<tr data-md-field="herkomst" data-md-detail>
<th>Herkomst</th>
<td>EMSO</td>
</tr>
<tr data-md-field="definitie" data-md-definition>
<th>Definitie</th>
<td>Hoge draagconstructie voor een installatie of het transport van energie en elektromagnetische straling.</td>
</tr>
<tr data-md-field="herkomstDefinitie" data-md-detail>
<th>Herkomst definitie</th>
<td>EMSO</td>
</tr>
<tr data-md-field="begrip">
<th>Begrip</th>
<td>
<a href="https://definities.geostandaarden.nl/ibro/id/begrip/mast">https://definities.geostandaarden.nl/ibro/id/begrip/mast</a></td>
</tr>
<tr data-md-field="populatie">
<th>Populatie</th>
<td>Het betreft hier een samenvoeging van een subset van de bestaande populaties overig bouwwerk, kunstwerkdeel en mast zoals deze zijn opgenomen in de basisregistratie grootschalige topografie.</td>
</tr>
<tr data-md-field="datumOpname" data-md-detail>
<th>Datum opname</th>
<td>2025-06-30</td>
</tr>
<tbody>
</tbody>
</table>

<section class="notoc">
<h5>Details generalisaties van Mast</h5>
<table id="informatiemodel_imibro_conceptueel_domein_overige_constructies_objecttype_mast_generalisatie_constructie" data-md-element="0d2ac73d-fa3b-40d7-b829-745e80bb1768" data-md-kind="Generalisatie" style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#Mast.generalisatie-Constructie</td>
</tr>
<tr data-md-field="subtype">
<th>Subtype</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_overige_constructies_objecttype_mast" data-md-ref="1a0c185a-8934-44d9-828d-d7e68e7b6ade">Mast</a>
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
<h5>Overzicht attribuutsoorten van Mast</h5>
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
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_overige_constructies_objecttype_mast_attribuutsoort_indicatie_open_mast" data-md-ref="a1b7310c-da75-4a70-8fbd-b3627d40a9ca">indicatieOpenMast</a>
</td>
<td>
Geeft aan of een mast al dan niet open is.</td>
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
<h5>Overzicht relaties van Mast</h5>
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
Mast <a class="link" href="#informatiemodel_imibro_conceptueel_domein_overige_constructies_objecttype_mast_generalisatie_constructie" data-md-ref="0d2ac73d-fa3b-40d7-b829-745e80bb1768">is specialisatie van</a>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_kern_objecttype_constructie" data-md-ref="e7452541-acc2-4cf3-8663-7e7ec3c5a050">Constructie</a>
</td>
<td>
Gebouwd object dat direct of indirect met de bodem is verbonden en bedoeld is om ter plaatse te functioneren.</td>
</tr>
</tbody>
</table>
</section>

<section class="notoc">
<h5>Details attribuutsoorten van Mast</h5>
<section class="notoc" id="informatiemodel_imibro_conceptueel_domein_overige_constructies_objecttype_mast_attribuutsoort_indicatie_open_mast" data-md-element="a1b7310c-da75-4a70-8fbd-b3627d40a9ca" data-md-kind="Attribuutsoort">
<h6>indicatieOpenMast</h6>
<p><strong>Attribuutsoort indicatieOpenMast van <a class="link" href="#informatiemodel_imibro_conceptueel_domein_overige_constructies_objecttype_mast" data-md-ref="1a0c185a-8934-44d9-828d-d7e68e7b6ade">Mast</a></strong></p><table style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#indicatieOpenMast</td>
</tr>
<tr data-md-field="naam">
<th>Naam</th>
<td>indicatieOpenMast</td>
</tr>
<tr data-md-field="alias">
<th>Alias</th>
<td>indicatie open mast</td>
</tr>
<tr data-md-field="herkomst" data-md-detail>
<th>Herkomst</th>
<td>EMSO</td>
</tr>
<tr data-md-field="definitie" data-md-definition>
<th>Definitie</th>
<td>Geeft aan of een mast al dan niet open is.</td>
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

<section id="informatiemodel_imibro_conceptueel_domein_overige_constructies_objecttype_hoogspanningsmast" data-md-element="719ef6cf-54fa-4b5d-a897-584886cd8edb" data-md-kind="Objecttype">
<h5>Hoogspanningsmast</h5>

<table style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#Hoogspanningsmast</td>
</tr>
<tr data-md-field="naam">
<th>Naam</th>
<td>Hoogspanningsmast</td>
</tr>
<tr data-md-field="herkomst" data-md-detail>
<th>Herkomst</th>
<td>EMSO</td>
</tr>
<tr data-md-field="definitie" data-md-definition>
<th>Definitie</th>
<td>Hoge draagconstructie voor het transport van energie en elektromagnetische straling.</td>
</tr>
<tr data-md-field="herkomstDefinitie" data-md-detail>
<th>Herkomst definitie</th>
<td>EMSO</td>
</tr>
<tr data-md-field="begrip">
<th>Begrip</th>
<td>
<a href="https://definities.geostandaarden.nl/ibro/id/begrip/hoogspanningsmast">https://definities.geostandaarden.nl/ibro/id/begrip/hoogspanningsmast</a></td>
</tr>
<tr data-md-field="datumOpname" data-md-detail>
<th>Datum opname</th>
<td>2025-06-30</td>
</tr>
<tbody>
</tbody>
</table>

<section class="notoc">
<h5>Details generalisaties van Hoogspanningsmast</h5>
<table id="informatiemodel_imibro_conceptueel_domein_overige_constructies_objecttype_hoogspanningsmast_generalisatie_mast" data-md-element="d5c353ab-eb15-494b-bc35-629199e81e8b" data-md-kind="Generalisatie" style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#Hoogspanningsmast.generalisatie-Mast</td>
</tr>
<tr data-md-field="subtype">
<th>Subtype</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_overige_constructies_objecttype_hoogspanningsmast" data-md-ref="719ef6cf-54fa-4b5d-a897-584886cd8edb">Hoogspanningsmast</a>
</td>
</tr>
<tr data-md-field="supertype">
<th>Supertype</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_overige_constructies_objecttype_mast" data-md-ref="1a0c185a-8934-44d9-828d-d7e68e7b6ade">Mast</a>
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
<h5>Overzicht relaties van Hoogspanningsmast</h5>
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
Hoogspanningsmast <a class="link" href="#informatiemodel_imibro_conceptueel_domein_overige_constructies_objecttype_hoogspanningsmast_generalisatie_mast" data-md-ref="d5c353ab-eb15-494b-bc35-629199e81e8b">is specialisatie van</a>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_overige_constructies_objecttype_mast" data-md-ref="1a0c185a-8934-44d9-828d-d7e68e7b6ade">Mast</a>
</td>
<td>
Hoge draagconstructie voor een installatie of het transport van energie en elektromagnetische straling.</td>
</tr>
</tbody>
</table>
</section>

</section>
</section>

<section id="informatiemodel_imibro_conceptueel_domein_overige_constructies_objecttype_muur" data-md-element="2d56ad5d-9e3a-4b65-9c4a-a4bd711a279c" data-md-kind="Objecttype">
<h4>Muur</h4>

<table style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#Muur</td>
</tr>
<tr data-md-field="naam">
<th>Naam</th>
<td>Muur</td>
</tr>
<tr data-md-field="herkomst" data-md-detail>
<th>Herkomst</th>
<td>EMSO</td>
</tr>
<tr data-md-field="definitie" data-md-definition>
<th>Definitie</th>
<td>Constructie die een relatief smal, rechtopstaand bouwwerk betreft.</td>
</tr>
<tr data-md-field="herkomstDefinitie" data-md-detail>
<th>Herkomst definitie</th>
<td>Gebaseerd op Basisregistratie Topografie: Catalogus en Productspecificaties (versie 1.2.0.1)</td>
</tr>
<tr data-md-field="begrip">
<th>Begrip</th>
<td>
<a href="https://definities.geostandaarden.nl/ibro/id/begrip/muur">https://definities.geostandaarden.nl/ibro/id/begrip/muur</a></td>
</tr>
<tr data-md-field="populatie">
<th>Populatie</th>
<td>Het betreft hier grotendeels de bestaande populatie scheidingen, type muur en type kademuur, en kunstwerkdeel, type keermuur zoals deze is opgenomen in de basisregistratie grootschalige topografie.</td>
</tr>
<tr data-md-field="datumOpname" data-md-detail>
<th>Datum opname</th>
<td>2025-06-30</td>
</tr>
<tbody>
</tbody>
</table>

<section class="notoc">
<h5>Details generalisaties van Muur</h5>
<table id="informatiemodel_imibro_conceptueel_domein_overige_constructies_objecttype_muur_generalisatie_constructie" data-md-element="fb461e20-d607-48ad-8f55-fb3ff9cddc35" data-md-kind="Generalisatie" style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#Muur.generalisatie-Constructie</td>
</tr>
<tr data-md-field="subtype">
<th>Subtype</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_overige_constructies_objecttype_muur" data-md-ref="2d56ad5d-9e3a-4b65-9c4a-a4bd711a279c">Muur</a>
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
<h5>Overzicht attribuutsoorten van Muur</h5>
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
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_overige_constructies_objecttype_muur_attribuutsoort_indicatie_valbescherming" data-md-ref="6d7a165f-5553-41ea-9a56-bd3db8d78d29">indicatieValbescherming</a>
</td>
<td>
Muur die al dan niet bedoeld is om vallen te voorkomen.</td>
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
<h5>Overzicht relaties van Muur</h5>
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
Muur <a class="link" href="#informatiemodel_imibro_conceptueel_domein_overige_constructies_objecttype_muur_relatiesoort_heeft_functie" data-md-ref="85afdae9-e03a-4973-98fc-a72caeb0f3d5">heeftFunctie</a>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_functionele_ruimten_keuze_relatiedoel__kering_of_afscheiding" data-md-ref="28faa21f-bbca-45f2-9bae-1964de0063fa">KeringOfAfscheiding</a>
[ 0..1 ]
</td>
<td>
Functie die dit object vervult.</td>
</tr>
<tr>
<td>
Muur <a class="link" href="#informatiemodel_imibro_conceptueel_domein_overige_constructies_objecttype_muur_generalisatie_constructie" data-md-ref="fb461e20-d607-48ad-8f55-fb3ff9cddc35">is specialisatie van</a>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_kern_objecttype_constructie" data-md-ref="e7452541-acc2-4cf3-8663-7e7ec3c5a050">Constructie</a>
</td>
<td>
Gebouwd object dat direct of indirect met de bodem is verbonden en bedoeld is om ter plaatse te functioneren.</td>
</tr>
</tbody>
</table>
</section>

<section class="notoc">
<h5>Details attribuutsoorten van Muur</h5>
<section class="notoc" id="informatiemodel_imibro_conceptueel_domein_overige_constructies_objecttype_muur_attribuutsoort_indicatie_valbescherming" data-md-element="6d7a165f-5553-41ea-9a56-bd3db8d78d29" data-md-kind="Attribuutsoort">
<h6>indicatieValbescherming</h6>
<p><strong>Attribuutsoort indicatieValbescherming van <a class="link" href="#informatiemodel_imibro_conceptueel_domein_overige_constructies_objecttype_muur" data-md-ref="2d56ad5d-9e3a-4b65-9c4a-a4bd711a279c">Muur</a></strong></p><table style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#indicatieValbescherming</td>
</tr>
<tr data-md-field="naam">
<th>Naam</th>
<td>indicatieValbescherming</td>
</tr>
<tr data-md-field="alias">
<th>Alias</th>
<td>indicatie valbescherming</td>
</tr>
<tr data-md-field="herkomst" data-md-detail>
<th>Herkomst</th>
<td>EMSO</td>
</tr>
<tr data-md-field="definitie" data-md-definition>
<th>Definitie</th>
<td>Muur die al dan niet bedoeld is om vallen te voorkomen.</td>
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
<h5>Details Relatiesoorten van Muur</h5>
<section class="notoc" id="informatiemodel_imibro_conceptueel_domein_overige_constructies_objecttype_muur_relatiesoort_heeft_functie" data-md-element="85afdae9-e03a-4973-98fc-a72caeb0f3d5" data-md-kind="Relatiesoort">
<h6>heeftFunctie</h6>
<p><strong>Relatiesoort heeftFunctie van <a class="link" href="#informatiemodel_imibro_conceptueel_domein_overige_constructies_objecttype_muur" data-md-ref="2d56ad5d-9e3a-4b65-9c4a-a4bd711a279c">Muur</a></strong></p><table style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#heeftFunctie</td>
</tr>
<tr data-md-field="naam">
<th>Naam</th>
<td>heeftFunctie</td>
</tr>
<tr data-md-field="alias">
<th>Alias</th>
<td>heeft functie</td>
</tr>
<tr data-md-field="herkomst" data-md-detail>
<th>Herkomst</th>
<td>EMSO</td>
</tr>
<tr data-md-field="definitie" data-md-definition>
<th>Definitie</th>
<td>Functie die dit object vervult.</td>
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
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_overige_constructies_objecttype_muur" data-md-ref="2d56ad5d-9e3a-4b65-9c4a-a4bd711a279c">Muur</a>
</td>
</tr>
<tr data-md-field="doel">
<th>Doel</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_functionele_ruimten_keuze_relatiedoel__kering_of_afscheiding" data-md-ref="28faa21f-bbca-45f2-9bae-1964de0063fa">KeringOfAfscheiding</a>
</td>
</tr>
<tbody>
</tbody>
</table>
</section>
</section>

<section id="informatiemodel_imibro_conceptueel_domein_overige_constructies_objecttype_kademuur" data-md-element="b2ffd35e-042f-4cde-b9db-484e25718e80" data-md-kind="Objecttype">
<h5>Kademuur</h5>

<table style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#Kademuur</td>
</tr>
<tr data-md-field="naam">
<th>Naam</th>
<td>Kademuur</td>
</tr>
<tr data-md-field="herkomst" data-md-detail>
<th>Herkomst</th>
<td>EMSO</td>
</tr>
<tr data-md-field="definitie" data-md-definition>
<th>Definitie</th>
<td>Verticale wand ter scheiding van land en water, opgebouwd uit een muur van gemetselde stenen of gestort beton.</td>
</tr>
<tr data-md-field="herkomstDefinitie" data-md-detail>
<th>Herkomst definitie</th>
<td>EMSO</td>
</tr>
<tr data-md-field="begrip">
<th>Begrip</th>
<td>
<a href="https://definities.geostandaarden.nl/ibro/id/begrip/kademuur">https://definities.geostandaarden.nl/ibro/id/begrip/kademuur</a></td>
</tr>
<tr data-md-field="datumOpname" data-md-detail>
<th>Datum opname</th>
<td>2025-06-30</td>
</tr>
<tbody>
</tbody>
</table>

<section class="notoc">
<h5>Details generalisaties van Kademuur</h5>
<table id="informatiemodel_imibro_conceptueel_domein_overige_constructies_objecttype_kademuur_generalisatie_muur" data-md-element="82da31e5-736e-4e01-a4be-caba86dae4f2" data-md-kind="Generalisatie" style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#Kademuur.generalisatie-Muur</td>
</tr>
<tr data-md-field="subtype">
<th>Subtype</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_overige_constructies_objecttype_kademuur" data-md-ref="b2ffd35e-042f-4cde-b9db-484e25718e80">Kademuur</a>
</td>
</tr>
<tr data-md-field="supertype">
<th>Supertype</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_overige_constructies_objecttype_muur" data-md-ref="2d56ad5d-9e3a-4b65-9c4a-a4bd711a279c">Muur</a>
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
<h5>Overzicht relaties van Kademuur</h5>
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
Kademuur <a class="link" href="#informatiemodel_imibro_conceptueel_domein_overige_constructies_objecttype_kademuur_generalisatie_muur" data-md-ref="82da31e5-736e-4e01-a4be-caba86dae4f2">is specialisatie van</a>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_overige_constructies_objecttype_muur" data-md-ref="2d56ad5d-9e3a-4b65-9c4a-a4bd711a279c">Muur</a>
</td>
<td>
Constructie die een relatief smal, rechtopstaand bouwwerk betreft.</td>
</tr>
</tbody>
</table>
</section>

</section>

<section id="informatiemodel_imibro_conceptueel_domein_overige_constructies_objecttype_keermuur" data-md-element="9590b6a6-33c0-4fa9-bbf9-dae5d5eb2bd7" data-md-kind="Objecttype">
<h5>Keermuur</h5>

<table style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#Keermuur</td>
</tr>
<tr data-md-field="naam">
<th>Naam</th>
<td>Keermuur</td>
</tr>
<tr data-md-field="herkomst" data-md-detail>
<th>Herkomst</th>
<td>EMSO</td>
</tr>
<tr data-md-field="definitie" data-md-definition>
<th>Definitie</th>
<td>Muur die door vorm, gewicht en fundering zonder verankering de grond keert.</td>
</tr>
<tr data-md-field="herkomstDefinitie" data-md-detail>
<th>Herkomst definitie</th>
<td>EMSO</td>
</tr>
<tr data-md-field="begrip">
<th>Begrip</th>
<td>
<a href="https://definities.geostandaarden.nl/ibro/id/begrip/keermuur">https://definities.geostandaarden.nl/ibro/id/begrip/keermuur</a></td>
</tr>
<tr data-md-field="datumOpname" data-md-detail>
<th>Datum opname</th>
<td>2025-06-30</td>
</tr>
<tbody>
</tbody>
</table>

<section class="notoc">
<h5>Details generalisaties van Keermuur</h5>
<table id="informatiemodel_imibro_conceptueel_domein_overige_constructies_objecttype_keermuur_generalisatie_muur" data-md-element="3212aec4-16e9-42ec-8808-dc315c184f62" data-md-kind="Generalisatie" style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#Keermuur.generalisatie-Muur</td>
</tr>
<tr data-md-field="subtype">
<th>Subtype</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_overige_constructies_objecttype_keermuur" data-md-ref="9590b6a6-33c0-4fa9-bbf9-dae5d5eb2bd7">Keermuur</a>
</td>
</tr>
<tr data-md-field="supertype">
<th>Supertype</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_overige_constructies_objecttype_muur" data-md-ref="2d56ad5d-9e3a-4b65-9c4a-a4bd711a279c">Muur</a>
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
<h5>Overzicht relaties van Keermuur</h5>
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
Keermuur <a class="link" href="#informatiemodel_imibro_conceptueel_domein_overige_constructies_objecttype_keermuur_generalisatie_muur" data-md-ref="3212aec4-16e9-42ec-8808-dc315c184f62">is specialisatie van</a>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_overige_constructies_objecttype_muur" data-md-ref="2d56ad5d-9e3a-4b65-9c4a-a4bd711a279c">Muur</a>
</td>
<td>
Constructie die een relatief smal, rechtopstaand bouwwerk betreft.</td>
</tr>
</tbody>
</table>
</section>

</section>
</section>

<section id="informatiemodel_imibro_conceptueel_domein_overige_constructies_objecttype_omheining" data-md-element="9c6408eb-6d21-4d3a-a064-538fc7d5e9b6" data-md-kind="Objecttype">
<h4>Omheining</h4>

<table style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#Omheining</td>
</tr>
<tr data-md-field="naam">
<th>Naam</th>
<td>Omheining</td>
</tr>
<tr data-md-field="herkomst" data-md-detail>
<th>Herkomst</th>
<td>EMSO</td>
</tr>
<tr data-md-field="definitie" data-md-definition>
<th>Definitie</th>
<td>Kunstmatige verticale constructie die bedoeld is om de toegang tot een gebied te weren.</td>
</tr>
<tr data-md-field="herkomstDefinitie" data-md-detail>
<th>Herkomst definitie</th>
<td>EMSO</td>
</tr>
<tr data-md-field="begrip">
<th>Begrip</th>
<td>
<a href="https://definities.geostandaarden.nl/ibro/id/begrip/omheining">https://definities.geostandaarden.nl/ibro/id/begrip/omheining</a></td>
</tr>
<tr data-md-field="populatie">
<th>Populatie</th>
<td>Het betreft hier grotendeels de bestaande populatie scheidingen, Type hek en Type draadraster, faunaraster zoals deze is opgenomen in de basisregistratie grootschalige topografie.</td>
</tr>
<tr data-md-field="datumOpname" data-md-detail>
<th>Datum opname</th>
<td>2025-06-30</td>
</tr>
<tbody>
</tbody>
</table>

<section class="notoc">
<h5>Details generalisaties van Omheining</h5>
<table id="informatiemodel_imibro_conceptueel_domein_overige_constructies_objecttype_omheining_generalisatie_constructie" data-md-element="e85602ee-7e5f-4f2a-951a-de2045d265ac" data-md-kind="Generalisatie" style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#Omheining.generalisatie-Constructie</td>
</tr>
<tr data-md-field="subtype">
<th>Subtype</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_overige_constructies_objecttype_omheining" data-md-ref="9c6408eb-6d21-4d3a-a064-538fc7d5e9b6">Omheining</a>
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
<h5>Overzicht attribuutsoorten van Omheining</h5>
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
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_overige_constructies_objecttype_omheining_attribuutsoort_indicatie_valbescherming" data-md-ref="34d52a4e-66dc-4e13-8bb2-1e654c59edda">indicatieValbescherming</a>
</td>
<td>
Omheining die al dan niet bedoeld is om vallen te voorkomen.</td>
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
<h5>Overzicht relaties van Omheining</h5>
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
Omheining <a class="link" href="#informatiemodel_imibro_conceptueel_domein_overige_constructies_objecttype_omheining_relatiesoort_heeft_functie" data-md-ref="c9ef72c4-5bf5-4f27-8e4c-b0c92edfaf62">heeftFunctie</a>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_functionele_ruimten_objecttype_afscheiding" data-md-ref="435b1ff2-6865-4bec-aaab-c3d7fb178311">Afscheiding</a>
[ 0..1 ]
</td>
<td>
Functie die dit object vervult.</td>
</tr>
<tr>
<td>
Omheining <a class="link" href="#informatiemodel_imibro_conceptueel_domein_overige_constructies_objecttype_omheining_generalisatie_constructie" data-md-ref="e85602ee-7e5f-4f2a-951a-de2045d265ac">is specialisatie van</a>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_kern_objecttype_constructie" data-md-ref="e7452541-acc2-4cf3-8663-7e7ec3c5a050">Constructie</a>
</td>
<td>
Gebouwd object dat direct of indirect met de bodem is verbonden en bedoeld is om ter plaatse te functioneren.</td>
</tr>
</tbody>
</table>
</section>

<section class="notoc">
<h5>Details attribuutsoorten van Omheining</h5>
<section class="notoc" id="informatiemodel_imibro_conceptueel_domein_overige_constructies_objecttype_omheining_attribuutsoort_indicatie_valbescherming" data-md-element="34d52a4e-66dc-4e13-8bb2-1e654c59edda" data-md-kind="Attribuutsoort">
<h6>indicatieValbescherming</h6>
<p><strong>Attribuutsoort indicatieValbescherming van <a class="link" href="#informatiemodel_imibro_conceptueel_domein_overige_constructies_objecttype_omheining" data-md-ref="9c6408eb-6d21-4d3a-a064-538fc7d5e9b6">Omheining</a></strong></p><table style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#indicatieValbescherming</td>
</tr>
<tr data-md-field="naam">
<th>Naam</th>
<td>indicatieValbescherming</td>
</tr>
<tr data-md-field="alias">
<th>Alias</th>
<td>indicatie valbescherming</td>
</tr>
<tr data-md-field="herkomst" data-md-detail>
<th>Herkomst</th>
<td>EMSO</td>
</tr>
<tr data-md-field="definitie" data-md-definition>
<th>Definitie</th>
<td>Omheining die al dan niet bedoeld is om vallen te voorkomen.</td>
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
<h5>Details Relatiesoorten van Omheining</h5>
<section class="notoc" id="informatiemodel_imibro_conceptueel_domein_overige_constructies_objecttype_omheining_relatiesoort_heeft_functie" data-md-element="c9ef72c4-5bf5-4f27-8e4c-b0c92edfaf62" data-md-kind="Relatiesoort">
<h6>heeftFunctie</h6>
<p><strong>Relatiesoort heeftFunctie van <a class="link" href="#informatiemodel_imibro_conceptueel_domein_overige_constructies_objecttype_omheining" data-md-ref="9c6408eb-6d21-4d3a-a064-538fc7d5e9b6">Omheining</a></strong></p><table style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#heeftFunctie</td>
</tr>
<tr data-md-field="naam">
<th>Naam</th>
<td>heeftFunctie</td>
</tr>
<tr data-md-field="alias">
<th>Alias</th>
<td>heeft functie</td>
</tr>
<tr data-md-field="herkomst" data-md-detail>
<th>Herkomst</th>
<td>EMSO</td>
</tr>
<tr data-md-field="definitie" data-md-definition>
<th>Definitie</th>
<td>Functie die dit object vervult.</td>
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
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_overige_constructies_objecttype_omheining" data-md-ref="9c6408eb-6d21-4d3a-a064-538fc7d5e9b6">Omheining</a>
</td>
</tr>
<tr data-md-field="doel">
<th>Doel</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_functionele_ruimten_objecttype_afscheiding" data-md-ref="435b1ff2-6865-4bec-aaab-c3d7fb178311">Afscheiding</a>
</td>
</tr>
<tbody>
</tbody>
</table>
</section>
</section>

</section>

<section id="informatiemodel_imibro_conceptueel_domein_overige_constructies_objecttype_opslagtank" data-md-element="be301455-4f66-42c1-b807-f7b26d742926" data-md-kind="Objecttype">
<h4>Opslagtank</h4>

<table style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#Opslagtank</td>
</tr>
<tr data-md-field="naam">
<th>Naam</th>
<td>Opslagtank</td>
</tr>
<tr data-md-field="herkomst" data-md-detail>
<th>Herkomst</th>
<td>EMSO</td>
</tr>
<tr data-md-field="definitie" data-md-definition>
<th>Definitie</th>
<td>Constructie in de vorm van een bovengronds, afgesloten reservoir bestemd voor gassen, energie of vloeistoffen.</td>
</tr>
<tr data-md-field="herkomstDefinitie" data-md-detail>
<th>Herkomst definitie</th>
<td>IMGeo 2.2</td>
</tr>
<tr data-md-field="begrip">
<th>Begrip</th>
<td>
<a href="https://definities.geostandaarden.nl/ibro/id/begrip/opslagtank">https://definities.geostandaarden.nl/ibro/id/begrip/opslagtank</a></td>
</tr>
<tr data-md-field="populatie">
<th>Populatie</th>
<td>Het betreft hier de bestaande populatie overig bouwwerk, type opslagtank zoals deze is opgenomen in de basisregistratie grootschalige topografie.</td>
</tr>
<tr data-md-field="datumOpname" data-md-detail>
<th>Datum opname</th>
<td>2025-06-30</td>
</tr>
<tbody>
</tbody>
</table>

<section class="notoc">
<h5>Details generalisaties van Opslagtank</h5>
<table id="informatiemodel_imibro_conceptueel_domein_overige_constructies_objecttype_opslagtank_generalisatie_constructie" data-md-element="2a214407-87a6-446e-b8f8-17473dbdc7fd" data-md-kind="Generalisatie" style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#Opslagtank.generalisatie-Constructie</td>
</tr>
<tr data-md-field="subtype">
<th>Subtype</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_overige_constructies_objecttype_opslagtank" data-md-ref="be301455-4f66-42c1-b807-f7b26d742926">Opslagtank</a>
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
<h5>Overzicht relaties van Opslagtank</h5>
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
Opslagtank <a class="link" href="#informatiemodel_imibro_conceptueel_domein_overige_constructies_objecttype_opslagtank_generalisatie_constructie" data-md-ref="2a214407-87a6-446e-b8f8-17473dbdc7fd">is specialisatie van</a>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_kern_objecttype_constructie" data-md-ref="e7452541-acc2-4cf3-8663-7e7ec3c5a050">Constructie</a>
</td>
<td>
Gebouwd object dat direct of indirect met de bodem is verbonden en bedoeld is om ter plaatse te functioneren.</td>
</tr>
</tbody>
</table>
</section>

</section>

<section id="informatiemodel_imibro_conceptueel_domein_overige_constructies_objecttype_paal" data-md-element="509d97e4-04d1-4461-949a-5a2f768d5279" data-md-kind="Objecttype">
<h4>Paal</h4>

<table style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#Paal</td>
</tr>
<tr data-md-field="naam">
<th>Naam</th>
<td>Paal</td>
</tr>
<tr data-md-field="herkomst" data-md-detail>
<th>Herkomst</th>
<td>EMSO</td>
</tr>
<tr data-md-field="definitie" data-md-definition>
<th>Definitie</th>
<td>Lage draagconstructie voor onder meer installaties of borden.</td>
</tr>
<tr data-md-field="herkomstDefinitie" data-md-detail>
<th>Herkomst definitie</th>
<td>EMSO</td>
</tr>
<tr data-md-field="begrip">
<th>Begrip</th>
<td>
<a href="https://definities.geostandaarden.nl/ibro/id/begrip/paal">https://definities.geostandaarden.nl/ibro/id/begrip/paal</a></td>
</tr>
<tr data-md-field="populatie">
<th>Populatie</th>
<td>Het betreft hier een samenvoeging van een subset van de bestaande populaties palen en borden zoals deze zijn opgenomen in de basisregistratie grootschalige topografie.</td>
</tr>
<tr data-md-field="datumOpname" data-md-detail>
<th>Datum opname</th>
<td>2025-06-30</td>
</tr>
<tbody>
</tbody>
</table>

<section class="notoc">
<h5>Details generalisaties van Paal</h5>
<table id="informatiemodel_imibro_conceptueel_domein_overige_constructies_objecttype_paal_generalisatie_constructie" data-md-element="441e8ef3-825b-40d6-919f-f0b5696afb62" data-md-kind="Generalisatie" style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#Paal.generalisatie-Constructie</td>
</tr>
<tr data-md-field="subtype">
<th>Subtype</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_overige_constructies_objecttype_paal" data-md-ref="509d97e4-04d1-4461-949a-5a2f768d5279">Paal</a>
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
<h5>Overzicht relaties van Paal</h5>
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
Paal <a class="link" href="#informatiemodel_imibro_conceptueel_domein_overige_constructies_objecttype_paal_generalisatie_constructie" data-md-ref="441e8ef3-825b-40d6-919f-f0b5696afb62">is specialisatie van</a>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_kern_objecttype_constructie" data-md-ref="e7452541-acc2-4cf3-8663-7e7ec3c5a050">Constructie</a>
</td>
<td>
Gebouwd object dat direct of indirect met de bodem is verbonden en bedoeld is om ter plaatse te functioneren.</td>
</tr>
</tbody>
</table>
</section>

</section>

<section id="informatiemodel_imibro_conceptueel_domein_overige_constructies_objecttype_putdeksel" data-md-element="a46d5729-0e52-41ef-be1c-64decf228f2c" data-md-kind="Objecttype">
<h4>Putdeksel</h4>

<table style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#Putdeksel</td>
</tr>
<tr data-md-field="naam">
<th>Naam</th>
<td>Putdeksel</td>
</tr>
<tr data-md-field="herkomst" data-md-detail>
<th>Herkomst</th>
<td>EMSO</td>
</tr>
<tr data-md-field="definitie" data-md-definition>
<th>Definitie</th>
<td>Afsluitende deel van een toegang tot een ingegraven constructie of netwerk.</td>
</tr>
<tr data-md-field="herkomstDefinitie" data-md-detail>
<th>Herkomst definitie</th>
<td>Afgeleid van de definitie van een put in IMGeo 2.2</td>
</tr>
<tr data-md-field="begrip">
<th>Begrip</th>
<td>
<a href="https://definities.geostandaarden.nl/ibro/id/begrip/putdeksel">https://definities.geostandaarden.nl/ibro/id/begrip/putdeksel</a></td>
</tr>
<tr data-md-field="datumOpname" data-md-detail>
<th>Datum opname</th>
<td>2025-06-30</td>
</tr>
<tbody>
</tbody>
</table>

<section class="notoc">
<h5>Details generalisaties van Putdeksel</h5>
<table id="informatiemodel_imibro_conceptueel_domein_overige_constructies_objecttype_putdeksel_generalisatie_constructie" data-md-element="54c71cf2-964d-42f9-8871-ad16e17fa16d" data-md-kind="Generalisatie" style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#Putdeksel.generalisatie-Constructie</td>
</tr>
<tr data-md-field="subtype">
<th>Subtype</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_overige_constructies_objecttype_putdeksel" data-md-ref="a46d5729-0e52-41ef-be1c-64decf228f2c">Putdeksel</a>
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
<h5>Overzicht relaties van Putdeksel</h5>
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
Putdeksel <a class="link" href="#informatiemodel_imibro_conceptueel_domein_overige_constructies_objecttype_putdeksel_generalisatie_constructie" data-md-ref="54c71cf2-964d-42f9-8871-ad16e17fa16d">is specialisatie van</a>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_kern_objecttype_constructie" data-md-ref="e7452541-acc2-4cf3-8663-7e7ec3c5a050">Constructie</a>
</td>
<td>
Gebouwd object dat direct of indirect met de bodem is verbonden en bedoeld is om ter plaatse te functioneren.</td>
</tr>
</tbody>
</table>
</section>

</section>

<section id="informatiemodel_imibro_conceptueel_domein_overige_constructies_objecttype_reservoir" data-md-element="2bbbf1bd-031a-4ae0-b775-5caef43ed3b7" data-md-kind="Objecttype">
<h4>Reservoir</h4>

<table style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#Reservoir</td>
</tr>
<tr data-md-field="naam">
<th>Naam</th>
<td>Reservoir</td>
</tr>
<tr data-md-field="herkomst" data-md-detail>
<th>Herkomst</th>
<td>EMSO</td>
</tr>
<tr data-md-field="definitie" data-md-definition>
<th>Definitie</th>
<td>Constructie voor het (tijdelijk) bergen van water.</td>
</tr>
<tr data-md-field="herkomstDefinitie" data-md-detail>
<th>Herkomst definitie</th>
<td>gebaseerd op IMBOR 2020</td>
</tr>
<tr data-md-field="begrip">
<th>Begrip</th>
<td>
<a href="https://definities.geostandaarden.nl/ibro/id/begrip/reservoir">https://definities.geostandaarden.nl/ibro/id/begrip/reservoir</a></td>
</tr>
<tr data-md-field="populatie">
<th>Populatie</th>
<td>Het betreft hier de bestaande populatie overig bouwwerk, type bezinkbak en type bassin zoals deze is opgenomen in de basisregistratie grootschalige topografie.</td>
</tr>
<tr data-md-field="datumOpname" data-md-detail>
<th>Datum opname</th>
<td>2025-06-30</td>
</tr>
<tbody>
</tbody>
</table>

<section class="notoc">
<h5>Details generalisaties van Reservoir</h5>
<table id="informatiemodel_imibro_conceptueel_domein_overige_constructies_objecttype_reservoir_generalisatie_constructie" data-md-element="b654bfd2-e73d-4cb7-ac94-9f008992ad1d" data-md-kind="Generalisatie" style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#Reservoir.generalisatie-Constructie</td>
</tr>
<tr data-md-field="subtype">
<th>Subtype</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_overige_constructies_objecttype_reservoir" data-md-ref="2bbbf1bd-031a-4ae0-b775-5caef43ed3b7">Reservoir</a>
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
<h5>Overzicht relaties van Reservoir</h5>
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
Reservoir <a class="link" href="#informatiemodel_imibro_conceptueel_domein_overige_constructies_objecttype_reservoir_generalisatie_constructie" data-md-ref="b654bfd2-e73d-4cb7-ac94-9f008992ad1d">is specialisatie van</a>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_kern_objecttype_constructie" data-md-ref="e7452541-acc2-4cf3-8663-7e7ec3c5a050">Constructie</a>
</td>
<td>
Gebouwd object dat direct of indirect met de bodem is verbonden en bedoeld is om ter plaatse te functioneren.</td>
</tr>
</tbody>
</table>
</section>

<section id="informatiemodel_imibro_conceptueel_domein_overige_constructies_objecttype_bassin" data-md-element="0b5c9a9c-4379-4eb6-b0de-531939856b83" data-md-kind="Objecttype">
<h5>Bassin</h5>

<table style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#Bassin</td>
</tr>
<tr data-md-field="naam">
<th>Naam</th>
<td>Bassin</td>
</tr>
<tr data-md-field="herkomst" data-md-detail>
<th>Herkomst</th>
<td>BGT</td>
</tr>
<tr data-md-field="definitie" data-md-definition>
<th>Definitie</th>
<td>Waterbak, niet zijnde een zwembad of een dok.</td>
</tr>
<tr data-md-field="herkomstDefinitie" data-md-detail>
<th>Herkomst definitie</th>
<td>IMIBRO</td>
</tr>
<tr data-md-field="begrip">
<th>Begrip</th>
<td>
<a href="https://definities.geostandaarden.nl/ibro/id/begrip/bassin">https://definities.geostandaarden.nl/ibro/id/begrip/bassin</a></td>
</tr>
<tr data-md-field="datumOpname" data-md-detail>
<th>Datum opname</th>
<td>2025-06-30</td>
</tr>
<tbody>
</tbody>
</table>

<section class="notoc">
<h5>Details generalisaties van Bassin</h5>
<table id="informatiemodel_imibro_conceptueel_domein_overige_constructies_objecttype_bassin_generalisatie_reservoir" data-md-element="46726885-f59f-4c12-8f41-1869016cde86" data-md-kind="Generalisatie" style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#Bassin.generalisatie-Reservoir</td>
</tr>
<tr data-md-field="subtype">
<th>Subtype</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_overige_constructies_objecttype_bassin" data-md-ref="0b5c9a9c-4379-4eb6-b0de-531939856b83">Bassin</a>
</td>
</tr>
<tr data-md-field="supertype">
<th>Supertype</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_overige_constructies_objecttype_reservoir" data-md-ref="2bbbf1bd-031a-4ae0-b775-5caef43ed3b7">Reservoir</a>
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
<h5>Overzicht relaties van Bassin</h5>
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
Bassin <a class="link" href="#informatiemodel_imibro_conceptueel_domein_overige_constructies_objecttype_bassin_generalisatie_reservoir" data-md-ref="46726885-f59f-4c12-8f41-1869016cde86">is specialisatie van</a>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_overige_constructies_objecttype_reservoir" data-md-ref="2bbbf1bd-031a-4ae0-b775-5caef43ed3b7">Reservoir</a>
</td>
<td>
Constructie voor het (tijdelijk) bergen van water.</td>
</tr>
</tbody>
</table>
</section>

</section>

<section id="informatiemodel_imibro_conceptueel_domein_overige_constructies_objecttype_bezinkbak" data-md-element="8815a50b-db99-4fdc-b27a-d137f46ce1f0" data-md-kind="Objecttype">
<h5>Bezinkbak</h5>

<table style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#Bezinkbak</td>
</tr>
<tr data-md-field="naam">
<th>Naam</th>
<td>Bezinkbak</td>
</tr>
<tr data-md-field="herkomst" data-md-detail>
<th>Herkomst</th>
<td>BGT</td>
</tr>
<tr data-md-field="definitie" data-md-definition>
<th>Definitie</th>
<td>Een gesloten reservoir waarin het afvalwater tijdelijk wordt opgevangen met een slibreinigende voorziening.</td>
</tr>
<tr data-md-field="herkomstDefinitie" data-md-detail>
<th>Herkomst definitie</th>
<td>BGT</td>
</tr>
<tr data-md-field="begrip">
<th>Begrip</th>
<td>
<a href="https://definities.geostandaarden.nl/ibro/id/begrip/bezinkbak">https://definities.geostandaarden.nl/ibro/id/begrip/bezinkbak</a></td>
</tr>
<tr data-md-field="datumOpname" data-md-detail>
<th>Datum opname</th>
<td>2025-06-30</td>
</tr>
<tbody>
</tbody>
</table>

<section class="notoc">
<h5>Details generalisaties van Bezinkbak</h5>
<table id="informatiemodel_imibro_conceptueel_domein_overige_constructies_objecttype_bezinkbak_generalisatie_reservoir" data-md-element="211d6e7d-3bc4-4d45-82b3-40851d20489f" data-md-kind="Generalisatie" style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#Bezinkbak.generalisatie-Reservoir</td>
</tr>
<tr data-md-field="subtype">
<th>Subtype</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_overige_constructies_objecttype_bezinkbak" data-md-ref="8815a50b-db99-4fdc-b27a-d137f46ce1f0">Bezinkbak</a>
</td>
</tr>
<tr data-md-field="supertype">
<th>Supertype</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_overige_constructies_objecttype_reservoir" data-md-ref="2bbbf1bd-031a-4ae0-b775-5caef43ed3b7">Reservoir</a>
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
<h5>Overzicht relaties van Bezinkbak</h5>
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
Bezinkbak <a class="link" href="#informatiemodel_imibro_conceptueel_domein_overige_constructies_objecttype_bezinkbak_generalisatie_reservoir" data-md-ref="211d6e7d-3bc4-4d45-82b3-40851d20489f">is specialisatie van</a>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_overige_constructies_objecttype_reservoir" data-md-ref="2bbbf1bd-031a-4ae0-b775-5caef43ed3b7">Reservoir</a>
</td>
<td>
Constructie voor het (tijdelijk) bergen van water.</td>
</tr>
</tbody>
</table>
</section>

</section>
</section>

<section id="informatiemodel_imibro_conceptueel_domein_overige_constructies_objecttype_scherm" data-md-element="e305859b-d479-4158-99bf-237bbc9359c9" data-md-kind="Objecttype">
<h4>Scherm</h4>

<table style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#Scherm</td>
</tr>
<tr data-md-field="naam">
<th>Naam</th>
<td>Scherm</td>
</tr>
<tr data-md-field="herkomst" data-md-detail>
<th>Herkomst</th>
<td>EMSO</td>
</tr>
<tr data-md-field="definitie" data-md-definition>
<th>Definitie</th>
<td>Lineaire constructie specifiek bedoeld om te reduceren.</td>
</tr>
<tr data-md-field="herkomstDefinitie" data-md-detail>
<th>Herkomst definitie</th>
<td>EMSO</td>
</tr>
<tr data-md-field="begrip">
<th>Begrip</th>
<td>
<a href="https://definities.geostandaarden.nl/ibro/id/begrip/scherm">https://definities.geostandaarden.nl/ibro/id/begrip/scherm</a></td>
</tr>
<tr data-md-field="populatie">
<th>Populatie</th>
<td>Het betreft hier grotendeels de bestaande populatie scheidingen, Type geluidscherm zoals deze is opgenomen in de basisregistratie grootschalige topografie.</td>
</tr>
<tr data-md-field="datumOpname" data-md-detail>
<th>Datum opname</th>
<td>2025-06-30</td>
</tr>
<tbody>
</tbody>
</table>

<section class="notoc">
<h5>Details generalisaties van Scherm</h5>
<table id="informatiemodel_imibro_conceptueel_domein_overige_constructies_objecttype_scherm_generalisatie_constructie" data-md-element="9629147c-f4db-403c-896b-a6b9f0c68d75" data-md-kind="Generalisatie" style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#Scherm.generalisatie-Constructie</td>
</tr>
<tr data-md-field="subtype">
<th>Subtype</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_overige_constructies_objecttype_scherm" data-md-ref="e305859b-d479-4158-99bf-237bbc9359c9">Scherm</a>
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
<h5>Overzicht relaties van Scherm</h5>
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
Scherm <a class="link" href="#informatiemodel_imibro_conceptueel_domein_overige_constructies_objecttype_scherm_relatiesoort_heeft_functie" data-md-ref="cc61881c-e3e9-44eb-8ab4-8232bfe80309">heeftFunctie</a>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_functionele_ruimten_objecttype_reducering" data-md-ref="e8b0c065-7d5f-48c3-8c4b-c472dd9db46e">Reducering</a>
[ 0..1 ]
</td>
<td>
Functie die dit object vervult.</td>
</tr>
<tr>
<td>
Scherm <a class="link" href="#informatiemodel_imibro_conceptueel_domein_overige_constructies_objecttype_scherm_generalisatie_constructie" data-md-ref="9629147c-f4db-403c-896b-a6b9f0c68d75">is specialisatie van</a>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_kern_objecttype_constructie" data-md-ref="e7452541-acc2-4cf3-8663-7e7ec3c5a050">Constructie</a>
</td>
<td>
Gebouwd object dat direct of indirect met de bodem is verbonden en bedoeld is om ter plaatse te functioneren.</td>
</tr>
</tbody>
</table>
</section>

<section class="notoc">
<h5>Details Relatiesoorten van Scherm</h5>
<section class="notoc" id="informatiemodel_imibro_conceptueel_domein_overige_constructies_objecttype_scherm_relatiesoort_heeft_functie" data-md-element="cc61881c-e3e9-44eb-8ab4-8232bfe80309" data-md-kind="Relatiesoort">
<h6>heeftFunctie</h6>
<p><strong>Relatiesoort heeftFunctie van <a class="link" href="#informatiemodel_imibro_conceptueel_domein_overige_constructies_objecttype_scherm" data-md-ref="e305859b-d479-4158-99bf-237bbc9359c9">Scherm</a></strong></p><table style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#heeftFunctie</td>
</tr>
<tr data-md-field="naam">
<th>Naam</th>
<td>heeftFunctie</td>
</tr>
<tr data-md-field="alias">
<th>Alias</th>
<td>heeft functie</td>
</tr>
<tr data-md-field="herkomst" data-md-detail>
<th>Herkomst</th>
<td>EMSO</td>
</tr>
<tr data-md-field="definitie" data-md-definition>
<th>Definitie</th>
<td>Functie die dit object vervult.</td>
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
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_overige_constructies_objecttype_scherm" data-md-ref="e305859b-d479-4158-99bf-237bbc9359c9">Scherm</a>
</td>
</tr>
<tr data-md-field="doel">
<th>Doel</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_functionele_ruimten_objecttype_reducering" data-md-ref="e8b0c065-7d5f-48c3-8c4b-c472dd9db46e">Reducering</a>
</td>
</tr>
<tbody>
</tbody>
</table>
</section>
</section>

</section>

<section id="informatiemodel_imibro_conceptueel_domein_overige_constructies_objecttype_straatmeubilair" data-md-element="6666f4fa-2e22-490e-81fc-ab7ac0a23674" data-md-kind="Objecttype">
<h4>Straatmeubilair</h4>

<table style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#Straatmeubilair</td>
</tr>
<tr data-md-field="naam">
<th>Naam</th>
<td>Straatmeubilair</td>
</tr>
<tr data-md-field="herkomst" data-md-detail>
<th>Herkomst</th>
<td>EMSO</td>
</tr>
<tr data-md-field="definitie" data-md-definition>
<th>Definitie</th>
<td>Constructie ter inrichting van de openbare ruimte niet verbonden met ondergrondse objecten.</td>
</tr>
<tr data-md-field="herkomstDefinitie" data-md-detail>
<th>Herkomst definitie</th>
<td>Gebaseerd op IMGeo 2.2</td>
</tr>
<tr data-md-field="begrip">
<th>Begrip</th>
<td>
<a href="https://definities.geostandaarden.nl/ibro/id/begrip/straatmeubilair">https://definities.geostandaarden.nl/ibro/id/begrip/straatmeubilair</a></td>
</tr>
<tr data-md-field="populatie">
<th>Populatie</th>
<td>Het betreft hier een subset van de bestaande populaties bak en straatmeubilair zoals deze zijn opgenomen in de basisregistratie grootschalige topografie.</td>
</tr>
<tr data-md-field="datumOpname" data-md-detail>
<th>Datum opname</th>
<td>2025-06-30</td>
</tr>
<tbody>
</tbody>
</table>

<section class="notoc">
<h5>Details generalisaties van Straatmeubilair</h5>
<table id="informatiemodel_imibro_conceptueel_domein_overige_constructies_objecttype_straatmeubilair_generalisatie_constructie" data-md-element="377d0e88-5fec-42f1-87cb-a426c76717bf" data-md-kind="Generalisatie" style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#Straatmeubilair.generalisatie-Constructie</td>
</tr>
<tr data-md-field="subtype">
<th>Subtype</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_overige_constructies_objecttype_straatmeubilair" data-md-ref="6666f4fa-2e22-490e-81fc-ab7ac0a23674">Straatmeubilair</a>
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
<h5>Overzicht relaties van Straatmeubilair</h5>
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
Straatmeubilair <a class="link" href="#informatiemodel_imibro_conceptueel_domein_overige_constructies_objecttype_straatmeubilair_generalisatie_constructie" data-md-ref="377d0e88-5fec-42f1-87cb-a426c76717bf">is specialisatie van</a>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_kern_objecttype_constructie" data-md-ref="e7452541-acc2-4cf3-8663-7e7ec3c5a050">Constructie</a>
</td>
<td>
Gebouwd object dat direct of indirect met de bodem is verbonden en bedoeld is om ter plaatse te functioneren.</td>
</tr>
</tbody>
</table>
</section>

<section id="informatiemodel_imibro_conceptueel_domein_overige_constructies_objecttype_abri" data-md-element="0d03bac2-8088-4659-b81a-6ffd5c0363c0" data-md-kind="Objecttype">
<h5>Abri</h5>

<table style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#Abri</td>
</tr>
<tr data-md-field="naam">
<th>Naam</th>
<td>Abri</td>
</tr>
<tr data-md-field="herkomst" data-md-detail>
<th>Herkomst</th>
<td>EMSO</td>
</tr>
<tr data-md-field="definitie" data-md-definition>
<th>Definitie</th>
<td>Overdekte wachtplaats voor passagiers van het openbaar vervoer.</td>
</tr>
<tr data-md-field="herkomstDefinitie" data-md-detail>
<th>Herkomst definitie</th>
<td>EMSO</td>
</tr>
<tr data-md-field="begrip">
<th>Begrip</th>
<td>
<a href="https://definities.geostandaarden.nl/ibro/id/begrip/abri">https://definities.geostandaarden.nl/ibro/id/begrip/abri</a></td>
</tr>
<tr data-md-field="datumOpname" data-md-detail>
<th>Datum opname</th>
<td>2025-06-30</td>
</tr>
<tbody>
</tbody>
</table>

<section class="notoc">
<h5>Details generalisaties van Abri</h5>
<table id="informatiemodel_imibro_conceptueel_domein_overige_constructies_objecttype_abri_generalisatie_straatmeubilair" data-md-element="91a68e95-01aa-491b-b882-d0f55f6ed9c9" data-md-kind="Generalisatie" style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#Abri.generalisatie-Straatmeubilair</td>
</tr>
<tr data-md-field="subtype">
<th>Subtype</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_overige_constructies_objecttype_abri" data-md-ref="0d03bac2-8088-4659-b81a-6ffd5c0363c0">Abri</a>
</td>
</tr>
<tr data-md-field="supertype">
<th>Supertype</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_overige_constructies_objecttype_straatmeubilair" data-md-ref="6666f4fa-2e22-490e-81fc-ab7ac0a23674">Straatmeubilair</a>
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
<h5>Overzicht relaties van Abri</h5>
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
Abri <a class="link" href="#informatiemodel_imibro_conceptueel_domein_overige_constructies_objecttype_abri_generalisatie_straatmeubilair" data-md-ref="91a68e95-01aa-491b-b882-d0f55f6ed9c9">is specialisatie van</a>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_overige_constructies_objecttype_straatmeubilair" data-md-ref="6666f4fa-2e22-490e-81fc-ab7ac0a23674">Straatmeubilair</a>
</td>
<td>
Constructie ter inrichting van de openbare ruimte niet verbonden met ondergrondse objecten.</td>
</tr>
</tbody>
</table>
</section>

</section>

<section id="informatiemodel_imibro_conceptueel_domein_overige_constructies_objecttype_afvalbak" data-md-element="dd1cc3f2-5bdc-4e1d-9fab-5f93010a7a96" data-md-kind="Objecttype">
<h5>Afvalbak</h5>

<table style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#Afvalbak</td>
</tr>
<tr data-md-field="naam">
<th>Naam</th>
<td>Afvalbak</td>
</tr>
<tr data-md-field="herkomst" data-md-detail>
<th>Herkomst</th>
<td>EMSO</td>
</tr>
<tr data-md-field="definitie" data-md-definition>
<th>Definitie</th>
<td>Bak of korf in de openbare ruimte met een permanent karakter; bedoeld voor het verzamelen van (meestal los) afval.</td>
</tr>
<tr data-md-field="herkomstDefinitie" data-md-detail>
<th>Herkomst definitie</th>
<td>EMSO</td>
</tr>
<tr data-md-field="begrip">
<th>Begrip</th>
<td>
<a href="https://definities.geostandaarden.nl/ibro/id/begrip/afvalbak">https://definities.geostandaarden.nl/ibro/id/begrip/afvalbak</a></td>
</tr>
<tr data-md-field="datumOpname" data-md-detail>
<th>Datum opname</th>
<td>2025-06-30</td>
</tr>
<tbody>
</tbody>
</table>

<section class="notoc">
<h5>Details generalisaties van Afvalbak</h5>
<table id="informatiemodel_imibro_conceptueel_domein_overige_constructies_objecttype_afvalbak_generalisatie_straatmeubilair" data-md-element="a0455103-aa72-45e5-afe7-d71864f6179a" data-md-kind="Generalisatie" style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#Afvalbak.generalisatie-Straatmeubilair</td>
</tr>
<tr data-md-field="subtype">
<th>Subtype</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_overige_constructies_objecttype_afvalbak" data-md-ref="dd1cc3f2-5bdc-4e1d-9fab-5f93010a7a96">Afvalbak</a>
</td>
</tr>
<tr data-md-field="supertype">
<th>Supertype</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_overige_constructies_objecttype_straatmeubilair" data-md-ref="6666f4fa-2e22-490e-81fc-ab7ac0a23674">Straatmeubilair</a>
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
<h5>Overzicht relaties van Afvalbak</h5>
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
Afvalbak <a class="link" href="#informatiemodel_imibro_conceptueel_domein_overige_constructies_objecttype_afvalbak_generalisatie_straatmeubilair" data-md-ref="a0455103-aa72-45e5-afe7-d71864f6179a">is specialisatie van</a>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_overige_constructies_objecttype_straatmeubilair" data-md-ref="6666f4fa-2e22-490e-81fc-ab7ac0a23674">Straatmeubilair</a>
</td>
<td>
Constructie ter inrichting van de openbare ruimte niet verbonden met ondergrondse objecten.</td>
</tr>
</tbody>
</table>
</section>

</section>

<section id="informatiemodel_imibro_conceptueel_domein_overige_constructies_objecttype_fietsenparkeerplaats" data-md-element="312740ab-426f-48e5-b92e-e164bfbb7d13" data-md-kind="Objecttype">
<h5>Fietsenparkeerplaats</h5>

<table style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#Fietsenparkeerplaats</td>
</tr>
<tr data-md-field="naam">
<th>Naam</th>
<td>Fietsenparkeerplaats</td>
</tr>
<tr data-md-field="herkomst" data-md-detail>
<th>Herkomst</th>
<td>EMSO</td>
</tr>
<tr data-md-field="definitie" data-md-definition>
<th>Definitie</th>
<td>Voorziening in de openbare ruimte voor het stallen van fietsen.</td>
</tr>
<tr data-md-field="herkomstDefinitie" data-md-detail>
<th>Herkomst definitie</th>
<td>EMSO</td>
</tr>
<tr data-md-field="begrip">
<th>Begrip</th>
<td>
<a href="https://definities.geostandaarden.nl/ibro/id/begrip/fietsenparkeerplaats">https://definities.geostandaarden.nl/ibro/id/begrip/fietsenparkeerplaats</a></td>
</tr>
<tr data-md-field="datumOpname" data-md-detail>
<th>Datum opname</th>
<td>2025-06-30</td>
</tr>
<tbody>
</tbody>
</table>

<section class="notoc">
<h5>Details generalisaties van Fietsenparkeerplaats</h5>
<table id="informatiemodel_imibro_conceptueel_domein_overige_constructies_objecttype_fietsenparkeerplaats_generalisatie_straatmeubilair" data-md-element="9896071d-29d7-4c02-8e36-f30337eda227" data-md-kind="Generalisatie" style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#Fietsenparkeerplaats.generalisatie-Straatmeubilair</td>
</tr>
<tr data-md-field="subtype">
<th>Subtype</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_overige_constructies_objecttype_fietsenparkeerplaats" data-md-ref="312740ab-426f-48e5-b92e-e164bfbb7d13">Fietsenparkeerplaats</a>
</td>
</tr>
<tr data-md-field="supertype">
<th>Supertype</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_overige_constructies_objecttype_straatmeubilair" data-md-ref="6666f4fa-2e22-490e-81fc-ab7ac0a23674">Straatmeubilair</a>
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
<h5>Overzicht relaties van Fietsenparkeerplaats</h5>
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
Fietsenparkeerplaats <a class="link" href="#informatiemodel_imibro_conceptueel_domein_overige_constructies_objecttype_fietsenparkeerplaats_generalisatie_straatmeubilair" data-md-ref="9896071d-29d7-4c02-8e36-f30337eda227">is specialisatie van</a>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_overige_constructies_objecttype_straatmeubilair" data-md-ref="6666f4fa-2e22-490e-81fc-ab7ac0a23674">Straatmeubilair</a>
</td>
<td>
Constructie ter inrichting van de openbare ruimte niet verbonden met ondergrondse objecten.</td>
</tr>
</tbody>
</table>
</section>

</section>

<section id="informatiemodel_imibro_conceptueel_domein_overige_constructies_objecttype_fontein" data-md-element="d26bb9fa-107e-4417-a114-7acc023fcf50" data-md-kind="Objecttype">
<h5>Fontein</h5>

<table style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#Fontein</td>
</tr>
<tr data-md-field="naam">
<th>Naam</th>
<td>Fontein</td>
</tr>
<tr data-md-field="herkomst" data-md-detail>
<th>Herkomst</th>
<td>EMSO</td>
</tr>
<tr data-md-field="definitie" data-md-definition>
<th>Definitie</th>
<td>Natuurlijke of kunstmatige installatie die water spuit.</td>
</tr>
<tr data-md-field="herkomstDefinitie" data-md-detail>
<th>Herkomst definitie</th>
<td>EMSO</td>
</tr>
<tr data-md-field="begrip">
<th>Begrip</th>
<td>
<a href="https://definities.geostandaarden.nl/ibro/id/begrip/fontein">https://definities.geostandaarden.nl/ibro/id/begrip/fontein</a></td>
</tr>
<tr data-md-field="datumOpname" data-md-detail>
<th>Datum opname</th>
<td>2025-06-30</td>
</tr>
<tbody>
</tbody>
</table>

<section class="notoc">
<h5>Details generalisaties van Fontein</h5>
<table id="informatiemodel_imibro_conceptueel_domein_overige_constructies_objecttype_fontein_generalisatie_straatmeubilair" data-md-element="6b38e5a3-f27a-4723-b72c-9607e7a480d9" data-md-kind="Generalisatie" style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#Fontein.generalisatie-Straatmeubilair</td>
</tr>
<tr data-md-field="subtype">
<th>Subtype</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_overige_constructies_objecttype_fontein" data-md-ref="d26bb9fa-107e-4417-a114-7acc023fcf50">Fontein</a>
</td>
</tr>
<tr data-md-field="supertype">
<th>Supertype</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_overige_constructies_objecttype_straatmeubilair" data-md-ref="6666f4fa-2e22-490e-81fc-ab7ac0a23674">Straatmeubilair</a>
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
<h5>Overzicht relaties van Fontein</h5>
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
Fontein <a class="link" href="#informatiemodel_imibro_conceptueel_domein_overige_constructies_objecttype_fontein_generalisatie_straatmeubilair" data-md-ref="6b38e5a3-f27a-4723-b72c-9607e7a480d9">is specialisatie van</a>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_overige_constructies_objecttype_straatmeubilair" data-md-ref="6666f4fa-2e22-490e-81fc-ab7ac0a23674">Straatmeubilair</a>
</td>
<td>
Constructie ter inrichting van de openbare ruimte niet verbonden met ondergrondse objecten.</td>
</tr>
</tbody>
</table>
</section>

</section>

<section id="informatiemodel_imibro_conceptueel_domein_overige_constructies_objecttype_herdenkingsmonument" data-md-element="099c620f-137e-4c56-ba21-0940d14f2830" data-md-kind="Objecttype">
<h5>Herdenkingsmonument</h5>

<table style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#Herdenkingsmonument</td>
</tr>
<tr data-md-field="naam">
<th>Naam</th>
<td>Herdenkingsmonument</td>
</tr>
<tr data-md-field="herkomst" data-md-detail>
<th>Herkomst</th>
<td>EMSO</td>
</tr>
<tr data-md-field="definitie" data-md-definition>
<th>Definitie</th>
<td>Langs de weg of elders in het terrein aangelegd object ter herdenking van personen of gebeurtenissen.</td>
</tr>
<tr data-md-field="herkomstDefinitie" data-md-detail>
<th>Herkomst definitie</th>
<td>EMSO</td>
</tr>
<tr data-md-field="begrip">
<th>Begrip</th>
<td>
<a href="https://definities.geostandaarden.nl/ibro/id/begrip/herdenkingsmonument">https://definities.geostandaarden.nl/ibro/id/begrip/herdenkingsmonument</a></td>
</tr>
<tr data-md-field="datumOpname" data-md-detail>
<th>Datum opname</th>
<td>2025-06-30</td>
</tr>
<tbody>
</tbody>
</table>

<section class="notoc">
<h5>Details generalisaties van Herdenkingsmonument</h5>
<table id="informatiemodel_imibro_conceptueel_domein_overige_constructies_objecttype_herdenkingsmonument_generalisatie_straatmeubilair" data-md-element="7be93c18-8369-4c4b-8740-e10f82631777" data-md-kind="Generalisatie" style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#Herdenkingsmonument.generalisatie-Straatmeubilair</td>
</tr>
<tr data-md-field="subtype">
<th>Subtype</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_overige_constructies_objecttype_herdenkingsmonument" data-md-ref="099c620f-137e-4c56-ba21-0940d14f2830">Herdenkingsmonument</a>
</td>
</tr>
<tr data-md-field="supertype">
<th>Supertype</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_overige_constructies_objecttype_straatmeubilair" data-md-ref="6666f4fa-2e22-490e-81fc-ab7ac0a23674">Straatmeubilair</a>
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
<h5>Overzicht relaties van Herdenkingsmonument</h5>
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
Herdenkingsmonument <a class="link" href="#informatiemodel_imibro_conceptueel_domein_overige_constructies_objecttype_herdenkingsmonument_generalisatie_straatmeubilair" data-md-ref="7be93c18-8369-4c4b-8740-e10f82631777">is specialisatie van</a>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_overige_constructies_objecttype_straatmeubilair" data-md-ref="6666f4fa-2e22-490e-81fc-ab7ac0a23674">Straatmeubilair</a>
</td>
<td>
Constructie ter inrichting van de openbare ruimte niet verbonden met ondergrondse objecten.</td>
</tr>
</tbody>
</table>
</section>

</section>

<section id="informatiemodel_imibro_conceptueel_domein_overige_constructies_objecttype_kunstobject" data-md-element="3fadc051-8fb3-49bf-821b-1b73bab809b0" data-md-kind="Objecttype">
<h5>Kunstobject</h5>

<table style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#Kunstobject</td>
</tr>
<tr data-md-field="naam">
<th>Naam</th>
<td>Kunstobject</td>
</tr>
<tr data-md-field="herkomst" data-md-detail>
<th>Herkomst</th>
<td>EMSO</td>
</tr>
<tr data-md-field="definitie" data-md-definition>
<th>Definitie</th>
<td>Object dat als kunst gezien wordt en een bepaalde schoonheid heeft, niet door de natuur gemaakt.</td>
</tr>
<tr data-md-field="herkomstDefinitie" data-md-detail>
<th>Herkomst definitie</th>
<td>EMSO</td>
</tr>
<tr data-md-field="begrip">
<th>Begrip</th>
<td>
<a href="https://definities.geostandaarden.nl/ibro/id/begrip/kunstobject">https://definities.geostandaarden.nl/ibro/id/begrip/kunstobject</a></td>
</tr>
<tr data-md-field="datumOpname" data-md-detail>
<th>Datum opname</th>
<td>2025-06-30</td>
</tr>
<tbody>
</tbody>
</table>

<section class="notoc">
<h5>Details generalisaties van Kunstobject</h5>
<table id="informatiemodel_imibro_conceptueel_domein_overige_constructies_objecttype_kunstobject_generalisatie_straatmeubilair" data-md-element="3c804071-709c-4f8b-baea-af656abfe068" data-md-kind="Generalisatie" style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#Kunstobject.generalisatie-Straatmeubilair</td>
</tr>
<tr data-md-field="subtype">
<th>Subtype</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_overige_constructies_objecttype_kunstobject" data-md-ref="3fadc051-8fb3-49bf-821b-1b73bab809b0">Kunstobject</a>
</td>
</tr>
<tr data-md-field="supertype">
<th>Supertype</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_overige_constructies_objecttype_straatmeubilair" data-md-ref="6666f4fa-2e22-490e-81fc-ab7ac0a23674">Straatmeubilair</a>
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
<h5>Overzicht relaties van Kunstobject</h5>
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
Kunstobject <a class="link" href="#informatiemodel_imibro_conceptueel_domein_overige_constructies_objecttype_kunstobject_generalisatie_straatmeubilair" data-md-ref="3c804071-709c-4f8b-baea-af656abfe068">is specialisatie van</a>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_overige_constructies_objecttype_straatmeubilair" data-md-ref="6666f4fa-2e22-490e-81fc-ab7ac0a23674">Straatmeubilair</a>
</td>
<td>
Constructie ter inrichting van de openbare ruimte niet verbonden met ondergrondse objecten.</td>
</tr>
</tbody>
</table>
</section>

</section>

<section id="informatiemodel_imibro_conceptueel_domein_overige_constructies_objecttype_openbaar_toilet" data-md-element="cf3a382f-02be-4136-ac8e-51e41e6885da" data-md-kind="Objecttype">
<h5>OpenbaarToilet</h5>

<table style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#OpenbaarToilet</td>
</tr>
<tr data-md-field="naam">
<th>Naam</th>
<td>OpenbaarToilet</td>
</tr>
<tr data-md-field="alias">
<th>Alias</th>
<td>Openbaar toilet</td>
</tr>
<tr data-md-field="herkomst" data-md-detail>
<th>Herkomst</th>
<td>EMSO</td>
</tr>
<tr data-md-field="definitie" data-md-definition>
<th>Definitie</th>
<td>Voor mensen bedoeld toilet niet zijnde een gebouw, langs de openbare weg.</td>
</tr>
<tr data-md-field="herkomstDefinitie" data-md-detail>
<th>Herkomst definitie</th>
<td>EMSO</td>
</tr>
<tr data-md-field="begrip">
<th>Begrip</th>
<td>
<a href="https://definities.geostandaarden.nl/ibro/id/begrip/openbaar_toilet">https://definities.geostandaarden.nl/ibro/id/begrip/openbaar_toilet</a></td>
</tr>
<tr data-md-field="datumOpname" data-md-detail>
<th>Datum opname</th>
<td>2025-06-30</td>
</tr>
<tbody>
</tbody>
</table>

<section class="notoc">
<h5>Details generalisaties van OpenbaarToilet</h5>
<table id="informatiemodel_imibro_conceptueel_domein_overige_constructies_objecttype_openbaar_toilet_generalisatie_straatmeubilair" data-md-element="e91e67cb-367d-4893-b3b3-40c55d97b2b0" data-md-kind="Generalisatie" style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#OpenbaarToilet.generalisatie-Straatmeubilair</td>
</tr>
<tr data-md-field="subtype">
<th>Subtype</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_overige_constructies_objecttype_openbaar_toilet" data-md-ref="cf3a382f-02be-4136-ac8e-51e41e6885da">OpenbaarToilet</a>
</td>
</tr>
<tr data-md-field="supertype">
<th>Supertype</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_overige_constructies_objecttype_straatmeubilair" data-md-ref="6666f4fa-2e22-490e-81fc-ab7ac0a23674">Straatmeubilair</a>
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
<h5>Overzicht relaties van OpenbaarToilet</h5>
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
OpenbaarToilet <a class="link" href="#informatiemodel_imibro_conceptueel_domein_overige_constructies_objecttype_openbaar_toilet_generalisatie_straatmeubilair" data-md-ref="e91e67cb-367d-4893-b3b3-40c55d97b2b0">is specialisatie van</a>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_overige_constructies_objecttype_straatmeubilair" data-md-ref="6666f4fa-2e22-490e-81fc-ab7ac0a23674">Straatmeubilair</a>
</td>
<td>
Constructie ter inrichting van de openbare ruimte niet verbonden met ondergrondse objecten.</td>
</tr>
</tbody>
</table>
</section>

</section>

<section id="informatiemodel_imibro_conceptueel_domein_overige_constructies_objecttype_picknicktafel" data-md-element="c03e5132-71f7-4757-a24e-5dc40ce99bd4" data-md-kind="Objecttype">
<h5>Picknicktafel</h5>

<table style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#Picknicktafel</td>
</tr>
<tr data-md-field="naam">
<th>Naam</th>
<td>Picknicktafel</td>
</tr>
<tr data-md-field="herkomst" data-md-detail>
<th>Herkomst</th>
<td>EMSO</td>
</tr>
<tr data-md-field="definitie" data-md-definition>
<th>Definitie</th>
<td>Tafel met vaak daaraan gemonteerde zitbanken of stoelen die kan gebruikt worden om te picknicken, bedoeld voor openbaar gebruik en geplaatst in de openbare ruimte (vnl. in parken, plantsoenen, bossen en langs wegen).</td>
</tr>
<tr data-md-field="herkomstDefinitie" data-md-detail>
<th>Herkomst definitie</th>
<td>EMSO</td>
</tr>
<tr data-md-field="begrip">
<th>Begrip</th>
<td>
<a href="https://definities.geostandaarden.nl/ibro/id/begrip/picknicktafel">https://definities.geostandaarden.nl/ibro/id/begrip/picknicktafel</a></td>
</tr>
<tr data-md-field="datumOpname" data-md-detail>
<th>Datum opname</th>
<td>2025-06-30</td>
</tr>
<tbody>
</tbody>
</table>

<section class="notoc">
<h5>Details generalisaties van Picknicktafel</h5>
<table id="informatiemodel_imibro_conceptueel_domein_overige_constructies_objecttype_picknicktafel_generalisatie_straatmeubilair" data-md-element="acb90311-c6bc-4626-ad99-71b1b8a4b946" data-md-kind="Generalisatie" style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#Picknicktafel.generalisatie-Straatmeubilair</td>
</tr>
<tr data-md-field="subtype">
<th>Subtype</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_overige_constructies_objecttype_picknicktafel" data-md-ref="c03e5132-71f7-4757-a24e-5dc40ce99bd4">Picknicktafel</a>
</td>
</tr>
<tr data-md-field="supertype">
<th>Supertype</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_overige_constructies_objecttype_straatmeubilair" data-md-ref="6666f4fa-2e22-490e-81fc-ab7ac0a23674">Straatmeubilair</a>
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
<h5>Overzicht relaties van Picknicktafel</h5>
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
Picknicktafel <a class="link" href="#informatiemodel_imibro_conceptueel_domein_overige_constructies_objecttype_picknicktafel_generalisatie_straatmeubilair" data-md-ref="acb90311-c6bc-4626-ad99-71b1b8a4b946">is specialisatie van</a>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_overige_constructies_objecttype_straatmeubilair" data-md-ref="6666f4fa-2e22-490e-81fc-ab7ac0a23674">Straatmeubilair</a>
</td>
<td>
Constructie ter inrichting van de openbare ruimte niet verbonden met ondergrondse objecten.</td>
</tr>
</tbody>
</table>
</section>

</section>

<section id="informatiemodel_imibro_conceptueel_domein_overige_constructies_objecttype_speelvoorziening" data-md-element="f52e4a2a-9114-4596-ad7e-3b46feff9859" data-md-kind="Objecttype">
<h5>Speelvoorziening</h5>

<table style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#Speelvoorziening</td>
</tr>
<tr data-md-field="naam">
<th>Naam</th>
<td>Speelvoorziening</td>
</tr>
<tr data-md-field="herkomst" data-md-detail>
<th>Herkomst</th>
<td>EMSO</td>
</tr>
<tr data-md-field="definitie" data-md-definition>
<th>Definitie</th>
<td>Aard en nagelvast met de grond verbonden constructie in de openbare ruimte, bedoeld als speelmateriaal voor kinderen.</td>
</tr>
<tr data-md-field="herkomstDefinitie" data-md-detail>
<th>Herkomst definitie</th>
<td>EMSO</td>
</tr>
<tr data-md-field="begrip">
<th>Begrip</th>
<td>
<a href="https://definities.geostandaarden.nl/ibro/id/begrip/speelvoorziening">https://definities.geostandaarden.nl/ibro/id/begrip/speelvoorziening</a></td>
</tr>
<tr data-md-field="datumOpname" data-md-detail>
<th>Datum opname</th>
<td>2025-06-30</td>
</tr>
<tbody>
</tbody>
</table>

<section class="notoc">
<h5>Details generalisaties van Speelvoorziening</h5>
<table id="informatiemodel_imibro_conceptueel_domein_overige_constructies_objecttype_speelvoorziening_generalisatie_straatmeubilair" data-md-element="40563a74-f65d-451c-b44e-5673a9b0302a" data-md-kind="Generalisatie" style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#Speelvoorziening.generalisatie-Straatmeubilair</td>
</tr>
<tr data-md-field="subtype">
<th>Subtype</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_overige_constructies_objecttype_speelvoorziening" data-md-ref="f52e4a2a-9114-4596-ad7e-3b46feff9859">Speelvoorziening</a>
</td>
</tr>
<tr data-md-field="supertype">
<th>Supertype</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_overige_constructies_objecttype_straatmeubilair" data-md-ref="6666f4fa-2e22-490e-81fc-ab7ac0a23674">Straatmeubilair</a>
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
<h5>Overzicht relaties van Speelvoorziening</h5>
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
Speelvoorziening <a class="link" href="#informatiemodel_imibro_conceptueel_domein_overige_constructies_objecttype_speelvoorziening_generalisatie_straatmeubilair" data-md-ref="40563a74-f65d-451c-b44e-5673a9b0302a">is specialisatie van</a>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_overige_constructies_objecttype_straatmeubilair" data-md-ref="6666f4fa-2e22-490e-81fc-ab7ac0a23674">Straatmeubilair</a>
</td>
<td>
Constructie ter inrichting van de openbare ruimte niet verbonden met ondergrondse objecten.</td>
</tr>
</tbody>
</table>
</section>

</section>

<section id="informatiemodel_imibro_conceptueel_domein_overige_constructies_objecttype_zitelement" data-md-element="6993258f-f31a-48d6-a263-c210f928be4f" data-md-kind="Objecttype">
<h5>Zitelement</h5>

<table style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#Zitelement</td>
</tr>
<tr data-md-field="naam">
<th>Naam</th>
<td>Zitelement</td>
</tr>
<tr data-md-field="herkomst" data-md-detail>
<th>Herkomst</th>
<td>IMBOR</td>
</tr>
<tr data-md-field="definitie" data-md-definition>
<th>Definitie</th>
<td>Zit- of steunplaats voor één of meerdere personen, bedoeld voor openbaar gebruik en geplaatst in de openbare ruimte.</td>
</tr>
<tr data-md-field="herkomstDefinitie" data-md-detail>
<th>Herkomst definitie</th>
<td>IMBOR</td>
</tr>
<tr data-md-field="toelichting">
<th>Toelichting</th>
<td>Voornamelijk in parken, plantsoenen, bossen en langs wegen.</td>
</tr>
<tr data-md-field="begrip">
<th>Begrip</th>
<td>
<a href="https://definities.geostandaarden.nl/ibro/id/begrip/zitelement">https://definities.geostandaarden.nl/ibro/id/begrip/zitelement</a></td>
</tr>
<tr data-md-field="datumOpname" data-md-detail>
<th>Datum opname</th>
<td>2025-06-30</td>
</tr>
<tbody>
</tbody>
</table>

<section class="notoc">
<h5>Details generalisaties van Zitelement</h5>
<table id="informatiemodel_imibro_conceptueel_domein_overige_constructies_objecttype_zitelement_generalisatie_straatmeubilair" data-md-element="1c9b43ca-02fe-4be1-97bf-ed059eceb0e9" data-md-kind="Generalisatie" style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#Zitelement.generalisatie-Straatmeubilair</td>
</tr>
<tr data-md-field="subtype">
<th>Subtype</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_overige_constructies_objecttype_zitelement" data-md-ref="6993258f-f31a-48d6-a263-c210f928be4f">Zitelement</a>
</td>
</tr>
<tr data-md-field="supertype">
<th>Supertype</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_overige_constructies_objecttype_straatmeubilair" data-md-ref="6666f4fa-2e22-490e-81fc-ab7ac0a23674">Straatmeubilair</a>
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
<h5>Overzicht relaties van Zitelement</h5>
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
Zitelement <a class="link" href="#informatiemodel_imibro_conceptueel_domein_overige_constructies_objecttype_zitelement_generalisatie_straatmeubilair" data-md-ref="1c9b43ca-02fe-4be1-97bf-ed059eceb0e9">is specialisatie van</a>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_overige_constructies_objecttype_straatmeubilair" data-md-ref="6666f4fa-2e22-490e-81fc-ab7ac0a23674">Straatmeubilair</a>
</td>
<td>
Constructie ter inrichting van de openbare ruimte niet verbonden met ondergrondse objecten.</td>
</tr>
</tbody>
</table>
</section>

</section>
</section>

<section id="informatiemodel_imibro_conceptueel_domein_overige_constructies_objecttype_zwembad" data-md-element="8193e020-379e-432f-81ec-ea14e3819700" data-md-kind="Objecttype">
<h4>Zwembad</h4>

<table style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#Zwembad</td>
</tr>
<tr data-md-field="naam">
<th>Naam</th>
<td>Zwembad</td>
</tr>
<tr data-md-field="herkomst" data-md-detail>
<th>Herkomst</th>
<td>EMSO</td>
</tr>
<tr data-md-field="definitie" data-md-definition>
<th>Definitie</th>
<td>Constructie in de vorm van een bassin bedoeld om in te zwemmen.</td>
</tr>
<tr data-md-field="herkomstDefinitie" data-md-detail>
<th>Herkomst definitie</th>
<td>EMSO</td>
</tr>
<tr data-md-field="toelichting">
<th>Toelichting</th>
<td>In een later stadium zullen registratieregels worden opgesteld waarin een nadere invulling wordt gegeven aan de interpretatie die aan zwembad moet worden gegeven. Daarbij zal ook nader worden bepaald in welke gevallen overdekte zwembaden in de registratie worden opgenomen.</td>
</tr>
<tr data-md-field="begrip">
<th>Begrip</th>
<td>
<a href="https://definities.geostandaarden.nl/ibro/id/begrip/zwembad">https://definities.geostandaarden.nl/ibro/id/begrip/zwembad</a></td>
</tr>
<tr data-md-field="populatie">
<th>Populatie</th>
<td>Het betreft hier deels de bestaande populatie overig bouwwerk type bassin zoals deze is opgenomen in de basisregistratie grootschalige topografie.</td>
</tr>
<tr data-md-field="datumOpname" data-md-detail>
<th>Datum opname</th>
<td>2025-06-30</td>
</tr>
<tbody>
</tbody>
</table>

<section class="notoc">
<h5>Details generalisaties van Zwembad</h5>
<table id="informatiemodel_imibro_conceptueel_domein_overige_constructies_objecttype_zwembad_generalisatie_constructie" data-md-element="a4f80d09-aeed-4ce0-8abc-c46df8b5dbfa" data-md-kind="Generalisatie" style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#Zwembad.generalisatie-Constructie</td>
</tr>
<tr data-md-field="subtype">
<th>Subtype</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_overige_constructies_objecttype_zwembad" data-md-ref="8193e020-379e-432f-81ec-ea14e3819700">Zwembad</a>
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
<h5>Overzicht relaties van Zwembad</h5>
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
Zwembad <a class="link" href="#informatiemodel_imibro_conceptueel_domein_overige_constructies_objecttype_zwembad_generalisatie_constructie" data-md-ref="a4f80d09-aeed-4ce0-8abc-c46df8b5dbfa">is specialisatie van</a>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_kern_objecttype_constructie" data-md-ref="e7452541-acc2-4cf3-8663-7e7ec3c5a050">Constructie</a>
</td>
<td>
Gebouwd object dat direct of indirect met de bodem is verbonden en bedoeld is om ter plaatse te functioneren.</td>
</tr>
</tbody>
</table>
</section>

</section>
