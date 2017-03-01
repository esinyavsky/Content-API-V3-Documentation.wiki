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
- {version} (optional): The API version; for example, _v2_. When this parameter value is not specified, the latest API version is returned. 

### Optional Parameters
> **_Note_**: An implied AND operator is used between the parameters.

- {q}: The query expression used to search or filter content. For more information, see [Supported Query Syntax](https://github.com/esinyavsky/Content-API-Documentation/wiki/Search-and-Feed#supported-query-syntax). Examples:
```
Sarah+Jessica+Parker
```
```
Tom+Cruise&creationDate%3E2008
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

# Supported Query Syntax
