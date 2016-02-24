The following instruction has been tested on Ubuntu 14.04

Below a number of installation recipe for building from source code.

# Prerequisites (Dependencies)
The full ChemTreeMap installation needs RDKit, ETE2, and GraphViz.
## RDKit
RDKit is an Open source toolkit for cheminformatics.

A number of installation recipes are presented on RDKit installation page <http://www.rdkit.org/docs/Install.html>.

For Ubuntu system, RDKit is available via the Ubuntu repositories. To install:

    $ sudo apt-get install python-rdkit librdkit1 rdkit-data

## ETE2
The ETE2 toolkits are Python library that assists in the analysis, manipulation and visualization of (phylogenetic) trees.

A number of ways to install ETE2 are shown here <http://etetoolkit.org/download/>.

The pypi way <https://pypi.python.org/pypi/ete2> is:

    $ pip install --upgrade ete2

Or using easy_install:

    $ sudo easy_install -U ete2

## GraphViz


### Install GTS 
GTS <http://gts.sourceforge.net/> is critical for sfdp to render nice graph.
GTS can be built from source. It depends on glib, which can be install in Ubuntu by

    $ sudo apt-get install libglib2.0-dev

### Install Graphviz
This link <http://www.graphviz.org/doc/build.html> shows how to install GraphViz from source, this is the easy way to enable sfdp.

## Install ChemTree
    $ git clone https://github.com/ajing/ChemTree.git
    $ cd ChemTree/backend
    $ python setup.py install

After installation, examples can be run by:
    $ cd treebuild/examples
    $ python examples.py