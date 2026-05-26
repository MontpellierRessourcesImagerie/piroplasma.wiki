# Creating Tiles

1. Open an image in napari. 
1. Open the ``Tiler`` widget from the ``napari-tiler``-plugin. You can either use the menu ``Plugins>Napari Tiler>Tiler`` or press ``ctrl+shift+p``, type ``tiler`` and press enter.

    <div align="center">
    <img width="75%"  alt="tiler" src="https://github.com/user-attachments/assets/6cac165c-87a5-4e35-b470-30b72b3e8c03" />
    <br>   
    <small>
    Fig. 1 &ndash; The napari-tiler plugin.
    </small>
    </div>

1. Enter the tile size and the overlap. Yolo uses a tile size of 640x640 pixels. A multiple of that would be convenient. A tile should at least contain multiple cells completely, so that enough context is present for the network to learn. 
1. Activate the ``Preview``-checkbox to visualize the tiles. **Note**: You might need to zoom into the image to see the grid correctly.
1. The ``mode``-parameter decides what will be done at places where the tiles are partly outside of the image. ``constant`` will add a constant value for the outside pixels to the tile, for example 0. ``drop`` will remove tiles that do not fall entirely into the image.
1. Once you selected the parameters, you can set the input and output folders and run the batch processing. The tiles will be written into the output folder.

# Making Annotations

