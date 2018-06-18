Let's review a few key concepts of RESTful APIs as we start reasoning about our own application. First of all, we need to think about the basic elements used in REST:

* Resources - You can think of those as the "nouns" of your system. For example, in a food-delivery service API, the nouns would be restaurant, menu, menu item, restaurant owner, etc. Those nouns are what hold the State, the "S" in REST.
* Representations - Representations are the way API clients see the resources. A RESTful API never hands resources directly to a user. Interactions happen only via representations of the real resource. For example, you can store all the menu items for a restaurant in a database table, but the representations of these items in your API might be a list of names and prices, perhaps filtered to reflect restrictions specified by the user. To do this, we use media types such as JSON and XML. That's why REST is "RE"presentational.
* Actions - Because API clients do not have direct access to resources, they need actions to alter the state of a resource. Those actions are the verbs of our system. They are what "transfer" the state, the "T" of REST.

This section explains the design of RESTful Web Service.
### 1. Resource extraction
It is published as a resource on Web as the means to provide information stored in the system to client.
It signifies that resources can be accessed using HTTP protocol and URI is used as a method to identify resources.
For example, following information is published on the Web as resource, for a Web system providing shopping site.

* Product information
* Stock information
* Order information
* Member information
* Authentication information for each member (Login ID and password etc.)
* Order history information for each member
* Authentication history information for each member
* and more …
### 2. Assigning URI
URI is assigned to the extracted resource for identifying it.

It is recommended to use following formats for the URI.
```url
http(s)://{Domain name (:Port number)}/{A value indicating REST API}/{API version}/{path for identifying a resource}
http(s)://{Domain name indicating REST API(:Port number)}/{API version}/{path for identifying a resource}
```
A typical example is given below.

```url
http://example.com/api/v1/members/M000000001
http://api.example.com/v1/members/M000000001
```
**2.1 Assigning a URI that indicates the API as REST API**

It is recommended to include api within the URI domain or path, to clearly indicate that the URI is intended for RESTful Web Service (REST API).

Typically, the URI is as given below.
```url
http://example.com/api/...
http://api.example.com/...
```
**2.2 Assigning a URI for identifying the API version**

It is recommended to include a value that identifies the API version, in the URI to be published to the client, since it may be necessary to run RESTful Web Service in multiple versions.

Typically, the URI format is as follows.
```
http://example.com/api/{API version}/{path for identifying a resource}
http://api.example.com/{API version}/{path for identifying a resource}
```

**2.3 Assigning a path for identifying resource**
* method GET path `/companies` should get the list of all companies
* method GET path `/companies/34` should get the detail of company 34
* method DELETE path `/companies/34` should delete company 34
* `method **GET** path` /companies/3/employees` should get the list of all employees from company 3
* `method **GET** path `/companies/3/employees/45` should get the details of employee 45, which belongs to company 3
* `method **DELETE** path `/companies/3/employees/45` should delete employee 45, which belongs to company 3
* `method **POST** path `/companies` should create a new company and return the details of the new company created


<div><p>APIs given below are used as the REST API to be implemented.</p>
<table border="1" class="colwidths-given docutils">
<colgroup>
<col width="10%">
<col width="15%">
<col width="10%">
<col width="25%">
<col width="15%">
<col width="25%">
</colgroup>
<thead valign="bottom">
<tr class="row-odd"><th class="head"><div class="first last line-block">
<div class="line">Sr. No.</div>
</div>
</th>
<th class="head"><div class="first last line-block">
<div class="line">API name</div>
</div>
</th>
<th class="head"><div class="first last line-block">
<div class="line">HTTP</div>
<div class="line">Method</div>
</div>
</th>
<th class="head"><div class="first last line-block">
<div class="line">Resource path</div>
</div>
</th>
<th class="head"><div class="first last line-block">
<div class="line">Status</div>
<div class="line">Code</div>
</div>
</th>
<th class="head"><div class="first last line-block">
<div class="line">API Overview</div>
</div>
</th>
</tr>
</thead>
<tbody valign="top">
<tr class="row-even"><td><div class="first last line-block">
<div class="line">(1)</div>
</div>
</td>
<td><a class="reference internal" href="#resthowtouseapiimplementationofgetcollection"><span class="std std-ref">GET Members</span></a></td>
<td>GET</td>
<td><code class="docutils literal"><span class="pre">/api/v1/members</span></code></td>
<td><div class="first last line-block">
<div class="line">200</div>
<div class="line">(OK)</div>
</div>
</td>
<td><div class="first last line-block">
<div class="line">Page is searched for Member resource that matches the condition.</div>
</div>
</td>
</tr>
<tr class="row-odd"><td><div class="first last line-block">
<div class="line">(2)</div>
</div>
</td>
<td><a class="reference internal" href="#resthowtouseapiimplementationofpostcollection"><span class="std std-ref">POST Members</span></a></td>
<td>POST</td>
<td><code class="docutils literal"><span class="pre">/api/v1/members</span></code></td>
<td><div class="first last line-block">
<div class="line">201</div>
<div class="line">(Created)</div>
</div>
</td>
<td>One Member resource is created.</td>
</tr>
<tr class="row-even"><td><div class="first last line-block">
<div class="line">(3)</div>
</div>
</td>
<td><a class="reference internal" href="#resthowtouseapiimplementationofgetspecifiedresource"><span class="std std-ref">GET Member</span></a></td>
<td>GET</td>
<td><code class="docutils literal"><span class="pre">/api/v1/members/{memberId}</span></code></td>
<td><div class="first last line-block">
<div class="line">200</div>
<div class="line">(OK)</div>
</div>
</td>
<td>One Member resource is fetched.</td>
</tr>
<tr class="row-odd"><td><div class="first last line-block">
<div class="line">(4)</div>
</div>
</td>
<td><a class="reference internal" href="#resthowtouseapiimplementationofputspecifiedresource"><span class="std std-ref">PUT Member</span></a></td>
<td>PUT</td>
<td><code class="docutils literal"><span class="pre">/api/v1/members/{memberId}</span></code></td>
<td><div class="first last line-block">
<div class="line">200</div>
<div class="line">(OK)</div>
</div>
</td>
<td>One Member resource is updated.</td>
</tr>
<tr class="row-even"><td><div class="first last line-block">
<div class="line">(5)</div>
</div>
</td>
<td><a class="reference internal" href="#resthowtouseapiimplementationofdeletespecifiedresource"><span class="std std-ref">DELETE Member</span></a></td>
<td>DELETE</td>
<td><code class="docutils literal"><span class="pre">/api/v1/members/{memberId}</span></code></td>
<td><div class="first last line-block">
<div class="line">204</div>
<div class="line">(No Content)</div>
</div>
</td>
<td>One Member resource is deleted.</td>
</tr>
</tbody>
</table>
</div>

### Resource operations using HTTP methods

Resource operations can be performed by using HTTP methods (GET, POST, PUT, DELETE).
In ROA, HTTP methods are called as “Unified interface”.
It implies that HTTP methods can be executed for all the resources published on the Web and that the meaning of HTTP method does not change with each resource.
The association of resource operations assigned to HTTP methods and the post-conditions ensured by each operation, are explained below.

<table border="1" class="colwidths-given docutils">
<colgroup>
<col width="10%">
<col width="20%">
<col width="35%">
<col width="35%">
</colgroup>
<thead valign="bottom">
<tr class="row-odd"><th class="head">Sr. No.</th>
<th class="head">HTTP method</th>
<th class="head">Resource operations</th>
<th class="head">Post-conditions that the operation should ensure</th>
</tr>
</thead>
<tbody valign="top">
<tr class="row-even"><td><div class="first last line-block">
<div class="line">(1)</div>
</div>
</td>
<td><div class="first last line-block">
<div class="line">GET</div>
</div>
</td>
<td><div class="first last line-block">
<div class="line">Resource is fetched.</div>
</div>
</td>
<td><div class="first last line-block">
<div class="line">Safety, idempotency.</div>
</div>
</td>
</tr>
<tr class="row-odd"><td><div class="first last line-block">
<div class="line">(2)</div>
</div>
</td>
<td><div class="first last line-block">
<div class="line">POST</div>
</div>
</td>
<td><div class="first last line-block">
<div class="line">Resource is created.</div>
</div>
</td>
<td><div class="first last line-block">
<div class="line">Server assigns the URI for created resource, this assigned URI is set to Location header of response and is returned to client.</div>
</div>
</td>
</tr>
<tr class="row-even"><td><div class="first last line-block">
<div class="line">(4)</div>
</div>
</td>
<td><div class="first last line-block">
<div class="line">PUT</div>
</div>
</td>
<td><div class="first last line-block">
<div class="line">Resource is created or updated.</div>
</div>
</td>
<td><div class="first last line-block">
<div class="line">Idempotency.</div>
</div>
</td>
</tr>
<tr class="row-odd"><td><div class="first last line-block">
<div class="line">(5)</div>
</div>
</td>
<td><div class="first last line-block">
<div class="line">PATCH</div>
</div>
</td>
<td><div class="first last line-block">
<div class="line">Resource difference is updated.</div>
</div>
</td>
<td><div class="first last line-block">
<div class="line">Idempotency.</div>
</div>
</td>
</tr>
<tr class="row-even"><td><div class="first last line-block">
<div class="line">(6)</div>
</div>
</td>
<td><div class="first last line-block">
<div class="line">DELETE</div>
</div>
</td>
<td><div class="first last line-block">
<div class="line">Resource is deleted.</div>
</div>
</td>
<td><div class="first last line-block">
<div class="line">Idempotency.</div>
</div>
</td>
</tr>
<tr class="row-odd"><td><div class="first last line-block">
<div class="line">(7)</div>
</div>
</td>
<td><div class="first last line-block">
<div class="line">HEAD</div>
</div>
</td>
<td><div class="first last line-block">
<div class="line">Meta information of resource is fetched.</div>
<div class="line">Same process as GET is performed and responds with header only.</div>
</div>
</td>
<td><div class="first last line-block">
<div class="line">Safety, Idempotency.</div>
</div>
</td>
</tr>
<tr class="row-even"><td><div class="first last line-block">
<div class="line">(8)</div>
</div>
</td>
<td><div class="first last line-block">
<div class="line">OPTIONS</div>
</div>
</td>
<td><div class="first last line-block">
<div class="line">Responds with a list of HTTP methods that can be used for resources.</div>
</div>
</td>
<td><div class="first last line-block">
<div class="line">Safety, idempotency.</div>
</div>
</td>
</tr>
</tbody>
</table>

### Using an appropriate format
**JSON or XM**L that indicate data structure, are used for resource format.

However, formats other than JSON or XML can also be used depending on the type of resource.
For example, a resource classified as statistical information can be published with line graph represented in image format (Binary data).

**Changing format by using the MIME type in Accept header of request.**

A typical MIME type used in RESTful Web Service is shown below.

<table border="1" class="colwidths-given docutils">
<colgroup>
<col width="10%">
<col width="30%">
<col width="60%">
</colgroup>
<thead valign="bottom">
<tr class="row-odd"><th class="head">Sr. No.</th>
<th class="head">Format</th>
<th class="head">MIME type</th>
</tr>
</thead>
<tbody valign="top">
<tr class="row-even"><td><div class="first last line-block">
<div class="line">(1)</div>
</div>
</td>
<td><div class="first last line-block">
<div class="line">JSON</div>
</div>
</td>
<td><div class="first last line-block">
<div class="line">application/json</div>
</div>
</td>
</tr>
<tr class="row-odd"><td><div class="first last line-block">
<div class="line">(2)</div>
</div>
</td>
<td><div class="first last line-block">
<div class="line">XML</div>
</div>
</td>
<td><div class="first last line-block">
<div class="line">application/xml</div>
</div>
</td>
</tr>
</tbody>
</table>

<div class="section" id="http-status-code">
<span id="resthowtodesignhttpstatuscode"></span><h3><a class="toc-backref" href="#id33">HTTP Status Code</a><a class="headerlink" href="#http-status-code" title="Permalink to this headline">¶</a></h3>
<p>HTTP status code is sent as the response, in accordance with the following guidelines.</p>
<blockquote>
<div><table border="1" class="colwidths-given docutils">
<colgroup>
<col width="10%">
<col width="90%">
</colgroup>
<thead valign="bottom">
<tr class="row-odd"><th class="head">Sr. No.</th>
<th class="head">Objectives</th>
</tr>
</thead>
<tbody valign="top">
<tr class="row-even"><td><div class="first last line-block">
<div class="line">(1)</div>
</div>
</td>
<td><div class="first last line-block">
<div class="line">When the request is successful, an HTTP status code indicating success or transfer (2xx or 3xx system) is sent as response.</div>
</div>
</td>
</tr>
<tr class="row-odd"><td><div class="first last line-block">
<div class="line">(2)</div>
</div>
</td>
<td><div class="first last line-block">
<div class="line">When the cause of request failure lies at client side, an HTTP status code indicating client error (4xx system) is sent as the response.</div>
<div class="line">When client is not responsible for request failure however, when the request may be successful through a re-operation by client, it is still considered as client error.</div>
</div>
</td>
</tr>
<tr class="row-even"><td><div class="first last line-block">
<div class="line">(3)</div>
</div>
</td>
<td><div class="first last line-block">
<div class="line">When the cause of request failure lies at server side, an HTTP status code indicating server error (5xx system) is sent as the response.</div>
</div>
</td>
</tr>
</tbody>
</table>
</div></blockquote>
<div class="line-block">
<div class="line"><br></div>
</div>
<div class="section" id="http-status-codes-when-the-request-is-successful">
<span id="resthowtodesignhttpstatuscodeforsuccess"></span><h4><a class="toc-backref" href="#id34">5.1.3.5.1. HTTP status codes when the request is successful</a><a class="headerlink" href="#http-status-codes-when-the-request-is-successful" title="Permalink to this headline">¶</a></h4>
<p>When the request is successful, following HTTP status codes are sent as responses, depending on status.</p>
<blockquote>
<div><table border="1" class="colwidths-given docutils">
<colgroup>
<col width="10%">
<col width="20%">
<col width="30%">
<col width="40%">
</colgroup>
<thead valign="bottom">
<tr class="row-odd"><th class="head"><div class="first last line-block">
<div class="line">Sr. No.</div>
</div>
</th>
<th class="head"><div class="first last line-block">
<div class="line">HTTP</div>
<div class="line">Status codes</div>
</div>
</th>
<th class="head"><div class="first last line-block">
<div class="line">Description</div>
</div>
</th>
<th class="head"><div class="first last line-block">
<div class="line">Applicable conditions</div>
</div>
</th>
</tr>
</thead>
<tbody valign="top">
<tr class="row-even"><td><div class="first last line-block">
<div class="line">(1)</div>
</div>
</td>
<td><div class="first last line-block">
<div class="line">200</div>
<div class="line">OK</div>
</div>
</td>
<td><div class="first last line-block">
<div class="line">HTTP status code notifying that the request was successful.</div>
</div>
</td>
<td><div class="first last line-block">
<div class="line">It is sent as a response when the resource information corresponding to the request is output in the entity body of response, as a result of successful request,</div>
</div>
</td>
</tr>
<tr class="row-odd"><td><div class="first last line-block">
<div class="line">(2)</div>
</div>
</td>
<td><div class="first last line-block">
<div class="line">201</div>
<div class="line">Created</div>
</div>
</td>
<td><div class="first last line-block">
<div class="line">HTTP status code notifying the creation of a new resource.</div>
</div>
</td>
<td><div class="first last line-block">
<div class="line">It is used when a new resource is created using POST method.</div>
<div class="line">URI for created resource is set in the Location header of the response.</div>
</div>
</td>
</tr>
<tr class="row-even"><td><div class="first last line-block">
<div class="line">(3)</div>
</div>
</td>
<td><div class="first last line-block">
<div class="line">204</div>
<div class="line">No Content</div>
</div>
</td>
<td><div class="first last line-block">
<div class="line">HTTP status code notifying a successful request.</div>
</div>
</td>
<td><div class="first last line-block">
<div class="line">It is sent as a response when the resource information corresponding to request is not output in the entity body of response, as a result of successful request.</div>
</div>
</td>
</tr>
</tbody>
</table>
<div class="admonition tip">
<p class="first admonition-title">Tip</p>
<p class="last">The difference between <code class="docutils literal"><span class="pre">"200</span> <span class="pre">OK</span></code> and <code class="docutils literal"><span class="pre">"204</span> <span class="pre">No</span> <span class="pre">Content"</span></code> is whether the resource information is output/not output in the response body.</p>
</div>
</div></blockquote>
<div class="line-block">
<div class="line"><br></div>
</div>
</div>
<div class="section" id="http-status-code-when-the-cause-of-request-failure-lies-at-client-side">
<span id="resthowtodesignhttpstatuscodeforclienterror"></span><h4><a class="toc-backref" href="#id35">5.1.3.5.2. HTTP status code when the cause of request failure lies at client side</a><a class="headerlink" href="#http-status-code-when-the-cause-of-request-failure-lies-at-client-side" title="Permalink to this headline">¶</a></h4>
<p>When the cause of request failure lies at client side, following HTTP status codes are sent as responses depending on the status.</p>
<p>Status codes that must be identified by individual REST APIs handling the resources, are as given below.</p>
<blockquote>
<div><table border="1" class="colwidths-given docutils">
<colgroup>
<col width="10%">
<col width="20%">
<col width="30%">
<col width="40%">
</colgroup>
<thead valign="bottom">
<tr class="row-odd"><th class="head"><div class="first last line-block">
<div class="line">Sr. No.</div>
</div>
</th>
<th class="head"><div class="first last line-block">
<div class="line">HTTP</div>
<div class="line">Status code</div>
</div>
</th>
<th class="head"><div class="first last line-block">
<div class="line">Description</div>
</div>
</th>
<th class="head"><div class="first last line-block">
<div class="line">Applicable conditions</div>
</div>
</th>
</tr>
</thead>
<tbody valign="top">
<tr class="row-even"><td><div class="first last line-block">
<div class="line">(1)</div>
</div>
</td>
<td><div class="first last line-block">
<div class="line">400</div>
<div class="line">Bad Request</div>
</div>
</td>
<td><div class="first last line-block">
<div class="line">HTTP status code notifying that the request syntax or requested value is incorrect.</div>
</div>
</td>
<td><div class="first last line-block">
<div class="line">It is sent as a response when an incomplete JSON or XML format specified in entity body is detected or an incomplete input value is specified in JSON or XML format or in the request parameters.</div>
</div>
</td>
</tr>
<tr class="row-odd"><td><div class="first last line-block">
<div class="line">(2)</div>
</div>
</td>
<td><div class="first last line-block">
<div class="line">404</div>
<div class="line">Not Found</div>
</div>
</td>
<td><div class="first last line-block">
<div class="line">HTTP status code notifying that the specified resource does not exist.</div>
</div>
</td>
<td><div class="first last line-block">
<div class="line">It is sent as a response when resource corresponding to specified URI does not exist in the system.</div>
</div>
</td>
</tr>
<tr class="row-even"><td><div class="first last line-block">
<div class="line">(3)</div>
</div>
</td>
<td><div class="first last line-block">
<div class="line">409</div>
<div class="line">Conflict</div>
</div>
</td>
<td><div class="first last line-block">
<div class="line">HTTP status code notifying that the process is terminated due to conflict in resource status when the request status is changed by requested contents.</div>
</div>
</td>
<td><div class="first last line-block">
<div class="line">It is sent as a response when an exclusive error or a business error is detected.</div>
<div class="line">Conflict details and error details required to resolve the conflict need to be output to the entity body.</div>
</div>
</td>
</tr>
</tbody>
</table>
</div></blockquote>
<div class="line-block">
<div class="line"><br></div>
</div>
<div class="line-block">
<div class="line">Following status codes need not be identified by individual REST APIs which handle the resources.</div>
<div class="line">These status codes need to be identified as the framework or common process.</div>
</div>
<blockquote>
<div><table border="1" class="colwidths-given docutils">
<colgroup>
<col width="10%">
<col width="20%">
<col width="30%">
<col width="40%">
</colgroup>
<thead valign="bottom">
<tr class="row-odd"><th class="head"><div class="first last line-block">
<div class="line">Sr. No.</div>
</div>
</th>
<th class="head"><div class="first last line-block">
<div class="line">HTTP</div>
<div class="line">Status codes</div>
</div>
</th>
<th class="head"><div class="first last line-block">
<div class="line">Description</div>
</div>
</th>
<th class="head"><div class="first last line-block">
<div class="line">Applicable conditions</div>
</div>
</th>
</tr>
</thead>
<tbody valign="top">
<tr class="row-even"><td><div class="first last line-block">
<div class="line">(4)</div>
</div>
</td>
<td><div class="first last line-block">
<div class="line">405</div>
<div class="line">Method Not Allowed</div>
</div>
</td>
<td><div class="first last line-block">
<div class="line">HTTP status code notifying that the used HTTP method is not supported by the specified resource.</div>
</div>
</td>
<td><div class="first last line-block">
<div class="line">It is sent as a response when an unsupported HTTP method is used.</div>
<div class="line">The list of allowed methods is set in the Allow header of response.</div>
</div>
</td>
</tr>
<tr class="row-odd"><td><div class="first last line-block">
<div class="line">(5)</div>
</div>
</td>
<td><div class="first last line-block">
<div class="line">406</div>
<div class="line">Not Acceptable</div>
</div>
</td>
<td><div class="first last line-block">
<div class="line">HTTP status code notifying the inability to receive a request, as the resource status cannot be sent as a response in the specified format.</div>
</div>
</td>
<td><div class="first last line-block">
<div class="line">It is sent as a response when, the format specified in extension or Accept header is not supported as a response format.</div>
</div>
</td>
</tr>
<tr class="row-even"><td><div class="first last line-block">
<div class="line">(6)</div>
</div>
</td>
<td><div class="first last line-block">
<div class="line">415</div>
<div class="line">Unsupported Media Type</div>
</div>
</td>
<td><div class="first last line-block">
<div class="line">HTTP status code notifying that the request cannot be received, as the format specified in entity body is not supported.</div>
</div>
</td>
<td><div class="first last line-block">
<div class="line">It is sent as a response when an unsupported format is specified in Content-Type header, as request format.</div>
</div>
</td>
</tr>
</tbody>
</table>
</div></blockquote>
<div class="line-block">
<div class="line"><br></div>
</div>
</div>
<div class="section" id="http-status-code-when-the-cause-of-request-failure-lies-at-server-side">
<span id="resthowtodesignhttpstatuscodeforservererror"></span><h4><a class="toc-backref" href="#id36">5.1.3.5.3. HTTP status code when the cause of request failure lies at server side</a><a class="headerlink" href="#http-status-code-when-the-cause-of-request-failure-lies-at-server-side" title="Permalink to this headline">¶</a></h4>
<p>When the cause of request failure lies at server side, HTTP status codes given below are sent as responses, depending on the status.</p>
<blockquote>
<div><table border="1" class="colwidths-given docutils">
<colgroup>
<col width="10%">
<col width="20%">
<col width="30%">
<col width="40%">
</colgroup>
<thead valign="bottom">
<tr class="row-odd"><th class="head"><div class="first last line-block">
<div class="line">Sr. No.</div>
</div>
</th>
<th class="head"><div class="first last line-block">
<div class="line">HTTP</div>
<div class="line">Status code</div>
</div>
</th>
<th class="head"><div class="first last line-block">
<div class="line">Description</div>
</div>
</th>
<th class="head"><div class="first last line-block">
<div class="line">Applicable conditions</div>
</div>
</th>
</tr>
</thead>
<tbody valign="top">
<tr class="row-even"><td><div class="first last line-block">
<div class="line">(1)</div>
</div>
</td>
<td><div class="first last line-block">
<div class="line">500</div>
<div class="line">Internal Server Error</div>
</div>
</td>
<td><div class="first last line-block">
<div class="line">HTTP status code notifying that an internal error has occurred in the server.</div>
</div>
</td>
<td><div class="first last line-block">
<div class="line">It is sent as a response when an unexpected error has occurred in the server or a status that should not occur during a normal operation is detected.</div>
</div>
</td>
</tr>
</tbody>
</table>
</div></blockquote>
<div class="line-block">
<div class="line"><br></div>
</div>
</div>
</div>
