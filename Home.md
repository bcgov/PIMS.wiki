# Property Inventory Management System (PIMS)

[![License](https://img.shields.io/badge/License-Apache%202.0-blue.svg)](LICENSE)
[![contributions welcome](https://img.shields.io/badge/contributions-welcome-brightgreen.svg?style=flat)](https://github.com/bcgov/pims/issues)
![API (DEV)](<https://github.com/bcgov/PIMS/workflows/API%20(.NET%20Core)/badge.svg?branch=master>)
![APP (React)](<https://github.com/bcgov/PIMS/workflows/APP%20(React)/badge.svg?branch=master>)
[![codecov](https://codecov.io/gh/bcgov/PIMS/branch/master/graph/badge.svg)](https://codecov.io/gh/bcgov/PIMS)

![Uptime Robot status](https://img.shields.io/uptimerobot/status/m785642034-52dfb03d1b68bef84fbaa1f1)
[![img](https://img.shields.io/badge/Lifecycle-Stable-97ca00)](https://github.com/bcgov/repomountie/blob/master/doc/lifecycle-badges.md)

The PIMS solution will provide a geo-spatial inventory of properties to assist Strategic Real Estate Services branch of Real Property Division to manage and oversee the disposal of assets surplus to government, optimize the benefits to the government and citizens of BC related to the management of public real estate assets, and be a trusted source for accurate information for Government owned titled property.

> This is a public site. No private information should be stored here.

## Description

PIMS provides a securely shared central inventory of properties, and a claim based workflow engine that assists agencies in the disposal of properties. PIMS is an opensource microservice container platform, built from the ground-up to support reuse, scalability, and customizability. In addition to a web application, the open API can provide integration with 3rd parties and other agencies.

PIMS provides a way for agencies to manage their inventory of properties and control who has access to this information, along with what they can do with it. It provides a way to follow mandated processes to identify and dispose of properties through the Surplus Property Program (SPP). Properties can now be reviewed co-operatively to provide approval and to identify issues.

### Overview

![Overview](images/pims-overview.png)

Designed and developed to support continous development through transparent Agile processes. Developers are able to replicate the whole architecture locally to build, debug and enhance.

### Architectural Summary

![Architectural Summary](images/architecture-summary.png)

DevOps CI/CD pipelines, configuration, scans and testing all setup and running (infrastructure as code). Commits to the `dev` branch are immediately built, tested, scanned and deployed to the **DEV** environment for **QA**. Merges to the `master` branch are tagged, built, tested, scanned and deployed to the **TEST** environment for **UAT**. Upon approval tagged artifacts can be deployed to the **PROD** environment.

### DevOps Summary

![DevOPs](images/devops-overview.png)

The PIMS technical architecture stack continues to grow as features and enhancements are added. The current components and integrations are listed below;

## Overview

| Subject                                                                         | Description                                                   |
| ------------------------------------------------------------------------------- | ------------------------------------------------------------- |
| [Start Developing](Development)                                                 | How to get your local environment setup and start development |
| [GitHub Workflow](GitHub-Workflow)                                              | How we use git and GitHub                                     |
| [Architecture](Architecture)                                                    | PIMS architecture design information                          |
| [Security](Architecture-Security)                                               | PIMS security information                                     |
| [Database](Database)                                                            | PIMS database design information                              |
| [API](API)                                                                      | PIMS RESTful API information                                  |
| [Swagger](https://pims.gov.bc.ca/api-docs/index.html)                           | Swagger documentation for API                                 |
| [APP](APP)                                                                      | PIMS Application information                                  |
| [OpenShift](https://github.com/bcgov/PIMS/tree/master/openshift)                | OpenShift documentation                                       |
| [DevOps CI/CD](DevOps)                                                          | DevOps documentation                                          |
| [Code Quality](Code-Quality)                                                    | Code Quality information                                      |
| [Transition Plan](TransitionPlan)                                               | Transition Plan and Roadmap                                   |
| [Versions](Versions)                                                            | Version information                                           |
| [Bulk Agency Transfer](https://github.com/bcgov/PIMS/wiki/Agency-Bulk-Transfer) | How to bulk transfer properties to another agency             |

## Features

There are many features within PIMS, however there are a few that should be highlighted as they have been designed in a generic way so that they can be extended in the future.

| Name                                     | Description                                  |
| ---------------------------------------- | -------------------------------------------- |
| [Light Workflow Engine](Workflow-Engine) | Workflow architecture design information     |
| [Notifications](Notifications)           | Notification architecture design information |

## Tools

Presently there are a few custom built tools to help with development.
Both the **Converter** and **Importer** tools are generic and can be used outside of PIMS.

| Name                           | Description                                       |
| ------------------------------ | ------------------------------------------------- |
| [Converter](Converter)         | Converter Excel Worksheets into JSON              |
| [Importer](Importer)           | Parse JSON files and send them to an API endpoint |
| [Keycloak Sync](Keycloak-Sync) | Synchronize Keycloak with PIMS                    |

## Monitoring

In an effort to improve supporting PIMS, watching performance and logs, the following tools have been implemented.

| Name                   | Description                                                                                    |
| ---------------------- | ---------------------------------------------------------------------------------------------- |
| [Performance](Grafana) | Monitor the performance of the whole solution in all environments with Prometheus and Grafana. |
| [Logging](Kibana)      | Monitor all logs from the whole solution in all environments with Elasticsearch and Kibana.    |

## SRES Workflow Process Documentation

PIMS presently has two primary core goals, a single source of property inventory and a project workflow process to support **SRES** in adhering to policy when disposing properties.

| Name                                                                        | Description                                |
| --------------------------------------------------------------------------- | ------------------------------------------ |
| [Submit Surplus Property Process Project](Workflow-Submit-Disposal)         | SRES Workflow to submit a disposal project |
| [Assess Surplus Property Process Project Request](Workflow-Assess-Disposal) | SRES Workflow to assess a disposal project |

### Components

The following list provides a summary of all components that are fundamental in the development of PIMS.

| &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;                | Component          | Technical Stack      |              Version | Description                                                                                                              |
| --------------------------------------------------- | ------------------ | -------------------- | -------------------: | ------------------------------------------------------------------------------------------------------------------------ |
|                                                     | **Application**    |
| <img src="./images/logo-react.svg" width="25">      | Application        | React/Node           |           16.12.0/10 | UI for PIMS                                                                                                              |
| <img src="./images/logo-dotnetcore.svg" width="25"> | API                | .NET Core            |                  3.1 | RESTful Open API for data access                                                                                         |
| <img src="./images/logo-mssql.svg" width="25">      | Database           | MSSQL                |                 2019 | Inventory datasource                                                                                                     |
| <img src="./images/logo-keycloak.png" width="25">   | Authentication     | KeyCloak             | 7&#46;3&#46;0&#46;GA | Authenticate users                                                                                                       |
|                                                     | **GIS**            |
| <img src="./images/logo-leaflett.png" width="25">   | Mapping            | Leaflet              |                      | Source for UI maps                                                                                                       |
| <img src="./images/gov-bc-logo.svg" width="25">     | Layers             | Data BC              |                      | Mapping layers (i.e. parcel boundaries)                                                                                  |
| <img src="./images/gov-bc-logo.svg" width="25">     | Civic Address      | Geocoder             |                      | Validating and fetching Civic Addresses                                                                                  |
| <img src="./images/gov-bc-logo.svg" width="25">     | PID                | Geocoder             |                      | Fetching PIDs for validated addresses                                                                                    |
|                                                     | **Notifications**  |                      |                      |
| <img src="./images/gov-bc-logo.svg" width="25">     | Email              | CHES                 |                      | Notification via Common Hosted Email Service                                                                             |
|                                                     | **Infrastructure** |
| <img src="./images/logo-github.svg" width="25">     | Source Code        | GitHub               |                      | Source code repository                                                                                                   |
| <img src="./images/logo-github.svg" width="25">     | GitHub Actions     | GitHub               |                      | GitHub Actions ensure stability before allowing merge                                                                    |
| <img src="./images/logo-OpenShift.svg" width="25">  | Cloud Hosting      | OpenShift            |                 3.11 | Environment for solution                                                                                                 |
| <img src="./images/logo-OpenShift.svg" width="25">  | DevOps Hosting     | OpenShift            |                 3.11 | CI/CD pipeline environment                                                                                               |
| <img src="./images/logo-jenkins.svg" width="25">    | DevOps Pipeline    | Jenkins              |              2.138.4 | CI/CD pipeline tooling                                                                                                   |
| <img src="./images/logo-docker.svg" width="25">     | Containers         | Docker               |                      | Container platform tooling                                                                                               |
| <img src="./images/oauth-2.svg" width="25">         | Authentication     | Open ID Connect      |                  2.0 | Identity membership managed by IDIR, BCeID and GitHub                                                                    |
| <img src="./images/logo-dotnetcore.svg" width="25"> | EF Core            | EntityFramework Core |                3.1.3 | A lightweight, extensible, open source and cross-platform version of the popular Entity Framework data access technology |
| <img src="./images/redux.svg" width="25">           | Redux              | React+Redux          |                4.0.5 | A Predictable State Container for JS Apps                                                                                |
| <img src="./images/formik.png" width="25">          | Formik             | React+Formik         |                2.1.4 | Build forms in React, without the tears                                                                                  |
| <img src="./images/typescript.svg" width="25">      | Typescript         | Javascript           |                3.7.3 | TypeScript is a typed superset of JavaScript that compiles to plain JavaScript.                                          |

## Tools

There are a number of tools used to develop and analyze the PIMS project.

|         &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;         | Name                                                                                                                                                                                                                                                                                                                                                                                     | Description                                                                                                                                                                                                                                                                               |
| :--------------------------------------------------: | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
|     <img src="./images/codecov.svg" width="25">      | [CodeCov](https://codecov.io/gh/bcgov/PIMS)                                                                                                                                                                                                                                                                                                                                              | Improve your code review workflow and quality. Codecov provides highly integrated tools to group, merge, archive, and compare coverage reports.                                                                                                                                           |
| <img src="./images/logo-uptimerobot.svg" width="25"> | [UptimeRobot](https://stats.uptimerobot.com/M7nQzH52nW)                                                                                                                                                                                                                                                                                                                                  | Uptime Robot is all about helping you to keep your websites up                                                                                                                                                                                                                            |
|  <img src="./images/logo-sonarqube.png" width="25">  | [SonarQube](https://sonarqube-jcxjin-tools.pathfinder.gov.bc.ca/about)                                                                                                                                                                                                                                                                                                                   | SonarQube empowers all developers to write cleaner and safer code.                                                                                                                                                                                                                        |
|   <img src="./images/snyk-avatar.png" width="25">    | [Snyk](https://app.snyk.io/org/bc-gov/)                                                                                                                                                                                                                                                                                                                                                  | Automatically find, prioritize and fix vulnerabilities in your open source dependencies throughout your development process.                                                                                                                                                              |
|    <img src="./images/logo-jira.png" width="25">     | [Jira](https://pimsteam.atlassian.net/secure/RapidBoard.jspa?rapidView=33&projectKey=PIMS&view=planning&issueLimit=100)                                                                                                                                                                                                                                                                  | The #1 software development tool used by agile teams                                                                                                                                                                                                                                      |
| <img src="./images/logo-confluence.png" width="25">  | [Confluence](https://pimsteam.atlassian.net/wiki/spaces/PIMS/overview)                                                                                                                                                                                                                                                                                                                   | Confluence is your team workspace where knowledge and collaboration meet to achieve great things.                                                                                                                                                                                         |
|    <img src="./images/logo-miro.png" width="25">     | [Miro](https://miro.com/app/board/o9J_ku8iw90=/)                                                                                                                                                                                                                                                                                                                                         | Scalable, secure, cross-device and enterprise-ready team collaboration whiteboard for distributed teams.                                                                                                                                                                                  |
|    <img src="./images/logo-uxpin.png" width="25">    | [UXPin](https://preview.uxpin.com/bcfcebd6d46b70cc4030fc7ec0b363b72d9d2d99#/pages/126907807/simulate/sitemap)                                                                                                                                                                                                                                                                            | Design tool like no other. Prototypes that feel real, with powers of code components, logic, states and design systems.                                                                                                                                                                   |
|   <img src="./images/logo-github.svg" width="25">    | [GitHub](https://github.com/bcgov/pims)                                                                                                                                                                                                                                                                                                                                                  | Provides hosting for software development version control using Git.                                                                                                                                                                                                                      |
|  <img src="./images/logo-OpenShift.svg" width="25">  | [OpenShift](https://console.pathfinder.gov.bc.ca:8443/console/projects)                                                                                                                                                                                                                                                                                                                  | OpenShift is a family of containerization software developed by Red Hat. Its flagship product is the OpenShift Container Platform—an on-premises platform as a service built around Docker containers orchestrated and managed by Kubernetes on a foundation of Red Hat Enterprise Linux. |
|   <img src="./images/logo-jenkins.svg" width="25">   | [Jenkins](https://jenkins-jcxjin-tools.pathfinder.gov.bc.ca/)                                                                                                                                                                                                                                                                                                                            | The leading open source automation server, Jenkins provides hundreds of plugins to support building, deploying and automating any project.                                                                                                                                                |
|  <img src="./images/logo-keycloak.png" width="25">   | [Keycloak - DEV](https://sso-dev.pathfinder.gov.bc.ca/auth/realms/xz0xtue5/protocol/openid-connect/auth?client_id=security-admin-console&redirect_uri=https%3A%2F%2Fsso-dev.pathfinder.gov.bc.ca%2Fauth%2Fadmin%2Fxz0xtue5%2Fconsole%2F&state=a8bc8e3c-bb40-4dd5-a5a8-2dd74b44df3b&response_mode=fragment&response_type=code&scope=openid&nonce=87068b23-6edd-4654-8625-55a9dc2e7c42)    | Keycloak is an open source software product to allow single sign-on with Identity Management and Access Management aimed at modern applications and services.                                                                                                                             |
|  <img src="./images/logo-keycloak.png" width="25">   | [Keycloak - TEST](https://sso-test.pathfinder.gov.bc.ca/auth/realms/xz0xtue5/protocol/openid-connect/auth?client_id=security-admin-console&redirect_uri=https%3A%2F%2Fsso-test.pathfinder.gov.bc.ca%2Fauth%2Fadmin%2Fxz0xtue5%2Fconsole%2F&state=bb712666-eb33-49ae-825b-bb5da481cb36&response_mode=fragment&response_type=code&scope=openid&nonce=e7a871ad-d8e0-4a40-bf83-9247e87964bf) | Keycloak is an open source software product to allow single sign-on with Identity Management and Access Management aimed at modern applications and services.                                                                                                                             |
|  <img src="./images/logo-keycloak.png" width="25">   | [Keycloak - PROD](https://sso.pathfinder.gov.bc.ca/auth/realms/xz0xtue5/protocol/openid-connect/auth?client_id=security-admin-console&redirect_uri=https%3A%2F%2Fsso.pathfinder.gov.bc.ca%2Fauth%2Fadmin%2Fxz0xtue5%2Fconsole%2F&state=58f4e8fa-626a-48b1-a304-929943a8382b&response_mode=fragment&response_type=code&scope=openid&nonce=87680620-9e91-45fd-8741-a635f96ffa9b)           | Keycloak is an open source software product to allow single sign-on with Identity Management and Access Management aimed at modern applications and services.                                                                                                                             |
|    <img src="./images/prometheus.svg" width="25">    | [Prometheus](https://prometheus.io/)                                                                                                                                                                                                                                                                                                                                                     | Prometheus is an open-source systems monitoring and alerting toolkit.                                                                                                                                                                                                                     |
|     <img src="./images/grafana.svg" width="25">      | [Grafana](https://grafana.com/oss/)                                                                                                                                                                                                                                                                                                                                                      | Grafana allows you to query, visualise, alert on and understand your metrics no matter where they are stored. Create, explore, and share dashboards with your team and foster a data driven culture.                                                                                      |
|  <img src="./images/elasticsearch.svg" width="25">   | [Elasticsearch](https://www.elastic.co/elasticsearch/)                                                                                                                                                                                                                                                                                                                                   | Elasticsearch is a distributed, RESTful search and analytics engine capable of addressing a growing number of use cases. As the heart of the Elastic Stack, it centrally stores your data for lightning fast search, fine‑tuned relevancy, and powerful analytics that scale with ease.   |
|      <img src="./images/kibana.svg" width="25">      | [Kibana](https://www.elastic.co/kibana)                                                                                                                                                                                                                                                                                                                                                  | Kibana is a free and open user interface that lets you visualize your Elasticsearch data and navigate the Elastic Stack. Do anything from tracking query load to understanding the way requests flow through your apps.                                                                   |
