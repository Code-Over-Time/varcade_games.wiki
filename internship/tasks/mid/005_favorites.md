# Favorites

**Category**: Fullstack Development

**Level:** Mid

## Description

Varcade Games needs a favorites feature.

Players should be able to add / remove favorites from their favorites list. They should also be able to see their favorite games in their home screen (currently they can see 'active' games and 'coming soon' games).

Once again - UI design is up to you here. Think about apps and websites you have used in the past, they have likely had some sort of favorites or bookmark functionality. You can use your favorite apps/sites for inspiration here.

Here is an example of one way you could approach this:

![Screenshot of a sample UI](../img/favourites_sample.png)

I mocked this up using GIMP (like Photoshop, but open source). In this simple example each game would have a grey star beside the title. When you click the star it turns yellow, indicating that this is a favorite game (I just duplicated the Rock, Paper, Scissors for this example - don't be afraid to duplicate things and mock out scenarios like this - just to see how things look).

## Deliverable

* Updated database models to allow for storage of favorites
* Updated game portal API to add, remove and fetch a users favorites
* Updated Varcade Games client UI to display favorites
* Updated Varcade Games client UI to add / remove favorites

## Acceptance Criteria

* A new 'favorites' section on the Varcade Games home screen (similar to active / coming soon sections)
* UI for adding / removing games from favorites

***

## Task Tips!

* You will be representing a ['many to many'](https://docs.djangoproject.com/en/4.1/topics/db/examples/many_to_many/) relationship in your database.
* You will need to add a new field to the existing `Profile` model, which will represent their favorites
