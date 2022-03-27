# Proposal

## A Facebook App w/ Photos and a Ad generating service

### Group 6
_**Harsh Jobanputra**_

_**Khadija Hasta**_

_**Pravesh Jain**_

_**Sankalp Kasle**_

We are proposing an application which would generate advertisements determined from the results obtained from the Google Cloud Vision API. Our interface would essentially have an Upload button for uploading images of a Facebook user. This image would then be stored in the Google Datastore where we would check for the duplication of the image by checking for the URL entries.

We would then pass the unique image to the Google Cloud Vision API for computer vision analysis, where it would determine the various features retrieved from the image such as Objects, Labels, Faces, Landmarks, Text etc.
Next we would develop an additional service which on running would take the keywords of the objects present in the image to generate advertisements relatable to the user. Additionally we would also provide a feature where these ads would be posted on the Instagram/Facebook for the user to save it to his wishlist/saved posts.

For example, a user uploading an image showcasing the Taj Mahal, would be able to view more such travel related posts on his social media which he/she can save.
