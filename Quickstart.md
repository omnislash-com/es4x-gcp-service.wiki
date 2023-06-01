# Design your services
The very first step consists in knowing what you want to build!

## Determine the different data types
First of all, you need to make a list of all the different data types your system is going to manage.
You can identify all the different data types you need to manage by looking at your client application graphic design or mockup.

## Make the list of the endpoints
An endpoint can be considered as an action to perform on a data type.
Actions can be:
* read an object, 
* list objects, 
* create an object,
* update an object,
* delete the object

And you can obviously add _custom actions_ for your specific needs.

Now that you have your list of data types, you can go over your application design and list of each one of them which actions you will have to do. That will give you the list of the endpoints to create.

For each action you can also list the different parameters required or optional for it.

If you have different client application you need to write down which endpoint will be available to which application (or API). You can also write down the required authentication for each endpoint: is it available to anyone? Only to the data's owner?

Finally you can also think about the events that action can potentially emit, and what kind of pre-processing or post-processing it can perform on the data.

## Define the services
Once you have the list of data types and their actions, you can split them in different services if needed. Each service will be in charge of a list of data types and related endpoints. For each data type, you can also determine what kind of storage you will use to store it.

## Summary
Ultimately you need to build a list of services.

In each service, you have a list of data types.

For each data type, you need to know its fields, where to store it, and the list of actions to perform.

For each action, you need to know the parameters, what does it return, required authentication, which API will it be available from.

# Set up your core project service
Now that you know what you have to build, you can move to the first step of the implementation: create the core project for your services.
This consists in inheriting the core classes for a service into your own. This dependency will be added in each one of your services. You will be able to also add any custom helpers or other processing methods you want to share between services.

To make it easier, we prepared a template for you: [core service template](https://github.com/omnislash-com/es4x-tpl-project-core).

You can go ahead and use this template to create your own library.

# Create your first service

# Create your first API service

# Create your first API client
