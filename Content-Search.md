# Content Search Method

## Description
Searches AP Images or AP Video content using the specified search criteria. Optionally, returns content item pricing information.

## Request
- Method: _GET_
- Request URI:
```
https://api.ap.org/{version}/search[/{mediaType}]?apiKey={apiKey}[{OptionalSearchParameters}]
```
> **_Important:_** The request URI must be URL-encoded.

### Base Request URI Parameters
- {version} (required): The API version; currently, the only valid value is _v2_.
- {mediaType} (optional): The content media type; valid values are _photo_ (this is the default for AP Images, including all GraphicsBank content), _graphic_ and _video_. 

### Optional Search Parameters
> **_Note_**: An implied AND operator is used between the parameters.

- {q}: The query expression. For more information, see “Supported Search Syntax”. Examples:
```
Sarah+Jessica+Parker
```
```
Tom+Cruise&creationDate%3E2008
```