# Papyrus tiles for PHYLLO, set d

The papyrus of the flat Herculaneum blocks of [PHYLLO](https://github.com/AndreasHad04/herculaneum-stacks) at the full resolution of the scan, one pixel for every voxel. The page <https://andreashad04.github.io/herculaneum-stacks/> loads these files when you zoom in.

Every pixel is read from the scan on the released mesh, as the mean of three depths (one voxel under the surface, on it, one voxel over it). Mesh node (row, column) of a layer is pixel (8 row, 8 column) of that layer.

| folder | block | layers | papyrus | voxel |
|---|---|---|---|---|
| PHerc1592p | PHerc. 1592p | 107 | 2794 cm2 | 8.139 um |

Inside a folder are the two finest levels of a deep zoom picture of the whole block, tiles of 512 pixels named `level/column_row.webp`. `fine.json` holds the size of the picture and says which tiles exist (one bit each, row by row). The coarser levels, the place of every layer in the picture (`turns.json`) and the ink lie with the page.

Scans: Vesuvius Challenge and EduceLab, [CC BY-NC 4.0](https://creativecommons.org/licenses/by-nc/4.0/). The pictures are made from them and carry the same licence.
