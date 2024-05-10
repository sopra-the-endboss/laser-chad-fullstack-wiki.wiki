This is the wiki for the group LaserChad in the course 2024 Advanced Software Engineering. 

# What the project is about
The original LaserChads Ecommerce platform is a all-purpose Ecommerce store with a strong focus on electronic products and consumer electronics.
Anybody can sign up as a buyer and/or seller and offer any products they want to in his or her shop.
The focus is the easy of use, where only a few clicks enable anybody to sign up and post available products. The platform features a search function, category filters, comments for products as well as 

# Description of the high level architecture

# How to run it
Refer to the README of the root
## Explain the deployment
## Manual deployment

# CI/CD
## Repository images to harbor
## Testing and Code Quality

# Backend microservices with API documentation
## Setup (APIG)
## Diagram which microservice is located/hosted in which container
## API documentation
[Refer to the API documentation page](https://github.com/sopra-the-endboss/laser-chad-fullstack-wiki/wiki/Microservices-API-documentation)

# Organization and project structure
## Kanban Board
link to board, explain how we organized the sprints and the issues
## Branching regime
explain how we organized the issues with linked branches, e.g. one branch per issue 

# Known limitations and further work
## Known limitations
- Upon the first loading of the application, sometimes the fetch of the products from the backend fails, which leads to a need to refresh the page.
- The lambda hander services started by the localstack containers take some time when used for the first time. This startup of the container leads to up to 20 seconds loading on the first usage of the website. This is due to the localstack setup and could surely be circumvented with real AWS services.
- Sometimes when using a category or product search filter in the navigation bar, the view will not refresh when clicking the "Overview" tab. Then a click on the serach icon in the top right removes the filter.

## Further work
- Support image upload by including S3 Storage. This feature is currently limited due to the focus on localstack development instead of the real AWS services.
- A user can comment on any product, not only the ones he has bought.


