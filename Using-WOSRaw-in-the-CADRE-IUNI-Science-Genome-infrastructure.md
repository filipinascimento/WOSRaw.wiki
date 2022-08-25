# Accessing the Web of Science data

Three versions of the Web of Science data are available for the science genome project, corresponding to the years 2019, 2020, and 2022. All include the CORE dataset and Science Citation Index Expanded. 

## XML Raw Files
The data are originally available as raw XML files according to the WOS Schema and can be found in the `IUNI1` machine.

Paths to the XML files and number of entries for each version:

| Version | XML Path in `IUNI1`| Count |
| --- | --- | --- |
| 2019 | `/raw/WoS_18_19` | 74883966 |
| 2020 | `/raw/WoS_20_21` | 78395509 |
| 2022 | `/raw/WoS_2022` | 84162157 |


## Documentation for the RAW Files
Clarivate provides documentation for the XML raw files in:
https://clarivate.libguides.com/c.php?g=593069&p=4101845

Including the Schema user guide:
https://clarivate.libguides.com/ld.php?content_id=27109663


## Fast access to the RAW data via DBGZ (only 2022)
A [DBGZ](https://github.com/filipinascimento/dbgz) version of the 2022 data is available both in `IUNI1` and `Cinder`/`Ember` machines. This provides a fast way to access the raw data. About 2 hours are needed to iterate over all the entries in sequence. The framework also provides a way to access the entries in a random order based on the `WOS ID`(UID).

Code to generate archives from the XML files and to extract information from the WOS dbgz files can be found in https://github.com/filipinascimento/WOSRaw (this guide will be updated to account for this package).


### Installation
You need to use the `dbgz` python package to open it (make sure you have at least version 0.5):

```bash
pip install -U dbgz
```

### Location
The aggregated file can be found in
```bash
/gpfs/sciencegenome/WOS/WoS_2022_All.dbgz
```
for `Cinder`/`Ember` and
```bash
/raw/WOS/WoS_2022_All.dbgz
```
for `IUNI1`.


### Usage
To iterate over all the entries, you can use the following code:

```python
from pathlib import Path
import dbgz
from tqdm.auto import tqdm
WOSArchivePath = Path("/gpfs/sciencegenome/WOS/WoS_2022_All.dbgz")

with dbgz.DBGZReader(WOSArchivePath) as fd:
    # getting the number of entries
    print("\t Number of entries: ", fd.entriesCount)
    # getting the schema (currently UID and data)
    print("\t Scheme: ", fd.scheme)
    # TQDM can be used to print the progressbar
    for entry in tqdm(fd.entries, total=fd.entriesCount):
        UID = entry["UID"]
        entryData = entry["data"] # XML records data
        ... # do something with the data
```

The entries are all based on the RAW XML and were not further processed. It contains only two fields at the first level:
- `UID`: WoS ID
- `data`: Python dictionary directly converted from the XML record (see the XML guides). The only addition is the field `origin` which stores the name of the original zip file containing this entry.


### Random access to the WoS entries
We also provide an index based on UID, which allow random access to the entries data:
```bash
/gpfs/sciencegenome/WOS/WoS_2022_All_byUID.idbgz
```
for `Cinder`/`Ember` and
```bash
/raw/WOS/WoS_2022_All_byUID.idbgz
```
for `IUNI1`

If using in the science-genome systems, we recommend to move the `.dbgz` and `.idbgz` to a local folder (such as `/home/<user>` or `/data/`), otherwise the random access can become slow.

Example usage of the index:
```python
import dbgz
from pathlib import Path
from tqdm.auto import tqdm

WOSIndexPath = Path("/gpfs/sciencegenome/WoS_2022_DBGZ/WoS_2022_All_byUID.idbgz")
print("Loading the index dictionary")
indexDictionary = dbgz.readIndicesDictionary(WOSIndexPath)
wosUID = "WOS:000200919700142" # or any other UID
with dbgz.DBGZReader(WOSArchivePath) as fd:
    wosEntry = fd.readAt(indexDictionary[wosUID])[0]
...
```

### Using WOSRaw to extract data from the dbgz files
A package named [WOSRaw](https://github.com/filipinascimento/WOSRaw) was created to export data from dbgz files.
First it can be installed by running

```bash
python -m pip install git+https://github.com/filipinascimento/WOSRaw.git
```

Check the examples in https://github.com/filipinascimento/WOSRaw/tree/main/Examples

The utilities functions in `WOSRaw.utilities` can be used to get certain properties from the entries in the dbgz files. For instance:
```python
from pathlib import Path
from timeit import default_timer as timer
import dbgz
from tqdm.auto import tqdm
import WOSRaw as wos

# Path to the existing dbgz file
WOSArchivePath = Path("/gpfs/sciencegenome/WOS/WoS_2022_All.dbgz")


# Reading the file sequentially
with dbgz.DBGZReader(WOSArchivePath) as fd:
    # getting the number of entries
    print("\t Number of entries: ", fd.entriesCount)
    # getting the schema (currently UID and data)
    print("\t Scheme: ", fd.scheme)
    # TQDM can be used to print the progressbar
    for wosEntry in tqdm(fd.entries, total=fd.entriesCount):
        UID = wosEntry["UID"]
        entryData = wosEntry["data"] # XML records data
        wos.utilities.getTitle(wosEntry) # Extracting the title
        ... # do something with the data
```

## TSV Files
TSV fileswhere generated from the most recent (2022) version of the WoS data. They can be found in:

```bash
/gpfs/sciencegenome/WOS/WoS_2022.tsv
/gpfs/sciencegenome/WOS/WoS_2022_extra.tsv
/gpfs/sciencegenome/WOS/WoS_2022_abstract.tsv
/gpfs/sciencegenome/WOS/WoS_2022_references.tsv
```

Description of the files:

 - `WoS_2022.tsv` contains fields organized in the same fashion as the output of the web of science web interface. These fields are described in https://images.webofknowledge.com/images/help/WOS/hs_wos_fieldtags.html
 - `WoS_2022_extra.tsv` contains fields with complete data in json format
 - `WoS_2022_abstract.tsv` contains the abstracts and respective `UID`
 - `WoS_2022_references.tsv` pairs of citing and cited UIDs

### Description of the fields (under construction)

Tags with three letters (also marked by a *) are new to WoS and include complete JSON entries in the `WoS_2022_extra.tsv`.

| Tag | Description | Utility function |
| --- | --- | --- |
| PIR* | Publication Info (JSON) | `getPublicationInfo(wosEntry)` |
| PT | Publication Type: Journal, Book in series, Book, Conference | `getPublicationType(publicationInfo)` |
| ADR* | Author Data (JSON) | `getAuthors(wosEntry)` |
| AU | Authors | `getAuthorNames(authorData,"wos_standard")` |
| BA |  Book Authors | `# TODO Not sure how to get it should be the same as AU` |
| BE | Book Editors | `getAuthorNames(getAuthors(wosEntry,roles={"book_editor"}),"wos_standard")` |
| BA | Book Author Groups | `# TODO Not sure how to get it` |
| AF | Authors Full Name | ` getAuthorNames(authorData,"full_name")` |
| BF | Book Authors Full Name | `# TODO Not sure how to get it should be the same as AF` |
| CA | Group Authors | `# TODO Not sure how to get it` |
| GP | Group Authors? | `# TODO Not sure how to get it` |
| TI | Title | `getTitle(wosEntry)` |
| SOR* | Sources Data (JSON) | `getSources(wosEntry)` |
| SO | Publication Name | `getPublicationName(sourcesData)` |
| SE | Book Series Title | `getBookSeriesTitle(sourcesData)` |
| LA | Language | `getPrimaryLanguage(wosEntry)` |
| DT | Document Type | `getDocTypes(wosEntry)` |
| CT | Conference Title | `getConferencesTitles(getConferences(wosEntry))` |
| CY | Conference Dates | `getConferencesDates(getConferences(wosEntry))` |
| CL | Conference Locations | `getConferencesLocations(getConferences(wosEntry))` |
| SP | Conference Sponsors | `getConferenceSponsors(getConferences(wosEntry))` |
| HO | Conference Hosts | `getConferencesHosts(getConferences(wosEntry))` |
| DE | Keywords | `getKeywords(wosEntry)` |
| ID | Keywords Plus | `getKeywordsPlus(wosEntry)` |
| AB | Abstract | `getAbstract(wosEntry) # Not saved in the CVS` |
| C1R* | Addresses Data (JSON) | `getAddressesAndAuthors(wosEntry)` |
| C1 | Addresses | `formatAddressesWOS(addressesData)` |
| RPR* | Reprint Data (JSON) | `getAddressesAndAuthors(wosEntry, forceReprint=True)` |
| RP | Reprint Addresses | `formatAddressesWOS(repringData)` |
| EM | Email Addresses | `getAuthorNames(authorData,"email_addr")` |
| RI | ResearcherID | ` # TODO` |
| OI | ORCID | `# TODO` |
| FUR* | Funding Data (JSON) | `getFunding(wosEntry)` |
| FU | Format Funding WOS | `formatFundingWOS(fundingData)` |
| FP | Funding Agency Name | `# TODO` |
| FX | Funding Text | `getFundingText(wosEntry)` |
| CRR* | References Data (JSON) | `getReferences(wosEntry)` |
| CI | References UIDs | `getReferencesUIDs(referencesData)` |
| PU | Publisher Name | `getPublisherName(wosEntry)` |
| PI | Publisher City | `getPublisherCity(wosEntry)` |
| PA | Publisher Address | `getPublisherAddress(wosEntry)` |
| IDR* | IDs Data (JSON) | `getIDs(wosEntry)` |
| SN | ISSN | `getISSN(ids)` |
| EI | EISSN | `getEISSN(ids)` |
| BN | ISBN | `getISBN(ids)` |
| J9 | Source 29-abbreviation | `getSource29Abbreviation(ids)` |
| JI | Source ISO-abbreviation | `getSourceISOAbbreviation(ids)` |
| PD | Publication Month | `getPublicationMonth(publicationInfo)` |
| PY | Publication Year | `getPublicationYear(publicationInfo)` |
| VL | Publication Volume | `getPublicationVolume(publicationInfo)` |
| IS | Publication Issue | `getPublicationIssue(publicationInfo)` |
| PN | Publication Part Number | `getPublicationPartNumber(publicationInfo)` |
| SU | Publication Supplement | `getPublicationSupplement(publicationInfo)` |
| SI | Publication Special Issue | `getPublicationSpecialIssue(publicationInfo)` |
| MA | Meeting Abstract | `# TODO` |
| BP | Publication Page Begin | `getPublicationPageBegin(publicationInfo)` |
| EP | Publication Page End | `getPublicationPageEnd(publicationInfo)` |
| AR | Publication Article Number | `getPublicationArticleNumber(publicationInfo)` |
| DI | DOI | `getDOI(ids)` |
| DL | URL | `# TODO` |
| D2 | Book DOI | `# TODO` |
| EA | Publication Early Access Month | `getPublicationEarlyMonth(publicationInfo)` |
| EB | Publication Early Access Year | `getPublicationEarlyYear(publicationInfo)` |
| PG | Page Count | `getPublicationPageCount(publicationInfo)` |
| WCR* | Category Info Data (JSON) | `getCategoryInfo(wosEntry)` |
| WC | Subject Categories | `getCategorySubjects(categoryInfo)` |
| WE | WOS Edition | `getWOSEditions(wosEntry)` |
| SC | Research Areas | `getCategoryResearchAreas(categoryInfo)` |
| GA | Document Delivery Number | `# TODO` |
| PM | PMID | `getPMID(ids)` |
| HC | Cited Half-life | `# TODO` |
| HP | Cited References Count | `# TODO` |
| OA | Open Access | `getOpenAccess(wosEntry)` |
| UT | UID | `wosEntry["UID"]` |








## JSON Version (deprecated)
The data for 2019 and 2020 were processed and converted to JSON files by means of the following spark script:

https://github.com/iuni-cadre/DataPipelineAndProvenanceForCADRE/blob/master/wosParseYan/WoScompactTable.ipynb

The dataset for 2019 contains `74883966` entries and for 2020, `78395509` entries.

The files json for 2019 and 2020 are available in:

```bash
/gpfs/sciencegenome/WoSjson2019/
```
and
```bash
/gpfs/sciencegenome/WoSjson2020/
```

Processing the JSON files may take over 8 hours to finish. Please check [[Fast raw access to WoS 2019 2020]] for an alternative way to quickly access the Web of Science data from the aggregated version.



### JSON Schema (old)
The schema for the JSON files can be found in:

https://github.com/iuni-cadre/DataPipelineAndProvenanceForCADRE/blob/master/wosParseYan/WOS_TabDelimitedFields.csv

### Extra data (old)

The citation edges list can also be accessed from the paths:
```bash
/gpfs/sciencegenome/WoSjson2019/citeEdges.csv/
```
and
```bash
/gpfs/sciencegenome/WoSjson2019/json/citeEdges.csv/
```
Please, note that these paths are directories and not files.

### Misc. (old)
 - Cleaned from raw XML: `/gpfs/sciencegnome/WoSjson2019/`
 - citing and cited edges: `/gpfs/sciencegnome/WoSjson/WoSedges/`
 - 2019 update: `/gpfs/sciencegnome/WoSjson2019/`
 - 2019 cited edges: `/gpfs/sciencegnome/WoSjson2019/WoSedges/citeEdges.csv/`
 - 2019 WoS keywords, keywords plus and category_info, `/gpfs/sciencegnome/WoSjson2019/category_keywords_updated.csv` (updated to include multiple labels for category_info)
 - XML schema: (https://github.com/iuni-cadre/Collaborative-projects/blob/master/xmlFieldsCompact.csv)

 - Descriptions of the fields: (https://github.com/iuni-cadre/DataPipelineAndProvenanceForCADRE/blob/master/wosParseYan/WOS_TabDelimitedFields.csv)

 - Detailed data dictionary (Updated for the 2019 version):
https://cadre.iu.edu/resources/documentation

- Doi-UID mapping table: 
  - File: `/gpfs/sciencegnome/WoSjson2019/uid-doi-mapping-table.csv` 
  - Script: `/gpfs/sciencegenome/WoSjson2019/make_wos_doi_mapping_table.py`
