# What does an ESB do?

You heard that an ESB supports the VETRO(Validate, Enrich, Transform, Route and Operate) pattern. But what does that mean?

Simplified: It takes an incomming message and executes a series of actions against it.

What is a message in this context?
A message (internally named ESBMessage) not only consists of a message body (content you usually look at) but also meta data.
The ESBMessage consists of body, header and variables.

Why?

Consider an incoming REST service call:
* If it is a POST then not only the body has meaning but also the verb, (resource-) path, query parameters and HTTP headers. The HTTP headers are stored as headers in the ESBMessage other data is stored in variables (variable names are 'HttpMethod', 'appendHttpUrlPath' and 'QueryString').
* If it is GET request then body is even empty! The relevant data then only is transported in the headers and variables.

The ESBMessage is an abstraction not only fitting to HTTP. E.g. in the case of JMS the headers and properties are stored in the metadata of the ESBMessage

Variables are partly predefined by esb0 but you can use own variables (user defined variables).
Headers are more volatile while excuting a service flow. E.g. the headers (Content-Length, Date, Host, User-Agent) of an incoming HTTP request can typically not be used for outgoing HTTP.

The series of actions to be executed are defined in service flows stored as XML in files with the file extension '*.xservice'

# The incoming protocols are:
* HTTP
* JMS
* Kafka
* File(-events)
* Timer (obviously without body)

# How about outgoing protocols (the O in VETRO for operate)?
To make an ESBMessage outgoing use the appropriate action. There are actions for the following protocols:
* HTTP
* JMS
* Kafka
* File
* JDBC
* SMTP
* dump (to internal appserver logfile)
* ICAP (Provided by extensibility mechanism through [esb0-utils](https://github.com/karalus/esb0-utils))

# Categories of actions
## Validate
* [validate](https://github.com/karalus/esb0/wiki/action_validate)

## Transform (or alter ESBMessage in any regard)
* 	update
* 	applyXSLT
* 	transform
* 	assign
* 	xml2json
* 	json2xml
* 	processJson
* 	unwrapSOAP
* 	wrapSOAP
* 	preSOAPHttp
* 	postSOAPHttp
* 	deserializeXop
* 	serializeXop
 	
## Operate
* 	http
* 	jms
* 	produceKafka
* 	file
* 	jdbc
* 	jdbcProcedure
* 	sendMail
* 	dump
	
## control flow
* 	branchOnVariable
* 	branchOnPath
* 	conditional
* 	actionPipelineRef
* 	internalService
* 	throwException
* 	iterate
* 	suspend
* 	resume
* 	spawn
* 	fork

## special
* 	cache
* 	uncache
* 	admin
* 	executeAction
	
## What about the E and R in VETRO?
The E (enrichment) is made by using an operate action in the middle of the service flow (you might need to backup parts of the current ESBMessage in user variables).

The R (routing) is typically made with a branchOnVariable action that routes to different targets in the respective branches making the decision on a (computed) variable.

# Dangerous actions
...are those that depend on slow or limited resources

I/O bound
*	all operate Actions

limited by (fixed) thread pools
*	spawn
*	fork
*	all incoming endpoints

limited by heap memory
*	cache


Operate actions that use asynchronous I/O are also limited by thread pools for delivering responses but on the other hand alleviate incoming endpoints. If balanced well this reduces overall thread allocation!

