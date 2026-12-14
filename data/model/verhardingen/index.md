<h2 id="informatiemodel_imibro_conceptueel_domein_verhardingen" data-md-element="9bd3411d-90a6-4a97-8730-ec8647b8d037" data-md-kind="Domein">Domein Verhardingen</h2>

<figure data-md-diagram="f3177518-f81b-4743-8f01-4f2e8ed1e2c2">
<div data-include="data/model/verhardingen/package-view.svg" data-include-format="html"><img src="data/model/verhardingen/package-view.png" alt="Domein Verhardingen" loading="lazy"></div>
<figcaption>Domein Verhardingen</figcaption>
</figure>

### Objecttypen

<section id="informatiemodel_imibro_conceptueel_domein_verhardingen_objecttype_verharding" data-md-element="4606da69-ae80-40ed-8e19-a0e9fb11eefb" data-md-kind="Objecttype">
<h4>Verharding</h4>

<table style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#Verharding</td>
</tr>
<tr data-md-field="naam">
<th>Naam</th>
<td>Verharding</td>
</tr>
<tr data-md-field="herkomst" data-md-detail>
<th>Herkomst</th>
<td>EMSO</td>
</tr>
<tr data-md-field="definitie" data-md-definition>
<th>Definitie</th>
<td>Een door egaliseren, verstevigen en/of verruwen voor het beoogde gebruik geschikt gemaakt oppervlak, bestaande uit in een of meer lagen over een bodem of onderliggende constructie aangelegd materiaal.</td>
</tr>
<tr data-md-field="herkomstDefinitie" data-md-detail>
<th>Herkomst definitie</th>
<td>NEN 3610:2022 nl</td>
</tr>
<tr data-md-field="toelichting">
<th>Toelichting</th>
<td>Dit objecttype is gelijk aan het objecttype Verharding uit NEN 3610, maar is opgenomen als specialisatie daarvan omdat er specifieke kenmerken voor zijn gedefinieerd.
Een verhardingsvlak bestaat uit één Type verharding. Het gaat hierbij over het Type verharding waarmee het vlak overwegend is bedekt.</td>
</tr>
<tr data-md-field="begrip">
<th>Begrip</th>
<td>
<a href="https://definities.geostandaarden.nl/ibro/id/begrip/verharding">https://definities.geostandaarden.nl/ibro/id/begrip/verharding</a></td>
</tr>
<tr data-md-field="populatie">
<th>Populatie</th>
<td>Het betreft hier een selectie van de bestaande populatie fysieke voorkomen van wegdelen, ondersteunende wegdelen en onbegroeide terreindelen zoals deze is opgenomen in de basisregistratie grootschalige topografie.</td>
</tr>
<tr data-md-field="datumOpname" data-md-detail>
<th>Datum opname</th>
<td>2025-06-30</td>
</tr>
<tbody>
</tbody>
</table>

<section class="notoc">
<h5>Details generalisaties van Verharding</h5>
<table id="informatiemodel_imibro_conceptueel_domein_verhardingen_objecttype_verharding_generalisatie_verharding" data-md-element="4b9fadc0-1367-476f-94d4-219c359881e0" data-md-kind="Generalisatie" style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#Verharding.generalisatie-Verharding</td>
</tr>
<tr data-md-field="subtype">
<th>Subtype</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_verhardingen_objecttype_verharding" data-md-ref="4606da69-ae80-40ed-8e19-a0e9fb11eefb">Verharding</a>
</td>
</tr>
<tr data-md-field="supertype">
<th>Supertype</th>
<td>
<a class="link" href="#informatiemodel_nen3610_domein_semantisch_model_objecttype_verharding" data-md-ref="c5f66158-f38d-4710-9ed7-308f41a037f0">Verharding (NEN 3610:2022 - Basismodel geo-informatie)</a>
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
<table id="informatiemodel_imibro_conceptueel_domein_verhardingen_objecttype_verharding_generalisatie_constructie" data-md-element="d2c2c7a7-dd20-4557-98fd-a1c6454b9a07" data-md-kind="Generalisatie" style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#Verharding.generalisatie-Constructie</td>
</tr>
<tr data-md-field="subtype">
<th>Subtype</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_verhardingen_objecttype_verharding" data-md-ref="4606da69-ae80-40ed-8e19-a0e9fb11eefb">Verharding</a>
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
<h5>Overzicht relaties van Verharding</h5>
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
Verharding <a class="link" href="#informatiemodel_imibro_conceptueel_domein_verhardingen_objecttype_verharding_generalisatie_verharding" data-md-ref="4b9fadc0-1367-476f-94d4-219c359881e0">is specialisatie van</a>
<a class="link" href="#informatiemodel_nen3610_domein_semantisch_model_objecttype_verharding" data-md-ref="c5f66158-f38d-4710-9ed7-308f41a037f0">Verharding (NEN 3610:2022 - Basismodel geo-informatie)</a>
</td>
<td>
Een door egaliseren, verstevigen en/of verruwen voor het beoogde gebruik geschikt gemaakt oppervlak, bestaande uit in een of meer lagen over een bodem of onderliggende constructie aangelegd materiaal.</td>
</tr>
<tr>
<td>
Verharding <a class="link" href="#informatiemodel_imibro_conceptueel_domein_verhardingen_objecttype_verharding_generalisatie_constructie" data-md-ref="d2c2c7a7-dd20-4557-98fd-a1c6454b9a07">is specialisatie van</a>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_kern_objecttype_constructie" data-md-ref="e7452541-acc2-4cf3-8663-7e7ec3c5a050">Constructie</a>
</td>
<td>
Gebouwd object dat direct of indirect met de bodem is verbonden en bedoeld is om ter plaatse te functioneren.</td>
</tr>
</tbody>
</table>
</section>

<section id="informatiemodel_imibro_conceptueel_domein_verhardingen_objecttype_asfaltverharding" data-md-element="8de1b239-9f2c-496b-8fe0-4c05308679b7" data-md-kind="Objecttype">
<h5>Asfaltverharding</h5>

<table style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#Asfaltverharding</td>
</tr>
<tr data-md-field="naam">
<th>Naam</th>
<td>Asfaltverharding</td>
</tr>
<tr data-md-field="herkomst" data-md-detail>
<th>Herkomst</th>
<td>EMSO</td>
</tr>
<tr data-md-field="definitie" data-md-definition>
<th>Definitie</th>
<td>Gesloten verharding bestaande uit asfaltbeton of andere met bitumen gebonden materialen.</td>
</tr>
<tr data-md-field="herkomstDefinitie" data-md-detail>
<th>Herkomst definitie</th>
<td>EMSO</td>
</tr>
<tr data-md-field="begrip">
<th>Begrip</th>
<td>
<a href="https://definities.geostandaarden.nl/ibro/id/begrip/asfaltverharding">https://definities.geostandaarden.nl/ibro/id/begrip/asfaltverharding</a></td>
</tr>
<tr data-md-field="datumOpname" data-md-detail>
<th>Datum opname</th>
<td>2025-06-30</td>
</tr>
<tbody>
</tbody>
</table>

<section class="notoc">
<h5>Details generalisaties van Asfaltverharding</h5>
<table id="informatiemodel_imibro_conceptueel_domein_verhardingen_objecttype_asfaltverharding_generalisatie_verharding" data-md-element="7acd1acb-121f-485f-95d2-056066ddb60e" data-md-kind="Generalisatie" style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#Asfaltverharding.generalisatie-Verharding</td>
</tr>
<tr data-md-field="subtype">
<th>Subtype</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_verhardingen_objecttype_asfaltverharding" data-md-ref="8de1b239-9f2c-496b-8fe0-4c05308679b7">Asfaltverharding</a>
</td>
</tr>
<tr data-md-field="supertype">
<th>Supertype</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_verhardingen_objecttype_verharding" data-md-ref="4606da69-ae80-40ed-8e19-a0e9fb11eefb">Verharding</a>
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
<h5>Overzicht relaties van Asfaltverharding</h5>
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
Asfaltverharding <a class="link" href="#informatiemodel_imibro_conceptueel_domein_verhardingen_objecttype_asfaltverharding_generalisatie_verharding" data-md-ref="7acd1acb-121f-485f-95d2-056066ddb60e">is specialisatie van</a>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_verhardingen_objecttype_verharding" data-md-ref="4606da69-ae80-40ed-8e19-a0e9fb11eefb">Verharding</a>
</td>
<td>
Een door egaliseren, verstevigen en/of verruwen voor het beoogde gebruik geschikt gemaakt oppervlak, bestaande uit in een of meer lagen over een bodem of onderliggende constructie aangelegd materiaal.</td>
</tr>
</tbody>
</table>
</section>

</section>

<section id="informatiemodel_imibro_conceptueel_domein_verhardingen_objecttype_betonverharding" data-md-element="d6770056-102c-4035-a547-0435e59c459d" data-md-kind="Objecttype">
<h5>Betonverharding</h5>

<table style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#Betonverharding</td>
</tr>
<tr data-md-field="naam">
<th>Naam</th>
<td>Betonverharding</td>
</tr>
<tr data-md-field="herkomst" data-md-detail>
<th>Herkomst</th>
<td>EMSO</td>
</tr>
<tr data-md-field="definitie" data-md-definition>
<th>Definitie</th>
<td>Gesloten verharding bestaande uit gewapend of ongewapend beton.</td>
</tr>
<tr data-md-field="herkomstDefinitie" data-md-detail>
<th>Herkomst definitie</th>
<td>EMSO</td>
</tr>
<tr data-md-field="begrip">
<th>Begrip</th>
<td>
<a href="https://definities.geostandaarden.nl/ibro/id/begrip/betonverharding">https://definities.geostandaarden.nl/ibro/id/begrip/betonverharding</a></td>
</tr>
<tr data-md-field="datumOpname" data-md-detail>
<th>Datum opname</th>
<td>2025-06-30</td>
</tr>
<tbody>
</tbody>
</table>

<section class="notoc">
<h5>Details generalisaties van Betonverharding</h5>
<table id="informatiemodel_imibro_conceptueel_domein_verhardingen_objecttype_betonverharding_generalisatie_verharding" data-md-element="1ff28ffb-5c54-4261-9c00-e0cb8d03dfa7" data-md-kind="Generalisatie" style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#Betonverharding.generalisatie-Verharding</td>
</tr>
<tr data-md-field="subtype">
<th>Subtype</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_verhardingen_objecttype_betonverharding" data-md-ref="d6770056-102c-4035-a547-0435e59c459d">Betonverharding</a>
</td>
</tr>
<tr data-md-field="supertype">
<th>Supertype</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_verhardingen_objecttype_verharding" data-md-ref="4606da69-ae80-40ed-8e19-a0e9fb11eefb">Verharding</a>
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
<h5>Overzicht relaties van Betonverharding</h5>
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
Betonverharding <a class="link" href="#informatiemodel_imibro_conceptueel_domein_verhardingen_objecttype_betonverharding_generalisatie_verharding" data-md-ref="1ff28ffb-5c54-4261-9c00-e0cb8d03dfa7">is specialisatie van</a>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_verhardingen_objecttype_verharding" data-md-ref="4606da69-ae80-40ed-8e19-a0e9fb11eefb">Verharding</a>
</td>
<td>
Een door egaliseren, verstevigen en/of verruwen voor het beoogde gebruik geschikt gemaakt oppervlak, bestaande uit in een of meer lagen over een bodem of onderliggende constructie aangelegd materiaal.</td>
</tr>
</tbody>
</table>
</section>

</section>

<section id="informatiemodel_imibro_conceptueel_domein_verhardingen_objecttype_elementenverharding" data-md-element="71d0d863-2d24-4feb-bb7f-f830bc20b683" data-md-kind="Objecttype">
<h5>Elementenverharding</h5>

<table style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#Elementenverharding</td>
</tr>
<tr data-md-field="naam">
<th>Naam</th>
<td>Elementenverharding</td>
</tr>
<tr data-md-field="herkomst" data-md-detail>
<th>Herkomst</th>
<td>EMSO</td>
</tr>
<tr data-md-field="definitie" data-md-definition>
<th>Definitie</th>
<td>Open verharding opgebouwd uit losse elementen die in meer of mindere mate met elkaar verbonden zijn.</td>
</tr>
<tr data-md-field="herkomstDefinitie" data-md-detail>
<th>Herkomst definitie</th>
<td>EMSO</td>
</tr>
<tr data-md-field="begrip">
<th>Begrip</th>
<td>
<a href="https://definities.geostandaarden.nl/ibro/id/begrip/elementenverharding">https://definities.geostandaarden.nl/ibro/id/begrip/elementenverharding</a></td>
</tr>
<tr data-md-field="datumOpname" data-md-detail>
<th>Datum opname</th>
<td>2025-06-30</td>
</tr>
<tbody>
</tbody>
</table>

<section class="notoc">
<h5>Details generalisaties van Elementenverharding</h5>
<table id="informatiemodel_imibro_conceptueel_domein_verhardingen_objecttype_elementenverharding_generalisatie_verharding" data-md-element="fa7e1a6b-3779-4aab-9f0f-29f6660c5054" data-md-kind="Generalisatie" style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#Elementenverharding.generalisatie-Verharding</td>
</tr>
<tr data-md-field="subtype">
<th>Subtype</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_verhardingen_objecttype_elementenverharding" data-md-ref="71d0d863-2d24-4feb-bb7f-f830bc20b683">Elementenverharding</a>
</td>
</tr>
<tr data-md-field="supertype">
<th>Supertype</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_verhardingen_objecttype_verharding" data-md-ref="4606da69-ae80-40ed-8e19-a0e9fb11eefb">Verharding</a>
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
<h5>Overzicht relaties van Elementenverharding</h5>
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
Elementenverharding <a class="link" href="#informatiemodel_imibro_conceptueel_domein_verhardingen_objecttype_elementenverharding_generalisatie_verharding" data-md-ref="fa7e1a6b-3779-4aab-9f0f-29f6660c5054">is specialisatie van</a>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_verhardingen_objecttype_verharding" data-md-ref="4606da69-ae80-40ed-8e19-a0e9fb11eefb">Verharding</a>
</td>
<td>
Een door egaliseren, verstevigen en/of verruwen voor het beoogde gebruik geschikt gemaakt oppervlak, bestaande uit in een of meer lagen over een bodem of onderliggende constructie aangelegd materiaal.</td>
</tr>
</tbody>
</table>
</section>

</section>

<section id="informatiemodel_imibro_conceptueel_domein_verhardingen_objecttype_halfverharding" data-md-element="4d8dfd94-e721-499f-ad7e-f3b081e8524e" data-md-kind="Objecttype">
<h5>Halfverharding</h5>

<table style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#Halfverharding</td>
</tr>
<tr data-md-field="naam">
<th>Naam</th>
<td>Halfverharding</td>
</tr>
<tr data-md-field="herkomst" data-md-detail>
<th>Herkomst</th>
<td>EMSO</td>
</tr>
<tr data-md-field="definitie" data-md-definition>
<th>Definitie</th>
<td>Open verharding bestaande uit onsamenhangend materiaal dat meer draagkracht levert dan de originele grond.</td>
</tr>
<tr data-md-field="herkomstDefinitie" data-md-detail>
<th>Herkomst definitie</th>
<td>EMSO</td>
</tr>
<tr data-md-field="begrip">
<th>Begrip</th>
<td>
<a href="https://definities.geostandaarden.nl/ibro/id/begrip/halfverharding">https://definities.geostandaarden.nl/ibro/id/begrip/halfverharding</a></td>
</tr>
<tr data-md-field="datumOpname" data-md-detail>
<th>Datum opname</th>
<td>2025-06-30</td>
</tr>
<tbody>
</tbody>
</table>

<section class="notoc">
<h5>Details generalisaties van Halfverharding</h5>
<table id="informatiemodel_imibro_conceptueel_domein_verhardingen_objecttype_halfverharding_generalisatie_verharding" data-md-element="e41f44e3-c95a-4f00-9c69-a5e6fd30ac8d" data-md-kind="Generalisatie" style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#Halfverharding.generalisatie-Verharding</td>
</tr>
<tr data-md-field="subtype">
<th>Subtype</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_verhardingen_objecttype_halfverharding" data-md-ref="4d8dfd94-e721-499f-ad7e-f3b081e8524e">Halfverharding</a>
</td>
</tr>
<tr data-md-field="supertype">
<th>Supertype</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_verhardingen_objecttype_verharding" data-md-ref="4606da69-ae80-40ed-8e19-a0e9fb11eefb">Verharding</a>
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
<h5>Overzicht relaties van Halfverharding</h5>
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
Halfverharding <a class="link" href="#informatiemodel_imibro_conceptueel_domein_verhardingen_objecttype_halfverharding_generalisatie_verharding" data-md-ref="e41f44e3-c95a-4f00-9c69-a5e6fd30ac8d">is specialisatie van</a>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_verhardingen_objecttype_verharding" data-md-ref="4606da69-ae80-40ed-8e19-a0e9fb11eefb">Verharding</a>
</td>
<td>
Een door egaliseren, verstevigen en/of verruwen voor het beoogde gebruik geschikt gemaakt oppervlak, bestaande uit in een of meer lagen over een bodem of onderliggende constructie aangelegd materiaal.</td>
</tr>
</tbody>
</table>
</section>

</section>

<section id="informatiemodel_imibro_conceptueel_domein_verhardingen_objecttype_kunststofverharding" data-md-element="70916ea4-e930-41df-8b98-3f8acaccff5a" data-md-kind="Objecttype">
<h5>Kunststofverharding</h5>

<table style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#Kunststofverharding</td>
</tr>
<tr data-md-field="naam">
<th>Naam</th>
<td>Kunststofverharding</td>
</tr>
<tr data-md-field="herkomst" data-md-detail>
<th>Herkomst</th>
<td>EMSO</td>
</tr>
<tr data-md-field="definitie" data-md-definition>
<th>Definitie</th>
<td>Verharding bestaande uit een synthetisch vervaardigd materiaal.</td>
</tr>
<tr data-md-field="herkomstDefinitie" data-md-detail>
<th>Herkomst definitie</th>
<td>EMSO</td>
</tr>
<tr data-md-field="begrip">
<th>Begrip</th>
<td>
<a href="https://definities.geostandaarden.nl/ibro/id/begrip/kunststofverharding">https://definities.geostandaarden.nl/ibro/id/begrip/kunststofverharding</a></td>
</tr>
<tr data-md-field="datumOpname" data-md-detail>
<th>Datum opname</th>
<td>2025-06-30</td>
</tr>
<tbody>
</tbody>
</table>

<section class="notoc">
<h5>Details generalisaties van Kunststofverharding</h5>
<table id="informatiemodel_imibro_conceptueel_domein_verhardingen_objecttype_kunststofverharding_generalisatie_verharding" data-md-element="cc33f498-17cb-4582-830c-ace58fda2474" data-md-kind="Generalisatie" style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#Kunststofverharding.generalisatie-Verharding</td>
</tr>
<tr data-md-field="subtype">
<th>Subtype</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_verhardingen_objecttype_kunststofverharding" data-md-ref="70916ea4-e930-41df-8b98-3f8acaccff5a">Kunststofverharding</a>
</td>
</tr>
<tr data-md-field="supertype">
<th>Supertype</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_verhardingen_objecttype_verharding" data-md-ref="4606da69-ae80-40ed-8e19-a0e9fb11eefb">Verharding</a>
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
<h5>Overzicht relaties van Kunststofverharding</h5>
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
Kunststofverharding <a class="link" href="#informatiemodel_imibro_conceptueel_domein_verhardingen_objecttype_kunststofverharding_generalisatie_verharding" data-md-ref="cc33f498-17cb-4582-830c-ace58fda2474">is specialisatie van</a>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_verhardingen_objecttype_verharding" data-md-ref="4606da69-ae80-40ed-8e19-a0e9fb11eefb">Verharding</a>
</td>
<td>
Een door egaliseren, verstevigen en/of verruwen voor het beoogde gebruik geschikt gemaakt oppervlak, bestaande uit in een of meer lagen over een bodem of onderliggende constructie aangelegd materiaal.</td>
</tr>
</tbody>
</table>
</section>

</section>

<section id="informatiemodel_imibro_conceptueel_domein_verhardingen_objecttype_onverhard" data-md-element="291fd6fe-3ce9-4054-bf58-8ce4934c3fe6" data-md-kind="Objecttype">
<h5>Onverhard</h5>

<table style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#Onverhard</td>
</tr>
<tr data-md-field="naam">
<th>Naam</th>
<td>Onverhard</td>
</tr>
<tr data-md-field="herkomst" data-md-detail>
<th>Herkomst</th>
<td>EMSO</td>
</tr>
<tr data-md-field="definitie" data-md-definition>
<th>Definitie</th>
<td>Verharding bestaande uit natuurlijke materialen met een onverhard karakter.</td>
</tr>
<tr data-md-field="herkomstDefinitie" data-md-detail>
<th>Herkomst definitie</th>
<td>EMSO</td>
</tr>
<tr data-md-field="begrip">
<th>Begrip</th>
<td>
 https://definities.geostandaarden.nl/ibro/id/begrip/onverhard</td>
</tr>
<tr data-md-field="populatie">
<th>Populatie</th>
<td>Het betreft hier een selectie van de bestaande populatie fysieke voorkomen van wegdelen en ondersteunende wegdelen zoals deze is opgenomen in de basisregistratie grootschalige topografie.</td>
</tr>
<tr data-md-field="datumOpname" data-md-detail>
<th>Datum opname</th>
<td>2025-06-30</td>
</tr>
<tbody>
</tbody>
</table>

<section class="notoc">
<h5>Details generalisaties van Onverhard</h5>
<table id="informatiemodel_imibro_conceptueel_domein_verhardingen_objecttype_onverhard_generalisatie_verharding" data-md-element="8da63b79-28db-4305-98fa-bbe2c56ec933" data-md-kind="Generalisatie" style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#Onverhard.generalisatie-Verharding</td>
</tr>
<tr data-md-field="subtype">
<th>Subtype</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_verhardingen_objecttype_onverhard" data-md-ref="291fd6fe-3ce9-4054-bf58-8ce4934c3fe6">Onverhard</a>
</td>
</tr>
<tr data-md-field="supertype">
<th>Supertype</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_verhardingen_objecttype_verharding" data-md-ref="4606da69-ae80-40ed-8e19-a0e9fb11eefb">Verharding</a>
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
<h5>Overzicht relaties van Onverhard</h5>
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
Onverhard <a class="link" href="#informatiemodel_imibro_conceptueel_domein_verhardingen_objecttype_onverhard_generalisatie_verharding" data-md-ref="8da63b79-28db-4305-98fa-bbe2c56ec933">is specialisatie van</a>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_verhardingen_objecttype_verharding" data-md-ref="4606da69-ae80-40ed-8e19-a0e9fb11eefb">Verharding</a>
</td>
<td>
Een door egaliseren, verstevigen en/of verruwen voor het beoogde gebruik geschikt gemaakt oppervlak, bestaande uit in een of meer lagen over een bodem of onderliggende constructie aangelegd materiaal.</td>
</tr>
</tbody>
</table>
</section>

</section>
</section>
