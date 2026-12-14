<h2 id="informatiemodel_imibro_conceptueel_domein_bodem" data-md-element="f2312d64-2c6d-4771-959f-d9fe97da458c" data-md-kind="Domein">Domein Bodem</h2>

<figure data-md-diagram="cb216991-86ab-3daa-a0aa-5d877d597249">
<div data-include="data/model/bodem/package-view.svg" data-include-format="html"><img src="data/model/bodem/package-view.png" alt="Domein Bodem" loading="lazy"></div>
<figcaption>Domein Bodem</figcaption>
</figure>

### Objecttypen

<section id="informatiemodel_imibro_conceptueel_domein_bodem_objecttype_onbegroeide_grond" data-md-element="06ae4cf7-7d15-4e7f-be22-d0a11471c6ba" data-md-kind="Objecttype">
<h4>OnbegroeideGrond</h4>

<table style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#OnbegroeideGrond</td>
</tr>
<tr data-md-field="naam">
<th>Naam</th>
<td>OnbegroeideGrond</td>
</tr>
<tr data-md-field="alias">
<th>Alias</th>
<td>Onbegroeide grond</td>
</tr>
<tr data-md-field="herkomst" data-md-detail>
<th>Herkomst</th>
<td>EMSO</td>
</tr>
<tr data-md-field="definitie" data-md-definition>
<th>Definitie</th>
<td>Oppervlakte die niet bedekt is met enige vorm van begroeiing, water, verharding, gebouwen of andere constructies.</td>
</tr>
<tr data-md-field="herkomstDefinitie" data-md-detail>
<th>Herkomst definitie</th>
<td>EMSO</td>
</tr>
<tr data-md-field="toelichting">
<th>Toelichting</th>
<td>Onbegroeide grond is bewust niet bedekt.</td>
</tr>
<tr data-md-field="begrip">
<th>Begrip</th>
<td>
<a href="https://definities.geostandaarden.nl/ibro/id/begrip/onbegroeide_grond">https://definities.geostandaarden.nl/ibro/id/begrip/onbegroeide_grond</a></td>
</tr>
<tr data-md-field="populatie">
<th>Populatie</th>
<td>Het betreft hier ten opzichte van de bestaande basisregistraties een nieuw objecttype, grotendeels het bestaande fysieke voorkomen type onverhard of zand van OnbegroeidTerreindeel in de basisregistratie grootschalige topografie.</td>
</tr>
<tr data-md-field="datumOpname" data-md-detail>
<th>Datum opname</th>
<td>2025-06-30</td>
</tr>
<tbody>
</tbody>
</table>

<section class="notoc">
<h5>Details generalisaties van OnbegroeideGrond</h5>
<table id="informatiemodel_imibro_conceptueel_domein_bodem_objecttype_onbegroeide_grond_generalisatie_reeel_object" data-md-element="61291f0f-d924-4929-9ba0-c0f905a066e0" data-md-kind="Generalisatie" style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#Bodem:OnbegroeideGrond.generalisatie-ReeelObject</td>
</tr>
<tr data-md-field="subtype">
<th>Subtype</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_bodem_objecttype_onbegroeide_grond" data-md-ref="06ae4cf7-7d15-4e7f-be22-d0a11471c6ba">OnbegroeideGrond</a>
</td>
</tr>
<tr data-md-field="supertype">
<th>Supertype</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_kern_objecttype_reeel_object" data-md-ref="eb4e8b35-9c7d-47ed-80b7-526f428d64b8">ReeelObject</a>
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
<table id="informatiemodel_imibro_conceptueel_domein_bodem_objecttype_onbegroeide_grond_generalisatie_bodem" data-md-element="84072a30-8b64-4197-b1c7-1adb662edf57" data-md-kind="Generalisatie" style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#Bodem:OnbegroeideGrond.generalisatie-Bodem</td>
</tr>
<tr data-md-field="subtype">
<th>Subtype</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_bodem_objecttype_onbegroeide_grond" data-md-ref="06ae4cf7-7d15-4e7f-be22-d0a11471c6ba">OnbegroeideGrond</a>
</td>
</tr>
<tr data-md-field="supertype">
<th>Supertype</th>
<td>
<a class="link" href="#informatiemodel_nen3610_domein_semantisch_model_objecttype_bodem" data-md-ref="d46df904-7a53-4485-80a0-4df782e5154a">Bodem (NEN 3610:2022 - Basismodel geo-informatie)</a>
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
<h5>Overzicht relaties van OnbegroeideGrond</h5>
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
OnbegroeideGrond <a class="link" href="#informatiemodel_imibro_conceptueel_domein_bodem_objecttype_onbegroeide_grond_generalisatie_reeel_object" data-md-ref="61291f0f-d924-4929-9ba0-c0f905a066e0">is specialisatie van</a>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_kern_objecttype_reeel_object" data-md-ref="eb4e8b35-9c7d-47ed-80b7-526f428d64b8">ReeelObject</a>
</td>
<td>
Geo-object dat zich geheel materieel manifesteert.</td>
</tr>
<tr>
<td>
OnbegroeideGrond <a class="link" href="#informatiemodel_imibro_conceptueel_domein_bodem_objecttype_onbegroeide_grond_generalisatie_bodem" data-md-ref="84072a30-8b64-4197-b1c7-1adb662edf57">is specialisatie van</a>
<a class="link" href="#informatiemodel_nen3610_domein_semantisch_model_objecttype_bodem" data-md-ref="d46df904-7a53-4485-80a0-4df782e5154a">Bodem (NEN 3610:2022 - Basismodel geo-informatie)</a>
</td>
<td>
Bovenste deel van de aarde, exclusief oppervlaktewater.</td>
</tr>
</tbody>
</table>
</section>

</section>
