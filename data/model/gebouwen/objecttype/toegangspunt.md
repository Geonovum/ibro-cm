<section id="informatiemodel_imibro_conceptueel_domein_gebouwen_objecttype_toegangspunt" data-md-element="626907fd-f9ab-4d23-8999-bf14d5331759" data-md-kind="Objecttype">
<h2>Toegangspunt</h2>

<table style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#Toegangspunt</td>
</tr>
<tr data-md-field="naam">
<th>Naam</th>
<td>Toegangspunt</td>
</tr>
<tr data-md-field="herkomst" data-md-detail>
<th>Herkomst</th>
<td>IMIBRO</td>
</tr>
<tr data-md-field="definitie" data-md-definition>
<th>Definitie</th>
<td>Een voorziening die vanaf de openbare weg, een erf of een gedeelde verkeersruimte toegang geeft tot een object.</td>
</tr>
<tr data-md-field="herkomstDefinitie" data-md-detail>
<th>Herkomst definitie</th>
<td>EMSO</td>
</tr>
<tr data-md-field="begrip">
<th>Begrip</th>
<td>
<a href="https://definities.geostandaarden.nl/ibro/id/begrip/toegangspunt">https://definities.geostandaarden.nl/ibro/id/begrip/toegangspunt</a></td>
</tr>
<tr data-md-field="datumOpname" data-md-detail>
<th>Datum opname</th>
<td>2025-06-30</td>
</tr>
<tbody>
</tbody>
</table>

<section class="notoc">
<h5>Details generalisaties van Toegangspunt</h5>
<table id="informatiemodel_imibro_conceptueel_domein_gebouwen_objecttype_toegangspunt_generalisatie_functionele_ruimte" data-md-element="4d40d1d4-7a7a-4cf2-b460-7e60810d87d6" data-md-kind="Generalisatie" style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#Toegangspunt.generalisatie-FunctioneleRuimte</td>
</tr>
<tr data-md-field="subtype">
<th>Subtype</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_gebouwen_objecttype_toegangspunt" data-md-ref="626907fd-f9ab-4d23-8999-bf14d5331759">Toegangspunt</a>
</td>
</tr>
<tr data-md-field="supertype">
<th>Supertype</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_kern_objecttype_functionele_ruimte" data-md-ref="ce0b2b12-0d4b-42d7-9301-26d771e0620d">FunctioneleRuimte</a>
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
<h5>Overzicht attribuutsoorten van Toegangspunt</h5>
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
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_gebouwen_objecttype_toegangspunt_attribuutsoort_geometrie" data-md-ref="66779c6d-cbbd-4e7d-87f9-26ca46bdaa1c">geometrie</a>
</td>
<td>
Geometrische representatie van een object.</td>
<td>
<a class="external-link" href="https://geonovum.github.io/iso-19107-datatypen/#global_class_ISO191072003Spatialschema_GM_Point"> GM_Point</a>
</td>
<td>
1</td>
</tr>
<tr>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_gebouwen_objecttype_toegangspunt_attribuutsoort_toegangssoort" data-md-ref="28c3c0f9-9954-410d-9b09-561149b61f49">toegangssoort</a>
</td>
<td>
Plaats waarvan een toegangsdeur toegang geeft.</td>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_gebouwen_enumeratie_toegangssoort" data-md-ref="f4d75246-a699-4e2f-89c1-de7a43c3a20e">Toegangssoort</a>
</td>
<td>
1</td>
</tr>
<tr>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_gebouwen_objecttype_toegangspunt_attribuutsoort_gebruiksaard" data-md-ref="2b918007-bb84-4fb2-93a0-65d7cb8ce2fc">gebruiksaard</a>
</td>
<td>
Aard van gebruik van een toegangsdeur.</td>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_gebouwen_enumeratie_gebruiksaard_toegangpunt" data-md-ref="4561bfa4-f59a-4811-8b13-d0b9c7157cc5">GebruiksaardToegangpunt</a>
</td>
<td>
1</td>
</tr>
</tbody>
</table>
</section>

<section class="notoc">
<h5>Overzicht relaties van Toegangspunt</h5>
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
Toegangspunt <a class="link" href="#informatiemodel_imibro_conceptueel_domein_gebouwen_objecttype_toegangspunt_relatiesoort_hoort_bij" data-md-ref="4ba88028-f966-4743-af10-90a7403470d9">hoortBij</a>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_gebouwen_keuze_relatiedoel__pand_of_verblijfsobject" data-md-ref="47b7df77-19cc-4829-bf9f-eb39d73c0ce7">PandOfVerblijfsobject</a>
[ 1 ]
</td>
<td>
Object waar dit object bijhoort.</td>
</tr>
<tr>
<td>
Toegangspunt <a class="link" href="#informatiemodel_imibro_conceptueel_domein_gebouwen_objecttype_toegangspunt_generalisatie_functionele_ruimte" data-md-ref="4d40d1d4-7a7a-4cf2-b460-7e60810d87d6">is specialisatie van</a>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_kern_objecttype_functionele_ruimte" data-md-ref="ce0b2b12-0d4b-42d7-9301-26d771e0620d">FunctioneleRuimte</a>
</td>
<td>
Ruimte met een specifieke functie.</td>
</tr>
</tbody>
</table>
</section>

<section class="notoc">
<h5>Details attribuutsoorten van Toegangspunt</h5>
<section class="notoc" id="informatiemodel_imibro_conceptueel_domein_gebouwen_objecttype_toegangspunt_attribuutsoort_geometrie" data-md-element="66779c6d-cbbd-4e7d-87f9-26ca46bdaa1c" data-md-kind="Attribuutsoort">
<h6>geometrie</h6>
<p><strong>Attribuutsoort geometrie van <a class="link" href="#informatiemodel_imibro_conceptueel_domein_gebouwen_objecttype_toegangspunt" data-md-ref="626907fd-f9ab-4d23-8999-bf14d5331759">Toegangspunt</a></strong></p><table style="width: 100%">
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
<td>IMIBRO</td>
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
<a class="external-link" href="https://geonovum.github.io/iso-19107-datatypen/#global_class_ISO191072003Spatialschema_GM_Point"> GM_Point</a>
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
<section class="notoc" id="informatiemodel_imibro_conceptueel_domein_gebouwen_objecttype_toegangspunt_attribuutsoort_toegangssoort" data-md-element="28c3c0f9-9954-410d-9b09-561149b61f49" data-md-kind="Attribuutsoort">
<h6>toegangssoort</h6>
<p><strong>Attribuutsoort toegangssoort van <a class="link" href="#informatiemodel_imibro_conceptueel_domein_gebouwen_objecttype_toegangspunt" data-md-ref="626907fd-f9ab-4d23-8999-bf14d5331759">Toegangspunt</a></strong></p><table style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#toegangssoort</td>
</tr>
<tr data-md-field="naam">
<th>Naam</th>
<td>toegangssoort</td>
</tr>
<tr data-md-field="herkomst" data-md-detail>
<th>Herkomst</th>
<td>EMSO</td>
</tr>
<tr data-md-field="definitie" data-md-definition>
<th>Definitie</th>
<td>Plaats waarvan een toegangsdeur toegang geeft.</td>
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
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_gebouwen_enumeratie_toegangssoort" data-md-ref="f4d75246-a699-4e2f-89c1-de7a43c3a20e">Toegangssoort</a>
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
<section class="notoc" id="informatiemodel_imibro_conceptueel_domein_gebouwen_objecttype_toegangspunt_attribuutsoort_gebruiksaard" data-md-element="2b918007-bb84-4fb2-93a0-65d7cb8ce2fc" data-md-kind="Attribuutsoort">
<h6>gebruiksaard</h6>
<p><strong>Attribuutsoort gebruiksaard van <a class="link" href="#informatiemodel_imibro_conceptueel_domein_gebouwen_objecttype_toegangspunt" data-md-ref="626907fd-f9ab-4d23-8999-bf14d5331759">Toegangspunt</a></strong></p><table style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#gebruiksaard</td>
</tr>
<tr data-md-field="naam">
<th>Naam</th>
<td>gebruiksaard</td>
</tr>
<tr data-md-field="herkomst" data-md-detail>
<th>Herkomst</th>
<td>EMSO</td>
</tr>
<tr data-md-field="definitie" data-md-definition>
<th>Definitie</th>
<td>Aard van gebruik van een toegangsdeur.</td>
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
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_gebouwen_enumeratie_gebruiksaard_toegangpunt" data-md-ref="4561bfa4-f59a-4811-8b13-d0b9c7157cc5">GebruiksaardToegangpunt</a>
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
<h5>Details Relatiesoorten van Toegangspunt</h5>
<section class="notoc" id="informatiemodel_imibro_conceptueel_domein_gebouwen_objecttype_toegangspunt_relatiesoort_hoort_bij" data-md-element="4ba88028-f966-4743-af10-90a7403470d9" data-md-kind="Relatiesoort">
<h6>hoortBij</h6>
<p><strong>Relatiesoort hoortBij van <a class="link" href="#informatiemodel_imibro_conceptueel_domein_gebouwen_objecttype_toegangspunt" data-md-ref="626907fd-f9ab-4d23-8999-bf14d5331759">Toegangspunt</a></strong></p><table style="width: 100%">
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
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_gebouwen_objecttype_toegangspunt" data-md-ref="626907fd-f9ab-4d23-8999-bf14d5331759">Toegangspunt</a>
</td>
</tr>
<tr data-md-field="doel">
<th>Doel</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_gebouwen_keuze_relatiedoel__pand_of_verblijfsobject" data-md-ref="47b7df77-19cc-4829-bf9f-eb39d73c0ce7">PandOfVerblijfsobject</a>
</td>
</tr>
<tbody>
</tbody>
</table>
</section>
</section>

</section>
