# Creating Tiles

1. Open an image in napari. 
1. Open the ``Tiler`` widget from the ``napari-tiler``-plugin. You can either use the menu ``Plugins>Napari Tiler>Tiler`` or press ``ctrl+shift+p``, type ``tiler`` and press enter.

    <div align="center">
    <img width="75%"  alt="tiler" src="https://github.com/user-attachments/assets/6cac165c-87a5-4e35-b470-30b72b3e8c03" />
    <br>   
    <small>
    Fig. 1.1 &ndash; The napari-tiler plugin.
    </small>
    </div>

1. Enter the tile size and the overlap. Yolo uses a tile size of 640x640 pixels. A multiple of that would be convenient. A tile should at least contain multiple cells completely, so that enough context is present for the network to learn. 
1. Activate the ``Preview``-checkbox to visualize the tiles. **Note**: You might need to zoom into the image to see the grid correctly.
1. The ``mode``-parameter decides what will be done at places where the tiles are partly outside of the image. ``constant`` will add a constant value for the outside pixels to the tile, for example 0. ``drop`` will remove tiles that do not fall entirely into the image.
1. Once you selected the parameters, you can set the input and output folders and run the batch processing. The tiles will be written into the output folder.

**Note**: Do not modify the parameters, while ``Preview`` is checked. Uncheck ``Preview``, make your modifications and check ``Preview`` again.

# Making Annotations

1. Open the ``Bbox annotation`` widget of the ``SimpleAnnotate``-plugin. You can either run it from the menu ``Plugins>SimpleAnnotate>Bbox annotation`` or press ``ctrl+shift+p``, type ``bbox`` and hit enter.
1. Press the ``Open Directory``-button and select the folder with the tiles, created as described in the last section. Click on a file in the list to open the image, or use the up and down arrow keys on your keyboard to navigate the tiles.

    <div align="center">
    <img width="75%"  alt="tiler" src="https://github.com/user-attachments/assets/76113167-a9f7-47d3-918d-0e5ac218afca" />
    <br>   
    <small>
    Fig. 2.1 &ndash; The SimpleAnnotate-plugin
    </small>
    </div>

1. Create the classes. Enter the name of the first class and press the ``Add class```-button. Repeat for the second class.
1. Open a tile and select the first class. Make sure that in the layer box on the left, the ``bbox_layer`` is selected. Select the ``rectangle``-tool and draw bounding boxes around cells that are in the first class. Then select the second class and draw bounding boxes around cells of the second class. Save the annotations, before you change the tile. Annotate multiple tiles, until you have reached the number of cells needed for each class.

    <div align="center">
    <img width="75%"  alt="tiler" src="https://github.com/user-attachments/assets/59879056-61c1-4c12-81a8-865898e91871" />
    <br>   
    <small>
    Fig. 2.2 &ndash; Bounding boxes and classification of some cells.
    </small>
    </div>

**Notes**: 

1. If you want to have bounding boxes with a transparent background, click on ``face color`` and set ``Alpha Channel`` to zero.
2. When you click on a class while having a bounding box activated, the class will be attributed to the bounding box. To avoid setting the last bounding box to the wrong class when you change the class, deselect the bounding box, for example by selecting the ``Move``-tool. The keyboard shortcuts are:

    - z: activate the ``Move``-tool
    - r: activate the ``Rectangle``-tool 
3. After drawing a bounding box, you can press ``s``. This will activate the  ``selection tool`` and select the current bounding box. You can move the handles to adjust the sides of the box.

The class and bounding box information will be written into text-files in the input folder.