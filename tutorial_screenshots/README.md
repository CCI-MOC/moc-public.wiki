## Organization of the image 
Images are organized in folders by OpenStack release. 
Some of the oldest images may still be links in the format <img src="<some imgur url>">.  These images should be updated.
    

## Deciding which images to update
Each time a new OpenStack release is deployed in Kaizen, check through the images.  Only update images where the screen is substantially different.
Examples:
1. From Kilo to Liberty, the login page looks almost exactly the same, but the blue button text changed from "Sign In" to "Connect".  Our users are smart enough to figure this out, no need to update this image.
2. From Kilo to Liberty, the network diagrams on the Network Topology page look very different. These images need to be updated.

## How to update the images
1. Create a brand new project called 'tutorial' and add your user to it with the role _member_.  It's important to be _member_ on the project, otherwise the screenshots will show admin-only options, which would be confusing to the end users.
2. Log out and back in so the project is available to you, and switch to the project.
3. Follow every step in the tutorial. As you reach each new screen, check whether a new screenshot is required, and take one if yes.
4. This is also a good time to notice whether any of the tutorial text is out of date, and update that.  
5. Crop and appropriately resize your screenshot images (see Criteria for images below)
6. Create a folder for the openstack release under tutorial_screenshots if one doesnt exist already
7. Add the image to the subdirectory you just made (or found). Give the image file the same name as the old one.
8. Update the image source path of the image.  For example, `tutorial_screenshots/kilo/network_topology_01.png` would become `tutorial_screenshots/libety/network_topology_01.png`. Make sure to do this for every reference to the image - some are referenced on multiple pages. Grep is a good tool to find all the references.
9. Push all your changes to github.
10. Check through the tutorial again with your browser to make sure your new images appear, and that all images load properly.
11. If you are done with the updates, delete all the project's resources and then delete the project.

## Criteria for images
1. No admin-only stuff should be visible.  Do the tutorial from a brand new project, on which you have the _member_ role but not the admin role.
2. Try to be consistent with the information already in the tutorial - give things like networks, public keys, etc. the same name as they have in the old photos. If you can't, consider updating more photos.
3. Images should match what is described in the surrounding text. If the text is incorrect, update it.
4. Resize the images.  Images of the full screen should be about 900 pixels wide.  Images of smaller popups can be about 575 pixels wide.
5. Make sure they are easy to see once on the wiki page.  You may need to make your browser window as narrow as you can without obscuring anything, in order to make the text appear large enough in the screenshot. It's a good idea to do just one screenshot, add it to the wiki, and make sure it looks OK before you continue.
