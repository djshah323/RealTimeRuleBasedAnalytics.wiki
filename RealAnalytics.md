![](https://i.ibb.co/ZVxjZ6J/Analytics.png)

# Building Custom Data Pipelines
## Preface
A DataScience Pipeline has become a necessity for organisations to make informed decisions
about their businesses or for their customers. It helps to provide several insights on various
aspects relating to security, finance, sales, banking and logistics etc. Having a working data
pipeline is an indispensable asset for a company.
However a significant amount of time is spent in building, testing, maintaining and evolving the
data pipeline as the needs of the organization changes or evolves. This project is an attempt to
build a platform that helps to address this issue.
## Requirements
The platform should be able to support different kinds of data coming in from a variety of
domains. The users of this platform who typically are data scientists should be able to process
their data, model and train it. Data processing could be both real time and offline. The users
should not have to bother with infrastructure aspects of the data processing like configuring
kafka, deploying pipelines.
## Pipeline Config
In this project Yaml is chosen as a way to structure pipeline configurations.
Yaml is a good human readable way of defining configurations. Yaml derives its inspiration from
json but does away with all the braces and brackets that are required to define every value in a
json. This makes yaml extremely readable.
A sample of the yaml file in use in this project is given below. The yaml file represents the flow
of data in a data pipeline. It defines a number of parameters starting with the basic ones like
the pipeline names, input/output sources and sinks, the data and its expected format. It also
mainly defines the processing that would be executed on the data.
These configurations are listed as:
1) Name : Name of the pipeline.
2) inputTopic: The kafka topic from where the data is sourced.
3) OutputTopic: The kafka topic where the data eventually goes.
4) Input : This parameter defines the names and type format of the source data.
5) Notify: Parameters that are included when passed to the output topic.
6) Rule: The data is processed as per the rules defined in the configuration.
### Pipeline Configuration file
[configuration file](https://github.com/djshah323/RA/blob/master/src/main/resources/pipeline.yaml)
## Pipeline Rules
This is a very important part of the pipeline configuration. The Rules govern the ways of
processing the data. The rules consist of three parts, Conditions, Actions and Verbs.
### Conditions
These mainly consist of the “IF” condition clause. The IF condition is applicable on a key or an
attribute of a data record. This evaluates to a true if the condition matches the output of the
“verb” supplied with it.
Currently “if-key” and “if-value-<attribute_name>” (for ex “if-value-email or if-value-srcIp”) is
supported.
The conditions support the following operators such as eq (equals), ne (not equals), lt (less
than), gt (greater than), le (less than or equal), ge (greater than or equal to).
### Actions
These effect a change in the data that is being processed. It could be a simple action of filtering
out records that meet a specific criteria or a complex aggregation.
Currently, following actions are supported.
### Do-Allow: It is an allow filter that will filter in the record if the condition matches.
### Do-Deny: It is a deny filter that will filter out the record if the condition matches.
### Do-Map: It remaps the key to a value as evaluated by the verb.
### Do-Window: It maintains time window based aggregation of the selected key or value
attribute.

Apart from the above , Actions can be extended to support newer actions like exporting as a
CSV, (Do-Export) , Storing records in mongo (Do-Save) , enriching data records by allowing to
make a one off rest calls (Do-RestAPI). These haven’t been implemented as yet.
### Verb
These support both Conditions and Actions and help in resolution of the parameters that Actions
and Conditions act upon. These wrap around an argument. They are prepended with a hash
sign (#)
### any:
It is a verb to allow a match with any value. It does not take any argument.
Ex eq: #any()
### key:
This verb evaluates to a key of the record. It does not take any argument.
Ex eq: #key()
### value:
This verb evaluates to the value of the attribute passed in its parameter. It takes one
parameter as argument
For ex eq: #value(email).
The above verb resolves to the value of the “email” attribute of the record.
### string:
This verb treats the parameter passed as a literal. Ex #string( admin@domain.com )
evaluates to a literal “admin@domain.com”
### pattern:
This verb treats the parameter as regex pattern.
### Window:
This verb takes two parameters. One a group by attribute and the other time of the
window session. For ex #window(srcIp, 5) . This verb helps the “Do-Window” action to
fetch the group by attribute and the time period of the window.
## Pipeline Weights
Each pipeline action carries a “weight” integer that is required to determine the position of the
rule in the sequence of rules of a pipeline. The rules are sequenced in the ascending order of
their weights.
### End Users
The end user or a data scientist is not required to know the details about creating a yaml file.
The file can be created using a pipeline creation wizard, where basic questions are posed to
the user about the data record, what he wants to filter, how he wants to map the data and
finally what he wants to do with the data.
## Architecture
### Pipeline Service
This component receives the configuration of the pipeline in form of a yaml file. It interacts with
the Pipeline Repo Service to save the yaml configuration file into a data store. It also retrieves
the configuration when needed.
### Scheduler
This component allots a RuleSandbox kafka stream instance to the pipelines that have been
created. It is currently not implemented in the project. This provides the main scaling mechanism
whereby a number of pipelines are allotted to available RuleSandbox instances.
### Event Service
This is the point of contact for incoming data. Depending on the pipeline the incoming data is
parsed as per the attributes declared in the pipeline. The resulting record is passed on to an
input topic as configured in the pipeline configuration.
### RuleSandBox Service
This service provides a sandboxed environment for execution of kafka streams. This service
fetches all the rules defined in a pipeline and parses them to create instances of Rule actions,
conditions and verbs. This builds the kafka stream using these rules. It also acts as a kafka
stream controller, shutting the kafka stream services down when asked to do so by the
scheduler.
