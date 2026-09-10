## Without git

1. You need to have conda installed on your machine. We recommend the miniconda version.
1. Open a conda prompt.
1. Create a conda environment with python 3.11 installed inside.

    ```conda create -y -n babesia python=3.11```

    and activate the environment:

    ```conda activate babesia```

1. Install napari

    ```pip install napari[all]```

1. Download the source code of the project from the github repository. ON the main page click onto the green button ``code`` and select ``Download Zip``
1. Unzip the archive into a folder of your choice.
1. In the anaconda shell change the current directory to the newly downloaded project folder.
  
    ```|cd D:\my\path\piroplasma-main```

1. Install the code from the local folder with pip

    ```pip install .```

### Update to the latest version of Simple-Annotate (adds colors per class)

1. Download the source code from https://github.com/MontpellierRessourcesImagerie/napari-simpleannotate.
1. Unzip the archive into a folder of your choice.
1. In the anaconda shell change the current directory to the newly downloaded project folder.
1. Install the code from the local folder with pip

    ```pip install .```

## With git

1. Install [git](https://git-scm.com/install/) if you do not already have it.
1. You need to have conda installed on your machine. We recommend the miniconda version.
1. Open a conda prompt.
1. Create a conda environment with python 3.11 installed inside.

    ```conda create -y -n babesia python=3.11```

    and activate the environment:

    ```conda activate babesia```

1. Install napari

    ```pip install napari[all]```

1. Install the plugin via pip:

    ```pip install pip install git+https://github.com/MontpellierRessourcesImagerie/piroplasma.git```

1. Update Simple Annotate via pip:

    ```pip uninstall napari-simpleannotate```

    ```pip install pip install https://github.com/MontpellierRessourcesImagerie/napari-simpleannotate.git```

You can now run napari and you should find the two plugins ``Napari Tiler`` and ``Simple Annotate`` under the ``plugins``-menu
