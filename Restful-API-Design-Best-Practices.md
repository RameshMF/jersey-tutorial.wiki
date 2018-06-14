Before designing and developing Rest API, I suggest you to read this guide to develop good Rest API'S.

### How to create Rest API URL
URI is assigned to the extracted resource for identifying it.

**It is recommended to use following formats for the URL.**
```
http(s)://{Domain name (:Port number)}/{A value indicating REST API}/{API version}/{path for identifying a resource}

http(s)://{Domain name indicating REST API(:Port number)}/{API version}/{path for identifying a resource}
```
A typical example is given below.

http://example.com/api/v1/members/M000000001

http://api.example.com/v1/members/M000000001


### Rest API endpoints(resource URL)
Let’s write few APIs for **Companies** which has some **Employees**, to understand more.
`/getAllEmployees` is an API which will respond with the list of employees. Few more APIs around a Company will look like as follows:

* `/addNewEmployee`
* `/updateEmployee`
* `/deleteEmployee`
* `/deleteAllEmployees`
* `/promoteEmployee`
* `/promoteAllEmployees`
And there will be tons of other API endpoints like these for different operations. All of those will contain many redundant actions. Hence, all these API endpoints would be burdensome to maintain, when API count increases.

**What is wrong?**
The URL should only contain resources(nouns) not actions or verbs. The API path `/addNewEmployee` contains the action **addNew** along with the resource name **Employee**.

**Then what is the correct way?**
`/companies` endpoint is a good example, which contains no action. But the question is how do we tell the server about the actions to be performed on companies resource viz. whether to add, delete or update?

This is where the HTTP methods **(GET, POST, DELETE, PUT)**, also called as verbs, play the role.

The resource should always be **plural** in the API endpoint and if we want to access one instance of the resource, we can always pass the id in the URL.

* method GET path `/companies` should get the list of all companies
* method GET path `/companies/34` should get the detail of company 34
* method DELETE path `/companies/34` should delete company 34

In few other use cases, if we have resources under a resource, e.g Employees of a Company, then few of the sample API endpoints would be:

* `method **GET** path` /companies/3/employees` should get the list of all employees from company 3
* `method **GET** path `/companies/3/employees/45` should get the details of employee 45, which belongs to company 3
* `method **DELETE** path `/companies/3/employees/45` should delete employee 45, which belongs to company 3
* `method **POST** path `/companies` should create a new company and return the details of the new company created

**More examples**

If a relation can only exist within another resource, RESTful principles provide useful guidance.
These messages can be logically mapped to the /tickets endpoint as follows:

* `GET /tickets/12/messages` - Retrieves list of messages for ticket #12
* `GET /tickets/12/messages/5` - Retrieves message #5 for ticket #12
* `POST /tickets/12/message`s - Creates a new message in ticket #12
* `PUT /tickets/12/messages/5` - Updates message #5 for ticket #12
* `PATCH /tickets/12/messages/5` - Partially updates message #5 for ticket #12
* `DELETE /tickets/12/messages/5` - Deletes message #5 for ticket #12

**Conclusion:** The paths should contain the plural form of resources and the HTTP method should define the kind of action to be performed on the resource.

In more complex systems, it can be tempting to provide **URIs** that enable a client to navigate through several levels of relationships, such as `/customers/1/orders/99/products`. However, this level of complexity can be difficult to maintain and is inflexible if the relationships between resources change in the future. Instead, try to keep **URIs** relatively simple. Once an application has a reference to a resource, it should be possible to use this reference to find items related to that resource. 
The preceding query can be replaced with the URI `/customers/1/orders` to find all the orders for customer 1, and then `/orders/99/products` to find the products in this order.

**What about actions that don't fit into the world of CRUD operations?**

This is where things can get fuzzy. There are a number of approaches:

* Restructure the action to appear like a field of a resource. This works if the action doesn't take parameters. For example an **activate action** could be mapped to a boolean `activated` field and updated via a **PATCH** to the resource.
* Treat it like a sub-resource with RESTful principles. For example, GitHub's API lets you star a gist with PUT `/gists/:id/star` and unstar with DELETE `/gists/:id/star`.
* Sometimes you really have no way to map the action to a sensible RESTful structure. For example, a multi-resource search doesn't really make sense to be applied to a specific resource's endpoint. In this case, /search would make the most sense even though it isn't a resource. This is OK - just do what's right from the perspective of the API consumer and make sure it's documented clearly to avoid confusion.

### HTTP methods (verbs)
HTTP methods used by most RESTful web APIs are:
```
The URL is a sentence, where resources are nouns and HTTP methods are verbs.
```
* GET retrieves a representation of the resource at the specified URI. The body of the response message contains the details of the requested resource.
* POST creates a new resource at the specified URI. The body of the request message provides the details of the new resource. Note that POST can also be used to trigger operations that don't actually create resources.
* PUT either creates or replaces the resource at the specified URI. The body of the request message specifies the resource to be created or updated.
* PATCH performs a partial update of a resource. The request body specifies the set of changes to apply to the resource.
* DELETE removes the resource at the specified URI.

### HTTP response status codes
When the client raises a request to the server through an API, the client should know the feedback, whether it failed, passed or the request was wrong. HTTP status codes are bunch of standardized codes which has various explanations in various scenarios. The server should always return the right status code.
The following are the important categorization of HTTP codes:

**2xx (Success category)**
These status codes represent that the requested action was received and successfully processed by the server.

* **200 Ok** The standard HTTP response representing success for GET, PUT or POST.
* **201 Created** This status code should be returned whenever the new instance is created. E.g on creating a new instance, using POST method, should always return 201 status code.
* **204 No Content** represents the request is successfully processed, but has not returned any content.
* `DELETE` can be a good example of this.
* The API DELETE `/companies/43/employees/2` will delete the employee 2 and in return we do not need any data in the response body of the API, as we explicitly asked the system to delete. If there is any error, like if employee 2 does not exist in the database, then the response code would be not be of 2xx Success Category but around 4xx Client Error category.

**3xx (Redirection Category)**

* **304 Not Modified** indicates that the client has the response already in its cache. And hence there is no need to transfer the same data again.

**4xx (Client Error Category)**
These status codes represent that the client has raised a faulty request.

* **400 Bad Request** indicates that the request by the client was not processed, as the server could not understand what the client is asking for.
* **401 Unauthorized** indicates that the client is not allowed to access resources, and should re-request with the required credentials.
* **403 Forbidden** indicates that the request is valid and the client is authenticated, but the client is not allowed access the page or resource for any reason. E.g sometimes the authorized client is not allowed to access the directory on the server.
* **404 Not Found** indicates that the requested resource is not available now.
* **410 Gone** indicates that the requested resource is no longer available which has been intentionally moved.

**5xx (Server Error Category)**
* **500 Internal Server Error** indicates that the request is valid, but the server is totally confused and the server is asked to serve some unexpected condition.
* **503 Service Unavailable** indicates that the server is down or unavailable to receive and process the request. Mostly if the server is undergoing maintenance.

### Field name casing convention
You can follow any casing convention, but make sure it is consistent across the application. If the request body or response type is JSON then please follow camelCase to maintain the consistency.

### Searching, sorting, filtering and pagination
All of these actions are simply the query on one dataset. There will be no new set of APIs to handle these actions. We need to append the query params with the GET method API.
Let’s understand with few examples how to implement these actions.

* **Sorting** In case, the client wants to get the sorted list of companies, the GET `/companies` endpoint should accept multiple sort params in the query.
* E.g `GET /companies?sort=rank_asc` would sort the companies by its rank in ascending order.
* **Filtering** For filtering the dataset, we can pass various options through query params.
* E.g `GET /companies?category=banking&location=india` would filter the companies list data with the company category of Banking and where the location is India.
* **Searching** When searching the company name in companies list the API endpoint should be GET `/companies?search=Digital` Mckinsey
* **Pagination** When the dataset is too large, we divide the data set into smaller chunks, which helps in improving the performance and is easier to handle the response. Eg. GET `/companies?page=23` means get the list of companies on 23rd page.
* If adding many query params in GET methods makes the URI too long, the server may respond with 414 URI Too long HTTP status, in those cases params can also be passed in the request body of the POST method.

### Versioning
When your APIs are being consumed by the world, upgrading the APIs with some breaking change would also lead to breaking the existing products or services using your APIs.

`http://api.yourservice.com/v1/companies/34/employees` is a good example, which has the version number of the API in the path. If there is any major breaking update, we can name the new set of APIs as `v2` or `v1.x.x`

### Provide Links for Navigating through your API (HATEOAS)
**H**ypermedia **a**s the **E**ngine **o**f **A**pplication **S**tate is a principle that hypertext links should be used to create a better navigation through the API.

A hypermedia-driven site provides information to navigate the site’s REST interfaces dynamically by including hypermedia links with the responses.

A HATEOAS-based response would look like this:
```json
{
    "name": "Alice",

    "links": [ {

        "rel": "self",

        "href": "http://localhost:8080/customer/1"

    } ]
}
```
This response not only has the person’s name, but includes the self-linking URL where that person is located.

* `rel` means relationship. In this case, it’s a self-referencing hyperlink. For example, an order might have a “rel”:”customer” relationship, linking the order to its customer.
* `href` is a complete URL that uniquely defines the resource.

### Handling ERROR JSON
In an API handling error is important and it requires careful planning.

And it’s highly recommended that always return the error message in its own set of field.
A JSON error body should provide a few things for the developer – a useful error message, a unique error code (that can be looked up for more details in the docs) and possibly a detailed description.

A good error message response might look something like this:
```json
{
   “code”: 1234,
   “message” : “Something bad happened :(“,
   “description” : “More details about the error here”
}
```

### References
https://docs.microsoft.com/en-us/azure/architecture/best-practices/api-design

https://hackernoon.com/restful-api-designing-guidelines-the-best-practices-60e1d954e7c9

https://www.snyxius.com/21-best-practices-designing-launching-restful-api/

https://www.vinaysahni.com/best-practices-for-a-pragmatic-restful-api