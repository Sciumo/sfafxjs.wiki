# SFAFx JS
SFAFx JavaScript [PEG.JS](https://github.com/pegjs/pegjs) parser and support libraries for an extension to the [MCEB Pub 7 SFAF](https://acc.dau.mil/CommunityBrowser.aspx?id=283278) specification.

*SFAFxJS* is a browser [Bower](http://bower.io) JavaScript module with no dependencies that parses *SFAF* or *SFAFx* ([extended SFAF](http://www.sfafx.us)) into a JSON data model, while decoding most of the cryptic bits into human readable JSON.  Using this library is simple, just `bower install sfafxjs`, then include it and call `SFAFx.toJSON()` to convert to JSON and `SFAFx.toSFAF()` to convert back to SFAF.

You can use SFAFx to build browser client logic as well as JSON-friendly web services with some guarantees of supporting legacy SFAF formats.

#Install via Bower
If you don't want to build this library or use *Bower* et al, you can simply download either the `sfafx.js` or the minified `sfafx.min.js` library.

To use via Bower, first ensure [Bower](http://bower.io) is installed, then execute:
```shell
$bower install sfafxjs
```
and include `sfafx.js` in your HTML
```html
<script src="bower_components/sfafjs/sfafx.js"></script>
```

#Usage
`sfafxjs` library is intended to provide invertible conversion, meaning the results between SFAF text and JSON without any editing should be identical.
An invertible function (denoted as F<sup>-1</sup>) requires that F<sup>-1</sup>( F( x ) ) == x for all x.  When designing web services to interact with legacy formats, the invertible property of legacy format conversion is a critical property of properly decoupled web services.

For SFAFxJS this property requires that SFAFx.toSFAF( SFAFx.toJSON( SFAFRecord ) ) == SFAFRecord for all possible SFAF records.

```JavaScript
var text = getSFAFText();
text.localeCompare( SFAFx.toSFAF( SFAFx.toJSON( text ) ) ) == 0 // should return true for equal
```

The JSON version of the SFAF records are much friendlier to use with modern HTML libraries that generally work best with JSON data models.
```JavaScript
// returns an array of SFAF records
var records = SFAFx.toJSON(document.getElementById('sfaftext').innerText);
// manipulate records, and create edited SFAF
var sfaftxt = SFAFx.toSFAF(records);
```

##Dictionary
`sfafxjs` contains a Pub 7 dictionary of data elements.
*  ``getMaxOccurrences``  maximum ocurrences of this element
*  ``types`` unique list of the categories of elements
*  ``typeModel`` groups of data elements by type
*  ``required`` list of minimum data elements required for a new record


#Tools
There are a few development tools available for testing and command line usage as well.
*  `bin/sfaf2json.js` converts a file to JSON and logs to the console.
*  `bin/json2sfaf.js` converts a file to SFAF and logs to the console.

Because the conversion is invertible, you can do this:
```shell
$node sfaf2json.js ../test/af744251.sfaf > temp.json
$node json2sfaf.js temp.json > temp.sfaf
$diff temp.sfaf ../test/af744251.sfaf
```
#Testing
In the `/test` directory you will find a few test scripts and a *QUnit* HTML unit test.
*  ``test/inverttest.js`` ensures the invertible property of a file parameter or 'af744251.sfaf' by default.
*  ``test/timeparse.js`` attempts to provide parser timing benchmarks.
*  ``test/test.html`` is a *QUnit* HTML unit test for many of the SFAFx functions and models.

#Modeling
SFAF models a transmitter with a number of receiver, antennas, and emission designations which can result in fairly large combinatorics. Sections of are grouped together, such as `Adminstrative data` which are line entries in the range `005-108`.

*Not all of the entries are required except `005` for classification and `102` for serial ID, which is presumed to be a primary key.*

Most of the modeling occurs in the PEG parser, which produces the JSON model as per the example below. Wherever possible, human readable descriptions were used instead of cryptic codes to 'save space'.
Modern storage and communication methods usually have the capability to enable compression or is part of their design, such as gzipped HTTP or Solr inverted indices.

##Guide to the SFAF Data Items
*  Administrative data (005-108)
*  Emission characteristics (110-118)
*  Time/date information (130-152)
*  Organizational information (200-209)
*  Transmitter location data (300-306)
*  Space stations (315-321)
*  Transmitter equipment (340-349)
*  Transmitter antenna data (354-374)
*  Receiver location data (400-408)
*  Space stations (415-419)
*  Receiver equipment (440-443)
*  Receiver antenna data (454-463)
*  Space systems (470-473)
*  Supplementary details (500-531)
*  Other assignment identifiers (701-716)
*  Additional information (801-965)

##Occurs
SFAF has a idiosyncratic mechanism for enumerating child elements called an labeled 'occurs' in the SFAFx JSON model. For example, when an occur is left blank the default internal enumeration is "01".  SFAFx explicates this assumption in the JSON data model of the SFAF record.  The occur identifier is especially crucial for properly modeling equipment linkages.

##Example
Included in this project is a dummy record, that is not a 'technically' correct record, but has sufficient properly formatted elements for demonstration purposes.
