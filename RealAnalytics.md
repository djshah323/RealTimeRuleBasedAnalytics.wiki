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
`name: SamplePipeline`
`inputTopic: analytic_events`
`outputTopic: notifications`
`input:`
`eventId: String`
`user: String`
`userId: String`
`email: String`
`srcIp: String`
`createDate: String`
`country: String`
`city: String`
`deviceType: String`
`deviceName: String`
`deviceAuth: String`
`application: String`
`notify:`
`- userId`
`- email`
`rule:`
`- name: map`
`weight: 10`
`if-key:`
`eq: "#any()"`
`do-map: "#value(email)"`
`- name: allow-filter`
`weight: 35`
`if-value-srcIp:`
`match: "#pattern(^(([01]?\\d\\d?|2[0-4]\\d|25[0-5])\\.){3}([01]?\\d\\d?|2[0-4]\\d|25[0-5])$)"`
`do-allow:`
`- name: group`
`weight: 60`
`do-window: "#window(srcIp,5)"`