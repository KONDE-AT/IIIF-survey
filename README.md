# README for CLARIAH-AT survey on IIIF resources in Digital Scholarly Editions (and beyond)

We provide tabular data for

https://zenodo.org/communities/iiif-dse 

## Scope of this data

The data has been collected within the project "IIIF in/and Digital Scholarly Editions", funded by CLARIAH-AT in 2025, by Lydia Eder. The data has been collected between February and May, 2025, and presented during the [May 2025 Workshop](https://clariah.at/de/events/workshop-iiif-digital-scholarly-editions/) in Lydia Eder’s presentation [IIIF Resources in the CLARIAH-AT Framework](https://doi.org/10.5281/zenodo.15364959).  

For data publication, the data has been reviewed and converted to CSV in August 2025.

The goal of data collection was to assess all projects listed on the <https://clariah.at> website with regard to their use of IIIF technologies, with a special focus on the use of IIIF image API for digital scholarly edition. 

This could be the basis also for an assessment on how facsimiles are functionally used within the framework of digital editions. 

## Possible uses of this data

include: 

Integration into existing catalogues of DSE, such as 

- https://www.digitale-edition.de/ (Sahle)
- https://dig-ed-cat.acdh.oeaw.ac.at/ (Franzini, Andorfer)
- https://www.dla-marbach.de/digital-humanities/editionen-db/ (Kamzelak/Michel)

Finding examples as best practice for new edition applications 

Extending the data to digital scholarly editions beyond the CLARIAH-AT scope

## Data columns 

- Projekt [project]: Title of the assessed project
- Art [kind]: Classification of project
- Hosting Organisation [hosting institution]: responsible organization, useful for filtering by different CLARIAH-AT members
- Zeitraum [timeframe of project]: funding period for the project
- Link: start page of the project
- Beispiele für IIIF [examples of IIIF use]: is IIIF employed? can we still access the page? 
- Bemerkungen [comments]: 
- Image API/Presentation API: use of Image API and Presentation API 
- Content Search API: Binary field use of Content Search API
- Manifest; Beispiel [manifest, example]: Are IIIF manifests available? Url for example 
- Viewer: Which viewer is used? 
- pan: binary: is panning implemented in the viewer? 
- zoom: binary: is zooming implemented in the viewer? 
- resize: binary: is resizing implemented in the viewer? 
- rotate: binary: is rotating implemented in the viewer? 
- black/white: binary: is switching to bw display implemented in the viewer? 
- helligkeit [brightness]: binary: is a brightness slider implemented in the viewer? 
- Comments [comments]: more comments, esp. on additional functionality

Caveat: some fields contain multiple values separated by `|` within the CSV.

## Licence

The data and this README are licenced under [CC-BY 4.0](https://creativecommons.org/licenses/by/4.0/). 

Creators of the data are Lydia Eder and Stephan Kurz. See <CITATION.cff> on how to cite.

## Contact

Drop us a note for any further questions through GitHub issues. 

