# Design your services
The very first step consists in knowing what you want to build!

You can follow these steps to figure it out:
1. Determine the different **data types**: you can identify all the different data types you need to manage by looking at your client application graphic design or mockup.

2. Make the list of the **endpoints**: in the end you just need to only create the endpoints required by your client application. Look at the different screens of the client and determine for each one of them what endpoints it will have to call. While you are doing that, make sure to also list the different parameters for each endpoints. You need to make sure to design the endpoints the RESTful way: GET to read an object, LIST to get a list of objects, PUT to update an object, DEL to delete the object. An endpoint should also be linked to one main data type. If you have different client application you need to write down which endpoint will be available to which application (or API). You can also write down the required authentication for each endpoint: is it available to anyone? Only to the data's owner?

3. Define the **services**: once you have the list of data types and endpoints, you can split them in different services if needed. Each service will be in charge of a list of data types and related endpoints. For each service, you can also determine what kind of storage you will use to store the data.


# Set up your core project service

# Create your first service

# Create your first API service

# Create your first API client
