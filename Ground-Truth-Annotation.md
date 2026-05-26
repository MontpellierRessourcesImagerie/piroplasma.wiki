1. Open an image in napari. 
1. Open the ``Tiler`` widget from the ``napari-tiler``-plugin. You can either use the menu ``Plugins>Napari Tiler>Tiler`` or press ``ctrl+shift+p``, type ``tiler`` and press enter.

    <div align="center">
    <img width="75%"  alt="tiler" src="https://github.com/user-attachments/assets/6cac165c-87a5-4e35-b470-30b72b3e8c03" />
    <br>   
    <small>
    Fig. 1 &ndash; The napari-tiler plugin.
    </small>
    </div>

1. Enter the tile size and the overlap. Yolo uses a tile size of 640x640 pixels. A multiple of that would be convenient. A tile should at least contain multiple cells completly 