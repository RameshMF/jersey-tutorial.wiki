URI is assigned to the extracted resource for identifying it.

It is recommended to use following formats for the URI.
```
http(s)://{Domain name (:Port number)}/{A value indicating REST API}/{API version}/{path for identifying a resource}
http(s)://{Domain name indicating REST API(:Port number)}/{API version}/{path for identifying a resource}
```
A typical example is given below.
```
http://example.com/api/v1/members/M000000001
http://api.example.com/v1/members/M000000001
```

### Assigning a URI that indicates the API as REST API

It is recommended to include api within the URI domain or path, to clearly indicate that the URI is intended for RESTful Web Service (REST API).

Typically, the URI is as given below.
```
http://example.com/api/...
http://api.example.com/...
```
### Assigning a URI for identifying the API version
It is recommended to include a value that identifies the API version, in the URI to be published to the client, since it may be necessary to run RESTful Web Service in multiple versions.

Typically, the URI format is as follows.
```
http://example.com/api/{API version}/{path for identifying a resource}
http://api.example.com/{API version}/{path for identifying a resource}
```
### Assigning a path for identifying resource
The 2 URLs given below are assigned for resources that are published on Web.
Following is an example of a URI when publishing member information on Web.
**Example: It is the URI used for batch operations of resources**
```
URI format : /{Noun that represents collection of resources}
/api/v1/members
```
Example:It is the URI used while operating a specific resource.
```
URI format: /{Noun that represents collection of resources/resource identifier (ID etc)}
/api/v1/members/M0001
```
Example: It is the URI used at the time of batch operation of related resources.
```
UTI format : {Resource URI}/{Noun representing collection of related resources}
/api/v1/members/M0001/orders
```
Example: It is the URI used when operating a specific related resource.
```
URI Format: {Resource URI}/{Noun representing collection of related resources}/{Identifier for related resource (ID etc.)}
/api/v1/members/M0001/orders/O0001
```
## Case Study

Let's understand the designing URL for REST API with real-world example.
Let’s write few APIs for **Companies** which has some **Employees**, to understand more.
`/getAllEmployees` is an API which will respond with the list of employees. Few more APIs around a **Company** will look like as follows:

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

## Tips
```
Resources are nouns, example: /companies
```
```
HTTP methods are verbs like GET, POST, PUT, DELETE etc.
```
```
Keep resources plural, example : /companies
```

## Example from Twitter API Doc

### Tweets
Curate a collection of Tweets

* GET collections/entries
* GET collections/list
* GET collections/show
* POST collections/create
* POST collections/destroy
* POST collections/entries/add
* POST collections/entries/curate
* POST collections/entries/move
* POST collections/entries/remove
* POST collections/update

Look at some widely used APIs to get the hang of this and leverage the intuition of your teammates to refine your API resource URIs. Some example APIs are:

Twitter: https://developer.twitter.com/en/docs/api-reference-index

Facebook: http://developers.facebook.com/docs/reference/api/

LinkedIn: https://developer.linkedin.com/apis
