## API Title

### General

- Put a description of the API here 
- What can you use it for? For someone who is new to the project, provide enough context and 
  information to explain why this thing exists

#### Required Interfaces

- What other parts of the system does this API depend on?

#### Setup Instructions

- What do you have to set up if you want to test the API?

### Endpoint Documentation

Each public method of the API should be documented in the following tabular format. Exclude 
rows that don't make sense for your API. This table was stolen from 
[these guys](https://bocoup.com/weblog/documenting-your-api).

<table>
<colgroup>
<col width="16%">
<col width="83%">
</colgroup>
<tbody>
<tr class="odd">
<td><p>Title</p></td>
<td><p>The name of your API call <strong>Example : Show All Users</strong></p>
<p>Note: try to use verbs that match both request type (fetching vs modifying) and plurality (one vs multiple.) Note: Also add additional info here such as a description, if need be.</p></td>
</tr>
<tr class="even">
<td><p>URL</p></td>
<td><p>The URL Structure for your endpoint. If your API is not a RESTful API, use this to say where the request should be sent</p>
<p><code>/users</code> or <code>/users/:id</code> or <code>/users?id=:id</code></p>
<ol>
<li>For fixed urls: <code>/users</code> or <code>/photos</code></li>
<li>For urls with parameters in them: <code>/users/:id</code> or <code>/photos/:photo_id</code> or <code>/users?id=:id</code></li>
</ol></td>
</tr>
<tr class="odd">
<td><p>Method</p></td>
<td><p>The request type <code>GET | POST | DELETE | PUT</code></p></td>
</tr>
<tr class="even">
<td><p>URL Params</p></td>
<td><p>If URL params exist, specify them in accordance with name mentioned in URL section. Separate into optional and required.</p>
<p><strong>Required:</strong> <br> <code>id=[integer]</code> <br> example: <code>id=12</code> <br></p>
<p><strong>Optional:</strong> <br> <code>photo_id=[alphanumeric]</code> <br> example: <code>photo_id=2345kj3</code><br></p></td>
</tr>
<tr class="odd">
<td><p>Data Params</p></td>
<td><p>If making a post request, what should the body payload look like? This is a good time to document your various data constraints too.</p>
<p><strong>Example:</strong> <br></p>
<p><code>Here's a code sample!</code></p></td>
</tr>
<tr class="even">
<td><p>Success Response</p></td>
<td><p>What should the status code be on success and is there any returned data? This is useful when people need to to know what their callbacks should expect!</p>
<p><strong>Example:</strong> <br> <strong>Code:</strong> <code>200</code> <br> <strong>Content:</strong> <code>{ id : 12 }</code> <br></p></td>
</tr>
<tr class="odd">
<td><p>Error Response</p></td>
<td><p>Most endpoints will have many ways they can fail. From unauthorized access, to wrongful parameters etc. All of those should be listed here. It might seem repetitive, but it helps prevent assumptions from being made where they shouldn’t be.</p>
<p><strong>Example:</strong> <br> <strong>Code:</strong> <code>401 UNAUTHORIZED</code> <br> <strong>Content:</strong> <code>{ error : "Log in" }</code> <br> OR <br> <strong>Code:</strong> <code>422 Unprocessable Entry</code> <br> <strong>Content:</strong> <code>{ error : "Email invalid" }</code> <br></p></td>
</tr>
<tr class="even">
<td><p>Sample Call</p></td>
<td><p>Just a sample call to your endpoint in a runnable format ($.ajax call or a curl request) – this makes life easier and more predictable.</p>
<p><code>Here's a code sample!</code></p></td>
</tr>
<tr class="odd">
<td><p>Notes</p></td>
<td><p>This is where all uncertainties, commentary, discussion etc. can go. I recommend timestamping and identifying oneself when leaving comments here.</p></td>
</tr>
</tbody>
</table>


## Source

```
+---------------+-------------------------------------------------------------------------------+
| Title 		| The name of your API call                                                   	|
|       		| **Example : Show All Users**                                                  |
|      		 	|                                                                             	|
|       		| Note: try to use verbs that match both request type (fetching vs modifying) 	|
|       		| and plurality (one vs multiple.)												|
|       		| Note: Also add additional info here such as a description, if need be. 		|
+---------------+-------------------------------------------------------------------------------+
| URL         	| The URL Structure for your endpoint. If your API is not a RESTful API, use 	|
|				| this to say where the request should be sent									|
|				|											 									|
| 				| `/users` or `/users/:id` or `/users?id=:id` 									|
| 				| 																				|
| 				| 1. For fixed urls: `/users` or `/photos`										|
| 				| 2. For urls with parameters in them: `/users/:id` or `/photos/:photo_id` or 	|
| 				| `/users?id=:id`																|
+---------------+-------------------------------------------------------------------------------+
| Method		| The request type `GET | POST | DELETE | PUT` 									|
+---------------+-------------------------------------------------------------------------------+
| URL Params	| If URL params exist, specify them in accordance with name mentioned in URL 	|
|				| section. Separate into optional and required.  								|
|				|																				|
| 				| **Required:**	<br/>															|
| 				| `id=[integer]` <br/>															|
| 				| example: `id=12` 	<br/>														|
|				|																				|
|				| **Optional:** <br/>															|
|				| `photo_id=[alphanumeric]` <br/>												|
| 				| example: `photo_id=2345kj3`<br/>												|
+---------------+-------------------------------------------------------------------------------+
| Data Params	| If making a post request, what should the body payload look like? This is a	|
| 				| good time to document your various data constraints too.  					|
| 				|  																				|
|				| **Example:** <br/>															|
| 				|  																				|
|				|	`Here's a code sample!`														|
+---------------+-------------------------------------------------------------------------------+
| Success		| What should the status code be on success and is there any returned data? 	|
| Response		| This is useful when people need to to know what their callbacks should 		|
|  				| expect!  																		|
| 				|  																				|
| 				| **Example:** <br/>															|
| 				| **Code:** `200` <br/>															|
| 				| **Content:**  `{ id : 12 }` <br/>												|
+---------------+-------------------------------------------------------------------------------+
| Error			| Most endpoints will have many ways they can fail. From unauthorized access, 	|
| Response		| to wrongful parameters etc. All of those should be listed here. It might seem |
| 				| repetitive, but it helps prevent assumptions from being made where they 		|
| 				| shouldn’t be.																	|
| 				|  																				|
| 				| **Example:** 	<br/>															|
| 				| **Code:** `401 UNAUTHORIZED` <br/>											|
| 				| **Content:**  `{ error : "Log in" }` <br/>							 		|
| 				| OR <br/>  																	|
| 				| **Code:** `422 Unprocessable Entry` <br/>										|
| 				| **Content:**  `{ error : "Email invalid" }` <br/>								|
+---------------+-------------------------------------------------------------------------------+
| Sample Call	| Just a sample call to your endpoint in a runnable format ($.ajax call or a  	|
|				| curl request) – this makes life easier and more predictable.					|
|				|																				|
|				| `Here's a code sample!` 														|
+---------------+-------------------------------------------------------------------------------+
| Notes			| This is where all uncertainties, commentary, discussion etc. can go. I 		|
|				| recommend timestamping and identifying oneself when leaving comments here.  	|
+---------------+-------------------------------------------------------------------------------+
```