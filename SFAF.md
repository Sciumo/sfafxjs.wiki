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
