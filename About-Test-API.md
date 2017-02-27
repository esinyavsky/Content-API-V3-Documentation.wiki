# About Test API

The Test API allows you to search and download content using your own editorial tools, without having to visit our portals, such as [testimages.com](http://apimages.com).
The API provides access to:
- _Images_. TEST-owned, member-owned and third-party images, including the full TEST Images archive and the TESTGraphics collection.
- _Video_. TEST-produced and select third-party video.

> **_Important:_**
  - Content available to you via the API depends on your plan. Please refer to contract information for details and contact your Sales or Licensing representative with any questions.
  - If you currently access images via Test API and are interested in accessing video, please contact your Sales representative for more information.

## Typical Workflow Overview

![Content API Typical Workflow](http://developer.ap.org/sites/default/files/API_workflow.png)

_Work with your own editorial system_. Your editors search and download AP Images and AP Video content using your own editorial tools:

1. _Run a search._ When an editor performs a search in your editorial system, your custom program searches the AP Images or AP Video collection and displays search results along with key metadata. Content item pricing is available upon request.
2. _Pick a result to view metadata._ When an editor selects a search result, your custom program retrieves full content metadata (optionally, with pricing) from the AP Content API system.
3. _Download content._ When an editor wants to download an image or video file, your custom program downloads the requested content file from the AP Content API system.
4. _Review your account information._ When an editor wants to check how many downloads available for your plan have already been used or download your order history, your custom program retrieves your plan and usage information or order history from AP Content API.

## API Keys

An API key is the access key required for making API calls. If you have not received your API key, please contact Customer Support.

## Supported Protocols

- HTTPS 1.1 is supported for the API calls to _api.ap.org_. 
- HTTP 1.1 is supported for the API calls to _bapi.ap.org_.

## Client Implementation Requirement

The implementation of your client application must allow new data elements and attributes to be added by AP by ignoring any markup that it does not recognize.

## Recommended Practices

It is recommended that your client application download content item renditions or retrieve full metadata using the _links returned in search results_ instead of constructing those links.

> _Note:_ This practice is also beneficial since the links returned in search results may contain additional optional parameters used for performance or troubleshooting.

> **_Important:_** To receive pricing information in the Item Metadata method responses, make sure to add the _showPricing=true_ parameter to the item metadata links along with the _apiKey_ parameter.

## What’s New in This Release
### API Codes and Error Messages
#### JSON Error Messages

**_Important note for users of JSON search results:_** If you are currently requesting search results in JSON, you must _make changes to your client application_ to process the error messages returned in JSON.

By default, error messages are returned in XML. If JSON is requested (in the _Accept_ header or in the format parameter value), the error is now returned in JSON. For example, the following error is returned if JSON is requested and _detail=tires_ is specified instead of _detail=tiers_ in the My Plans request:

```JSON
{
  "code": 400,
  "detailCode": 5001,
  "message": "Specified value for detail 'tires' is invalid"
}
```
#### Detail Error Codes

In addition to HTTP status codes, Content API now returns detail error codes if available. For example, the following error is returned if _query_ is specified instead of _q_ in the search request:

```XML
<Error xmlns:i="http://www.w3.org/2001/XMLSchema-instance"> 
   <Code>400</code> 
   <DetailCode>5000</DetailCode> 
   <Message>Specified parameter 'query' is invalid</Message>
</Error>
```

**To access the list of detail error codes in XML:**

    http://api.ap.org/v2/docs/errors?apikey={apiKey}

**To access the list of detail error codes in JSON:**

    http://api.ap.org/v2/docs/errors?apikey={apiKey}&format=json

For more information about API codes and suggested actions, see "API Codes".

### Use Codes

#### Search Results and Full Item Metadata

A use code is now returned in addition to the pricing message in search results and full item metadata responses if the _showPricing=true_ parameter is specified in the request:

| Pricing Scenario | Use Code | Plan Type | API Pricing Message
| --- | --- | --- |--- |
| Included in Your Plan | 810 | Choice | Included in your Choice plan at the Tier indicated
| Included in Your Plan | 801 | Other plans| Included in your plan
| Not Included in Your Plan (Extra Charge) | 851 | All plans| Not included in your plan. Available for an extra charge.
| Not Included in Your Plan (Contact Licensing) | 860 | All plans| Not included in your plan. To learn more about license rights, please contact your licensing representative.

##### XML

In XML search results and full item metadata responses, the use code for the pricing message is returned in the "role" attribute of the `usageTerms `element (for example, `role="apusecode:801"`):

```XML
<usageTerms role="apusecode:801">Included in your plan.</usageTerms>
```

#####JSON

In JSON search results, the pricing message use code is returned in the "apUseCode" property; for example:

```JSON
  "usageTerms": [
      "This content is intended for editorial use only. For other uses, additional clearances may be required.",
      "No Use in Japan",
      "Included in your plan."],
   "apUseCode": "801",
```