* Login to Firebase database where the data is fetched from
* Generate image marker and 3D arrows from database data
* Verify compass accuracy
* Start the AR app once the compass accuracy is high enough to track the user correctly on the minimap
* Initial positioning relative to recognized image marker
* Offer to rescan the image marker to improve positioning
* The user should be able to choose a destination after an image marker was recognized
* The user should also be able to change his destination during the navigation
* A 3D arrow should appear at the destination
* Blue arrows should indicate the direction towards the destination (this doesn't alway work well)
* The camera's position is sent to react components (i.e. to display the distance from the current destination)