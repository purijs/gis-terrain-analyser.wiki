This wiki guide will walk you through the various steps, technical decision and methodologies taken to setup this app, in terms of how data was prepared from the given inputs and how can users interpret the analysis they do on the frontend application.

### Github Setup
This [repo](https://github.com/purijs/terrain-mapper) is the main branch which hosts the following components:
* FastAPI
* Docker Setup
* Links to Data
* PreProcessing Scripts

### Continuous Integration (CI)

The current strategy to merge changes in the main branch is by creating separate `feature` branches, for eg: `feature/0001`. On each commit, there is a CI `unittests` ([YAML File](https://github.com/purijs/terrain-mapper/blob/main/.github/workflows/run-unit-tests.yml)) that is triggered and can be tracked under [Github Actions](https://github.com/purijs/terrain-mapper/actions)

Following was the order to setup this application: 
`Raw Data > PreProcessing > Data Outputs > FastAPI App > Dockerised Deployment`

If you'd like to just use the App and understand how it is built and works, or even deploy it locally with the processed data, [read this](https://github.com/purijs/terrain-mapper/blob/main/README.md)

If you'd like to prepare the data from scratch, [read this](https://github.com/purijs/terrain-mapper/blob/main/preprocess/README.md)

***

### Conceptual Explanations

1. [Data PreProcessing Workflow](https://github.com/purijs/terrain-mapper/wiki/Data-Pre%E2%80%90Processing:-Workflow) explains the data preparation steps in [preprocess/](https://github.com/purijs/terrain-mapper/blob/main/preprocess/), _aimed for Developers_
2. [User Analytics: App Interaction](https://github.com/purijs/terrain-mapper/wiki/User-Analytics:-App-Interaction) explains how user can infer the analysis made in the UI, _aimed at Business Users_