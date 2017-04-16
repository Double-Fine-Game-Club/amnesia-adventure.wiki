# Naming conventions

## Models and materials
~~Model files should be named model_contributor.ext when exporting.~~

~~Also rename any materials in use with the same convention before exporting, when importing the model file into unity, it will create materials that match the name from the model file.~~

Variant folders should to be named variant-contributor, and the model name needs to match the base variant naming exactly for unity to load the variant files. Uncertain if this applies to materials as well, as long as the base mesh is found by unity.