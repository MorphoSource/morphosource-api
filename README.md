# MorphoSource REST API

[MorphoSource](https://www.morphosource.org) is a publicly accessible 3D data repository  that enables museums, researchers, and scholars to upload, curate, and share 3D and 2D media representing physical objects of scholarly importance that can be found, viewed, and downloaded by other subject experts, educators, and the public. The MorphoSource REST API allows users to query and search repository records, including Media, Physical Objects, Organizations, and media collections like Projects and Teams. Users can also use the API to download MorphoSource media. Users who manage projects and teams can use the API to retrieve usage information for media in their media collections, including numbers of downloads, download requests, and other usage statistics. 

The API is described with intuitive human-readable [documentation](https://www.morphosource.org/api/docs). This documentation includes example requests and responses which can be very helpful when getting started with the API. We also make available an [OpenAPI 3 Schema specification document](https://github.com/MorphoSource/morphosource-api) that expresses and describes the API in ways that machines can interpret.  

## Endpoints

This is a list of major API endpoints that are described in this documentation, with links to pages describing each endpoint.

### Media

| Endpoint | Description |
| --- | --- |
| [/api/media/{media-id}](https://www.morphosource.org/api/docs/#tag/media-endpoints/GET/api/media/%7Bmedia-id%7D) | Get individual media record |
| [/api/media/{media-id}/file-metadata](https://www.morphosource.org/api/docs/#tag/media-endpoints/GET/api/media/%7Bmedia-id%7D/file-metadata) | Get individual media file metadata |
| [/api/media/{media-id}/iiif/manifest](https://www.morphosource.org/api/docs/#tag/media-endpoints/GET/api/media/%7Bmedia-id%7D/iiif/manifest) | Get individual media IIIF manifest |
| [/api/media/{media-id}/iiif/manifest/{version}](https://www.morphosource.org/api/docs/#tag/media-endpoints/GET/api/media/%7Bmedia-id%7D/iiif/manifest/%7Bversion%7D) | Get individual media IIIF manifest by version |
| [/api/media](https://www.morphosource.org/api/docs/#tag/media-endpoints/GET/api/media) | Search media records |
| [/api/download/{media-id}](https://www.morphosource.org/api/docs/#tag/media-endpoints/POST/api/download/%7Bmedia-id%7D) | Download media file |

### Physical Objects

| Endpoint | Description |
| --- | --- |
| [/api/physical-objects/{physical-object-id}](https://www.morphosource.org/api/docs/#tag/physical-object-endpoints/GET/api/physical-objects/%7Bphysical-object-id%7D) | Get individual physical object record |
| [/api/physical-objects/occurrence/{occurrence-id}](https://www.morphosource.org/api/docs/#tag/physical-object-endpoints/GET/api/physical-objects/occurrence/%7Boccurrence-id%7D) | Get physical object record by occurrence ID |
| [/api/physical-objects](https://www.morphosource.org/api/docs/#tag/physical-object-endpoints/GET/api/physical-objects) | Search physical object records |
| [/api/physical-objects/{physical-object-id}/media](https://www.morphosource.org/api/docs/#tag/physical-object-endpoints/GET/api/physical-objects/%7Bphysical-object-id%7D/media) | Get media of physical object |

### Organizations

| Endpoint | Description |
| --- | --- |
| [/api/organizations/{organization-id}](https://www.morphosource.org/api/docs/#tag/organization-endpoints/GET/api/organizations/%7Borganization-id%7D) | Get individual organization record |
| [/api/organizations](https://www.morphosource.org/api/docs/#tag/organization-endpoints/GET/api/organizations) | Search organization records |

### Projects or Teams

| Endpoint | Description |
| --- | --- |
| [/api/projects/{project-or-team-id}](https://www.morphosource.org/api/docs/#tag/project-or-team-endpoints/GET/api/projects/%7Bproject-or-team-id%7D) | Get individual project or team records |
| [/api/projects](https://www.morphosource.org/api/docs/#tag/project-or-team-endpoints/GET/api/projects) | Search project or team records |
| [/api/projects/{project-or-team-id}/media](https://www.morphosource.org/api/docs/#tag/project-or-team-endpoints/GET/api/projects/%7Bproject-or-team-id%7D/media) | Get media in project or team |
| [/api/projects/{project-or-team-id}/biological-specimens](https://www.morphosource.org/api/docs/#tag/project-or-team-endpoints/GET/api/projects/%7Bproject-or-team-id%7D/biological-specimens) | Get biological specimens in project or team |
| [/api/projects/{project-or-team-id}/cultural-heritage-objects](https://www.morphosource.org/api/docs/#tag/project-or-team-endpoints/GET/api/projects/%7Bproject-or-team-id%7D/cultural-heritage-objects) | Get cultural heritage objects in project or team |
| [/api/projects/{project-or-team-id}/media-download-counts](https://www.morphosource.org/api/docs/#tag/project-or-team-endpoints/GET/api/projects/%7Bproject-or-team-id%7D/media-download-counts) | Get metadata and download counts of media in project or team |
| [/api/projects/{project-or-team-id}/media-downloads](https://www.morphosource.org/api/docs/#tag/project-or-team-endpoints/GET/api/projects/%7Bproject-or-team-id%7D/media-downloads) | Get downloads of media in project or team |
| [/api/projects/{project-or-team-id}/media-requests](https://www.morphosource.org/api/docs/#tag/project-or-team-endpoints/GET/api/projects/%7Bproject-or-team-id%7D/media-requests) | Get requests to download restricted media in project or team |
| [/api/projects/{team-id}/view-only-media-projects](https://www.morphosource.org/api/docs/#tag/project-or-team-endpoints/GET/api/projects/%7Bteam-id%7D/view-only-media-projects) | Get projects containing media in a team but not owned by team |

### Media Cart

| Endpoint | Description |
| --- | --- |
| [/api/media-cart](https://www.morphosource.org/api/docs/#tag/media-cart-endpoints/GET/api/media-cart) | Get media cart contents |

## Other Resources

To better understand the metadata fields and terms used in the API, consult the [MorphoSource Terms Vocabulary](https://www.morphosource.org/terms/ms) and [MorphoSource Controlled Vocabularies](https://www.morphosource.org/terms/mscv) terms ontologies. These ontologies define and characterize the data model and metadata fields used by MorphoSource to record important attributes of media and physical object records, as well as the imaging and processing workflows that produce media.  

## Authentication

Anyone can search and view published records through the API without authentication. Querying private records, downloading media, viewing a Media Cart, and retrieving project and team reports require a personal **API key**, sent in the `Authorization` header of each request. Every MorphoSource user's API key is shown in their profile under **Advanced User Functions**.

Developers building persistent applications that act on behalf of other MorphoSource users can instead use **OAuth access tokens**, a technically advanced alternative that most users do not need.

See [Authentication](https://www.morphosource.org/api/docs/#description/authentication) in the API documentation for details.

## Attribution

The creation of this API documentation was supported by the National Science Foundation under Grant Number DBI-2149257. Any opinions, findings, and conclusions or recommendations expressed in this material are those of the author(s) and do not necessarily reflect the views of the National Science Foundation.
