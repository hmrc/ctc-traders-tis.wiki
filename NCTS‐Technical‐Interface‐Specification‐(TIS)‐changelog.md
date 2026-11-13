# Version 1.8 - 24/07/2026

- Removed Out of Scope for IE022 message - [IE022 Message](https://developer.service.hmrc.gov.uk/guides/ctc-traders-tis/documentation/phase-6-messages-types/IE022.html)
- Added new process flows for IE022 messages [Process Flows](https://developer.service.hmrc.gov.uk/guides/ctc-traders-tis/documentation/process_flows.html#pre-lodgement-message-flows)

# Version 1.7 - 11/06/2026

- IE013, IE015, IE029: G0002 rule has been removed from HouseConsignment > CountryOfDestination
- IE057: Codelist has been changed from CL560 to CL570 from Transit Operation > Business rejection type

# Version 1.6 - 03/06/2026

- Updated Phase 6 XSDs to ensure we return the appropriate validation errors

| Data Group/Data Item                            | Change               |
|-------------------------------------------------|----------------------|
| arrivalDateAndTime                              | Optional -> Required |
| PlaceOfLoading                                  | Optional -> Required |
| customsOfficeAtBorderReferenceNumber            | Optional -> Required |
| ActiveBorderTransportMeans/typeOfIdentification | Optional -> Required |
| ActiveBorderTransportMeans/identificationNumber | Optional -> Required |
| DepartureTransportMeans/typeOfIdentification    | Optional -> Required |
| DepartureTransportMeans/identificationNumber    | Optional -> Required |

# Version 1.5 - 29/05/2026

- Updated UK specific rules GB002 and XI002
- NCTS ErrorCodes removed business rule BR20101 

# Version 1.4 - 20/05/2026

- Added missing hierarchy for IE013 Consignee data item

# Version 1.3 - 13/04/2026

- Phase 6 - [Known Error Log](https://developer.service.hmrc.gov.uk/guides/ctc-traders-tis/documentation/phase6-kel.html#phase-6-kel-known-error-log) have been updated
- Business Rule [BR20101](https://developer.service.hmrc.gov.uk/guides/ctc-traders-tis/documentation/error-codes.html#business-rules)  have been added
- Broken link in TAD printing guidelines have been fixed
- [UK speficic rules](https://developer.service.hmrc.gov.uk/guides/ctc-traders-tis/documentation/uk-specific-rules.html#uk-specific-rules) page have been updated


# Version 1.2 - 25/02/2026

- Index to rules have been added
- Rule formatting has been adjusted to have indentation
- Rules have been separated into individual pages rather than a single large page

# Version 1.1 - 21/01/2026

- Remove '-' to signify hierarchy in messages 
- Add collapsible parents in message hierarchy 
- Split messages to an individual page rather than a single large page

# Version 1.0 - 24/11/2025



Version 1.0 outlines the differences between NCTS5 and NCTS6 technical specifications.
Please note that the majority of changes relate to the removal of NCTS 5 transitional period
rules which have been defunct since the move to NCTS 5 final state rules on the 21st of January 2025.

Please do review the differences and identify where a change is immaterial to the NCTS 5 final state rules
(requiring no action on your part) and where a change may require a slight change of approach. HMRC has previously
issued an IE015 comparison table providing more detail on these changes in the IE015. The table below provides a
detailed comparison of the differences between Phase 5 and Phase 6 data elements, organized by message type.

If you have any further questions about the changes, please submit these for review at tech clinic or to Software
Development Support Team (SDST).

## Message Changes

---

### IE007 - Arrival Notification

**Removed**

| Key                               | Description                 |
|-----------------------------------|-----------------------------|
| CONSIGNMENT > INCIDENT            | Data element fully removed. |
| TRANSIT OPERATION > Incident Flag | Data element fully removed. |

**Changed**

| Key                                                           | Description                               |
|---------------------------------------------------------------|-------------------------------------------|
| TRADER AT DESTINATION > Communication language at destination | Rule **R0100** changed to rule **G0100**. |

---

### IE013 - Declaration Amendment

**Removed**

| Path                                                                                   | Description                                                                           |
|----------------------------------------------------------------------------------------|---------------------------------------------------------------------------------------|
| ACTIVE BORDER TRANSPORT MEANS                                                          | Rules **B1806** and **E1406** removed.                                                |
| ACTIVE BORDER TRANSPORT MEANS > Customs office at border reference number              | Rule **B1016** and **B2101** removed.                                                 |
| ACTIVE BORDER TRANSPORT MEANS > Identification number                                  | Rule **B1811**, **B1838**, **B2101**, and **E1103** removed.                          |
| ACTIVE BORDER TRANSPORT MEANS > Nationality                                            | Rule **B1850** and **B2101** removed.                                                 |
| ACTIVE BORDER TRANSPORT MEANS > Type of identification                                 | Rule **B1838** and **B2101** removed.                                                 |
| ADDITIONAL INFORMATION                                                                 | Rule **E1301** removed.                                                               |
| ADDITIONAL REFERENCE                                                                   | Rule **E1301** removed.                                                               |
| CONSIGNEE                                                                              | Rule **B1823** removed.                                                               |
| CONSIGNMENT > CONSIGNEE > ADDRESS > Postcode                                           | Rule **E1102** removed.                                                               |
| CONSIGNMENT > CONSIGNEE > ADDRESS > Street and number                                  | Rule **E1104** removed.                                                               |
| CONSIGNMENT > CONSIGNEE > Name                                                         | Rule **E1104** removed.                                                               |
| CONSIGNMENT > CONSIGNOR > ADDRESS > Postcode                                           | Rule **E1102** removed.                                                               |
| CONSIGNMENT > CONSIGNOR > ADDRESS > Street and number                                  | Rule **E1104** removed.                                                               |
| CONSIGNMENT > CONSIGNOR > Name                                                         | Rule **E1104** removed.                                                               |
| CONSIGNMENT > Country of dispatch                                                      | Rule **B1965** removed.                                                               |
| CONSIGNMENT > Gross mass                                                               | Rule **E1109** removed.                                                               |
| CONSIGNMENT > LOCATION OF GOODS > ADDRESS > Postcode                                   | Rule **E1102** removed.                                                               |
| CONSIGNMENT > LOCATION OF GOODS > ADDRESS > Street and number                          | Rule **E1104** removed.                                                               |
| CONSIGNMENT > Mode of transport at the border                                          | Rule **B1889** removed.                                                               |
| CONSIGNMENT > Reference number UCR                                                     | Rule **B1895** removed.                                                               |
| CONSIGNMENT > TRANSPORT EQUIPMENT > Number of seals                                    | Rule **B1832** removed.                                                               |
| COUNTRY OF ROUTING OF CONSIGNMENT                                                      | Rule **B1848** removed.                                                               |
| CUSTOMS OFFICE OF EXIT FOR TRANSIT (DECLARED)                                          | Rule **B1966** removed.                                                               |
| CUSTOMS OFFICE OF TRANSIT (DECLARED) > Arrival date and time (estimated)               | Rules **B1831** and **B1904** removed.                                                |
| CUSTOMS OFFICE OF TRANSIT (DECLARED) > Reference number                                | Rule **B1813** removed.                                                               |
| DEPARTURE TRANSPORT MEANS                                                              | Rules **B1890** and **B1891** removed.                                                |
| DEPARTURE TRANSPORT MEANS > Identification number                                      | Rules **B1815**, **B1892**, **B2101**, **E1103** removed.                             |
| DEPARTURE TRANSPORT MEANS > Nationality                                                | Rule **B1897** and **B2101** removed.                                                 |
| DEPARTURE TRANSPORT MEANS > Type of identification                                     | Rules **B1091**, **B1892**, **B2101** removed.                                        |
| GUARANTEE REFERENCE > Access code                                                      | Rule **E1118** removed.                                                               |
| GUARANTEE REFERENCE > Amount to be covered                                             | Rule **B2101** removed.                                                               |
| GUARANTEE REFERENCE > Currency                                                         | Rules **B1898** and **B2101** removed.                                                |
| HOLDER OF THE TRANSIT PROCEDURE > ADDRESS > Postcode                                   | Rule **E1102** removed.                                                               |
| HOLDER OF THE TRANSIT PROCEDURE > ADDRESS > Street and number                          | Rule **E1104** removed.                                                               |
| HOLDER OF THE TRANSIT PROCEDURE > Name                                                 | Rule **E1104** removed.                                                               |
| HOUSE CONSIGNMENT                                                                      | Rule **E1406** removed.                                                               |
| HOUSE CONSIGNMENT > ADDITIONAL INFORMATION                                             | Rule **E1301** removed.                                                               |
| HOUSE CONSIGNMENT > ADDITIONAL REFERENCE                                               | Rule **E1301** removed.                                                               |
| HOUSE CONSIGNMENT > CONSIGNEE                                                          | Rule **E1301** removed.                                                               |
| HOUSE CONSIGNMENT > CONSIGNMENT ITEM > ADDITIONAL INFORMATION > Code                   | Rule **B1814** removed.                                                               |
| HOUSE CONSIGNMENT > CONSIGNMENT ITEM > ADDITIONAL REFERENCE                            | Rule **E1407** removed.                                                               |
| HOUSE CONSIGNMENT > CONSIGNMENT ITEM > ADDITIONAL REFERENCE                            | Rule **E1407** removed.                                                               |
| HOUSE CONSIGNMENT > CONSIGNMENT ITEM > ADDITIONAL REFERENCE > Reference number         | Rule **E1104** removed.                                                               |
| HOUSE CONSIGNMENT > CONSIGNMENT ITEM > COMMODITY > Description of goods                | Rule **E1107** removed.                                                               |
| HOUSE CONSIGNMENT > CONSIGNMENT ITEM > COMMODITY > GOODS MEASURE > Gross mass          | Rule **B1860**, **B2101** and **E1109** removed.                                      |
| HOUSE CONSIGNMENT > CONSIGNMENT ITEM > COMMODITY > GOODS MEASURE > Net mass            | Rules **B1805**, **B1862** and **E1109** removed.                                     |
| HOUSE CONSIGNMENT > CONSIGNMENT ITEM > COMMODITY CODE                                  | Rule **B1834** removed.                                                               |
| HOUSE CONSIGNMENT > CONSIGNMENT ITEM > CONSIGNEE                                       | Data element removed along with rules: **B1820**, **B1877**, **B2400** and **G0001**. |
| HOUSE CONSIGNMENT > CONSIGNMENT ITEM > CONSIGNEE > ADDRESS                             | Data element removed along with rule **B1821**.                                       |
| HOUSE CONSIGNMENT > CONSIGNMENT ITEM > CONSIGNEE > ADDRESS > City                      | Data element removed.                                                                 |
| HOUSE CONSIGNMENT > CONSIGNMENT ITEM > CONSIGNEE > ADDRESS > Country                   | Data element removed and code list **CL248** removed.                                 |
| HOUSE CONSIGNMENT > CONSIGNMENT ITEM > CONSIGNEE > ADDRESS > Postcode                  | Data element removed and Rule **B1822** and **E1102** removed.                        |
| HOUSE CONSIGNMENT > CONSIGNMENT ITEM > CONSIGNEE > ADDRESS > Street and number         | Data element removed and Rule **E1104** removed.                                      |
| HOUSE CONSIGNMENT > CONSIGNMENT ITEM > CONSIGNEE > Identification number               | Data element removed and Rule **R0851** removed.                                      |
| HOUSE CONSIGNMENT > CONSIGNMENT ITEM > CONSIGNEE > Name                                | Data element removed and Rule **B1821** and **E1104** removed.                        |
| HOUSE CONSIGNMENT > CONSIGNMENT ITEM > Country of dispatch                             | Rule **B1965** removed.                                                               |
| HOUSE CONSIGNMENT > CONSIGNMENT ITEM > DANGEROUS GOODS                                 | Rules **E1406** & **C0153** removed.                                                  |
| HOUSE CONSIGNMENT > CONSIGNMENT ITEM > Declaration type                                | Rule **B1922** removed.                                                               |
| HOUSE CONSIGNMENT > CONSIGNMENT ITEM > GOODS MEASURE                                   | Rule **B2101** removed.                                                               |
| HOUSE CONSIGNMENT > CONSIGNMENT ITEM > PACKAGING > Number of packages                  | Rules **B1819**, **B1964**, **C0060** and **E1111** removed.                          |
| HOUSE CONSIGNMENT > CONSIGNMENT ITEM > PACKAGING > Shipping marks                      | Rule **E1105** removed.                                                               |
| HOUSE CONSIGNMENT > CONSIGNMENT ITEM > PACKAGING > Type of packages                    | Rule **B1919** removed.                                                               |
| HOUSE CONSIGNMENT > CONSIGNMENT ITEM > PREVIOUS DOCUMENT                               | Rules **B1000** and **E1401** removed.                                                |
| HOUSE CONSIGNMENT > CONSIGNMENT ITEM > PREVIOUS DOCUMENT                               | Rules **B1000** and **E1401** removed.                                                |
| HOUSE CONSIGNMENT > CONSIGNMENT ITEM > PREVIOUS DOCUMENT > Complement of information   | Rule **E1117** removed.                                                               |
| HOUSE CONSIGNMENT > CONSIGNMENT ITEM > PREVIOUS DOCUMENT > Reference number            | Rule **E1104** removed.                                                               |
| HOUSE CONSIGNMENT > CONSIGNMENT ITEM > Reference number UCR                            | Rule **B1895** removed.                                                               |
| HOUSE CONSIGNMENT > CONSIGNMENT ITEM > SUPPORTING DOCUMENT                             | Rule **E1407** removed.                                                               |
| HOUSE CONSIGNMENT > CONSIGNMENT ITEM > SUPPORTING DOCUMENT                             | Rule **E1407** removed.                                                               |
| HOUSE CONSIGNMENT > CONSIGNMENT ITEM > SUPPORTING DOCUMENT > Complement of information | Rule **E1117** removed.                                                               |
| HOUSE CONSIGNMENT > CONSIGNMENT ITEM > SUPPORTING DOCUMENT > Reference number          | Rule **E1104** removed.                                                               |
| HOUSE CONSIGNMENT > CONSIGNMENT ITEM > TRANSPORT CHARGES                               | Data element removed along with Rules **B1875**, **B1877**, and **B2400**.            |
| HOUSE CONSIGNMENT > CONSIGNMENT ITEM > TRANSPORT CHARGES                               | Data element removed and rules **B1875**, **B1877** and **B2400**.                    |
| HOUSE CONSIGNMENT > CONSIGNMENT ITEM > TRANSPORT CHARGES > Method of payment           | Data element removed and code list **CL116** removed.                                 |
| HOUSE CONSIGNMENT > CONSIGNMENT ITEM > TRANSPORT DOCUMENT                              | Data element removed and rules **B1896**, **B2400** and **E1407** removed.            |
| HOUSE CONSIGNMENT > CONSIGNMENT ITEM > TRANSPORT DOCUMENT > Reference number           | Data element removed **E1104** and **G0321** removed.                                 |
| HOUSE CONSIGNMENT > CONSIGNMENT ITEM > TRANSPORT DOCUMENT > Sequence number            | Data element removed and rule **R0987** removed.                                      |
| HOUSE CONSIGNMENT > CONSIGNMENT ITEM > TRANSPORT DOCUMENT > Type                       | Data element removed and rule **G0057** and code list **CL754** removed.              |
| HOUSE CONSIGNMENT > CONSIGNOR                                                          | Rule **E1301** removed.                                                               |
| HOUSE CONSIGNMENT > Country of destination                                             | Rule **E1301** removed.                                                               |
| HOUSE CONSIGNMENT > Country of dispatch                                                | Rules **B1965** and **E1301** removed.                                                |
| HOUSE CONSIGNMENT > DEPARTURE TRANSPORT MEANS                                          | Rule **E1301** removed.                                                               |
| HOUSE CONSIGNMENT > PREVIOUS DOCUMENT                                                  | Rule **E1301** removed.                                                               |
| HOUSE CONSIGNMENT > PREVIOUS DOCUMENT > Type                                           | Rule **G0991** removed.                                                               |
| HOUSE CONSIGNMENT > Reference number UCR                                               | Rule **E1301** removed.                                                               |
| HOUSE CONSIGNMENT > SUPPORTING DOCUMENT                                                | Rule **E1301** removed.                                                               |
| HOUSE CONSIGNMENT > TRANSPORT CHARGES                                                  | Rule **E1301** removed.                                                               |
| HOUSE CONSIGNMENT > TRANSPORT DOCUMENT                                                 | Rule **E1301** removed.                                                               |
| LOCATION OF GOODS                                                                      | Rule **B1804** removed.                                                               |
| MESSAGE > Correlation Identifier                                                       | Rule **B1833** removed.                                                               |
| PLACE OF LOADING                                                                       | Rule **B1893** removed.                                                               |
| PLACE OF LOADING > Location                                                            | Rule **E1114** removed.                                                               |
| PLACE OF UNLOADING                                                                     | Rule **B1858** removed.                                                               |
| PREVIOUS DOCUMENT                                                                      | Rule **E1301** removed.                                                               |
| SUPPORTING DOCUMENT                                                                    | Rule **E1301** removed.                                                               |
| TRANSIT OPERATION > Declaration type                                                   | Rule **B1922** removed.                                                               |
| TRANSPORT DOCUMENT                                                                     | Rule **E1301** removed.                                                               |

**Changed**

| Path                                                                          | Description                                       |
|-------------------------------------------------------------------------------|---------------------------------------------------|
| ACTIVE BORDER TRANSPORT MEANS > Customs office at border reference number     | **Optional ('O')** changed to **Required ('R')**. |
| ACTIVE BORDER TRANSPORT MEANS > Identification number                         | **Optional ('O')** changed to **Required ('R')**. |
| ACTIVE BORDER TRANSPORT MEANS > Nationality                                   | **Optional ('O')** changed to **Required ('R')**. |
| ACTIVE BORDER TRANSPORT MEANS > Type of identification                        | **Optional ('O')** changed to **Required ('R')**. |
| DEPARTURE TRANSPORT MEANS > Identification number                             | **Optional ('O')** changed to **Required ('R')**. |
| DEPARTURE TRANSPORT MEANS > Nationality                                       | **Optional ('O')** changed to **Required ('R')**. |
| DEPARTURE TRANSPORT MEANS > Type of identification                            | **Optional ('O')** changed to **Required ('R')**. |
| GUARANTEE > Guarantee type                                                    | **Optional ('O')** changed to **Required ('R')**. |
| GUARANTEE REFERENCE > Amount to be covered                                    | **Optional ('O')** changed to **Required ('R')**. |
| GUARANTEE REFERENCE > Currency                                                | **Optional ('O')** changed to **Required ('R')**. |
| HOUSE CONSIGNMENT > CONSIGNMENT ITEM > COMMODITY > GOODS MEASURE > Gross mass | **Optional ('O')** changed to **Required ('R')**. |
| HOUSE CONSIGNMENT > CONSIGNMENT ITEM > GOODS MEASURE                          | **Optional ('O')** changed to **Required ('R')**. |
| PLACE OF LOADING                                                              | Rule **C0403** changed to rule **C0409**.         |
| TRADER AT DESTINATION > Communication language at destination                 | Rule **R0100** changed to rule **G0100**.         |
| TRANSIT OPERATION > Communication language at departure                       | Rule **R0100** changed to rule **G0100**.         |

**Added**

| Path                                       | Description       |
|--------------------------------------------|-------------------|
| HOUSE CONSIGNMENT > Country of destination | Rule G0002 added. |

---

### IE015 - Declaration Data

**Removed**

| Path                                                                                               | Description                                                                            |
|----------------------------------------------------------------------------------------------------|----------------------------------------------------------------------------------------|
| CONSIGNMENT > ACTIVE BORDER TRANSPORT MEANS                                                        | Rule **B1806** and **E1406** removed.                                                  |
| CONSIGNMENT > ACTIVE BORDER TRANSPORT MEANS > Customs office at border reference number            | Rule **B1016**, **B2101** removed.                                                     |
| CONSIGNMENT > ACTIVE BORDER TRANSPORT MEANS > Identification number                                | Rule **B1811**, **B1838**, **B2101**, and **E1103** removed.                           |
| CONSIGNMENT > ACTIVE BORDER TRANSPORT MEANS > Nationality                                          | Rule **B1850** and **B2101** removed.                                                  |
| CONSIGNMENT > ACTIVE BORDER TRANSPORT MEANS > Type of identification                               | Rule **B1838**, and **B2101** removed.                                                 |
| CONSIGNMENT > ADDITIONAL INFORMATION                                                               | Rule **E1301** removed.                                                                |
| CONSIGNMENT > ADDITIONAL REFERENCE                                                                 | Rule **E1301** removed.                                                                |
| CONSIGNMENT > CONSIGNEE > ADDRESS > Postcode                                                       | Rule **E1102** removed.                                                                |
| CONSIGNMENT > CONSIGNEE > ADDRESS > Street and number                                              | Rule **E1104** removed.                                                                |
| CONSIGNMENT > CONSIGNEE > Name                                                                     | Rule **E1104** removed.                                                                |
| CONSIGNMENT > CONSIGNOR > ADDRESS > Postcode                                                       | Rule **E1102** removed.                                                                |
| CONSIGNMENT > CONSIGNOR > ADDRESS > Street and number                                              | Rule **E1104** removed.                                                                |
| CONSIGNMENT > CONSIGNOR > Name                                                                     | Rule **E1104** removed.                                                                |
| CONSIGNMENT > Country of dispatch                                                                  | Rule **B1965** removed.                                                                |
| CONSIGNMENT > DEPARTURE TRANSPORT MEANS                                                            | Rule **B1890** and **B1891** removed.                                                  |
| CONSIGNMENT > DEPARTURE TRANSPORT MEANS > Identification number                                    | Rule **B1815**, **B1892**, **B2101** and **E1103** removed.                            |
| CONSIGNMENT > DEPARTURE TRANSPORT MEANS > Nationality                                              | Rule **B1897** and **B2101** removed.                                                  |
| CONSIGNMENT > DEPARTURE TRANSPORT MEANS > Type of identification                                   | Rule **B1091**, **B1892** and **B2101** removed.                                       |
| CONSIGNMENT > Gross mass                                                                           | Rule **E1109** removed.                                                                |
| CONSIGNMENT > LOCATION OF GOODS                                                                    | Rule **B1804** removed.                                                                |
| CONSIGNMENT > LOCATION OF GOODS > ADDRESS > Postcode                                               | Rule **E1102** removed.                                                                |
| CONSIGNMENT > LOCATION OF GOODS > ADDRESS > Street and number                                      | Rule **E1104** removed.                                                                |
| CONSIGNMENT > Mode of transport at the border                                                      | Rule **B1869** removed.                                                                |
| CONSIGNMENT > PLACE OF LOADING                                                                     | Rule **B1893** removed.                                                                |
| CONSIGNMENT > PLACE OF LOADING > Location                                                          | Rule **E1114** removed.                                                                |
| CONSIGNMENT > PLACE OF UNLOADING                                                                   | Rule **B1858** removed.                                                                |
| CONSIGNMENT > PREVIOUS DOCUMENT                                                                    | Rule **E1301** removed.                                                                |
| CONSIGNMENT > Reference number UCR                                                                 | Rule **B1895** removed.                                                                |
| CONSIGNMENT > SUPPORTING DOCUMENT                                                                  | Rule **E1301** removed.                                                                |
| CONSIGNMENT > TRANSPORT DOCUMENT                                                                   | Rule **E1301** removed.                                                                |
| CONSIGNMENT > TRANSPORT EQUIPMENT > Number of seals                                                | Rule **B1832** removed.                                                                |
| CONSIGNMENT ITEM > CONSIGNEE                                                                       | Data element removed and rules **B1820**, **B1877**, **B2400**, and **G0001** removed. |
| CONSIGNMENT ITEM > CONSIGNEE > ADDRESS                                                             | Data element removed and rule **B1821** removed.                                       |
| COUNTRY OF ROUTING OF CONSIGNMENT                                                                  | Rule **B1848** removed.                                                                |
| CUSTOMS OFFICE OF EXIT FOR TRANSIT (DECLARED)                                                      | Rule **B1966** removed.                                                                |
| CUSTOMS OFFICE OF TRANSIT (DECLARED) > Arrival date and time (estimated)                           | Rule **B1831** and **B1904** removed.                                                  |
| CUSTOMS OFFICE OF TRANSIT (DECLARED) > Reference number                                            | Rule **B1813** removed.                                                                |
| GUARANTEE > GUARANTEE REFERENCE > Access code                                                      | Rule **E1118** removed.                                                                |
| GUARANTEE > GUARANTEE REFERENCE > Amount to be covered                                             | Rule **B2101** removed.                                                                |
| GUARANTEE > GUARANTEE REFERENCE > Currency                                                         | Rule **B1898** and **B2101** removed.                                                  |
| HOLDER OF THE TRANSIT PROCEDURE > ADDRESS > Postcode                                               | Rule **E1102** removed.                                                                |
| HOLDER OF THE TRANSIT PROCEDURE > ADDRESS > Street and number                                      | Rule **E1104** removed.                                                                |
| HOLDER OF THE TRANSIT PROCEDURE > Name                                                             | Rule **E1104** removed.                                                                |
| HOUSE CONSIGNMENT                                                                                  | Rule **E1406** removed.                                                                |
| HOUSE CONSIGNMENT > CONSIGNEE                                                                      | Rule **B1823** removed.                                                                |
| HOUSE CONSIGNMENT > CONSIGNEE                                                                      | Rule **E1301** removed.                                                                |
| HOUSE CONSIGNMENT > CONSIGNMENT ITEM > ADDITIONAL REFERENCE                                        | Rule **E1407** removed.                                                                |
| HOUSE CONSIGNMENT > CONSIGNMENT ITEM > COMMODITY > COMMODITY CODE                                  | Rule **B1834** removed.                                                                |
| HOUSE CONSIGNMENT > CONSIGNMENT ITEM > COMMODITY > DANGEROUS GOODS                                 | Rule **E1406** removed.                                                                |
| HOUSE CONSIGNMENT > CONSIGNMENT ITEM > COMMODITY > GOODS MEASURE                                   | Rule **B2101** removed.                                                                |
| HOUSE CONSIGNMENT > CONSIGNMENT ITEM > CONSIGNEE                                                   | Full data group removed                                                                |
| HOUSE CONSIGNMENT > CONSIGNMENT ITEM > CONSIGNEE > ADDITIONAL INFORMATION > Code                   | Rule **B1814** removed.                                                                |
| HOUSE CONSIGNMENT > CONSIGNMENT ITEM > CONSIGNEE > ADDITIONAL REFERENCE > Reference number         | Rule **E1104** removed.                                                                |
| HOUSE CONSIGNMENT > CONSIGNMENT ITEM > CONSIGNEE > ADDRESS > City                                  | Data element removed.                                                                  |
| HOUSE CONSIGNMENT > CONSIGNMENT ITEM > CONSIGNEE > ADDRESS > Country                               | Code list **CL248** removed.                                                           |
| HOUSE CONSIGNMENT > CONSIGNMENT ITEM > CONSIGNEE > ADDRESS > Postcode                              | Rule **B1822** and **E1102** removed.                                                  |
| HOUSE CONSIGNMENT > CONSIGNMENT ITEM > CONSIGNEE > ADDRESS > Street and number                     | Rule **E1104** removed.                                                                |
| HOUSE CONSIGNMENT > CONSIGNMENT ITEM > CONSIGNEE > COMMODITY > Description of goods                | Rule **E1107** removed.                                                                |
| HOUSE CONSIGNMENT > CONSIGNMENT ITEM > CONSIGNEE > COMMODITY > GOODS MEASURE > Gross mass          | Rule **B1860**, **B2101**, and **E1109** removed.                                      |
| HOUSE CONSIGNMENT > CONSIGNMENT ITEM > CONSIGNEE > COMMODITY > GOODS MEASURE > Net mass            | Rule **B1805**, **B1862** and **E1109**  removed.                                      |
| HOUSE CONSIGNMENT > CONSIGNMENT ITEM > CONSIGNEE > Identification number                           | Rule **R0851** removed.                                                                |
| HOUSE CONSIGNMENT > CONSIGNMENT ITEM > CONSIGNEE > Name                                            | Rule **B1821** and **E1104** removed.                                                  |
| HOUSE CONSIGNMENT > CONSIGNMENT ITEM > CONSIGNEE > PACKAGING > Number of packages                  | Rule **B1819**, **B1964**, and **E1111** removed.                                      |
| HOUSE CONSIGNMENT > CONSIGNMENT ITEM > CONSIGNEE > PACKAGING > Shipping marks                      | Rule **E1105** removed.                                                                |
| HOUSE CONSIGNMENT > CONSIGNMENT ITEM > CONSIGNEE > PACKAGING > Type of packages                    | Rule **B1919** removed.                                                                |
| HOUSE CONSIGNMENT > CONSIGNMENT ITEM > CONSIGNEE > PREVIOUS DOCUMENT > Complement of information   | Rule **E1117** removed.                                                                |
| HOUSE CONSIGNMENT > CONSIGNMENT ITEM > CONSIGNEE > PREVIOUS DOCUMENT > Reference number            | Rule **E1104** removed.                                                                |
| HOUSE CONSIGNMENT > CONSIGNMENT ITEM > CONSIGNEE > PREVIOUS DOCUMENT > Type                        | Rule **G0991** removed.                                                                |
| HOUSE CONSIGNMENT > CONSIGNMENT ITEM > CONSIGNEE > SUPPORTING DOCUMENT > Complement of information | Rule **E1117** removed.                                                                |
| HOUSE CONSIGNMENT > CONSIGNMENT ITEM > CONSIGNEE > SUPPORTING DOCUMENT > Reference number          | Rule **E1104** removed.                                                                |
| HOUSE CONSIGNMENT > CONSIGNMENT ITEM > CONSIGNEE > TRANSPORT CHARGES > Method of payment           | **Required ('R')** data item removed with code list **CL116** removed.                 |
| HOUSE CONSIGNMENT > CONSIGNMENT ITEM > CONSIGNEE > TRANSPORT DOCUMENT                              | Data element removed.                                                                  |
| HOUSE CONSIGNMENT > CONSIGNMENT ITEM > Country of dispatch                                         | Rule **B1965** removed.                                                                |
| HOUSE CONSIGNMENT > CONSIGNMENT ITEM > Declaration type                                            | Rule **B1922** removed.                                                                |
| HOUSE CONSIGNMENT > CONSIGNMENT ITEM > PREVIOUS DOCUMENT                                           | Rule **B1000** and **E1401** removed.                                                  |
| HOUSE CONSIGNMENT > CONSIGNMENT ITEM > Reference number UCR                                        | Rule **B1895** removed.                                                                |
| HOUSE CONSIGNMENT > CONSIGNMENT ITEM > SUPPORTING DOCUMENT                                         | Rule **E1407** removed.                                                                |
| HOUSE CONSIGNMENT > CONSIGNMENT ITEM > TRANSPORT CHARGES                                           | Data element removed and rules **B1875**, **B1877** and **B2400** removed.             |
| HOUSE CONSIGNMENT > CONSIGNMENT ITEM > TRANSPORT DOCUMENT                                          | Data element removed and rules **B1896**, **B2400**, and **E1407** removed.            |
| HOUSE CONSIGNMENT > CONSIGNMENT ITEM > TRANSPORT DOCUMENT > Reference number                       | Rule **E1104** and **G0321** removed.                                                  |
| HOUSE CONSIGNMENT > CONSIGNMENT ITEM > TRANSPORT DOCUMENT > Sequence number                        | Rule **R0987** removed.                                                                |
| HOUSE CONSIGNMENT > CONSIGNMENT ITEM > TRANSPORT DOCUMENT > Type                                   | Rules **CL754** and rule **G0057** removed.                                            |
| HOUSE CONSIGNMENT > CONSIGNOR                                                                      | Rule **E1301** removed.                                                                |
| HOUSE CONSIGNMENT > Country of destination                                                         | Rule **E1301** removed.                                                                |
| HOUSE CONSIGNMENT > Country of dispatch                                                            | Rule **B1965** and **E1301** removed.                                                  |
| HOUSE CONSIGNMENT > DEPARTURE TRANSPORT MEANS                                                      | Rule **E1301** removed.                                                                |
| HOUSE CONSIGNMENT > DEPARTURE TRANSPORT MEANS > Identification number                              | Rule **B1815**, **B1892**, **B2101** and **E1103** removed.                            |
| HOUSE CONSIGNMENT > DEPARTURE TRANSPORT MEANS > Nationality                                        | Rule **B1897** and **B2101** removed.                                                  |
| HOUSE CONSIGNMENT > DEPARTURE TRANSPORT MEANS > Type of identification                             | Rule **B1091**, **B1892** and **B2101** removed.                                       |
| HOUSE CONSIGNMENT > PREVIOUS DOCUMENT                                                              | Rule **E1301** removed.                                                                |
| HOUSE CONSIGNMENT > PREVIOUS DOCUMENT > Type                                                       | Rule **G0991** removed.                                                                |
| HOUSE CONSIGNMENT > Reference number UCR                                                           | Rule **E1301** removed.                                                                |
| HOUSE CONSIGNMENT > SUPPORTING DOCUMENT                                                            | Rule **E1301** removed.                                                                |
| HOUSE CONSIGNMENT > TRANSPORT CHARGES                                                              | Rule **E1301** removed.                                                                |
| HOUSE CONSIGNMENT > TRANSPORT DOCUMENT                                                             | Rule **E1301** removed.                                                                |
| MESSAGE > Correlation identifier                                                                   | Rule **B1833** removed.                                                                |
| TRANSIT OPERATION > Declaration Type                                                               | Rule **B1922** removed.                                                                |

**Changed**

| Path                                                                                      | Description                                       |
|-------------------------------------------------------------------------------------------|---------------------------------------------------|
| CONSIGNMENT > ACTIVE BORDER TRANSPORT MEANS > Customs office at border reference number   | **Optional ('O')** changed to **Required ('R')**. |
| CONSIGNMENT > ACTIVE BORDER TRANSPORT MEANS > Identification number                       | **Optional ('O')** changed to **Required ('R')**. |
| CONSIGNMENT > ACTIVE BORDER TRANSPORT MEANS > Nationality                                 | **Optional ('O')** changed to **Required ('R')**. |
| CONSIGNMENT > ACTIVE BORDER TRANSPORT MEANS > Type of identification                      | **Optional ('O')** changed to **Required ('R')**. |
| CONSIGNMENT > DEPARTURE TRANSPORT MEANS > Identification number                           | **Optional ('O')** changed to **Required ('R')**. |
| CONSIGNMENT > DEPARTURE TRANSPORT MEANS > Nationality                                     | **Optional ('O')** changed to **Required ('R')**. |
| CONSIGNMENT > DEPARTURE TRANSPORT MEANS > Type of identification                          | **Optional ('O')** changed to **Required ('R')**. |
| CONSIGNMENT > PLACE OF LOADING                                                            | Rule **C0403** changed to **C0409**.              |
| GUARANTEE > GUARANTEE REFERENCE > Amount to be covered                                    | **Optional ('O')** changed to **Required ('R')**. |
| GUARANTEE > GUARANTEE REFERENCE > Currency                                                | **Optional ('O')** changed to **Required ('R')**. |
| HOUSE CONSIGNMENT > CONSIGNMENT ITEM > COMMODITY > GOODS MEASURE                          | **Optional ('O')** changed to **Required ('R')**. |
| HOUSE CONSIGNMENT > CONSIGNMENT ITEM > CONSIGNEE > COMMODITY > GOODS MEASURE > Gross mass | **Optional ('O')** changed to **Required ('R')**. |
| TRANSIT OPERATION > Communication language at departure                                   | Rule **R0100** changed to **G0100**.              |

---

### IE019 Discrepancies

**Added**

| Path                              | Description           |
|-----------------------------------|-----------------------|
| GUARANTOR > Identification number | Rule **R0860** added. |

**Changed**

| Path                              | Description                                       |
|-----------------------------------|---------------------------------------------------|
| GUARANTOR > Identification number | **Optional ('O')** changed to **Required ('R')**. |

---

### IE025 Goods Release Notification

**Added**

| Path                           | Description           |
|--------------------------------|-----------------------|
| PACKAGING > Type of packages   | Rule **R0220** added. |
| PACKAGING > Number of packages | Rule **R0219** added. |

---

### IE029 Release For Transit

**Removed**

| Path                                                                                | Description                                              |
|-------------------------------------------------------------------------------------|----------------------------------------------------------|
| CUSTOMS OFFICE OF EXIT FOR TRANSIT (DECLARED)                                       | Rule **B1966** removed.                                  |
| CUSTOMS OFFICE OF TRANSIT (DECLARED) > Arrival date and time (estimated)            | Rule **B1903** removed.                                  |
| HOUSE CONSIGNMENT > CONSIGNMENT ITEM > CONSIGNEE                                    | Full data group removed.                                 |
| HOUSE CONSIGNMENT > CONSIGNMENT ITEM > CONSIGNEE                                    | Rule **G0001** and **G0989** removed.                    |
| HOUSE CONSIGNMENT > CONSIGNMENT ITEM > CONSIGNEE > ADDRESS                          | Rule **G0989** removed.                                  |
| HOUSE CONSIGNMENT > CONSIGNMENT ITEM > PREVIOUS DOCUMENT > Type                     | Rule **G0991** removed.                                  |
| HOUSE CONSIGNMENT > CONSIGNMENT ITEM > TRANSPORT CHARGES > Full data group removed  | Rule **G0989** removed.                                  |
| HOUSE CONSIGNMENT > CONSIGNMENT ITEM > TRANSPORT CHARGES > Method of payment        | Required field removed with code list **CL116** removed. |
| HOUSE CONSIGNMENT > CONSIGNMENT ITEM > TRANSPORT DOCUMENT                           | Full data group removed.                                 |
| HOUSE CONSIGNMENT > CONSIGNMENT ITEM > TRANSPORT DOCUMENT > Full data group removed | Rule **G0825** and **G0989** removed.                    |
| HOUSE CONSIGNMENT > Country of destination                                          | Rule **E1301** removed.                                  |
| HOUSE CONSIGNMENT > PREVIOUS DOCUMENT > Type                                        | Rule **G0991** removed.                                  |

**Changed**

| Path                                                    | Description                                        |
|---------------------------------------------------------|----------------------------------------------------|
| CONSIGNMENT > PLACE OF LOADING                          | **Required ('R')** changed to **Dependent ('D')**. |
| TRANSIT OPERATION > Communication language at departure | Rule **R0100** changed to **G0100**.               |

**Added**

| Path                           | Description           |
|--------------------------------|-----------------------|
| CONSIGNMENT > PLACE OF LOADING | Rule **C0410** added. |

---

### IE035 Recovery Notification

**Changed**

| Path                              | Description                                       |
|-----------------------------------|---------------------------------------------------|
| GUARANTOR > Identification number | **Optional ('O')** changed to **Required ('R')**. |

**Added**

| Path                              | Description           |
|-----------------------------------|-----------------------|
| GUARANTOR > Identification number | Rule **R0860** added. |

---

### IE043 Unloading Permission

**Removed**

| Path                                                            | Description             |
|-----------------------------------------------------------------|-------------------------|
| CONSIGNMENT > TRANSPORT EQUIPMENT > Number of seals             | Rule **R0448** removed. |
| HOUSE CONSIGNMENT > CONSIGNEE > Identification number           | Rule **R0851** removed. |
| HOUSE CONSIGNMENT > CONSIGNMENT ITEM > PREVIOUS DOCUMENT > Type | Rule **G0991** removed. |
| HOUSE CONSIGNMENT > Country of destination                      | Rule **G0042** removed. |
| HOUSE CONSIGNMENT > PREVIOUS DOCUMENT > Type                    | Rule **G0991** removed. |

**Changed**

| Path                                                                 | Description                               |
|----------------------------------------------------------------------|-------------------------------------------|
| CONSIGNMENT > CONSIGNEE                                              | Rule **C0001** changed to **C0003**.      |
| HOUSE CONSIGNMENT > CONSIGNEE                                        | Rule **C0001** changed to **C0003**.      |
| HOUSE CONSIGNMENT > CONSIGNMENT ITEM > COMMODITY > COMMODITY CODE    | Rule **C0153** changed to **C0154**.      |
| HOUSE CONSIGNMENT > CONSIGNMENT ITEM > CONSIGNEE > ADDRESS > Country | Code list **CL248** changed to **CL199**. |

**Added**

| Path                                                              | Description                                                                     |
|-------------------------------------------------------------------|---------------------------------------------------------------------------------|
| CONSIGNMENT > COUNTRY OF ROUTING OF CONSIGNMENT                   | **Dependent ('D')** field added with rules **C0586** and **G0079**.             |
| CONSIGNMENT > COUNTRY OF ROUTING OF CONSIGNMENT > Country         | **Required ('R')** field with code list **CL008** added.                        |
| CONSIGNMENT > COUNTRY OF ROUTING OF CONSIGNMENT > Sequence number | **Required ('R')** field with rule **R0987** added.                             |
| CONSIGNMENT > PREVIOUS DOCUMENT > Type                            | Rule **R0093** added.                                                           |
| CONSIGNMENT > Reference number UCR                                | **Dependent ('D')** field added with rules **C0502** and **G0002**.             |
| HOUSE CONSIGNMENT > CONSIGNMENT ITEM > Reference number UCR       | **Dependent ('D')** field added with rules **C0502**, **G0002**, and **G0062**. |
| HOUSE CONSIGNMENT > Reference number UCR                          | **Dependent ('D')** field added with rules **C0502** and **G0002**.             |

---

### IE044 Unloading Remarks

**Removed**

| Path                                                  | Description             |
|-------------------------------------------------------|-------------------------|
| CONSIGNMENT > TRANSPORT DOCUMENT > Type               | Rule **G0057** removed. |
| CONSIGNMENT > TRANSPORT EQUIPMENT > SEAL > Identifier | Rule **R0107** removed. |

**Changed**

| Path                                                                                | Description                                       |
|-------------------------------------------------------------------------------------|---------------------------------------------------|
| CONSIGNMENT > TRANSPORT EQUIPMENT > GOODS REFERENCE > Declaration goods item number | **Required ('R')** changed to **Optional ('O')**. |
| CONSIGNMENT > TRANSPORT EQUIPMENT > SEAL > Identifier                               | **Required ('R')** changed to **Optional ('O')**. |

**Added**

| Path                                                                                    | Description                                                                 |
|-----------------------------------------------------------------------------------------|-----------------------------------------------------------------------------|
| CONSIGNMENT > COUNTRY OF ROUTING OF CONSIGNMENT                                         | **Optional ('O')** field added with rule **G0360**.                         |
| CONSIGNMENT > Reference number UCR                                                      | **Optional ('O')** field added with rule **G0360**.                         |
| CONSIGNMENT > TRANSPORT EQUIPMENT > COUNTRY OF ROUTING OF CONSIGNMENT > Country         | **Optional ('O')** field added with code list **CL008** and rule **G0360**. |
| CONSIGNMENT > TRANSPORT EQUIPMENT > COUNTRY OF ROUTING OF CONSIGNMENT > Sequence number | **Required ('R')** field added with rule **R0054**.                         |
| HOUSE CONSIGNMENT > CONSIGNMENT ITEM > Reference number UCR                             | **Optional ('O')** field added with rule **G0360**.                         |
| HOUSE CONSIGNMENT > Reference number UCR                                                | **Optional ('O')** field added with rule **G0360**.                         |

---

### IE045 Write-Off Notification

**Changed**

| Path                       | Description                                       |
|----------------------------|---------------------------------------------------|
| GUARANTOR > Identification | **Optional ('O')** changed to **Required ('R')**. |

**Added**

| Path                       | Description           |
|----------------------------|-----------------------|
| GUARANTOR > Identification | Rule **R0860** added. |

---

### IE056 Rejection From Office Of Departure

**Changed**

| Path                                 | Description                                         |
|--------------------------------------|-----------------------------------------------------|
| FUNCTIONAL ERROR > Error code        | Code list **CL180** changed to code list **CL437**. |
| TRANSIT OPERATION > Rejection reason | Rule **C0492** changed to rule **C0495**.           |

**Added**

| Path                                        | Description           |
|---------------------------------------------|-----------------------|
| FUNCTIONAL ERROR > Error code               | Rule **R0437** added. |
| TRANSIT OPERATION > Business rejection type | Rule **R0852** added. |

---

### IE060 Control Decision Notification

**Changed**

| Path                    | Description                          |
|-------------------------|--------------------------------------|
| TRANSIT OPERATION > LRN | Rule **C0685** changed to **C0467**. |
| TRANSIT OPERATION > MRN | Rule **C0685** changed to **C0467**. |

---

### IE170 Presentation Notification For The Pre-Lodged Declaration

**Removed**

| Path                                                             | Description             |
|------------------------------------------------------------------|-------------------------|
| CONSIGNMENT > DEPARTURE TRANSPORT MEANS > Type of identification | Rule **B1091** removed. |

**Changed**

| Path                           | Description                               |
|--------------------------------|-------------------------------------------|
| CONSIGNMENT > PLACE OF LOADING | Rule **C0404** changed to rule **C0412**. |

**Added**

| Path                          | Description           |
|-------------------------------|-----------------------|
| CONSIGNMENT > GOODS REFERENCE | Rule **R0010** added. |

---

### IE182 Forwarded Incident Notification To ED

**Removed**

| Path                                  | Description             |
|---------------------------------------|-------------------------|
| TRANSPORT EQUIPMENT > Number of seals | Rule **R0448** removed. |
