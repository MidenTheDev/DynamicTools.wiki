# API vs Addons:
Dynamic Tools offers both an API and an Addon system. If all you're trying to do is create new modifiers for your server, the Addon system is the best way to do that. If you are looking to extend the functionality of the plugin or integrate some of its features (like, for example, the custom attributes) into your server, then you need to use the API.

# Adding the API:

## Maven:

## Gradle:

# Creating an Addon:

## Project Setup:
First, create a new, blank, Java Project in your IDE of choice. Then you must add PaperMC and Dynamic Tools to your new java project's dependencies:

### Maven:

### Gradle:

## Example Addon:
You can find a premade Example Addon [HERE](https://github.com/MidenTheDev/DynamicTools-ExampleAddon) that demonstrates the three kinds of Modifiers you can create and how to register them. If your new Addon isn't loading properly or isn't working as intended, check your code against the Example to make sure you didn't leave out any important 
parts.