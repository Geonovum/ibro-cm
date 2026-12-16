<section id="informatiemodel_imibro_conceptueel_domein_registratieve_ruimten_objecttype_nummeraanduiding" data-md-element="1c46e5be-5c36-4799-886a-2c4393b15e9d" data-md-kind="Objecttype">
<h2>Nummeraanduiding</h2>

<table style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#Nummeraanduiding</td>
</tr>
<tr data-md-field="naam">
<th>Naam</th>
<td>Nummeraanduiding</td>
</tr>
<tr data-md-field="herkomst" data-md-detail>
<th>Herkomst</th>
<td>EMSO</td>
</tr>
<tr data-md-field="definitie" data-md-definition>
<th>Definitie</th>
<td>Door het bevoegde gemeentelijke orgaan als zodanig toegekende aanduiding van een verblijfsobject of een benoemde plaats.</td>
</tr>
<tr data-md-field="herkomstDefinitie" data-md-detail>
<th>Herkomst definitie</th>
<td>Artikel 1 Wet basisregistraties adressen en gebouwen, Catalogus BAG 2018</td>
</tr>
<tr data-md-field="toelichting">
<th>Toelichting</th>
<td>Nummeraanduiding maakt samen met woonplaats en openbare ruimte het officiële adres. Een nummeraanduiding is gelegen aan een openbare ruimte en heeft daartoe een verwijzing naar deze gerelateerde openbare ruimte.</td>
</tr>
<tr data-md-field="begrip">
<th>Begrip</th>
<td>
<a href="https://definities.geostandaarden.nl/ibro/id/begrip/nummeraanduiding">https://definities.geostandaarden.nl/ibro/id/begrip/nummeraanduiding</a></td>
</tr>
<tr data-md-field="populatie">
<th>Populatie</th>
<td>Het betreft hier de bestaande populatie zoals opgenomen in de basisregistratie adressen en gebouwen.</td>
</tr>
<tr data-md-field="datumOpname" data-md-detail>
<th>Datum opname</th>
<td>2025-06-30</td>
</tr>
<tbody>
</tbody>
</table>

<section class="notoc">
<h5>Details generalisaties van Nummeraanduiding</h5>
<table id="informatiemodel_imibro_conceptueel_domein_registratieve_ruimten_objecttype_nummeraanduiding_generalisatie_registratieve_ruimte" data-md-element="c80c42ee-fda9-4dde-8701-a84820ff4c1d" data-md-kind="Generalisatie" style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#Nummeraanduiding.generalisatie-RegistratieveRuimte</td>
</tr>
<tr data-md-field="subtype">
<th>Subtype</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_registratieve_ruimten_objecttype_nummeraanduiding" data-md-ref="1c46e5be-5c36-4799-886a-2c4393b15e9d">Nummeraanduiding</a>
</td>
</tr>
<tr data-md-field="supertype">
<th>Supertype</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_kern_objecttype_registratieve_ruimte" data-md-ref="9899a2ae-bc29-4580-b22a-f8f63bf53d83">RegistratieveRuimte</a>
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
<h5>Overzicht attribuutsoorten van Nummeraanduiding</h5>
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
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_registratieve_ruimten_objecttype_nummeraanduiding_attribuutsoort_huisnummer" data-md-ref="61bc09a8-72c3-45e6-a742-a62bbc5ea713">huisnummer</a>
</td>
<td>
Een huisnummer is een door of namens het gemeentebestuur ten aanzien van een adresseerbaar object toegekende nummering.</td>
<td>
<a class="external-link" href="https://docs.geostandaarden.nl/mim/mim/#primitief-datatype-1"> Integer</a>
</td>
<td>
1</td>
</tr>
<tr>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_registratieve_ruimten_objecttype_nummeraanduiding_attribuutsoort_huisletter" data-md-ref="daa3ca08-3e66-411b-abed-ccdba05c7eb1">huisletter</a>
</td>
<td>
Een huisletter is een door of namens het gemeentebestuur ten aanzien van een adresseerbaar object toegekende toevoeging aan een huisnummer in de vorm van een alfanumeriek teken.</td>
<td>
<a class="external-link" href="https://docs.geostandaarden.nl/mim/mim/#primitief-datatype-1"> CharacterString</a>
</td>
<td>
0..1</td>
</tr>
<tr>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_registratieve_ruimten_objecttype_nummeraanduiding_attribuutsoort_huisnummertoevoeging" data-md-ref="556b647b-c59f-4fcc-9488-8bf1a476577a">huisnummertoevoeging</a>
</td>
<td>
Een huisnummertoevoeging is een door of namens het gemeentebestuur ten aanzien van een adresseerbaar object toegekende nadere toevoeging aan een huisnummer of een combinatie van huisnummer en huisletter.</td>
<td>
<a class="external-link" href="https://docs.geostandaarden.nl/mim/mim/#primitief-datatype-1"> CharacterString</a>
</td>
<td>
0..1</td>
</tr>
<tr>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_registratieve_ruimten_objecttype_nummeraanduiding_attribuutsoort_postcode" data-md-ref="c98473b9-1a71-47b0-8e4c-05d1f7e9140d">postcode</a>
</td>
<td>
De postcode is een door PostNL vastgestelde code behorende bij een bepaalde combinatie van een straatnaam en een huisnummer.</td>
<td>
<a class="external-link" href="https://docs.geostandaarden.nl/mim/mim/#primitief-datatype-1"> CharacterString</a>
</td>
<td>
1</td>
</tr>
</tbody>
</table>
</section>

<section class="notoc">
<h5>Overzicht relaties van Nummeraanduiding</h5>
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
Nummeraanduiding <a class="link" href="#informatiemodel_imibro_conceptueel_domein_registratieve_ruimten_objecttype_nummeraanduiding_relatiesoort_ligt_in" data-md-ref="c73f116e-1da6-4440-b18c-66d36e8764ff">ligtIn</a>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_registratieve_ruimten_objecttype_woonplaats" data-md-ref="ded439d9-defe-4940-8ae8-c02aa29c19b4">Woonplaats</a>
[ 1 ]
</td>
<td>
Object waarin dit object ligt.</td>
</tr>
<tr>
<td>
Nummeraanduiding <a class="link" href="#informatiemodel_imibro_conceptueel_domein_registratieve_ruimten_objecttype_nummeraanduiding_relatiesoort_ligt_aan" data-md-ref="c73fa3d4-6695-4008-8100-30b49a42f575">ligtAan</a>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_registratieve_ruimten_objecttype_openbare_ruimte" data-md-ref="77196683-ba58-4fb7-9cf5-e323dd689efc">OpenbareRuimte</a>
[ 1 ]
</td>
<td>
Object waaraan dit object ligt.</td>
</tr>
<tr>
<td>
Nummeraanduiding <a class="link" href="#informatiemodel_imibro_conceptueel_domein_registratieve_ruimten_objecttype_nummeraanduiding_generalisatie_registratieve_ruimte" data-md-ref="c80c42ee-fda9-4dde-8701-a84820ff4c1d">is specialisatie van</a>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_kern_objecttype_registratieve_ruimte" data-md-ref="9899a2ae-bc29-4580-b22a-f8f63bf53d83">RegistratieveRuimte</a>
</td>
<td>
Op basis van wet- of regelgeving afgebakende ruimte die als eenheid geldt van politiek-bestuurlijke verantwoordelijkheid of voor bedrijfsvoering.</td>
</tr>
</tbody>
</table>
</section>

<section class="notoc">
<h5>Details attribuutsoorten van Nummeraanduiding</h5>
<section class="notoc" id="informatiemodel_imibro_conceptueel_domein_registratieve_ruimten_objecttype_nummeraanduiding_attribuutsoort_huisnummer" data-md-element="61bc09a8-72c3-45e6-a742-a62bbc5ea713" data-md-kind="Attribuutsoort">
<h6>huisnummer</h6>
<p><strong>Attribuutsoort huisnummer van <a class="link" href="#informatiemodel_imibro_conceptueel_domein_registratieve_ruimten_objecttype_nummeraanduiding" data-md-ref="1c46e5be-5c36-4799-886a-2c4393b15e9d">Nummeraanduiding</a></strong></p><table style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#huisnummer</td>
</tr>
<tr data-md-field="naam">
<th>Naam</th>
<td>huisnummer</td>
</tr>
<tr data-md-field="herkomst" data-md-detail>
<th>Herkomst</th>
<td>EMSO</td>
</tr>
<tr data-md-field="definitie" data-md-definition>
<th>Definitie</th>
<td>Een huisnummer is een door of namens het gemeentebestuur ten aanzien van een adresseerbaar object toegekende nummering.</td>
</tr>
<tr data-md-field="herkomstDefinitie" data-md-detail>
<th>Herkomst definitie</th>
<td>Catalogus BAG 2018</td>
</tr>
<tr data-md-field="toelichting">
<th>Toelichting</th>
<td>De gemeente voegt een huisnummer toe aan een adresseerbaar object. Een huisnummer is altijd een getal tussen 1 en 99999.</td>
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
<a class="external-link" href="https://docs.geostandaarden.nl/mim/mim/#primitief-datatype-1"> Integer</a>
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
<section class="notoc" id="informatiemodel_imibro_conceptueel_domein_registratieve_ruimten_objecttype_nummeraanduiding_attribuutsoort_huisletter" data-md-element="daa3ca08-3e66-411b-abed-ccdba05c7eb1" data-md-kind="Attribuutsoort">
<h6>huisletter</h6>
<p><strong>Attribuutsoort huisletter van <a class="link" href="#informatiemodel_imibro_conceptueel_domein_registratieve_ruimten_objecttype_nummeraanduiding" data-md-ref="1c46e5be-5c36-4799-886a-2c4393b15e9d">Nummeraanduiding</a></strong></p><table style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#huisletter</td>
</tr>
<tr data-md-field="naam">
<th>Naam</th>
<td>huisletter</td>
</tr>
<tr data-md-field="herkomst" data-md-detail>
<th>Herkomst</th>
<td>EMSO</td>
</tr>
<tr data-md-field="definitie" data-md-definition>
<th>Definitie</th>
<td>Een huisletter is een door of namens het gemeentebestuur ten aanzien van een adresseerbaar object toegekende toevoeging aan een huisnummer in de vorm van een alfanumeriek teken.</td>
</tr>
<tr data-md-field="herkomstDefinitie" data-md-detail>
<th>Herkomst definitie</th>
<td>Catalogus BAG 2018</td>
</tr>
<tr data-md-field="toelichting">
<th>Toelichting</th>
<td>De gemeente kan een huisletter toevoegen aan een huisnummer. Een huisletter mag een hoofdletter of een kleine letter zijn.</td>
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
<section class="notoc" id="informatiemodel_imibro_conceptueel_domein_registratieve_ruimten_objecttype_nummeraanduiding_attribuutsoort_huisnummertoevoeging" data-md-element="556b647b-c59f-4fcc-9488-8bf1a476577a" data-md-kind="Attribuutsoort">
<h6>huisnummertoevoeging</h6>
<p><strong>Attribuutsoort huisnummertoevoeging van <a class="link" href="#informatiemodel_imibro_conceptueel_domein_registratieve_ruimten_objecttype_nummeraanduiding" data-md-ref="1c46e5be-5c36-4799-886a-2c4393b15e9d">Nummeraanduiding</a></strong></p><table style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#huisnummertoevoeging</td>
</tr>
<tr data-md-field="naam">
<th>Naam</th>
<td>huisnummertoevoeging</td>
</tr>
<tr data-md-field="herkomst" data-md-detail>
<th>Herkomst</th>
<td>EMSO</td>
</tr>
<tr data-md-field="definitie" data-md-definition>
<th>Definitie</th>
<td>Een huisnummertoevoeging is een door of namens het gemeentebestuur ten aanzien van een adresseerbaar object toegekende nadere toevoeging aan een huisnummer of een combinatie van huisnummer en huisletter.</td>
</tr>
<tr data-md-field="herkomstDefinitie" data-md-detail>
<th>Herkomst definitie</th>
<td>Catalogus BAG 2018</td>
</tr>
<tr data-md-field="toelichting">
<th>Toelichting</th>
<td>De gemeente kan een huisnummertoevoeging toevoegen aan een huisnummer en een eventuele huisletter. Een huisnummertoevoeging bestaat uit 4 tekens en kan een combinatie zijn van hoofdletters, kleine letters en/of cijfers.</td>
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
<section class="notoc" id="informatiemodel_imibro_conceptueel_domein_registratieve_ruimten_objecttype_nummeraanduiding_attribuutsoort_postcode" data-md-element="c98473b9-1a71-47b0-8e4c-05d1f7e9140d" data-md-kind="Attribuutsoort">
<h6>postcode</h6>
<p><strong>Attribuutsoort postcode van <a class="link" href="#informatiemodel_imibro_conceptueel_domein_registratieve_ruimten_objecttype_nummeraanduiding" data-md-ref="1c46e5be-5c36-4799-886a-2c4393b15e9d">Nummeraanduiding</a></strong></p><table style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#postcode</td>
</tr>
<tr data-md-field="naam">
<th>Naam</th>
<td>postcode</td>
</tr>
<tr data-md-field="herkomst" data-md-detail>
<th>Herkomst</th>
<td>EMSO</td>
</tr>
<tr data-md-field="definitie" data-md-definition>
<th>Definitie</th>
<td>De postcode is een door PostNL vastgestelde code behorende bij een bepaalde combinatie van een straatnaam en een huisnummer.</td>
</tr>
<tr data-md-field="herkomstDefinitie" data-md-detail>
<th>Herkomst definitie</th>
<td>Catalogus BAG 2018</td>
</tr>
<tr data-md-field="toelichting">
<th>Toelichting</th>
<td>De postcode is een door PostNL bepaalde code, die hoort bij een combinatie van een straatnaam en een huisnummer. Een postcode bestaat uit 4 cijfers en 2 letters. </td>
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
<h5>Details Relatiesoorten van Nummeraanduiding</h5>
<section class="notoc" id="informatiemodel_imibro_conceptueel_domein_registratieve_ruimten_objecttype_nummeraanduiding_relatiesoort_ligt_in" data-md-element="c73f116e-1da6-4440-b18c-66d36e8764ff" data-md-kind="Relatiesoort">
<h6>ligtIn</h6>
<p><strong>Relatiesoort ligtIn van <a class="link" href="#informatiemodel_imibro_conceptueel_domein_registratieve_ruimten_objecttype_nummeraanduiding" data-md-ref="1c46e5be-5c36-4799-886a-2c4393b15e9d">Nummeraanduiding</a></strong></p><table style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#ligtIn</td>
</tr>
<tr data-md-field="naam">
<th>Naam</th>
<td>ligtIn</td>
</tr>
<tr data-md-field="alias">
<th>Alias</th>
<td>ligt in</td>
</tr>
<tr data-md-field="herkomst" data-md-detail>
<th>Herkomst</th>
<td>EMSO</td>
</tr>
<tr data-md-field="definitie" data-md-definition>
<th>Definitie</th>
<td>Object waarin dit object ligt.</td>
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
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_registratieve_ruimten_objecttype_nummeraanduiding" data-md-ref="1c46e5be-5c36-4799-886a-2c4393b15e9d">Nummeraanduiding</a>
</td>
</tr>
<tr data-md-field="doel">
<th>Doel</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_registratieve_ruimten_objecttype_woonplaats" data-md-ref="ded439d9-defe-4940-8ae8-c02aa29c19b4">Woonplaats</a>
</td>
</tr>
<tbody>
</tbody>
</table>
</section>
<section class="notoc" id="informatiemodel_imibro_conceptueel_domein_registratieve_ruimten_objecttype_nummeraanduiding_relatiesoort_ligt_aan" data-md-element="c73fa3d4-6695-4008-8100-30b49a42f575" data-md-kind="Relatiesoort">
<h6>ligtAan</h6>
<p><strong>Relatiesoort ligtAan van <a class="link" href="#informatiemodel_imibro_conceptueel_domein_registratieve_ruimten_objecttype_nummeraanduiding" data-md-ref="1c46e5be-5c36-4799-886a-2c4393b15e9d">Nummeraanduiding</a></strong></p><table style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#ligtAan</td>
</tr>
<tr data-md-field="naam">
<th>Naam</th>
<td>ligtAan</td>
</tr>
<tr data-md-field="alias">
<th>Alias</th>
<td>ligt aan</td>
</tr>
<tr data-md-field="herkomst" data-md-detail>
<th>Herkomst</th>
<td>EMSO</td>
</tr>
<tr data-md-field="definitie" data-md-definition>
<th>Definitie</th>
<td>Object waaraan dit object ligt.</td>
</tr>
<tr data-md-field="herkomstDefinitie" data-md-detail>
<th>Herkomst definitie</th>
<td>Catalogus BAG 2018</td>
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
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_registratieve_ruimten_objecttype_nummeraanduiding" data-md-ref="1c46e5be-5c36-4799-886a-2c4393b15e9d">Nummeraanduiding</a>
</td>
</tr>
<tr data-md-field="doel">
<th>Doel</th>
<td>
<a class="link" href="#informatiemodel_imibro_conceptueel_domein_registratieve_ruimten_objecttype_openbare_ruimte" data-md-ref="77196683-ba58-4fb7-9cf5-e323dd689efc">OpenbareRuimte</a>
</td>
</tr>
<tbody>
</tbody>
</table>
</section>
</section>

</section>
