# Introduction:
## Project Description:
This project aims to facilitate the collaboration between startups and investors, providing a platform for them to discover and connect with each other. It serves as a business-to-business solution, enabling the exchange of information between startups and potential investors.

## Architecture:
Overview of Django Backend:
* The Django backend serves as the core of the project, leveraging the powerful features of the Django web framework to build a robust and scalable solution. The architecture is designed with a focus on flexibility, security, and seamless communication with the frontend.

## Custom Administrative Panel:
* A custom administrative panel has been implemented to enhance user management and content approval processes. This custom solution goes beyond the standard Django admin interface, providing tailored functionalities for approving users and content seamlessly.

## User Approval Workflow:
* The custom administrative panel plays a crucial role in the user approval workflow. It allows administrators to efficiently review and approve startup and investor profiles, ensuring the quality and reliability of the information presented on the platform.

## Content Approval Workflow:
* In addition to user profiles, the custom administrative panel manages the approval of content. This includes various types of information, such as startup details and investment opportunities. The panel streamlines the content approval process, allowing for quick and accurate validation.

## RESTful API for Frontend Communication:
* The backend communicates with the frontend through a RESTful API, powered by the Django REST Framework. This API facilitates the seamless transfer of information between the backend and the frontend, enabling dynamic and real-time updates.

## API Endpoints:
* The API exposes well-defined endpoints that cater to various functionalities, including user authentication, startup profiles, investor profiles, and content retrieval. Each endpoint follows RESTful principles, providing a standardized and intuitive interface.

##  Data Serialization:
* Django REST Framework handles data serialization, ensuring that data is transformed into a format suitable for consumption by the frontend. This includes serialization of user profiles, startup details, and other relevant information.

## Authentication and Authorization:
*The API employs authentication and authorization mechanisms to secure the endpoints. Token-based authentication, for example, is implemented to verify user identities and control access to sensitive information.

## Scalability and Flexibility:
* The chosen architecture is designed to be scalable, allowing the platform to handle increasing user and content volumes. The modular structure of Django and the RESTful API support flexibility, making it easier to adapt to future changes and feature enhancements.

# Documentation for Developers:
* Detailed documentation is provided for developers to understand the available API endpoints, request/response formats, and authentication mechanisms. This empowers frontend developers to seamlessly integrate the backend services into the user interface.

## Django App Structure:
### Small tree
* ├── README.md
* ├── LICENSE
* ├── requirements.txt
* ├── docker-compose.yml
* ├── Dockerfile
* ├── .env
* ├── sample.env
* ├── manage.py
* ├── administration => Custom Admin Panel
* ├── authentication => api interface
* ├── forum-sandbox => Project settings
* ├── profiles => api interface
* ├── media => Location of Graphic Content for Frontend
* │   ├── image 
* │   ├── logo
* ├──templates => Templates for Custom Administrative Section (HTML)
* │── static => Admin panel CSS styles

## Database:
* The project uses a relational database, PostgreSQL. Authentication data for operation is specified in the environment files.
* Specify that the project uses PostgreSQL as its database and list relevant packages:
    psycopg2 and psycopg2-binary for PostgreSQL interaction.
### Database variables are specified in the file settings.py => PG_DB / PG_USER / PG_PASSWORD / DB_HOST / DB_PORT
**Example of file .enf and sample.env filling **
* PG_DB= forum 
* PG_USER= postgres
* PG_PASSWORD= postgres
* DB_HOST= localhost
* DB_PORT= 5432
 
### Database schema diagram
![db_forum_sandbox](https://github.com/ita-social-projects/Forum-Sandbox/assets/123646984/6a84a3e0-fad2-41ed-80f0-4f4d236d61a4)


