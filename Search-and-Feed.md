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

### Base Request URI Parameter
- **version** (optional): The API version; for example, _v2_. When this parameter value is not specified, the latest API version is returned. 

### Optional Parameters
> **_Note_**: An implied AND operator is used between the parameters.

- **q**: The query expression used to search or filter content. For more information, see [Supported Query Syntax](https://github.com/esinyavsky/Content-API-Documentation/wiki/Search-and-Feed#supported-query-syntax). 

- **include**: A comma-separated list of fields to include in the response.

- **exclude**: A comma-separated list of fields to exclude from the response.

- **view**: Service-defined field sets that make it easier to request common item representations:
  - _basic_: Limited fields are returned for each item.
  - _full_: All fields are returned for each item.

- **content_set**: The content set to be searched. For the AP Images content, valid options are:
  - _editorial_: Editorial images.
  - _creativeRM_: Creative rights-managed images.
  - _creativeRF_: Creative royalty-free images.
  - _GraphicsBank_: All GraphicsBank content.
  - _GraphicsBank_Graphic_: Graphics content from GraphicsBank.
  - _GraphicsBank_Photo_: Photo content from GraphicsBank.
  - _all_: All available content sets (this is the default).
  
- **pricing**. By default, pricing information is not returned in the response. When _pricing=true_ is specified in the request, the response includes pricing for each content item.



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

# Supported Query Syntax
