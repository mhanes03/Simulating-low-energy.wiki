# Python plotting functions

These functions were developed using numpy arrays to load in each of the variables. For the energy plots the function below was used to calculate the energy. For the histograms if you want a step instead of a bar you can change the histtype variable to 'step'. 

```python

def energy(Px, Py, Pz):
    E = (Px**2 + Py**2 + Pz**2)/(2*105.66)
    return E

```

## Packages needed 

```python

import numpy as np 
import matplotlib.pyplot as plt
from matplotlib import colormaps

```

## 2D histogram energy versus time

Below creates the plot shown below, which is the 2D histogram of the energy and time of the muons in the gas cell

<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/a46a528b-5021-4734-a2ce-13843199f40b" />

```python

def twod_histogram(time, energy, no_of_bins, title, save_as):
    xmin = np.log10((time).min())
    xmax = np.log10((time).max())
    ymin = np.log10((energy*1e6).min())
    ymax = np.log10((energy*1e6).max())
    
    ybins = np.logspace(ymin, ymax, no_of_bins)
    xbins = np.logspace(xmin, xmax, no_of_bins)
    
    counts, _, _ = np.histogram2d(time, energy*1e6, bins=(xbins, ybins))

    plt.xticks(fontsize=14)
    plt.yticks(fontsize=14)
    
    plt.pcolormesh(xbins, ybins, counts,cmap=plt.cm.jet)
    plt.colorbar()
    plt.xlabel("Time (ns)", fontsize=14)
    plt.ylabel("Energy (eV)", fontsize=14)
    plt.title(title)
    plt.yscale("log")
    plt.xscale("log")
    plt.savefig(save_as)
    plt.show()

```

## Energy distribution 
<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/6cdca669-66bf-46e4-974b-0e5177eb65ba" />

```python
def energy_distr(energy, no_of_bins, title, save_as):
    vmin = np.log10((energy*1e6).min())
    vmax = np.log10((energy*1e6).max())
    bins = np.logspace(vmin, vmax, no_of_bins)

    fig = plt.figure()
    ax = fig.add_subplot(111)

    res_tuple = ax.hist(energy*1e6,
                     bins=bins,
                     histtype='bar',
                     alpha=1, color='hotpink')
    
    ax.set_xscale("log")
    
    ax.set_title(title)
    ax.set_xlabel("Energy (eV)", fontsize=14)
    ax.set_ylabel("Counts", fontsize=14)
    plt.xticks(fontsize=14)
    plt.yticks(fontsize=14)
    plt.savefig(save_as)
    plt.show()
    
```
### Comparison plots 
<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/6a3292c2-dca1-4651-914a-194bed016736" />


```python

def energy_distr_step_comp(energy_one, energy_two, no_of_bins, title, save_as, title_one, title_two):
    vmin = np.log10((energy_one*1e6).min())
    vmax = np.log10((energy_one*1e6).max())
    bins = np.logspace(vmin, vmax, no_of_bins)
    fig = plt.figure()
    ax = fig.add_subplot(111)

    ax.hist(energy_one*1e6,
                     bins=bins,
                     histtype='step',
                     alpha=1, color='green', label=title_one, linewidth=2, linestyle='dashed')

    vmin = np.log10((energy_two*1e6).min())
    vmax = np.log10((energy_two*1e6).max())
    bins = np.logspace(vmin, vmax, no_of_bins)

    ax.hist(energy_two*1e6,
                     bins=bins,
                     histtype='step',
                     alpha=1, color='blue', label=title_two, linewidth=3, linestyle='dotted')
    
    
    ax.set_xscale("log")
    
    ax.set_title(title)
    ax.set_xlabel("Energy (eV)", fontsize=14)
    ax.set_ylabel("Counts", fontsize=14)

    plt.xticks(fontsize=14)
    plt.yticks(fontsize=14)
    plt.legend(fontsize=14)
    plt.savefig(save_as)
    plt.show()


```
## Time distribution 

<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/2a27a116-29a1-4a3c-9d16-581c3ced2203" />

```python

def time_distr(time, no_of_bins, title, save_as):
    vmin = np.log10((time).min())
    vmax = np.log10((time).max())
    bins = np.logspace(vmin, vmax, no_of_bins)

    fig = plt.figure()
    ax = fig.add_subplot(111)

    res_tuple = ax.hist(time,
                     bins=bins,
                     histtype='bar',
                     alpha=1, color='cornflowerblue')
    
    ax.set_xscale("log")
    
    ax.set_title(title)
    ax.set_xlabel("Time (ns)")
    ax.set_ylabel("Counts")
    plt.savefig(save_as)
    plt.show()

```
### Comparison plots 
<img width="373" height="263" alt="image" src="https://github.com/user-attachments/assets/da80c728-7376-4140-b7b7-40083c1b7735" />

```python

def time_distr_step_comp(time_one, time_two, no_of_bins, title, save_as, title_one, title_two):
    vmin = np.log10((time_one).min())
    vmax = np.log10((time_one).max())
    bins = np.logspace(vmin, vmax, no_of_bins)

    fig = plt.figure()
    ax = fig.add_subplot(111)

    ax.hist(time_one,
                     bins=bins,
                     histtype='step',
                     alpha=1, color='green', label=title_one, linewidth=2, linestyle='dashed')

    vmin = np.log10((time_two).min())
    vmax = np.log10((time_two).max())
    bins = np.logspace(vmin, vmax, no_of_bins)

    ax.hist(time_two,
                     bins=bins,
                     histtype='step',
                     alpha=1, color='blue', label=title_two, linewidth=3, linestyle='dotted')
    
    
    ax.set_title(title)
    ax.set_xlabel("Time (ns)", fontsize=14)
    ax.set_ylabel("Counts", fontsize=14)
    ax.set_xscale("log")

    plt.xticks(fontsize=14)
    plt.yticks(fontsize=14)
    plt.legend(fontsize=14)
    plt.savefig(save_as)
    plt.show()

```