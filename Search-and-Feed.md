# Search Method

## Description
Searches content using the specified search criteria. Optionally, returns content item pricing information.

## Request
- Method: _GET_
- Request URI:
```
https://api.ap.org/[{version}]/content/search?api_key={api_key}[{optional_parameters}]
```
> **_Important:_** The request URI must be URL-encoded.

### Base URI Parameter
- **version** (optional): The API version; for example, _v2_. When this parameter value is not specified, the latest API version is returned. 

### Optional Parameters
> **_Note_**: An implied AND operator is used between the parameters.

- **q**: The query expression used to search for content. For more information, see [Supported Query Syntax](https://github.com/esinyavsky/Content-API-Documentation/wiki/Search-and-Feed#supported-query-syntax). 

- **include**: A comma-separated list of fields to include in the response.

- **exclude**: A comma-separated list of fields to exclude from the response.

- **view**: Returns a predefined set of fields for each content item:
  - _basic_: A limited set of fields (this is the default).
  - _full_: All available fields.

- **content_set**: The content set to be searched. For the AP Images content, valid options are:
  - _editorial_: Editorial images.
  - _creativeRM_: Creative rights-managed images.
  - _creativeRF_: Creative royalty-free images.
  - _GraphicsBank_: All GraphicsBank content.
  - _GraphicsBank_Graphic_: Graphics content from GraphicsBank.
  - _GraphicsBank_Photo_: Photo content from GraphicsBank.
  - _all_: All available content sets (this is the default).
  
- **pricing**. By default, pricing information is not returned in the response. When *pricing=true* is specified in the request, the response includes pricing for each content item.

- **all_filings**. When *all_filings=true* is specified in the request, the response includes all filings of ANPA and/or IPTC-formatted stories. If this parameter is not used, only the latest filing of a story is returned.

- **page**: The requested page number within the set of search results. The default is 1. 

- **page_size**: The maximum number of results to return per page. The default is 25 results with a maximum of 100 per page.

- **sort**: The sort order of the returned results.

- **parametrics**: By default, query facets that allow you to refine the original search are returned for each content item at the entry level only. When *parametrics=true* is specified in the request, the response also includes query facets for the entire result set in the "queries" array at the top of the JSON response. 

- **format**: The response format (currently, the only valid value is *json*). If no format is specified as the *format* parameter value or in the Accept header, JSON is returned. The *format* parameter value takes precedence over the Accept header value when both are specified.

### Request Headers (Optional)

- **Accept**: The MIME type of the returned data format (currently, only JSON is supported). The default is *application/json*. The format parameter value takes precedence over the Accept header value when both are specified.

- **Accept-Encoding**: Compresses the response to the gzip format. The valid value is *gzip*.

### Request URI Examples

**Example 1.** This request returns content items created on November 10, 2012 that match all of the specified keywords (“Sarah,” “Jessica” and “Parker”), including pricing information for each item:
```
https://api.ap.org/v2/search?apiKey={apiKey}&q=Sarah+Jessica+Parker&creationDate=2012-11-10&showPricing=true
```
**Example 2.** This request returns images featuring both Tom Cruise and Katie Holmes:
```
https://api.ap.org/v2/search?apiKey={apiKey}&person=Tom+Cruise&person=Katie+Holmes
```
**Example 3.** This request returns images featuring either Tom Cruise or Katie Holmes:
```
https://api.ap.org/v2/search?apiKey={apiKey}&person=Tom+Cruise,Katie+Holmes
```
**Example 4.** This request returns content items created before 2011 that match all of the specified keywords (“Tom” and “Cruise”):
```
https://api.ap.org/v2/search?apiKey={apiKey}&q=Tom+Cruise+AND+creationDate<2011
```
**Example 5.** This request returns all GraphicsBank items that match the keyword "football":
```
https://api.ap.org/v2/search?apiKey={apiKey}&q=football&contentSet=GraphicsBank
```
**Example 6.** This request returns all GraphicsBank graphics that match the keyword "football" and illustrate a news event that took place on November 9, 2013:
```
https://api.ap.org/v2/search?apiKey={apiKey}&q=football&contentSet=GraphicsBank_Graphic&creationDate=2013-11-09
```
**Example 7.** This request returns videos that match both keywords ("Tom" and "Cruise"):
```
https://api.ap.org/v2/search/video?apiKey={apiKey}&q=Tom+Cruise
```
**Example 8.** This request returns videos that match the keyword "soccer" that arrived later than ten days ago:
```
https://api.ap.org/v2/search/video?apiKey={apiKey}&q=soccer+AND+arrivaldate>10daysAgo
```



# Feed Method

## Description
Returns a feed of content matching the specified criteria. Optionally, returns content item pricing information.

## Request
- Method: _GET_
- Request URI:
```
https://api.ap.org/[{version}]/content/feed?api_key={api_key}[{optional_parameters}]
```
> **_Important:_** The request URI must be URL-encoded.

### Base Request URI Parameter
- **version** (optional): The API version; for example, _v2_. When this parameter value is not specified, the latest API version is returned. 

### Optional Parameters
> **_Note_**: An implied AND operator is used between the parameters.

- **q**: The query expression used to filter content. For more information, see [Supported Query Syntax](https://github.com/esinyavsky/Content-API-Documentation/wiki/Search-and-Feed#supported-query-syntax). 

- **include**: A comma-separated list of fields to include in the response.

- **exclude**: A comma-separated list of fields to exclude from the response.

- **view**: Returns a predefined set of fields for each content item:
  - _basic_: A limited set of fields (this is the default).
  - _full_: All available fields.

- **content_set**: The content set to be searched. For the AP Images content, valid options are:
  - _editorial_: Editorial images.
  - _creativeRM_: Creative rights-managed images.
  - _creativeRF_: Creative royalty-free images.
  - _GraphicsBank_: All GraphicsBank content.
  - _GraphicsBank_Graphic_: Graphics content from GraphicsBank.
  - _GraphicsBank_Photo_: Photo content from GraphicsBank.
  - _all_: All available content sets (this is the default).
  
- **pricing**. By default, pricing information is not returned in the response. When *pricing=true* is specified in the request, the response includes pricing for each content item.

- **all_filings**. When *all_filings=true* is specified in the request, the response includes all filings of ANPA and/or IPTC-formatted stories. If this parameter is not used, only the latest filing of a story is returned.

- **page**: The requested page number within the set of search results. The default is 1. 

- **page_size**: The maximum number of results to return per page. The default is 25 results with a maximum of 100 per page.

- **format**: The response format (currently, the only valid value is *json*). If no format is specified as the *format* parameter value or in the Accept header, JSON is returned. The *format* parameter value takes precedence over the Accept header value when both are specified.

### Request Headers (Optional)

- **Accept**: The MIME type of the returned data format (currently, only JSON is supported). The default is *application/json*. The format parameter value takes precedence over the Accept header value when both are specified.

- **Accept-Encoding**: Compresses the response to the gzip format. The valid value is *gzip*.

# Supported Query Syntax
