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

## Planning Timeline (subject to change)

|2017|Mid April    |text converter to v2 |
| --- | --- | --- |
|    |Mid April    |svgcheck |
|    |End April    |v2 to v3 converter |
|    |Mid May      |rfclint |
|    |Mid June     |preptool |
|    |End August   |v3 to text (xml2rfc) |
|    |Early October|xml diff |
|2018|Mid January  |text converter to v3 and idnits |
|    |Early April  |v3 to html (xml2rfc) |
|    |Mid April    |v3 to pdf (xml2rfc) |
