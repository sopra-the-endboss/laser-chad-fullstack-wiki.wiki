This is the wiki for the group LaserChad in the course 2024 Advanced Software Engineering. 

# What the project is about
The original LaserChads Ecommerce platform is a all-purpose Ecommerce store with a strong focus on electronic products and consumer electronics.
Anybody can sign up as a buyer and/or seller and offer any products they want to in his or her shop.
The focus is the easy of use, where only a few clicks enable anybody to sign up and post available products. The platform features a search function, category filters, comments for products as well as a simple checkout mechanism.  
Whether you want to sell or buy electornics, the LaserChads platform's got your back!



# Description of the high level architecture
The project consists of a frontend and a backend component. The backend infrastructure follows a strict microservice oriented architecture, using localstack to emulate AWS services. This architecture guarantees a strong availabilty and scalability of the backend. The usage of the localstack services makes it possible to run the project on actual AWS cloud services with ease.  

![Highlevel Architecture](https://github.com/sopra-the-endboss/laser-chad-fullstack/blob/main/ASE%20Architecture%20Diagram-Architecture%20Overview_1.drawio.svg)



# How to run it
For a detailed explanation on how to deploy the application, please refer to the [README of the main repo](https://github.com/sopra-the-endboss/laser-chad-fullstack/tree/main).  
There the full workflow and the deployment order is explained in detail.

# CI/CD
The project uses Github Actions for all CI/CD related tasks. There are two basic Actions that are triggered on push on `main`.
1. Pushing pre-built images to the harbor
2. Testing and Code Quality

## Repository images to harbor
In order to facilitate the deployment of the application, each push on `main` triggers the CICD pipeline to build the images and push them to the harbor. Refer to the [README](https://github.com/sopra-the-endboss/laser-chad-fullstack/blob/main/README.md) for a description of the tag and where to locate the images on the harbor.  
The goal of this integration is to enable the deployment via a pull from the harbor instead of building the images yourself. By simply pulling and starting the containers the deployment should be straightforward.

## Testing and Code Quality
For the tracking of the code quality, Qodana is used (https://www.jetbrains.com/de-de/qodana/). The Qodana cloud service enables for each push on `main` to scan the repository and create an automatic report regarding the code quality and possible vulnearbilities and bugs in the source code. Each Action run generates a new report which can be looked at [here](https://qodana.cloud/organizations/p4EKM).

# Backend microservices with API documentation
For a full API documentation [refer to the API documentation page](https://github.com/sopra-the-endboss/laser-chad-fullstack-wiki/wiki/Microservices-API-documentation)
The microservices containers merely serve to deploy the lambda functions at start-up time. After this they are terminated. The actual microservice functionality of the application comes from the lambda functions, which have the ability to scale individually and automatically. Originally we intnded to create a separate microservice container to deploy related groups of lambda functions to also create some encapsulation in the deploy process, but for performance reasons when running the application locally, we bundled the deployment of many lambda functions into the product-microservice container.

## Setup of the API Gateway
Refer to the [README](https://github.com/sopra-the-endboss/laser-chad-fullstack/blob/main/README.md) for an in-depth description of the deployment order. All backend microservices use some common infrastructure, namely the API Gateway and the lambda function to handle the OPTIONS methods. Upon deployment, this is the order in which those services are created:
1. The API Gateway is created
2. A separate service broadcasts the URL of the created API Gateway to the frontend
3. A lambda function which returns CORS headers is created and can be used for route integrations
4. A new microservice can now use the resources from step 1 to 3 to deploy its own routes and lambda functions

![API Gateway deployment order](https://github.com/sopra-the-endboss/laser-chad-fullstack/blob/main/backend/setup_deployment_apig.drawio.svg)





# Organization and project structure
## Kanban Board
To organize our team we created the organization [sopra-the-endboss](https://github.com/sopra-the-endboss). There we have our repositories, the [main repository](https://github.com/sopra-the-endboss/laser-chad-fullstack) and the [wiki repository](https://github.com/sopra-the-endboss/laser-chad-fullstack-wiki).  
We created issues in the main repository, according to our Envisioning document. Furthermore, we created a [Kanban board](https://github.com/orgs/sopra-the-endboss/projects/1) where we organized our work into the 3-week sprints. In weekly meetings and more frequent stand-ups, we keept the other teammembers up to date with our tasks and progress.

## Branching regime
Since we organized all our work around the issues, we followed the strategy to create a new branch for each separate issue. This allowed us to keep branches small which minimized merge conflicts and allowed a smooth collaboration. Whenever neccesary, we worked together on issues and branches that overlapped.  
Whenever a feature or issue was developed to our satisfaction, we merged it into main where it had to pass all the CICD checks.




# Known limitations and further work

## Known limitations
- Upon the first loading of the application, sometimes the fetch of the products from the backend fails, which leads to a need to refresh the page.
- The lambda hander services started by the localstack containers take some time when used for the first time. This startup of the container leads to up to 20 seconds loading on the first usage of the website. This is due to the localstack setup and could surely be circumvented with real AWS services.
- Sometimes when using a category or product search filter in the navigation bar, the view will not refresh when clicking the "Overview" tab. Then a click on the serach icon in the top right removes the filter.

## Further work
- Support image upload by including S3 Storage. This feature is currently limited due to the focus on localstack development instead of the real AWS services.
- A user can comment on any product, not only the ones he has bought.
- The shopping cart could be further imporved to support multiple devices. It should be synchronized on each add or remove so that other deviced will be updated with the most current shopping cart in real time.


