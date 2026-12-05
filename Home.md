
# Welcome to the GroupGMosaicCreator wiki!

The application supports two main types of mosaics: solid-block mosaics and picture mosaics. Solid-block mosaics divide the original image into smaller regions and replace each region with its average RGB color. Picture mosaics use a collection of images to recreate the original picture by matching the average colors of the source blocks with images in the palette.

We also implemented additional features that allow users to customize the resulting mosaics, including triangle blocks, zoom controls, black-and-white conversion, and image palette management.

Project Specifications: https://westga.view.usg.edu/d2l/lms/dropbox/user/folder_submit_files.d2l?ou=3593625&db=4969172

## Part 1 — Basic Mosaic Functionality

The following features have been implemented:

Source Image Loading: Users can select and display an image from their computer.

Solid-Block Mosaic Generation: The application divides an image into square blocks and calculates the average RGB values for each block.

Grid Size Selection: Users can specify different grid sizes to control the appearance of the resulting mosaic.

Grid Display: A white grid can be displayed over the original image. Users can turn the grid on and off.

////
Implemented in part 3.
Picture Mosaic Generation: Users can load a folder of images into an image palette. The application compares average RGB values to select images for the mosaic.

Mosaic Type Selection: Users can choose between solid-block and picture mosaics. 
////

Image Saving: Generated mosaics can be saved in supported image formats.

## Part 2 — Additional Functionality

We also implemented the following:

Zoom In and Zoom Out: Users can increase or decrease the magnification of the source and output images.

Scale to Fit: Images can be displayed within their respective viewing areas.

Triangle Mosaics: Solid-block mosaics can be generated using triangles instead of squares. Each square block is divided diagonally, and the triangles are assigned their own average RGB colors.

Triangle Grid Display: The grid displays diagonal lines when triangle blocks are selected.

Black-and-White Conversion: Generated mosaics can be displayed and saved in grayscale.

## Part 3 — Image Palette Functionality

The project also includes functionality for managing the image palette.

Adding individual images to the palette.

Removing images from the palette.

Clearing the palette.

Selecting and deselecting images for use in the mosaic.

An option to distribute image usage across the palette.

An option intended to prevent adjacent duplicate images.

## Team Contributions

### Abdulazeez

My contributions were primarily focused on the solid-block mosaic functionality and additional image customization features.

I worked on implementing the algorithm used to generate solid-block mosaics. This involved reading the pixels of the source image, dividing the image into blocks, calculating the average RGB values within each block, and producing the resulting mosaic.

I also worked on extending this algorithm to support triangle mosaics. The implementation separates each square into two triangles and calculates their average colors independently.

In addition to the mosaic generation logic, I worked on several GUI features:

Implementing zoom in, zoom out, and scale-to-fit functionality.

Implementing the grid overlay for square and triangle mosaics.

Allowing users to toggle grid visibility.

Implementing black-and-white conversion for generated mosaics.

Connecting mosaic generation and image display functionality to the interface.

These features allow users to customize the appearance of their mosaics and compare the generated results with the original image.

### Andrew

Andrew's contributions were the image palette and picture mosaic functionality.

This area of the project included loading collections of images, calculating their average RGB values, and using color comparisons to determine which images should be placed in the resulting picture mosaic.

The image palette functionality also includes:

Loading multiple images from a selected folder.

Adding and removing individual palette images.

Managing image usage and attempting to prevent adjacent duplicate tiles.

This functionality allows the application to create mosaics using actual images rather than only solid colors.

## Example 1 — Solid-Block Mosaic
<img width="122" height="102" alt="Golden Grin_ Jabber’s Gritty Reach" src="https://github.com/user-attachments/assets/817b4fe7-a91b-4b54-be39-ec27aab088c7" />
<img width="122" height="102" alt="jabber" src="https://github.com/user-attachments/assets/cd2d1145-da33-4ed6-b52a-e0de851a90bf" />

## Example 2 — Image Mosaic
<img width="122" height="102" alt="Golden Grin_ Jabber’s Gritty Reach" src="https://github.com/user-attachments/assets/805b1053-7c91-4423-a8c4-827c1c1daf78" />
<img width="50" height="50" alt="144" src="https://github.com/user-attachments/assets/d026665b-51f4-467a-b2e4-e5d339b26196" />
<img width="50" height="50" alt="6" src="https://github.com/user-attachments/assets/8efdc1a5-52f4-4d01-a78c-9f569c73fc69" />
<img width="122" height="102" alt="imagemosaic" src="https://github.com/user-attachments/assets/3bf635f1-cf66-4dff-9912-97db1400a61f" />