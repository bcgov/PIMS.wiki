
<img src="https://user-images.githubusercontent.com/16313579/227005328-ed5a615e-1d73-4669-86b1-7cbe971b1f4e.png">

## Table of Contents

[Pipelines](#pipelines)
- [DEV Pipeline](#dev-pipeline)
- [TEST Pipeline](#test-pipeline)
- [PROD Pipeline](#prod-pipeline)

[Builds](#builds)
- [Builds Configs](#build-configs)
- [Image Streams - Including tagging images](#image-streams)

## Pipelines

<img width="30%" src="https://user-images.githubusercontent.com/16313579/227033644-eb6a2ead-2c79-4b3e-86c2-5277bb46f9f3.PNG">

### DEV Pipeline

`pims-pipeline` 
- Builds and deploys to `DEV`.
- Automatically triggered when merging to `dev` branch.

### TEST Pipeline

`master-pipeline` 
- Builds and deploys to `TEST`.
- Manually triggered by selecting the pipeline, clicking `Actions` > `Start`, and then specifying an image tag such as `v02.03.12`.
- To know what image tag to use, follow these steps:
  - Go to `Builds` > `Image Streams`, find and click on `pims-app` or `pims-api`.
  - Scroll to the bottom of the `Tags` section.
  - Under `Name` column (1st column on left), you should see the final entry looks something like `pims-app:v02.03.12`.
  - The image tag to use when running the pipeline should be above this version number such as `v02.03.13`.
  - Use semantic versioning:
    - Major overhall to the application: `v03.00.00`
    - Minor but significant changes to the application: `v02.04.00`
    - Patch or minor changes to the application: `v02.03.13`


### PROD Pipeline

`deploy` 
- Deploys to `PROD`.
- Manually triggered by selecting the pipeline, clicking `Actions` > `Start`, and then specifying an image tag such as `v02.03.12`.
- To know what image tag to use, follow these steps:
  - Go to `Builds` > `Image Streams`, find and click on `pims-app` or `pims-api`.
  - Scroll to the bottom of the `Tags` section.
  - Under `Name` column (1st column on left), you should see the final entry looks something like `pims-app:v02.03.12`.
  - Use this image tag, example: `v02.03.12`.

## Builds

<img width="30%" src="https://user-images.githubusercontent.com/16313579/227036417-85fd7f97-5e06-4397-b563-ca199e81f0ee.PNG">

### Build Configs

`pims-app-base.dev` :
- Specifies the source image for building the DEV app.
- Outputs to `pims-app-base:latest` image.

`pims-app.dev` :
- Builds nginx runtime based on `pims-app-base:latest` image.
- Outputs to `pims-app:latest` image.

`pims-app-base.master` :
- Specifies the source image for building the TEST app.
- Outputs to `pims-app-base:latest` image.

`pims-app.master` :
- Builds nginx runtime based on `pims-app-base:latest` image.
- Outputs to `pims-app:latest` image.

`pims-api.dev` :
- Specifies Dockerfile with image for building DEV api.

`pims-api.master` :
- Specifies Dockerfile with image for building TEST api.

`pims-database.dev` :
- Specifies Dockerfile with image for building DEV database.

`pims-database.master` :
- Specifies Dockerfile with image for building TEST database.

### Image Streams

**Tagging Images**:
- In OpenShift, copy login command from the account dropdown in the top right corner of the dashboard.
- In a terminal with oc CLI tool installed, paste and run the login command.
- Make sure you are in the tools namespace by executing `oc project 354028-tools`.
- Tag an image using `oc tag <image> <imagestream>:<tag>`
  - Where `<image>` is the image and tag you want to use, such as a Docker image,  
    and `<imagestream>:<tag>` corresponds with an image in the `Builds` > `ImageStreams` section of OpenShift.
  - Example: `oc tag mcr.microsoft.com/mssql/server:2022-latest mssql-rhel-server:2022`.

`redhat-nodejs` :
- NodeJS image from RedHat for building the frontend app.
- Has tags `dev`, `test`, and `latest`.


