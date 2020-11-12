Welcome to the fullstackers-web wiki!

# Overview

This guide is to help you get started integrating with our API. More information about the product can be found here - What Is CustomsPro?.

The API supports both JSON and XML formats. Just be sure to specify the appropriate Content-Type with your requests.

Swagger documentation can be found here - https://roroclearances.co.uk/swagger/index.html. You will need to check there to find root node names if you plan to use XML.

Additional global values, used by the software, such as countries, ports, and routes can be found here - CustomsPro Additional Information.

# Authentication
Authentication to the API is done using a bearer token. (HTTP Header - `Authorization: Bearer <token>`).
This can be retrieved by making a POST request to the API endpoint `/api/v1/gettoken` with your username and password.
