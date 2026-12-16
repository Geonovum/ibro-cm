<h2 id="informatiemodel_imibro_conceptueel_domein_kern" data-md-element="828c276f-9130-4538-8df0-72ac24cf755f" data-md-kind="Domein">Domein Kern</h2>

<figure data-md-diagram="d95c9bd9-d92a-38a0-a5f8-d9ace9525ada">
<div data-include="data/model/kern/package-view.svg" data-include-format="html"><img src="data/model/kern/package-view.png" alt="Domein Kern" loading="lazy"></div>
<figcaption>Domein Kern</figcaption>
</figure>

### Objecttypen

<section id="informatiemodel_imibro_conceptueel_domein_kern_objecttype_object" data-md-element="480789d2-5079-47d0-bd1d-4e8e24e214a4" data-md-kind="Objecttype">
<h4>Object</h4>

<table style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#Object</td>
</tr>
<tr data-md-field="naam">
<th>Naam</th>
<td>Object</td>
</tr>
<tr data-md-field="herkomst" data-md-detail>
<th>Herkomst</th>
<td>NEN 3610:2022 nl</td>
</tr>
<tr data-md-field="definitie" data-md-definition>
<th>Definitie</th>
<td>Een fenomeen in de werkelijkheid dat direct of indirect is geassocieerd met een locatie relatief ten opzichte van de aarde.</td>
</tr>
<tr data-md-field="herkomstDefinitie" data-md-detail>
<th>Herkomst definitie</th>
<td>NEN 3610:2022 nl</td>
</tr>
<tr data-md-field="begrip">
<th>Begrip</th>
<td>
<a href="http://definities.geostandaarden.nl/nen3610-2022/id/begrip/object">http://definities.geostandaarden.nl/nen3610-2022/id/begrip/object</a></td>
</tr>
<tr data-md-field="datumOpname" data-md-detail>
<th>Datum opname</th>
<td>2025-06-30</td>
</tr>
<tbody>
</tbody>
</table>

<section class="notoc">
<h5>Details generalisaties van Object</h5>
<table id="informatiemodel_imibro_conceptueel_domein_kern_objecttype_object_generalisatie_geo_object" data-md-element="09e6d3d2-fb9c-4987-8908-543038f0ea55" data-md-kind="Generalisatie" style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#Object.generalisatie-GeoObject</td>
</tr>
<tr data-md-field="subtype">
<th>Subtype</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_kern_objecttype_object" data-md-ref="480789d2-5079-47d0-bd1d-4e8e24e214a4">Object</a>
</td>
</tr>
<tr data-md-field="supertype">
<th>Supertype</th>
<td>
<a class="link" href="#informatiemodel_nen3610_domein_semantisch_model_objecttype_geo_object" data-md-ref="fb9d0a3e-d8da-4752-a44d-65f58c3f8fee">GeoObject (NEN 3610:2022 - Basismodel geo-informatie)</a>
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
<h5>Overzicht relaties van Object</h5>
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
Object <a class="link" href="#informatiemodel_imibro_conceptueel_domein_kern_objecttype_object_relatiesoort_heeft_netwerkverwijzing" data-md-ref="0d01c46b-8b1a-42c9-b8ff-f499c8b441e6">heeftNetwerkverwijzing</a>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_netwerk_objecttype_netwerkverwijzing" data-md-ref="640d5103-5f29-4c2f-8c45-5fc330523dde">Netwerkverwijzing</a>
[ 0..* ]
</td>
<td>
Netwerkverwijzing die een object heeft.</td>
</tr>
<tr>
<td>
Object <a class="link" href="#informatiemodel_imibro_conceptueel_domein_kern_objecttype_object_generalisatie_geo_object" data-md-ref="09e6d3d2-fb9c-4987-8908-543038f0ea55">is specialisatie van</a>
<a class="link" href="#informatiemodel_nen3610_domein_semantisch_model_objecttype_geo_object" data-md-ref="fb9d0a3e-d8da-4752-a44d-65f58c3f8fee">GeoObject (NEN 3610:2022 - Basismodel geo-informatie)</a>
</td>
<td>
Een fenomeen in de werkelijkheid dat direct of indirect is geassocieerd met een locatie relatief ten opzichte van de aarde.</td>
</tr>
</tbody>
</table>
</section>

<section class="notoc">
<h5>Details Relatiesoorten van Object</h5>
<section class="notoc" id="informatiemodel_imibro_conceptueel_domein_kern_objecttype_object_relatiesoort_heeft_netwerkverwijzing" data-md-element="0d01c46b-8b1a-42c9-b8ff-f499c8b441e6" data-md-kind="Relatiesoort">
<h6>heeftNetwerkverwijzing</h6>
<p><strong>Relatiesoort heeftNetwerkverwijzing van <a class="link" href="#informatiemodel_imibro_conceptueel_domein_kern_objecttype_object" data-md-ref="480789d2-5079-47d0-bd1d-4e8e24e214a4">Object</a></strong></p><table style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#heeftNetwerkverwijzing</td>
</tr>
<tr data-md-field="naam">
<th>Naam</th>
<td>heeftNetwerkverwijzing</td>
</tr>
<tr data-md-field="alias">
<th>Alias</th>
<td>heeft netwerkverwijzing</td>
</tr>
<tr data-md-field="herkomst" data-md-detail>
<th>Herkomst</th>
<td>EMSO</td>
</tr>
<tr data-md-field="definitie" data-md-definition>
<th>Definitie</th>
<td>Netwerkverwijzing die een object heeft.</td>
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
<td>1</td>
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
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_kern_objecttype_object" data-md-ref="480789d2-5079-47d0-bd1d-4e8e24e214a4">Object</a>
</td>
</tr>
<tr data-md-field="doel">
<th>Doel</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_netwerk_objecttype_netwerkverwijzing" data-md-ref="640d5103-5f29-4c2f-8c45-5fc330523dde">Netwerkverwijzing</a>
</td>
</tr>
<tbody>
</tbody>
</table>
</section>
</section>

<section id="informatiemodel_imibro_conceptueel_domein_kern_objecttype_reeel_object" data-md-element="eb4e8b35-9c7d-47ed-80b7-526f428d64b8" data-md-kind="Objecttype">
<h5>ReeelObject</h5>

<table style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#ReeelObject</td>
</tr>
<tr data-md-field="naam">
<th>Naam</th>
<td>ReeelObject</td>
</tr>
<tr data-md-field="alias">
<th>Alias</th>
<td>Reëel object</td>
</tr>
<tr data-md-field="herkomst" data-md-detail>
<th>Herkomst</th>
<td>EMSO</td>
</tr>
<tr data-md-field="definitie" data-md-definition>
<th>Definitie</th>
<td>Geo-object dat zich geheel materieel manifesteert.</td>
</tr>
<tr data-md-field="herkomstDefinitie" data-md-detail>
<th>Herkomst definitie</th>
<td>NEN 3610:2022 nl</td>
</tr>
<tr data-md-field="toelichting">
<th>Toelichting</th>
<td>Dit objecttype is gelijk aan het objecttype Reëel object uit NEN 3610, maar is opgenomen als specialisatie daarvan omdat er specifieke kenmerken voor zijn gedefinieerd.</td>
</tr>
<tr data-md-field="begrip">
<th>Begrip</th>
<td>
<a href="http://definities.geostandaarden.nl/nen3610-2022/id/begrip/reeel_object">http://definities.geostandaarden.nl/nen3610-2022/id/begrip/reeel_object</a></td>
</tr>
<tr data-md-field="datumOpname" data-md-detail>
<th>Datum opname</th>
<td>2025-06-30</td>
</tr>
<tbody>
</tbody>
</table>

<section class="notoc">
<h5>Details generalisaties van ReeelObject</h5>
<table id="informatiemodel_imibro_conceptueel_domein_kern_objecttype_reeel_object_generalisatie_reeel_object" data-md-element="313b35bc-e015-4fb6-87bb-c7537233d6b3" data-md-kind="Generalisatie" style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#ReeelObject.generalisatie-ReeelObject</td>
</tr>
<tr data-md-field="subtype">
<th>Subtype</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_kern_objecttype_reeel_object" data-md-ref="eb4e8b35-9c7d-47ed-80b7-526f428d64b8">ReeelObject</a>
</td>
</tr>
<tr data-md-field="supertype">
<th>Supertype</th>
<td>
<a class="link" href="#informatiemodel_nen3610_domein_semantisch_model_objecttype_reeel_object" data-md-ref="a782b9cd-ec1d-4c74-82e6-b26ff4aa6c54">ReeelObject (NEN 3610:2022 - Basismodel geo-informatie)</a>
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
<table id="informatiemodel_imibro_conceptueel_domein_kern_objecttype_reeel_object_generalisatie_object" data-md-element="2581f5f2-9bba-4a38-bf06-a27230b22798" data-md-kind="Generalisatie" style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#ReeelObject.generalisatie-Object</td>
</tr>
<tr data-md-field="subtype">
<th>Subtype</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_kern_objecttype_reeel_object" data-md-ref="eb4e8b35-9c7d-47ed-80b7-526f428d64b8">ReeelObject</a>
</td>
</tr>
<tr data-md-field="supertype">
<th>Supertype</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_kern_objecttype_object" data-md-ref="480789d2-5079-47d0-bd1d-4e8e24e214a4">Object</a>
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
<h5>Overzicht attribuutsoorten van ReeelObject</h5>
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
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_kern_objecttype_reeel_object_attribuutsoort_status" data-md-ref="bd576182-4b1b-46e7-ab1e-0855511c2b2d">status</a>
</td>
<td>
Fase van de levenscyclus waarin een object zich bevindt.</td>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_kern_enumeratie_status_reeel_object" data-md-ref="aa361651-e3ee-4379-bf49-63b9312c1f77">StatusReeelObject</a>
</td>
<td>
1</td>
</tr>
<tr>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_kern_objecttype_reeel_object_attribuutsoort_geometrie" data-md-ref="480c8331-dcdb-43ad-8d58-a836eb6142b3">geometrie</a>
</td>
<td>
Geometrische representatie van een object.</td>
<td>
<a class="external-link" href="https://geonovum.github.io/iso-19107-datatypen/#global_class_ISO191072003Spatialschema_GM_Object"> GM_Object</a>
</td>
<td>
1..*</td>
</tr>
</tbody>
</table>
</section>

<section class="notoc">
<h5>Overzicht relaties van ReeelObject</h5>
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
ReeelObject <a class="link" href="#informatiemodel_imibro_conceptueel_domein_kern_objecttype_reeel_object_generalisatie_reeel_object" data-md-ref="313b35bc-e015-4fb6-87bb-c7537233d6b3">is specialisatie van</a>
<a class="link" href="#informatiemodel_nen3610_domein_semantisch_model_objecttype_reeel_object" data-md-ref="a782b9cd-ec1d-4c74-82e6-b26ff4aa6c54">ReeelObject (NEN 3610:2022 - Basismodel geo-informatie)</a>
</td>
<td>
Geo-object dat zich geheel materieel manifesteert.</td>
</tr>
<tr>
<td>
ReeelObject <a class="link" href="#informatiemodel_imibro_conceptueel_domein_kern_objecttype_reeel_object_generalisatie_object" data-md-ref="2581f5f2-9bba-4a38-bf06-a27230b22798">is specialisatie van</a>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_kern_objecttype_object" data-md-ref="480789d2-5079-47d0-bd1d-4e8e24e214a4">Object</a>
</td>
<td>
Een fenomeen in de werkelijkheid dat direct of indirect is geassocieerd met een locatie relatief ten opzichte van de aarde.</td>
</tr>
</tbody>
</table>
</section>

<section class="notoc">
<h5>Details attribuutsoorten van ReeelObject</h5>
<section class="notoc" id="informatiemodel_imibro_conceptueel_domein_kern_objecttype_reeel_object_attribuutsoort_status" data-md-element="bd576182-4b1b-46e7-ab1e-0855511c2b2d" data-md-kind="Attribuutsoort">
<h6>status</h6>
<p><strong>Attribuutsoort status van <a class="link" href="#informatiemodel_imibro_conceptueel_domein_kern_objecttype_reeel_object" data-md-ref="eb4e8b35-9c7d-47ed-80b7-526f428d64b8">ReeelObject</a></strong></p><table style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#status</td>
</tr>
<tr data-md-field="naam">
<th>Naam</th>
<td>status</td>
</tr>
<tr data-md-field="herkomst" data-md-detail>
<th>Herkomst</th>
<td>EMSO</td>
</tr>
<tr data-md-field="definitie" data-md-definition>
<th>Definitie</th>
<td>Fase van de levenscyclus waarin een object zich bevindt.</td>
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
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_kern_enumeratie_status_reeel_object" data-md-ref="aa361651-e3ee-4379-bf49-63b9312c1f77">StatusReeelObject</a>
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
<section class="notoc" id="informatiemodel_imibro_conceptueel_domein_kern_objecttype_reeel_object_attribuutsoort_geometrie" data-md-element="480c8331-dcdb-43ad-8d58-a836eb6142b3" data-md-kind="Attribuutsoort">
<h6>geometrie</h6>
<p><strong>Attribuutsoort geometrie van <a class="link" href="#informatiemodel_imibro_conceptueel_domein_kern_objecttype_reeel_object" data-md-ref="eb4e8b35-9c7d-47ed-80b7-526f428d64b8">ReeelObject</a></strong></p><table style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#geometrie</td>
</tr>
<tr data-md-field="naam">
<th>Naam</th>
<td>geometrie</td>
</tr>
<tr data-md-field="herkomst" data-md-detail>
<th>Herkomst</th>
<td>EMSO</td>
</tr>
<tr data-md-field="definitie" data-md-definition>
<th>Definitie</th>
<td>Geometrische representatie van een object.</td>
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
<a class="external-link" href="https://geonovum.github.io/iso-19107-datatypen/#global_class_ISO191072003Spatialschema_GM_Object"> GM_Object</a>
</td>
</tr>
<tr data-md-field="kardinaliteit">
<th>Kardinaliteit</th>
<td>1..*</td>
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

<section id="informatiemodel_imibro_conceptueel_domein_kern_objecttype_constructie" data-md-element="e7452541-acc2-4cf3-8663-7e7ec3c5a050" data-md-kind="Objecttype">
<h6>Constructie</h6>

<table style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#Constructie</td>
</tr>
<tr data-md-field="naam">
<th>Naam</th>
<td>Constructie</td>
</tr>
<tr data-md-field="herkomst" data-md-detail>
<th>Herkomst</th>
<td>EMSO</td>
</tr>
<tr data-md-field="definitie" data-md-definition>
<th>Definitie</th>
<td>Gebouwd object dat direct of indirect met de bodem is verbonden en bedoeld is om ter plaatse te functioneren.</td>
</tr>
<tr data-md-field="herkomstDefinitie" data-md-detail>
<th>Herkomst definitie</th>
<td>NEN 3610:2022 nl</td>
</tr>
<tr data-md-field="toelichting">
<th>Toelichting</th>
<td>Dit objecttype is gelijk aan het objecttype Constructie uit NEN 3610, maar is opgenomen als specialisatie daarvan omdat er specifieke kenmerken voor zijn gedefinieerd.</td>
</tr>
<tr data-md-field="begrip">
<th>Begrip</th>
<td>
<a href="https://definities.geostandaarden.nl/ibro/id/begrip/constructie">https://definities.geostandaarden.nl/ibro/id/begrip/constructie</a></td>
</tr>
<tr data-md-field="datumOpname" data-md-detail>
<th>Datum opname</th>
<td>2025-06-30</td>
</tr>
<tbody>
</tbody>
</table>

<section class="notoc">
<h5>Details generalisaties van Constructie</h5>
<table id="informatiemodel_imibro_conceptueel_domein_kern_objecttype_constructie_generalisatie_reeel_object" data-md-element="851a0bdd-da6b-46e7-939d-9fd8833c7acf" data-md-kind="Generalisatie" style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#Constructie.generalisatie-ReeelObject</td>
</tr>
<tr data-md-field="subtype">
<th>Subtype</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_kern_objecttype_constructie" data-md-ref="e7452541-acc2-4cf3-8663-7e7ec3c5a050">Constructie</a>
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
<table id="informatiemodel_imibro_conceptueel_domein_kern_objecttype_constructie_generalisatie_constructie" data-md-element="902342be-2551-456e-818a-0a6ce9033f06" data-md-kind="Generalisatie" style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#Constructie.generalisatie-Constructie</td>
</tr>
<tr data-md-field="subtype">
<th>Subtype</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_kern_objecttype_constructie" data-md-ref="e7452541-acc2-4cf3-8663-7e7ec3c5a050">Constructie</a>
</td>
</tr>
<tr data-md-field="supertype">
<th>Supertype</th>
<td>
<a class="link" href="#informatiemodel_nen3610_domein_semantisch_model_objecttype_constructie" data-md-ref="50512610-75a0-4946-88ea-260ecf19cdd7">Constructie (NEN 3610:2022 - Basismodel geo-informatie)</a>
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
<h5>Overzicht relaties van Constructie</h5>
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
Constructie <a class="link" href="#informatiemodel_imibro_conceptueel_domein_kern_objecttype_constructie_generalisatie_reeel_object" data-md-ref="851a0bdd-da6b-46e7-939d-9fd8833c7acf">is specialisatie van</a>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_kern_objecttype_reeel_object" data-md-ref="eb4e8b35-9c7d-47ed-80b7-526f428d64b8">ReeelObject</a>
</td>
<td>
Geo-object dat zich geheel materieel manifesteert.</td>
</tr>
<tr>
<td>
Constructie <a class="link" href="#informatiemodel_imibro_conceptueel_domein_kern_objecttype_constructie_generalisatie_constructie" data-md-ref="902342be-2551-456e-818a-0a6ce9033f06">is specialisatie van</a>
<a class="link" href="#informatiemodel_nen3610_domein_semantisch_model_objecttype_constructie" data-md-ref="50512610-75a0-4946-88ea-260ecf19cdd7">Constructie (NEN 3610:2022 - Basismodel geo-informatie)</a>
</td>
<td>
Gebouwd object dat direct of indirect met de bodem is verbonden en bedoeld is om ter plaatse te functioneren.</td>
</tr>
</tbody>
</table>
</section>

</section>

<section id="informatiemodel_imibro_conceptueel_domein_kern_objecttype_onbepaald_terrein" data-md-element="43b365b2-8acc-4c73-ba49-86041fcbeeb1" data-md-kind="Objecttype">
<h6>OnbepaaldTerrein</h6>

<table style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#OnbepaaldTerrein</td>
</tr>
<tr data-md-field="naam">
<th>Naam</th>
<td>OnbepaaldTerrein</td>
</tr>
<tr data-md-field="alias">
<th>Alias</th>
<td>Onbepaald terrein</td>
</tr>
<tr data-md-field="herkomst" data-md-detail>
<th>Herkomst</th>
<td>EMSO</td>
</tr>
<tr data-md-field="definitie" data-md-definition>
<th>Definitie</th>
<td>Fysiek begrensd en zichtbaar terrein dat bij een gebouw hoort, dat niet verder wordt gedetailleerd in andere reële objecten en dat bestaat uit een mengvorm van verharding, water, begroeiing en/of constructies.</td>
</tr>
<tr data-md-field="herkomstDefinitie" data-md-detail>
<th>Herkomst definitie</th>
<td>Gebaseerd op definitie van erf in BGT</td>
</tr>
<tr data-md-field="toelichting">
<th>Toelichting</th>
<td>In plaats van onbepaald terrein kan ter plaatse ook de reële topografie worden ingewonnen (vrijwillig).</td>
</tr>
<tr data-md-field="begrip">
<th>Begrip</th>
<td>
<a href="https://definities.geostandaarden.nl/ibro/id/begrip/onbepaald_terrein">https://definities.geostandaarden.nl/ibro/id/begrip/onbepaald_terrein</a></td>
</tr>
<tr data-md-field="populatie">
<th>Populatie</th>
<td>Het betreft hier de bestaande populatie Erf zoals deze is opgenomen in de basisregistratie grootschalige topografie.</td>
</tr>
<tr data-md-field="datumOpname" data-md-detail>
<th>Datum opname</th>
<td>2025-06-30</td>
</tr>
<tbody>
</tbody>
</table>

<section class="notoc">
<h5>Details generalisaties van OnbepaaldTerrein</h5>
<table id="informatiemodel_imibro_conceptueel_domein_kern_objecttype_onbepaald_terrein_generalisatie_reeel_object" data-md-element="3cd72660-805f-4fc5-a9fb-c3c137d7f919" data-md-kind="Generalisatie" style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#OnbepaaldTerrein.generalisatie-ReeelObject</td>
</tr>
<tr data-md-field="subtype">
<th>Subtype</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_kern_objecttype_onbepaald_terrein" data-md-ref="43b365b2-8acc-4c73-ba49-86041fcbeeb1">OnbepaaldTerrein</a>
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
</section>

<section class="notoc">
<h5>Overzicht relaties van OnbepaaldTerrein</h5>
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
OnbepaaldTerrein <a class="link" href="#informatiemodel_imibro_conceptueel_domein_kern_objecttype_onbepaald_terrein_generalisatie_reeel_object" data-md-ref="3cd72660-805f-4fc5-a9fb-c3c137d7f919">is specialisatie van</a>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_kern_objecttype_reeel_object" data-md-ref="eb4e8b35-9c7d-47ed-80b7-526f428d64b8">ReeelObject</a>
</td>
<td>
Geo-object dat zich geheel materieel manifesteert.</td>
</tr>
</tbody>
</table>
</section>

</section>
</section>

<section id="informatiemodel_imibro_conceptueel_domein_kern_objecttype_functionele_ruimte" data-md-element="ce0b2b12-0d4b-42d7-9301-26d771e0620d" data-md-kind="Objecttype">
<h5>FunctioneleRuimte</h5>

<table style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#FunctioneleRuimte</td>
</tr>
<tr data-md-field="naam">
<th>Naam</th>
<td>FunctioneleRuimte</td>
</tr>
<tr data-md-field="alias">
<th>Alias</th>
<td>Functionele ruimte</td>
</tr>
<tr data-md-field="herkomst" data-md-detail>
<th>Herkomst</th>
<td>EMSO</td>
</tr>
<tr data-md-field="definitie" data-md-definition>
<th>Definitie</th>
<td>Ruimte met een specifieke functie.</td>
</tr>
<tr data-md-field="herkomstDefinitie" data-md-detail>
<th>Herkomst definitie</th>
<td>NEN 3610:2022 nl</td>
</tr>
<tr data-md-field="toelichting">
<th>Toelichting</th>
<td>Dit objecttype is gelijk aan het objecttype Functionele ruimte uit NEN 3610, maar is opgenomen als specialisatie daarvan omdat er specifieke kenmerken voor zijn gedefinieerd.</td>
</tr>
<tr data-md-field="begrip">
<th>Begrip</th>
<td>
<a href="https://definities.geostandaarden.nl/ibro/id/begrip/functionele_ruimte">https://definities.geostandaarden.nl/ibro/id/begrip/functionele_ruimte</a></td>
</tr>
<tr data-md-field="datumOpname" data-md-detail>
<th>Datum opname</th>
<td>2025-06-30</td>
</tr>
<tbody>
</tbody>
</table>

<section class="notoc">
<h5>Details generalisaties van FunctioneleRuimte</h5>
<table id="informatiemodel_imibro_conceptueel_domein_kern_objecttype_functionele_ruimte_generalisatie_functionele_ruimte" data-md-element="0308de67-2aff-43bd-b193-dc31b3a903f8" data-md-kind="Generalisatie" style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#FunctioneleRuimte.generalisatie-FunctioneleRuimte</td>
</tr>
<tr data-md-field="subtype">
<th>Subtype</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_kern_objecttype_functionele_ruimte" data-md-ref="ce0b2b12-0d4b-42d7-9301-26d771e0620d">FunctioneleRuimte</a>
</td>
</tr>
<tr data-md-field="supertype">
<th>Supertype</th>
<td>
<a class="link" href="#informatiemodel_nen3610_domein_semantisch_model_objecttype_functionele_ruimte" data-md-ref="2f345df0-6fd2-4c27-98fe-0f2ef1973f86">FunctioneleRuimte (NEN 3610:2022 - Basismodel geo-informatie)</a>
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
<table id="informatiemodel_imibro_conceptueel_domein_kern_objecttype_functionele_ruimte_generalisatie_object" data-md-element="59e44453-d6ca-471a-be06-4b8f1ffb3061" data-md-kind="Generalisatie" style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#FunctioneleRuimte.generalisatie-Object</td>
</tr>
<tr data-md-field="subtype">
<th>Subtype</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_kern_objecttype_functionele_ruimte" data-md-ref="ce0b2b12-0d4b-42d7-9301-26d771e0620d">FunctioneleRuimte</a>
</td>
</tr>
<tr data-md-field="supertype">
<th>Supertype</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_kern_objecttype_object" data-md-ref="480789d2-5079-47d0-bd1d-4e8e24e214a4">Object</a>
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
<h5>Overzicht attribuutsoorten van FunctioneleRuimte</h5>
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
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_kern_objecttype_functionele_ruimte_attribuutsoort_status" data-md-ref="77940a35-8917-41b3-97e8-b0b9a8420406">status</a>
</td>
<td>
Fase van de levenscyclus waarin een object zich bevindt.</td>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_kern_enumeratie_status_functionele_ruimte" data-md-ref="979486ec-a614-4469-846b-9b51a620fe21">StatusFunctioneleRuimte</a>
</td>
<td>
1</td>
</tr>
</tbody>
</table>
</section>

<section class="notoc">
<h5>Overzicht relaties van FunctioneleRuimte</h5>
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
FunctioneleRuimte <a class="link" href="#informatiemodel_imibro_conceptueel_domein_kern_objecttype_functionele_ruimte_generalisatie_functionele_ruimte" data-md-ref="0308de67-2aff-43bd-b193-dc31b3a903f8">is specialisatie van</a>
<a class="link" href="#informatiemodel_nen3610_domein_semantisch_model_objecttype_functionele_ruimte" data-md-ref="2f345df0-6fd2-4c27-98fe-0f2ef1973f86">FunctioneleRuimte (NEN 3610:2022 - Basismodel geo-informatie)</a>
</td>
<td>
Ruimte met een specifieke functie.</td>
</tr>
<tr>
<td>
FunctioneleRuimte <a class="link" href="#informatiemodel_imibro_conceptueel_domein_kern_objecttype_functionele_ruimte_generalisatie_object" data-md-ref="59e44453-d6ca-471a-be06-4b8f1ffb3061">is specialisatie van</a>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_kern_objecttype_object" data-md-ref="480789d2-5079-47d0-bd1d-4e8e24e214a4">Object</a>
</td>
<td>
Een fenomeen in de werkelijkheid dat direct of indirect is geassocieerd met een locatie relatief ten opzichte van de aarde.</td>
</tr>
</tbody>
</table>
</section>

<section class="notoc">
<h5>Details attribuutsoorten van FunctioneleRuimte</h5>
<section class="notoc" id="informatiemodel_imibro_conceptueel_domein_kern_objecttype_functionele_ruimte_attribuutsoort_status" data-md-element="77940a35-8917-41b3-97e8-b0b9a8420406" data-md-kind="Attribuutsoort">
<h6>status</h6>
<p><strong>Attribuutsoort status van <a class="link" href="#informatiemodel_imibro_conceptueel_domein_kern_objecttype_functionele_ruimte" data-md-ref="ce0b2b12-0d4b-42d7-9301-26d771e0620d">FunctioneleRuimte</a></strong></p><table style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#status</td>
</tr>
<tr data-md-field="naam">
<th>Naam</th>
<td>status</td>
</tr>
<tr data-md-field="herkomst" data-md-detail>
<th>Herkomst</th>
<td>EMSO</td>
</tr>
<tr data-md-field="definitie" data-md-definition>
<th>Definitie</th>
<td>Fase van de levenscyclus waarin een object zich bevindt.</td>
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
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_kern_enumeratie_status_functionele_ruimte" data-md-ref="979486ec-a614-4469-846b-9b51a620fe21">StatusFunctioneleRuimte</a>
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

</section>

<section id="informatiemodel_imibro_conceptueel_domein_kern_objecttype_geografische_ruimte" data-md-element="4cea2010-452f-4244-be39-d05a440287de" data-md-kind="Objecttype">
<h5>GeografischeRuimte</h5>

<table style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#GeografischeRuimte</td>
</tr>
<tr data-md-field="naam">
<th>Naam</th>
<td>GeografischeRuimte</td>
</tr>
<tr data-md-field="alias">
<th>Alias</th>
<td>Geografische ruimte</td>
</tr>
<tr data-md-field="herkomst" data-md-detail>
<th>Herkomst</th>
<td>EMSO</td>
</tr>
<tr data-md-field="definitie" data-md-definition>
<th>Definitie</th>
<td>Ruimte die bekendstaat onder een vanuit de historie of het gebruik bekende benaming of een fysisch-geografische samenhang, al dan niet met zijn omgeving, kent.</td>
</tr>
<tr data-md-field="herkomstDefinitie" data-md-detail>
<th>Herkomst definitie</th>
<td>NEN 3610:2022 nl</td>
</tr>
<tr data-md-field="toelichting">
<th>Toelichting</th>
<td>Dit objecttype is gelijk aan het objecttype Geografische ruimte uit NEN 3610, maar is opgenomen als specialisatie daarvan omdat er specifieke kenmerken voor zijn gedefinieerd.</td>
</tr>
<tr data-md-field="begrip">
<th>Begrip</th>
<td>
<a href="https://definities.geostandaarden.nl/ibro/id/begrip/geografische_ruimte">https://definities.geostandaarden.nl/ibro/id/begrip/geografische_ruimte</a></td>
</tr>
<tr data-md-field="datumOpname" data-md-detail>
<th>Datum opname</th>
<td>2025-06-30</td>
</tr>
<tbody>
</tbody>
</table>

<section class="notoc">
<h5>Details generalisaties van GeografischeRuimte</h5>
<table id="informatiemodel_imibro_conceptueel_domein_kern_objecttype_geografische_ruimte_generalisatie_geografische_ruimte" data-md-element="456dd8fb-8bc6-47e3-98e7-0e75f81b9301" data-md-kind="Generalisatie" style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#GeografischeRuimte.generalisatie-GeografischeRuimte</td>
</tr>
<tr data-md-field="subtype">
<th>Subtype</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_kern_objecttype_geografische_ruimte" data-md-ref="4cea2010-452f-4244-be39-d05a440287de">GeografischeRuimte</a>
</td>
</tr>
<tr data-md-field="supertype">
<th>Supertype</th>
<td>
<a class="link" href="#informatiemodel_nen3610_domein_semantisch_model_objecttype_geografische_ruimte" data-md-ref="d38495fe-4162-48c3-bd84-ffe9dc0b23b9">GeografischeRuimte (NEN 3610:2022 - Basismodel geo-informatie)</a>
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
<table id="informatiemodel_imibro_conceptueel_domein_kern_objecttype_geografische_ruimte_generalisatie_object" data-md-element="6527be4a-aee7-4f58-82aa-ed8aea2ad552" data-md-kind="Generalisatie" style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#GeografischeRuimte.generalisatie-Object</td>
</tr>
<tr data-md-field="subtype">
<th>Subtype</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_kern_objecttype_geografische_ruimte" data-md-ref="4cea2010-452f-4244-be39-d05a440287de">GeografischeRuimte</a>
</td>
</tr>
<tr data-md-field="supertype">
<th>Supertype</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_kern_objecttype_object" data-md-ref="480789d2-5079-47d0-bd1d-4e8e24e214a4">Object</a>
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
<h5>Overzicht attribuutsoorten van GeografischeRuimte</h5>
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
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_kern_objecttype_geografische_ruimte_attribuutsoort_status" data-md-ref="87460baa-9752-4650-9b8c-e3989751656d">status</a>
</td>
<td>
Fase van de levenscyclus waarin een object zich bevindt.</td>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_kern_enumeratie_status_geografische_ruimte" data-md-ref="e6cd8fec-14d8-4504-9061-300a8d740021">StatusGeografischeRuimte</a>
</td>
<td>
1</td>
</tr>
</tbody>
</table>
</section>

<section class="notoc">
<h5>Overzicht relaties van GeografischeRuimte</h5>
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
GeografischeRuimte <a class="link" href="#informatiemodel_imibro_conceptueel_domein_kern_objecttype_geografische_ruimte_generalisatie_geografische_ruimte" data-md-ref="456dd8fb-8bc6-47e3-98e7-0e75f81b9301">is specialisatie van</a>
<a class="link" href="#informatiemodel_nen3610_domein_semantisch_model_objecttype_geografische_ruimte" data-md-ref="d38495fe-4162-48c3-bd84-ffe9dc0b23b9">GeografischeRuimte (NEN 3610:2022 - Basismodel geo-informatie)</a>
</td>
<td>
Ruimte die bekendstaat onder een vanuit de historie of het gebruik bekende benaming of een fysisch-geografische samenhang, al dan niet met zijn omgeving, kent.</td>
</tr>
<tr>
<td>
GeografischeRuimte <a class="link" href="#informatiemodel_imibro_conceptueel_domein_kern_objecttype_geografische_ruimte_generalisatie_object" data-md-ref="6527be4a-aee7-4f58-82aa-ed8aea2ad552">is specialisatie van</a>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_kern_objecttype_object" data-md-ref="480789d2-5079-47d0-bd1d-4e8e24e214a4">Object</a>
</td>
<td>
Een fenomeen in de werkelijkheid dat direct of indirect is geassocieerd met een locatie relatief ten opzichte van de aarde.</td>
</tr>
</tbody>
</table>
</section>

<section class="notoc">
<h5>Details attribuutsoorten van GeografischeRuimte</h5>
<section class="notoc" id="informatiemodel_imibro_conceptueel_domein_kern_objecttype_geografische_ruimte_attribuutsoort_status" data-md-element="87460baa-9752-4650-9b8c-e3989751656d" data-md-kind="Attribuutsoort">
<h6>status</h6>
<p><strong>Attribuutsoort status van <a class="link" href="#informatiemodel_imibro_conceptueel_domein_kern_objecttype_geografische_ruimte" data-md-ref="4cea2010-452f-4244-be39-d05a440287de">GeografischeRuimte</a></strong></p><table style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#status</td>
</tr>
<tr data-md-field="naam">
<th>Naam</th>
<td>status</td>
</tr>
<tr data-md-field="herkomst" data-md-detail>
<th>Herkomst</th>
<td>EMSO</td>
</tr>
<tr data-md-field="definitie" data-md-definition>
<th>Definitie</th>
<td>Fase van de levenscyclus waarin een object zich bevindt.</td>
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
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_kern_enumeratie_status_geografische_ruimte" data-md-ref="e6cd8fec-14d8-4504-9061-300a8d740021">StatusGeografischeRuimte</a>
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

</section>

<section id="informatiemodel_imibro_conceptueel_domein_kern_objecttype_registratieve_ruimte" data-md-element="9899a2ae-bc29-4580-b22a-f8f63bf53d83" data-md-kind="Objecttype">
<h5>RegistratieveRuimte</h5>

<table style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#RegistratieveRuimte</td>
</tr>
<tr data-md-field="naam">
<th>Naam</th>
<td>RegistratieveRuimte</td>
</tr>
<tr data-md-field="alias">
<th>Alias</th>
<td>Registratieve ruimte</td>
</tr>
<tr data-md-field="herkomst" data-md-detail>
<th>Herkomst</th>
<td>EMSO</td>
</tr>
<tr data-md-field="definitie" data-md-definition>
<th>Definitie</th>
<td>Op basis van wet- of regelgeving afgebakende ruimte die als eenheid geldt van politiek-bestuurlijke verantwoordelijkheid of voor bedrijfsvoering.</td>
</tr>
<tr data-md-field="herkomstDefinitie" data-md-detail>
<th>Herkomst definitie</th>
<td>NEN 3610:2022 nl</td>
</tr>
<tr data-md-field="toelichting">
<th>Toelichting</th>
<td>Dit objecttype is gelijk aan het objecttype Registratieve ruimte uit NEN 3610, maar is opgenomen als specialisatie daarvan omdat er specifieke kenmerken voor zijn gedefinieerd.</td>
</tr>
<tr data-md-field="begrip">
<th>Begrip</th>
<td>
<a href="https://definities.geostandaarden.nl/ibro/id/begrip/registratieve_ruimte">https://definities.geostandaarden.nl/ibro/id/begrip/registratieve_ruimte</a></td>
</tr>
<tr data-md-field="datumOpname" data-md-detail>
<th>Datum opname</th>
<td>2025-06-30</td>
</tr>
<tbody>
</tbody>
</table>

<section class="notoc">
<h5>Details generalisaties van RegistratieveRuimte</h5>
<table id="informatiemodel_imibro_conceptueel_domein_kern_objecttype_registratieve_ruimte_generalisatie_registratieve_ruimte" data-md-element="ab8cd7fe-8053-4aa6-bdd8-2638d5fbe718" data-md-kind="Generalisatie" style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#RegistratieveRuimte.generalisatie-RegistratieveRuimte</td>
</tr>
<tr data-md-field="subtype">
<th>Subtype</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_kern_objecttype_registratieve_ruimte" data-md-ref="9899a2ae-bc29-4580-b22a-f8f63bf53d83">RegistratieveRuimte</a>
</td>
</tr>
<tr data-md-field="supertype">
<th>Supertype</th>
<td>
<a class="link" href="#informatiemodel_nen3610_domein_semantisch_model_objecttype_registratieve_ruimte" data-md-ref="3953a140-e13b-49c3-b811-6e0a152328fb">RegistratieveRuimte (NEN 3610:2022 - Basismodel geo-informatie)</a>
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
<table id="informatiemodel_imibro_conceptueel_domein_kern_objecttype_registratieve_ruimte_generalisatie_object" data-md-element="e24b384f-61a2-4da5-a1e2-af24404ac133" data-md-kind="Generalisatie" style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#RegistratieveRuimte.generalisatie-Object</td>
</tr>
<tr data-md-field="subtype">
<th>Subtype</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_kern_objecttype_registratieve_ruimte" data-md-ref="9899a2ae-bc29-4580-b22a-f8f63bf53d83">RegistratieveRuimte</a>
</td>
</tr>
<tr data-md-field="supertype">
<th>Supertype</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_kern_objecttype_object" data-md-ref="480789d2-5079-47d0-bd1d-4e8e24e214a4">Object</a>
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
<h5>Overzicht attribuutsoorten van RegistratieveRuimte</h5>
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
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_kern_objecttype_registratieve_ruimte_attribuutsoort_status" data-md-ref="e2322e91-ddc7-4385-af9d-74b660832f15">status</a>
</td>
<td>
Fase van de levenscyclus waarin een object zich bevindt.</td>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_kern_enumeratie_status_registratieve_ruimte" data-md-ref="faa8b18d-8604-49d4-8464-e0e53f5eb27b">StatusRegistratieveRuimte</a>
</td>
<td>
1</td>
</tr>
</tbody>
</table>
</section>

<section class="notoc">
<h5>Overzicht relaties van RegistratieveRuimte</h5>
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
RegistratieveRuimte <a class="link" href="#informatiemodel_imibro_conceptueel_domein_kern_objecttype_registratieve_ruimte_generalisatie_registratieve_ruimte" data-md-ref="ab8cd7fe-8053-4aa6-bdd8-2638d5fbe718">is specialisatie van</a>
<a class="link" href="#informatiemodel_nen3610_domein_semantisch_model_objecttype_registratieve_ruimte" data-md-ref="3953a140-e13b-49c3-b811-6e0a152328fb">RegistratieveRuimte (NEN 3610:2022 - Basismodel geo-informatie)</a>
</td>
<td>
Op basis van wet- of regelgeving afgebakende ruimte die als eenheid geldt van politiek-bestuurlijke verantwoordelijkheid of voor bedrijfsvoering.</td>
</tr>
<tr>
<td>
RegistratieveRuimte <a class="link" href="#informatiemodel_imibro_conceptueel_domein_kern_objecttype_registratieve_ruimte_generalisatie_object" data-md-ref="e24b384f-61a2-4da5-a1e2-af24404ac133">is specialisatie van</a>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_kern_objecttype_object" data-md-ref="480789d2-5079-47d0-bd1d-4e8e24e214a4">Object</a>
</td>
<td>
Een fenomeen in de werkelijkheid dat direct of indirect is geassocieerd met een locatie relatief ten opzichte van de aarde.</td>
</tr>
</tbody>
</table>
</section>

<section class="notoc">
<h5>Details attribuutsoorten van RegistratieveRuimte</h5>
<section class="notoc" id="informatiemodel_imibro_conceptueel_domein_kern_objecttype_registratieve_ruimte_attribuutsoort_status" data-md-element="e2322e91-ddc7-4385-af9d-74b660832f15" data-md-kind="Attribuutsoort">
<h6>status</h6>
<p><strong>Attribuutsoort status van <a class="link" href="#informatiemodel_imibro_conceptueel_domein_kern_objecttype_registratieve_ruimte" data-md-ref="9899a2ae-bc29-4580-b22a-f8f63bf53d83">RegistratieveRuimte</a></strong></p><table style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#status</td>
</tr>
<tr data-md-field="naam">
<th>Naam</th>
<td>status</td>
</tr>
<tr data-md-field="herkomst" data-md-detail>
<th>Herkomst</th>
<td>EMSO</td>
</tr>
<tr data-md-field="definitie" data-md-definition>
<th>Definitie</th>
<td>Fase van de levenscyclus waarin een object zich bevindt.</td>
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
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_kern_enumeratie_status_registratieve_ruimte" data-md-ref="faa8b18d-8604-49d4-8464-e0e53f5eb27b">StatusRegistratieveRuimte</a>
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

</section>
</section>

### Keuzen tussen datatypen

<h4 id="informatiemodel_imibro_conceptueel_domein_kern_keuze_datatype__vlak_of_multivlak" data-md-element="526d67b6-eab8-4cbc-9272-e7a10be4512d" data-md-kind="Keuze[Datatype]">VlakOfMultivlak</h4>

<table style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#VlakOfMultivlak</td>
</tr>
<tr data-md-field="naam">
<th>Naam</th>
<td>VlakOfMultivlak</td>
</tr>
<tr data-md-field="alias">
<th>Alias</th>
<td>Vlak of multivlak</td>
</tr>
<tr data-md-field="herkomst" data-md-detail>
<th>Herkomst</th>
<td>EMSO</td>
</tr>
<tr data-md-field="definitie" data-md-definition>
<th>Definitie</th>
<td>Keuze uit een vlak- of multivlakgeometrie.</td>
</tr>
<tr data-md-field="herkomstDefinitie" data-md-detail>
<th>Herkomst definitie</th>
<td>EMSO</td>
</tr>
<tr data-md-field="datumOpname" data-md-detail>
<th>Datum opname</th>
<td>2025-06-30</td>
</tr>
<tbody>
</tbody>
</table>

<section class="notoc">
<h5>Overzicht datatypekeuzen van VlakOfMultivlak</h5>
<table data-md-summary style="width: 100%">
<colgroup style="width: 50%"></colgroup>
<tbody>
<tr>
  <th>Datatype</th>
</tr>
<tr>
<td>
<a class="external-link" href="https://geonovum.github.io/iso-19107-datatypen/#global_class_ISO191072003Spatialschema_GM_MultiSurface"> GM_MultiSurface</a>
</td>
<tr>
<td>
<a class="external-link" href="https://geonovum.github.io/iso-19107-datatypen/#global_class_ISO191072003Spatialschema_GM_Surface"> GM_Surface</a>
</td>
</tbody>
</table>
</section>

<h4 id="informatiemodel_imibro_conceptueel_domein_kern_keuze_datatype__punt_lijn_of_vlak" data-md-element="c5444cb5-dfdd-4ac5-b454-094e6cbcebef" data-md-kind="Keuze[Datatype]">PuntLijnOfVlak</h4>

<table style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#PuntLijnOfVlak</td>
</tr>
<tr data-md-field="naam">
<th>Naam</th>
<td>PuntLijnOfVlak</td>
</tr>
<tr data-md-field="alias">
<th>Alias</th>
<td>Punt, lijn of vlak</td>
</tr>
<tr data-md-field="herkomst" data-md-detail>
<th>Herkomst</th>
<td>EMSO</td>
</tr>
<tr data-md-field="definitie" data-md-definition>
<th>Definitie</th>
<td>Keuze uit een punt-, lijn- of vlakgeometrie.</td>
</tr>
<tr data-md-field="herkomstDefinitie" data-md-detail>
<th>Herkomst definitie</th>
<td>EMSO</td>
</tr>
<tr data-md-field="datumOpname" data-md-detail>
<th>Datum opname</th>
<td>2025-06-30</td>
</tr>
<tbody>
</tbody>
</table>

<section class="notoc">
<h5>Overzicht datatypekeuzen van PuntLijnOfVlak</h5>
<table data-md-summary style="width: 100%">
<colgroup style="width: 50%"></colgroup>
<tbody>
<tr>
  <th>Datatype</th>
</tr>
<tr>
<td>
<a class="external-link" href="https://geonovum.github.io/iso-19107-datatypen/#global_class_ISO191072003Spatialschema_GM_Point"> GM_Point</a>
</td>
<tr>
<td>
<a class="external-link" href="https://geonovum.github.io/iso-19107-datatypen/#global_class_ISO191072003Spatialschema_GM_LineString"> GM_LineString</a>
</td>
<tr>
<td>
<a class="external-link" href="https://geonovum.github.io/iso-19107-datatypen/#global_class_ISO191072003Spatialschema_GM_Surface"> GM_Surface</a>
</td>
</tbody>
</table>
</section>

<h4 id="informatiemodel_imibro_conceptueel_domein_kern_keuze_datatype__multi_punt_of_multi_vlak" data-md-element="4a91fe5f-68b5-4be2-a0bb-58a7581db97a" data-md-kind="Keuze[Datatype]">MultiPuntOfMultiVlak</h4>

<table style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#MultiPuntOfMultiVlak</td>
</tr>
<tr data-md-field="naam">
<th>Naam</th>
<td>MultiPuntOfMultiVlak</td>
</tr>
<tr data-md-field="alias">
<th>Alias</th>
<td>Multipunt of multivlak</td>
</tr>
<tr data-md-field="herkomst" data-md-detail>
<th>Herkomst</th>
<td>EMSO</td>
</tr>
<tr data-md-field="definitie" data-md-definition>
<th>Definitie</th>
<td>Keuze uit een multipunt- of multivlakgeometrie.</td>
</tr>
<tr data-md-field="herkomstDefinitie" data-md-detail>
<th>Herkomst definitie</th>
<td>EMSO</td>
</tr>
<tr data-md-field="datumOpname" data-md-detail>
<th>Datum opname</th>
<td>2025-06-30</td>
</tr>
<tbody>
</tbody>
</table>

<section class="notoc">
<h5>Overzicht datatypekeuzen van MultiPuntOfMultiVlak</h5>
<table data-md-summary style="width: 100%">
<colgroup style="width: 50%"></colgroup>
<tbody>
<tr>
  <th>Datatype</th>
</tr>
<tr>
<td>
<a class="external-link" href="https://geonovum.github.io/iso-19107-datatypen/#global_class_ISO191072003Spatialschema_GM_MultiPoint"> GM_MultiPoint</a>
</td>
<tr>
<td>
<a class="external-link" href="https://geonovum.github.io/iso-19107-datatypen/#global_class_ISO191072003Spatialschema_GM_MultiSurface"> GM_MultiSurface</a>
</td>
</tbody>
</table>
</section>

### Enumeraties

<h4 id="informatiemodel_imibro_conceptueel_domein_kern_enumeratie_status_reeel_object" data-md-element="aa361651-e3ee-4379-bf49-63b9312c1f77" data-md-kind="Enumeratie">StatusReeelObject</h4>

<table style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#StatusReeelObject</td>
</tr>
<tr data-md-field="naam">
<th>Naam</th>
<td>StatusReeelObject</td>
</tr>
<tr data-md-field="alias">
<th>Alias</th>
<td>Status reëel object</td>
</tr>
<tr data-md-field="herkomst" data-md-detail>
<th>Herkomst</th>
<td>EMSO</td>
</tr>
<tr data-md-field="definitie" data-md-definition>
<th>Definitie</th>
<td>Fase van ontwikkeling waarin een reëel object zich bevindt.</td>
</tr>
<tr data-md-field="herkomstDefinitie" data-md-detail>
<th>Herkomst definitie</th>
<td>EMSO</td>
</tr>
<tr data-md-field="datumOpname" data-md-detail>
<th>Datum opname</th>
<td>2025-06-30</td>
</tr>
<tbody>
</tbody>
</table>

<section class="notoc">
<h5>Overzicht waarden van StatusReeelObject</h5>    
<table style="width: 100%">
<colgroup style="width: 25%"></colgroup>
<colgroup style="width: 75%"></colgroup>
<tbody>
<tr>
  <th>Waarde</th>
  <th>Definitie</th>
</tr>
<tr id="informatiemodel_imibro_conceptueel_domein_kern_enumeratie_status_reeel_object_enumeratiewaarde_ontwerp" data-md-element="b8d4d432-ebea-4478-8fd8-c4a4852bbf26" data-md-kind="Enumeratiewaarde">
<td>
Ontwerp</td>
<td>
Object dat zich in de ontwerp- of planfase bevindt.</td>
</tr>
<tr id="informatiemodel_imibro_conceptueel_domein_kern_enumeratie_status_reeel_object_enumeratiewaarde_bouw_gepland" data-md-element="9d11d3d7-247a-4795-b495-58587c033706" data-md-kind="Enumeratiewaarde">
<td>
Bouw gepland</td>
<td>
Object dat nog niet is gebouwd of aangelegd maar waarvoor de voor de bouw of aanleg noodzakelijke ruimtelijke procedures zijn afgerond.</td>
</tr>
<tr id="informatiemodel_imibro_conceptueel_domein_kern_enumeratie_status_reeel_object_enumeratiewaarde_niet_gerealiseerd" data-md-element="a6b7e746-448a-4071-aa46-79b2167f0111" data-md-kind="Enumeratiewaarde">
<td>
Niet gerealiseerd</td>
<td>
Object waarvan is vastgesteld dat het ontwerp of een geplande bouw of aanleg niet heeft geleid tot een feitelijke realisatie van het object.</td>
</tr>
<tr id="informatiemodel_imibro_conceptueel_domein_kern_enumeratie_status_reeel_object_enumeratiewaarde_in_aanbouw" data-md-element="59e95421-5fdd-4710-a125-f093a2c78bfd" data-md-kind="Enumeratiewaarde">
<td>
In aanbouw</td>
<td>
Object waarvan de feitelijke bouw, verbouw of aanleg is aangevangen.</td>
</tr>
<tr id="informatiemodel_imibro_conceptueel_domein_kern_enumeratie_status_reeel_object_enumeratiewaarde_bestaand" data-md-element="06d884d0-0425-41f3-835b-a4e24cc87ad6" data-md-kind="Enumeratiewaarde">
<td>
Bestaand</td>
<td>
Object dat in gebruik is genomen of als gebruiksgereed kan worden beschouwd dan wel buiten gebruik is gesteld.</td>
</tr>
<tr id="informatiemodel_imibro_conceptueel_domein_kern_enumeratie_status_reeel_object_enumeratiewaarde_verbouw_gepland" data-md-element="f94ef885-1b76-4874-b7c0-cb4bfe6acd86" data-md-kind="Enumeratiewaarde">
<td>
Verbouw gepland</td>
<td>
Object dat nog geschikt is voor oorspronkelijk gebruik, maar waarvan de voor de verbouw of wijziging noodzakelijke ruimtelijke procedures zijn afgerond, en de verbouwing of wijziging nog niet is voltooid.</td>
</tr>
<tr id="informatiemodel_imibro_conceptueel_domein_kern_enumeratie_status_reeel_object_enumeratiewaarde_sloop_gepland" data-md-element="7e28dd44-885d-495a-b82c-06f61b14ec1b" data-md-kind="Enumeratiewaarde">
<td>
Sloop gepland</td>
<td>
Object waarvoor de voor de sloop of verwijdering noodzakelijke ruimtelijke procedures zijn afgerond.</td>
</tr>
<tr id="informatiemodel_imibro_conceptueel_domein_kern_enumeratie_status_reeel_object_enumeratiewaarde_in_sloop" data-md-element="e7561e70-89a1-4a41-a6f2-183e837d0445" data-md-kind="Enumeratiewaarde">
<td>
In sloop</td>
<td>
Object waarvan een langdurig slooptraject is aangevangen.</td>
</tr>
<tr id="informatiemodel_imibro_conceptueel_domein_kern_enumeratie_status_reeel_object_enumeratiewaarde_gesloopt" data-md-element="91a5ed3e-0096-4322-aae2-868f845a05d3" data-md-kind="Enumeratiewaarde">
<td>
Gesloopt</td>
<td>
Object waarvan de feitelijke sloop of verwijdering is afgerond.</td>
</tr>
</tbody>
</table>

</section>

<h4 id="informatiemodel_imibro_conceptueel_domein_kern_enumeratie_status_functionele_ruimte" data-md-element="979486ec-a614-4469-846b-9b51a620fe21" data-md-kind="Enumeratie">StatusFunctioneleRuimte</h4>

<table style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#StatusFunctioneleRuimte</td>
</tr>
<tr data-md-field="naam">
<th>Naam</th>
<td>StatusFunctioneleRuimte</td>
</tr>
<tr data-md-field="alias">
<th>Alias</th>
<td>Status functionele ruimte</td>
</tr>
<tr data-md-field="herkomst" data-md-detail>
<th>Herkomst</th>
<td>EMSO</td>
</tr>
<tr data-md-field="definitie" data-md-definition>
<th>Definitie</th>
<td>Fase van ontwikkeling waarin een functionele ruimte zich bevindt.</td>
</tr>
<tr data-md-field="herkomstDefinitie" data-md-detail>
<th>Herkomst definitie</th>
<td>EMSO</td>
</tr>
<tr data-md-field="datumOpname" data-md-detail>
<th>Datum opname</th>
<td>2025-06-30</td>
</tr>
<tbody>
</tbody>
</table>

<section class="notoc">
<h5>Overzicht waarden van StatusFunctioneleRuimte</h5>    
<table style="width: 100%">
<colgroup style="width: 25%"></colgroup>
<colgroup style="width: 75%"></colgroup>
<tbody>
<tr>
  <th>Waarde</th>
  <th>Definitie</th>
</tr>
<tr id="informatiemodel_imibro_conceptueel_domein_kern_enumeratie_status_functionele_ruimte_enumeratiewaarde_ontwerp" data-md-element="b0592872-cda2-4f54-9093-ee867d59de6c" data-md-kind="Enumeratiewaarde">
<td>
Ontwerp</td>
<td>
Object dat zich in de schets- of ontwerpfase bevindt.</td>
</tr>
<tr id="informatiemodel_imibro_conceptueel_domein_kern_enumeratie_status_functionele_ruimte_enumeratiewaarde_niet_gerealiseerd" data-md-element="b3983649-aee7-4f84-9050-5ce2bfa86700" data-md-kind="Enumeratiewaarde">
<td>
Niet gerealiseerd</td>
<td>
Object waarvan is vastgesteld dat het ontwerp niet heeft geleid tot de feitelijke vorming van het object.</td>
</tr>
<tr id="informatiemodel_imibro_conceptueel_domein_kern_enumeratie_status_functionele_ruimte_enumeratiewaarde_in_voorbereiding" data-md-element="c87e8a9c-7f90-4629-8809-4c0d1f672d6a" data-md-kind="Enumeratiewaarde">
<td>
In voorbereiding</td>
<td>
Gevormd object waarvan de voor vervulling van de functie noodzakelijke reële objecten nog niet gereed zijn.</td>
</tr>
<tr id="informatiemodel_imibro_conceptueel_domein_kern_enumeratie_status_functionele_ruimte_enumeratiewaarde_bestaand" data-md-element="e8f85736-7cb3-4f3e-9fa9-707b19117088" data-md-kind="Enumeratiewaarde">
<td>
Bestaand</td>
<td>
Object dat geschikt is om zijn functie te vervullen.</td>
</tr>
<tr id="informatiemodel_imibro_conceptueel_domein_kern_enumeratie_status_functionele_ruimte_enumeratiewaarde_onbruikbaar" data-md-element="f3aafaf2-5707-4fb4-a5e5-451e4a01ccde" data-md-kind="Enumeratiewaarde">
<td>
Onbruikbaar</td>
<td>
Object dat niet geschikt is om zijn functie te vervullen.</td>
</tr>
<tr id="informatiemodel_imibro_conceptueel_domein_kern_enumeratie_status_functionele_ruimte_enumeratiewaarde_opgeheven" data-md-element="af9aef74-f7aa-4518-ae80-db48d9d66dd3" data-md-kind="Enumeratiewaarde">
<td>
Opgeheven</td>
<td>
Object dat is opgeheven.</td>
</tr>
</tbody>
</table>

</section>

<h4 id="informatiemodel_imibro_conceptueel_domein_kern_enumeratie_status_registratieve_ruimte" data-md-element="faa8b18d-8604-49d4-8464-e0e53f5eb27b" data-md-kind="Enumeratie">StatusRegistratieveRuimte</h4>

<table style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#StatusRegistratieveRuimte</td>
</tr>
<tr data-md-field="naam">
<th>Naam</th>
<td>StatusRegistratieveRuimte</td>
</tr>
<tr data-md-field="alias">
<th>Alias</th>
<td>Status registratieve ruimte</td>
</tr>
<tr data-md-field="herkomst" data-md-detail>
<th>Herkomst</th>
<td>EMSO</td>
</tr>
<tr data-md-field="definitie" data-md-definition>
<th>Definitie</th>
<td>Fase van ontwikkeling waarin een registratieve ruimte zich bevindt.</td>
</tr>
<tr data-md-field="herkomstDefinitie" data-md-detail>
<th>Herkomst definitie</th>
<td>EMSO</td>
</tr>
<tr data-md-field="datumOpname" data-md-detail>
<th>Datum opname</th>
<td>2025-06-30</td>
</tr>
<tbody>
</tbody>
</table>

<section class="notoc">
<h5>Overzicht waarden van StatusRegistratieveRuimte</h5>    
<table style="width: 100%">
<colgroup style="width: 25%"></colgroup>
<colgroup style="width: 75%"></colgroup>
<tbody>
<tr>
  <th>Waarde</th>
  <th>Definitie</th>
</tr>
<tr id="informatiemodel_imibro_conceptueel_domein_kern_enumeratie_status_registratieve_ruimte_enumeratiewaarde_ontwerp" data-md-element="72d8d290-79ee-4a1a-b083-cb332400be80" data-md-kind="Enumeratiewaarde">
<td>
Ontwerp</td>
<td>
Object waarvan de vaststelling wordt voorbereid.</td>
</tr>
<tr id="informatiemodel_imibro_conceptueel_domein_kern_enumeratie_status_registratieve_ruimte_enumeratiewaarde_niet_gerealiseerd" data-md-element="75a3c3f5-6591-466a-b6dd-d997a1790a46" data-md-kind="Enumeratiewaarde">
<td>
Niet gerealiseerd</td>
<td>
Object waarvan de voorbereiding niet heeft geleid tot vaststelling.</td>
</tr>
<tr id="informatiemodel_imibro_conceptueel_domein_kern_enumeratie_status_registratieve_ruimte_enumeratiewaarde_vastgesteld" data-md-element="f31621bf-a6cd-4c55-8cb4-4e94825aefbd" data-md-kind="Enumeratiewaarde">
<td>
Vastgesteld</td>
<td>
Object dat door het bevoegd gezag is benoemd of afgebakend op grond van wet- of regelgeving.</td>
</tr>
<tr id="informatiemodel_imibro_conceptueel_domein_kern_enumeratie_status_registratieve_ruimte_enumeratiewaarde_ingetrokken" data-md-element="2193b94f-1d22-4350-af04-a07b702961d0" data-md-kind="Enumeratiewaarde">
<td>
Ingetrokken</td>
<td>
Object dat door het bevoegd gezag is ingetrokken op grond van wet- of regelgeving.</td>
</tr>
</tbody>
</table>

</section>

<h4 id="informatiemodel_imibro_conceptueel_domein_kern_enumeratie_status_geografische_ruimte" data-md-element="e6cd8fec-14d8-4504-9061-300a8d740021" data-md-kind="Enumeratie">StatusGeografischeRuimte</h4>

<table style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#StatusGeografischeRuimte</td>
</tr>
<tr data-md-field="naam">
<th>Naam</th>
<td>StatusGeografischeRuimte</td>
</tr>
<tr data-md-field="alias">
<th>Alias</th>
<td>Status geografische ruimte</td>
</tr>
<tr data-md-field="herkomst" data-md-detail>
<th>Herkomst</th>
<td>EMSO</td>
</tr>
<tr data-md-field="definitie" data-md-definition>
<th>Definitie</th>
<td>Fase van ontwikkeling waarin een geografische ruimte zich bevindt.</td>
</tr>
<tr data-md-field="herkomstDefinitie" data-md-detail>
<th>Herkomst definitie</th>
<td>EMSO</td>
</tr>
<tr data-md-field="datumOpname" data-md-detail>
<th>Datum opname</th>
<td>2025-06-30</td>
</tr>
<tbody>
</tbody>
</table>

<section class="notoc">
<h5>Overzicht waarden van StatusGeografischeRuimte</h5>    
<table style="width: 100%">
<colgroup style="width: 25%"></colgroup>
<colgroup style="width: 75%"></colgroup>
<tbody>
<tr>
  <th>Waarde</th>
  <th>Definitie</th>
</tr>
<tr id="informatiemodel_imibro_conceptueel_domein_kern_enumeratie_status_geografische_ruimte_enumeratiewaarde_ontwerp" data-md-element="a402d889-6f88-43d9-8a9c-13e21294b224" data-md-kind="Enumeratiewaarde">
<td>
Ontwerp</td>
<td>
Object waarvan de vorming wordt voorbereid.</td>
</tr>
<tr id="informatiemodel_imibro_conceptueel_domein_kern_enumeratie_status_geografische_ruimte_enumeratiewaarde_niet_gerealiseerd" data-md-element="91a73854-ca55-4ee1-9887-9b59595fda9a" data-md-kind="Enumeratiewaarde">
<td>
Niet gerealiseerd</td>
<td>
Object waarvan is vastgesteld dat het ontwerp niet heeft geleid tot de feitelijke vorming van het object.</td>
</tr>
<tr id="informatiemodel_imibro_conceptueel_domein_kern_enumeratie_status_geografische_ruimte_enumeratiewaarde_bestaand" data-md-element="7885989d-c06a-4a30-865a-c415c1ec438b" data-md-kind="Enumeratiewaarde">
<td>
Bestaand</td>
<td>
Object dat als zodanig wordt onderscheiden.</td>
</tr>
<tr id="informatiemodel_imibro_conceptueel_domein_kern_enumeratie_status_geografische_ruimte_enumeratiewaarde_opgeheven" data-md-element="a2eabe33-9dc8-4546-99d2-aab08141fbae" data-md-kind="Enumeratiewaarde">
<td>
Opgeheven</td>
<td>
Object dat niet langer als zodanig wordt aangemerkt.</td>
</tr>
</tbody>
</table>

</section>
