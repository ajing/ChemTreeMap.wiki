We have tested the following instruction on Ubuntu 14.04

Here is the list of dependencies and installation guide.

## RDKit
Please follow the instruction on RDKit page <http://www.rdkit.org/docs/Install.html>.

## ETE2
The pypi way <https://pypi.python.org/pypi/ete2>.

## GraphViz
### Install GTS 
GTS <http://gts.sourceforge.net/> is critical for sfdp to render nice graph.
GTS can be built from source. It depends on glib, which can be install in Ubuntu by

    $ sudo apt-get install libglib2.0-dev

### Install Graphviz
This link <http://www.graphviz.org/doc/build.html> shows how to install GraphViz from source, this is the easy way to enable sfdp.

## Install ChemTree
    $ git clone https://github.com/ajing/ChemTree.git
    $ cd ChemTree/frontend
    $ python setup.py install