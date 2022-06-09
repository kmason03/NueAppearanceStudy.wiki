Welcome to the NueAppearanceStudy wiki! Go to [quick start](https://github.com/kmason03/NueAppearanceStudy/wiki/Quick-Start) for the outline of the code pieces. 

**Installing this repository**

Generally, this repo just uses python scripts and jupyter notebooks. So nothing needs to build, you just want to make sure you have all the packages. 

To run the notebooks in this repository I use the lnstrex.mit.edu machine. Many of the lab computers have the packages already installed. One could also use their personal computer. These also have varying degrees of importance depending on which plots you are trying to make. ROOT and matplotlib are critical.

Needed packages (continuing to update as I go through everything):
* matplotlib
* pickle
* pandas
* numpy
* math 
* scipy
* textwrap
* seaborn
* mpl_toolkits
* ROOT
* sklearn
* xgboost
* scikit-learn (two different versions: 0.19.0 for 1e1p selection BDT, 0.24.2 for everything else)

The first step (if using a lab computer) is to ssh properly. We need a flag to be able to view jupyter notebooks. (I use 8004, just choose a node that is available). Note I have not been able to get this to work on the Tufts cluster. In theory, one could change the notebooks into python scripts and run those on the cluster if you prefer.

```
ssh  -L 127.0.0.1:800X:localhost:800X <username>@<computer address>
cd <workdir>
```

Next setup ROOT  (this path is trex, you will need to find your equivalent if on a different machine) You also want to make sure its the py3 version
```
source /usr/local/root/6.16.00_py3/bin/thisroot.sh
```

If its your first time, pull the repository
``` 
git pull https://github.com/kmason03/NueAppearanceStudy.git
cd NueAppearanceStudy
```

Many of my notebooks use txt files that are the outputs of my SBNfit studies. I am saving all of mine in: `\cluster\tufts\wongjiradlabnu\gen1_oscanalysis\SBNfitoutputs\.` if you don't need to rerun a study. Copy them to your working directory.

Now launch jupyter notebook. Once you run this command, an address for you to copy and paste into your browser will be given.
```
jupyter notebook --port=800X
```

I've made a notebook that just allows you to test all the inputs: ImportTest.ipynb. Make sure it runs without errors, then you should be good to go.



