## Requirements

To do a complete build of ConceptNet, you will need:

* **Python 3.3** or later
** While the ConceptNet code will run on Python 2.7, we don't recommend using it to build ConceptNet. ConceptNet makes very heavy use of Unicode, which is both more optimized and more correct in Python 3. On Python 2.7, you'll get slightly different data, and you'll get it slower.
* **NLTK** 3.0a or later (see "Setting up your environment" below)
* **Standard UNIX command-line tools**, including `make`, `curl`, `rsync`, `sed`, `sort`, `uniq`, and `cut`
* 40 GB of free disk space
* At least 10 GB of available RAM, if you are going to run the `build_assoc` step

We build ConceptNet on the GNU versions of the command-line tools. Most of them have a separate BSD version for non-GNU systems, such as Mac OS. We don't frequently build on the BSD versions, but we're not trying to do anything non-portable, so let us know about any bugs or discrepancies.

We don't recommend trying to build ConceptNet on Windows, but if you accomplish it, let us know what you did.

## Setting up your environment

### Making a Python 3 environment
We recommend building ConceptNet in a Python virtualenv, so that its dependencies are easy to keep track of. Fortunately, this is easy in Python 3.4.

* Make a virtualenv if you don't have one already:

```sh
pyvenv-3.4 conceptnet-env
```

* Activate the environment, which will make `python` refer to this Python 3.4 environment:

```sh
source conceptnet-env/bin/activate
```

### Installing NLTK 3
NLTK 3 is still in alpha and hasn't been released on the Python Package Index, but it works well enough for building ConceptNet.

* Download the latest .tar.gz from http://www.nltk.org/nltk3-alpha/.
* Extract it:

```sh
tar xvf nltk-3.0*.tar.gz
```

* With your virtual environment activated, enter that directory and install NLTK:

```sh
cd nltk-3.0*
python setup.py install
cd ..
```
### Installing the ConceptNet code

* Get the ConceptNet Python code from [PyPI](https://pypi.python.org/pypi/ConceptNet) or [GitHub](https://github.com/commonsense/conceptnet5/).
* Install it in "development mode" in your virtual environment. Assuming you've extracted it into a directory called `conceptnet5`:

```sh
cd conceptnet5
python setup.py develop
```

## The build process

### Setting up

Everything from here on is going to happen inside the `data/` directory.

```sh
cd data
```

If you want to be running this on some other disk, now is the time to set that up. For example, I do most of my development on an SSD, but building ConceptNet on an SSD would use up some expensive disk space and also put wear on the drive. So the first thing I do is move the entire `data/` directory onto an external, traditional hard disk.

We're going to build ConceptNet by running commands from the `Makefile` found here.

Although Makefiles are traditionally used for C code, they don't require any particular programming language. This Makefile manages the steps of building ConceptNet, via Python code and shell scripts.

The advantage of using Make is that it keeps track of dependencies, so that you can skip rebuilding data files that don't need to be rebuilt, and that it can run build steps in parallel.

The first thing you will need is the raw data from the resources that ConceptNet is built from. This will be over 9 gigabytes of data in total.

```sh
make download
```

### The main build step

Now you're ready to run the main build step. Simply run:

```sh
make -j8
```

The `-j8` option tells it to run 8 processes in parallel. A higher or lower number might be better for your machine.

This parallelism is really valuable. It's like "map-reduce" but it's been possible for decades, and it doesn't require networked servers. It cuts down the build time from about a day to a few hours.

### Building the assoc-space
