###Packing/unpacking models

All the information that defines a predictive model, together with the training/test sets
and generated parameters are stored inside the *data* folder, so a few utility additional
scripts are provided to ease cleaning, backing up, and restoring its contents.

* Cleaning data: Use *clean.py* script to remove any generated files in *data* and restore it
to its original state:

```bash
python clean.py
```

* Packing data: The data folder can be packed into a zip file inside the *store* folder 
with the *pack.py* script:

```bash
python pack.py [name of zip file]
```

* Unpacking data: A zip file generated with pack can be restored into the *data* folder 
using *unpack.py*. All previous files in *data* are removed:

```bash
python unpack.py [name of zip file]
```
