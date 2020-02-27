# Overview
Here, you will find tutorials and explanations for using AaronTools' functions, classes, and subroutines pertaining to our object for reading files: <code>FileReader</code>. 

# Creation
A <code>FileReader</code> object can be created by passing the path to a file. To begin, let's import <code>FileReader</code>:
```python
from AaronTools.fileIO import FileReader

fr = FileReader("benzene.log")
```

The file "benzene.log" will be read as a Gaussian output file because of the .log extension. Creating a Geometry from this FileReader is as simple as passing it to <code>Geometry</code>:
```python
from AaronTools.geometry import Geometry

geom = Geometry(fr)
```

If the file has an unexpected extension, we should specify it for AaronTools:

```python
fr = FileReader(("benzene.gout", "log", None))
```
Here, we've replaced the filename with a tuple containing
* the path to the file
* the format AaronTools should read the file as
* the content of the file we've read so far

Because we haven't read anything from the file yet, we specify <code>None</code> in our tuple. The <code>content</code> can also be a string containing the contents of a file of the specified format or a file-like object (''e.g.'' <code>sys.stdin</code>).

Below is a table containing AaronTool's expectations for file extensions:

| file type | extension |
|   :---:   |   :---:   |
|Gaussian input| com |
|Gaussian output| log |
|Orca output | out |
| XYZ | xyz |
| structure data file | sd |

# Getting More Information
<code>FileReader</code> initialization accepts two keywords: <code>get_all</code> and <code> <code>just_geom</code>. 

```python
fr = FileReader("benzene.log", get_all=True, just_geom=False)
```

## Multiple Structures
The <code>get_all</code> keyword tells <code>FileReader</code> to store all the structures it finds while reading the file (''e.g.'' all steps in an optimization or an XYZ trajectory). These structures are stored in the <code>FileReader</code>'s <code>all_geom</code> attribute. This will be a list with one of the items being a list of atoms. Other items in the list are associated that structure (''i.e.'' a comment). With <code>get_all=False</code>, the <code>FileReader</code>'s only structure will be the last one in the file. 

Below is sample code for turning each structure in a filereader into a <code>Geometry</code>:
```python
from AaronTools.atoms import Atom
from AaronTools.geometry import Geometry
from AaronTools.fileIO import FileReader

fr = FileReader('benzene.log', get_all=True)

geom_list = []
for struc in fr.all_geom:
    from item in struc:
        if isinstance(item, list) and all([isinstance(x, Atom) for x in item]):
            geom_list.append(Geometry(item))
```

## Calculation Information
The <code>just_geom</code> keyword controls whether the <code>FileReader</code> grabs more than the file's structure. Additional information will be stored as a dictionary in the <code>FileReader</code>'s <code>other</code> attribute. Below is a list of dictionary keys, what they are, and which of our file parsers can grab them.

|  key  | description | com | log | out | xyz | sd |
| :--- | :--- | :---: | :---: | :---: | :---: | :---: |
| energy | electronic energy | no | DFT, HF, and semi-empirical | yes | no | no |
| frequency | object containing normal mode info. | no | frequency only | frequency only | no | no |
| temperature | temperature | yes | yes | yes | no | no |
| mass | mass of structure in kg | no | yes | frequency only | no | no |
| charge | total charge of structure | yes | yes | yes | no | no |
| multiplicity | multiplicity of electronic state | yes | yes | yes | no | no |
| rotational_symmetry_number | rotational symmetric number (S<sub>n</sub>) | no | frequency only | frequency only | no | no |
| rotational_temperature | rotational constants in K | no | frequency only | frequency only | no | no |
| ZPVE | zero-point energy correction | no | frequency only | frequency only | no | no |
| E_ZPVE | sum of electronic energy and ZPVE | no | frequency only| no | no | no |
| enthalpy | sum of electronic energy and enthalpy | no | frequency only | frequency only | no | no |
| free_energy | sum of electronic energy and free energy correction | no | frequency only | no | no | no |
| hpmodes | whether high-precision vibrational modes were requested | no | yes | no | no | no |
| finished | whether the QM computation has finished without error | no | yes | yes | no | no | no |
| archive | the Gaussian archive section | no | yes | no | no | no |
| gradient | current status of convergence criteria | no | yes | no | no | no |
| error | type of error that caused job to terminate | no | yes | no | no | no |
| error_msg | full error message | no | yes | no | no | no |
| solvent | solvent used | yes | no | no | no | no |
| solvent_model | implicit solvent model | yes | no | no | no | no |
| constraint | frozen bonds | yes | no | no | no | no |
| footer | input file footer | yes | no | no | no | no |

