#KeywordMeme™ REST API v1.1 Resources

Returns a structured collection of correlated, weighted and clustered terms from a specified information stream segmented in intervals

_(Note that when selecting Twitter as source, Twitter’s search service and, by extension, the Search API is not meant to be an exhaustive source of Tweets. Not all Tweets will be indexed or made available via the search interface.)_

##### <a name="h.fntzyomlpwrg"></a><span>Sign in with your </span><span class="c27">[KeywordMeme.com](http://www.google.com/url?q=http%3A%2F%2Fwww.keywordmeme.com%2F&sa=D&sntz=1&usg=AFQjCNG7vGtrtaBkUULEbMV7r1xigffNog)</span><span> service account in order to use the OAuth tool to retrieve your token.</span>

<span class="c42 c50"> </span>

## <a name="h.z5zqrv8xipa9"></a><span>Resource Information</span>

<table cellpadding="0" cellspacing="0" class="c36">

<tbody>

<tr class="c16">

<td class="c8" colspan="1" rowspan="1">

<span class="c0">Rate Limited?</span>

</td>

<td class="c25" colspan="1" rowspan="1">

<span class="c0">Yes</span>

</td>

</tr>

<tr class="c16">

<td class="c43" colspan="1" rowspan="1">

<span class="c0">Requests per hours (for twitter source class)</span>

</td>

<td class="c34" colspan="1" rowspan="1">

<span class="c0">based on source provider</span>

</td>

</tr>

<tr class="c16">

<td class="c8" colspan="1" rowspan="1">

<span class="c0">Authentication</span>

</td>

<td class="c25" colspan="1" rowspan="1">

<span class="c0">Required</span>

</td>

</tr>

<tr class="c16">

<td class="c43" colspan="1" rowspan="1">

<span class="c0">Response Formats</span>

</td>

<td class="c34" colspan="1" rowspan="1">

<span class="c0">JSON</span>

</td>

</tr>

<tr class="c16">

<td class="c8" colspan="1" rowspan="1">

<span class="c0">HTTP Methods</span>

</td>

<td class="c25" colspan="1" rowspan="1">

<span class="c0">GET</span>

</td>

</tr>

<tr class="c16">

<td class="c43" colspan="1" rowspan="1">

<span class="c0">Resource family</span>

</td>

<td class="c34" colspan="1" rowspan="1">

<span class="c0">Create KeywordMeme</span>

<span class="c0"></span>

</td>

</tr>

<tr class="c16">

<td class="c8" colspan="1" rowspan="1">

<span class="c0">Response Object</span>

</td>

<td class="c25" colspan="1" rowspan="1">

<span class="c0">KeywordMeme Collection</span>

</td>

</tr>

<tr class="c16">

<td class="c26" colspan="1" rowspan="1">

<span class="c0">API Version</span>

</td>

<td class="c48" colspan="1" rowspan="1">

<span class="c0">v1.01b</span>

</td>

</tr>

</tbody>

</table>

<span></span>


## <span>Resource URL</span>

<span>http://api.KeywordMeme.com/v1/fetch?</span>

<span>Create a KeywordMeme™ collection based on sources and queries performed by the user.</span>

---

<table cellpadding="0" cellspacing="0" class="c36">

<tbody>

<tr class="c25">

<td class="c37" colspan="1" rowspan="1">

<span class="c13 c45">Parameters</span>

</td>

<td class="c47" colspan="1" rowspan="1">

<span class="c9 c39 c13 c45 c51"></span>

</td>

<td class="c46" colspan="1" rowspan="1">

<span class="c3 c9">Description</span>

</td>


</tr>

<tr class="c25">

<td class="c33" colspan="1" rowspan="1">

<span class="c3 c9">api_token  
</span>

</td>

<td class="c29" colspan="1" rowspan="1">

<span class="c21 c13">required</span>

</td>

<td class="c17" colspan="1" rowspan="1">

<span class="c3 c9">Required to access the API</span>

</td>

</tr>

<tr class="c25">

<td class="c15" colspan="1" rowspan="1">

<span class="c4">source</span><span class="c20 c9 c13">   
</span>

</td>

<td class="c12" colspan="1" rowspan="1">

<span class="c20 c9 c13">optional</span>

<span class="c21 c13">default=twitter</span>

</td>

<td class="c11" colspan="1" rowspan="1">

<span class="c3 c9">Specify the information source class used by Darwin Ecosystem’s Streams Collector, CSV file location, or upload. In V1.1 the default is Twitter and the upload is available through www.KeywordMeme.com’s user interface.</span>

<span class="c3 c9">options:</span>

<span class="c4">twitter</span><span class="c21 c13">  
</span><span class="c3 c9">news  
blogs</span>

<span class="c4">File=[system provided path by API]  
</span><span class="c7">Example: source=twitter</span>

</td>

</tr>

<tr class="c25">

<td class="c33" colspan="1" rowspan="1">

<span class="c3 c9">q</span>

</td>

<td class="c29" colspan="1" rowspan="1">

<span class="c21 c13">optional</span>

</td>

<td class="c17" colspan="1" rowspan="1">

<span class="c4">A UTF-8, URL-encoded search query of 500 characters maximum, including operators. Queries may additionally be limited by complexity.  
</span><span class="c7">Example Values: big AND data</span>

</td>

</tr>

<tr class="c25">

<td class="c15" colspan="1" rowspan="1">

<span class="c3 c9">geocode</span>

</td>

<td class="c12" colspan="1" rowspan="1">

<span class="c21 c13">optional</span>

</td>

<td class="c11" colspan="1" rowspan="1">

<span class="c4">Returns records located within a given radius of the given latitude/longitude. For Twitter as a source, the location is preferentially taken from the Geotagging API, but will fall back to the user Twitter profile. The parameter value is specified by “latitude,longitude,radius”, where radius units must be specified as either “mi” (miles) or “km” (kilometers). Note that you cannot use the near operator via the API to geocode arbitrary locations; however you can use this geocode parameter to search near geocodes directly. A maximum of 1,000 distinct “sub-regions” will be considered when using the radius modifier.  
</span><span class="c7">Example Values: 42.415278,-71.156944,1mi</span>

</td>

</tr>

<tr class="c25">

<td class="c33" colspan="1" rowspan="1">

<span class="c3 c9">lang</span>

</td>

<td class="c29" colspan="1" rowspan="1">

<span class="c21 c13">optional</span>

</td>

<td class="c17" colspan="1" rowspan="1">

<span class="c4">Restricts tweets to the given language, given by an ISO 639-1 code. Language detection is best-effort.  
</span><span class="c7">Example Values: en</span>

</td>

</tr>

<tr class="c25">

<td class="c15" colspan="1" rowspan="1">

<span class="c4">interval_window</span>

</td>

<td class="c12" colspan="1" rowspan="1">

<span class="c9 c13 c20">optional</span>

<span class="c20 c9 c13">default=10 minutes</span>

<span class="c3 c9"></span>

</td>

<td class="c11" colspan="1" rowspan="1">

<span class="c4">Sets the stream of records within a window delimited in minutes for each Keyword Meme Interval according to the record’s date of creation. Default is 10 minutes.  
</span><span class="c7">Example Values: 30</span><span class="c3 c9"> Default:10</span>

</td>

</tr>

<tr class="c25">

<td class="c33" colspan="1" rowspan="1">

<span class="c3 c9">interval_records</span>

</td>

<td class="c29" colspan="1" rowspan="1">

<span class="c21 c13">optional</span>

</td>

<td class="c17" colspan="1" rowspan="1">

<span class="c3 c9">Sets the window to a specific number of records.</span>

<span class="c7">Example Values: 1000</span>

</td>

</tr>

<tr class="c25">

<td class="c15" colspan="1" rowspan="1">

<span class="c3 c9">start_date</span>

</td>

<td class="c12" colspan="1" rowspan="1">

<span class="c21 c13">optional</span>

</td>

<td class="c11" colspan="1" rowspan="1">

<span class="c4">Returns KeywordMeme collection generated in a given start date and time frame set with the end_date.  
</span><span class="c7">Example Values: 2014-08-26 20:00:00 UTC</span>

</td>

</tr>

<tr class="c25">

<td class="c33" colspan="1" rowspan="1">

<span class="c3 c9">end_date</span>

</td>

<td class="c29" colspan="1" rowspan="1">

<span class="c21 c13">optional</span>

</td>

<td class="c17" colspan="1" rowspan="1">

<span class="c4">Returns KeywordMeme collection generated in a given start date and time frame set with the end_date.  
</span><span class="c7">Example Values: 2014-08-28 10:30:00 UTC</span>

</td>

</tr>

<tr class="c25">

<td class="c15" colspan="1" rowspan="1">

<span class="c4">include_KeywordMeme</span>

</td>

<td class="c12" colspan="1" rowspan="1">

<span class="c20 c9 c13">optional</span>

<span class="c13 c21">default=0</span>

</td>

<td class="c11" colspan="1" rowspan="1">

<span class="c3 c9">If present & =1, returns the Master KeywordMeme section of the output.  For the default value = 0, only the clustered KeywordMemes will be returned in the output.</span>
<span class="c3 c9"><strong>include_KeywordMeme=1 MUST be present at first fetch call to be available later. </strong> </span>
<span class="c7 c9 c39">Example: include_KeywordMeme=1</span>

</td>

</tr>

<tr class="c25">

<td class="c33" colspan="1" rowspan="1">

<span class="c3 c9">output</span>

</td>

<td class="c29" colspan="1" rowspan="1">

<span class="c21 c13">JSON</span>

</td>

<td class="c17" colspan="1" rowspan="1">

<span class="c4">JSON only in this release.  
</span><span class="c7">Example Values: JSON</span>

</td>

</tr>

<tr class="c25">

<td class="c15" colspan="1" rowspan="1">

<span class="c4">details</span>

</td>

<td class="c12" colspan="1" rowspan="1">

<span class="c21 c13">optional</span>

</td>

<td class="c11" colspan="1" rowspan="1">

<span class="c3 c9">Returns a list of all source records and information.</span>

<span class="c7 c9 c39">Example:  Details=1</span>

</td>

</tr>

<tr class="c25">

<td class="c33" colspan="1" rowspan="1">

<span class="c4">detail_record[]</span>

</td>

<td class="c29" colspan="1" rowspan="1">

<span class="c20 c9 c13">optional</span>

<span class="c21 c13">requires details=1</span>

</td>

<td class="c17" colspan="1" rowspan="1">

<span class="c3 c9">Returns details JSON containing only records specified by source_id.    
For each record requested, you must specify a new detail_record[] parameter.    
Must also include the details=1 parameter.</span>

<span class="c7">Example:  details=1&details_record[]=</span><span class="c7 c28">567331681502519297&details_record[]=567331917272326144</span>

</td>

</tr>

<tr class="c25">

<td class="c24" colspan="1" rowspan="1">


</td>

</tr>

</tbody>

</table>

## <a name="h.bvcm6e5j40ra"></a><span class="c6">Additional Resources</span>


<table cellpadding="0" cellspacing="0" class="c36">

<tbody>

<tbody>

<tr class="c25">

<td class="c37" colspan="1" rowspan="1">

<span class="c13 c45">Parameters</span>

</td>

<td class="c47" colspan="1" rowspan="1">

<span class="c9 c39 c13 c45 c51"></span>

</td>

<td class="c56" colspan="2" rowspan="1">

<span class="c3 c9">Description</span>

</td>

</tr>

<td class="c10" colspan="1" rowspan="1">

<span class="c20 c9 c13"></span>

</td>

<td class="c53" colspan="1" rowspan="1">

<span class="c13">http://api.KeywordMeme.com/v1/queries?</span>

</td>

<td> <span class="c13">Return a</span> <span class="c13 c42"> info/status</span> <span class="c9 c39 c13 c51 c55">collection of all or a single query of a user.</span>
</td>

</tr>

<tr class="c25">

<td class="c33" colspan="1" rowspan="1">

## <a name="h.bvcm6e5j40ra"></a><span class="c3">api_token</span>

</td>

<td class="c29" colspan="1" rowspan="1">

<span class="c20 c9 c13">required</span>

</td>

<td class="c17" colspan="1" rowspan="1">

<span class="c3 c9">Required to access the API</span>

</td>

</tr>

<tr class="c25">

<td class="c38" colspan="1" rowspan="1">

## <a name="h.bvcm6e5j40ra"></a><span class="c3">query_token</span>

</td>

<td class="c14" colspan="1" rowspan="1">

<span class="c20 c9 c13">optional</span>

</td>

<td class="c49" colspan="1" rowspan="1">

<span class="c3 c9">If present, returns an info/status JSON of only the  query specified by query_token.  If no query_token is specified, the info/status JSON will contain all queries by the user.</span>

</td>

</tr>

</tbody>

</table>

<span></span>
