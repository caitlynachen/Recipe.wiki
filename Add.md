##**Objective**  
Georecipe allows users to explore/post recipes with respect to their location, allowing people to discover local cuisines and food culture.

##**Audience**  
For anyone looking into making something delicious, specifically, home cooks to share their talent and love for food culture.

##**Experience**
Users are presented with a map that has recipes that were posted at certain locations. Users can browse through the various cultures offered by other users; if they click and expand a certain recipe, they are presented with the ingredients, instructions and a photo of the finished product, country of origin, and the description that the posting user provided. Users can also choose to login and post their own recipes with their own location tag.

##**Technical**  
###External Services
MapKit, Parse, Facebook Login, Bond, Convenience Kit, Core Location
###Screens
Map View, Post View (for browsing users), Post Display View (for posting users), Instructions Table View, Ingredients Table View
###View/View Controllers/Classes
MapViewController, PostViewController, PostDisplayViewController, InstructionsTableViewController, IngredientsTableViewController, InstructionsTableViewCell, IngredientsTableViewCell, Post, PhotoTakingHelper, ParseLoginHelper, ErrorHandling, ImageView, ContainerView inside PostViewController, ContainerView inside PostDisplayViewController, RecipeViewController (to lessen the clutter on the PostViewController)
###Data Models
Users, Post
###MVP Milestones
Week 4: be able to post recipes on maps using MKAnnotation. Make graphics and UI more efficient and aesthetically appealing (image editing, table view press return button, post button, create app icon)  
Week 5: image editing, commenting, liking. increase stability in app, make prettier graphics, assure constraints working properly, test on different types of iPhones. make sure app doesn't crash ever!  
Week 6: ship app to the app store, have family/friends try it out, make feedback forms and collect data  
Week 7: take collected data and apply changes  
Week 8: create a great pitch and practice for demo day!  


