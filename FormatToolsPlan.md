# RFC Format Tools Plan

## Components

### ElfTools
* PublicationFormatter
* Text Submission
* idnits

#### Strategy
Build the initial text converter, then go on with the 2to3 converter, preptool, and plaintext xml2rfc.  At that point, interleave the idnits rewrite, and a second round of the plaintext converter (the first round would emit xml useful with the current xml2rfc, while the second round would emit v3 xml2rfc) and then finish with the html xml2rfc and pdf xml2rfc.

### SeanTek
* svgcheck
* RFClint
* XML Diff

## Released
| 2017 | text converter to v2 |
| --- | --- |

## Planning Timeline (subject to change)


|2017|Mid June     |v2 to v3 converter |
| --- | --- | --- |
|    |End May      |svgcheck |
|    |Mid July     |rfclint |
|    |End July     |preptool |
|    |Mid September|v3 to text (xml2rfc) |
|    |End November |xml diff |
|2018|End January  |text converter to v3 and idnits |
|    |Mid April    |v3 to html (xml2rfc) |
|    |Early May    |v3 to pdf (xml2rfc) |
