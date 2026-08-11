---
jupytext:
  notebook_metadata_filter: -all,kernelspec,jupytext
  cell_metadata_filter: all,-trusted
  text_representation:
    extension: .md
    format_name: myst
    format_version: 0.13
    jupytext_version: 1.19.5
kernelspec:
  name: python3
  display_name: Python 3 (ipykernel)
  language: python
---

# Explore SeaBASS Tools

**Authors:** Anna Windle (NASA, SSAI), Michael Maniscalco (NASA, SSAI)

<div class="alert alert-success" role="alert">

The following notebooks are **prerequisites** for this tutorial.

- Learn with OCI: [Data Access](oci-data-access)

</div>

<div class="alert alert-info" role="alert">

An [Earthdata Login][edl] account is required to access data from the NASA Earthdata system, including NASA ocean color data.

</div>

[edl]: https://urs.earthdata.nasa.gov/

## Summary

This tutorial demonstrates how to acccess in situ oceanographic and atmopsheric data hosted in the NASA SeaWiFS Bio-optical Archive and Storage System ([SeaBASS](https://seabass.gsfc.nasa.gov/)) archive. SeaBASS is maintained by the NASA Ocean Biology Processing Group (OBPG) and serves as a central repository for in situ measurements that support the development, validation, and application of satellite ocean color products. The archive contains apparent and inherent optical properties, phytoplankton pigment concentrations, and a wide range of related oceanographic and atmospheric measurements collected using various instrument packages, primarily from ships, moorings, and autonomous platforms.

SeaBASS was developed to provide a user-friendly, searchable database of high-quality in situ bio-optical observations for the NASA Ocean Color Science Team and the broader scientific community. Data are contributed by NASA-funded researchers, U.S. and international collaborators, and voluntary contributors. All submissions must meet standardized formatting requirements and undergo quality assurance checks before being archived. However, because SeaBASS is a community-contributed repository, users should carefully review the accompanying metadata and quality flags and perform their own quality control before analysis, as some measurements may contain errors or may not be suitable for every application.

## Learning Objectives

At the end of this notebook you will be able to:

* Use SeaBASS software tools to open and read SeaBASS (`.sb`) files
* Understand the structure and contents of a SeaBASS (`.sb`) file.
* Use SeaBASS tools to visualize and analyze in situ measurements.
* Conduct in situ–satellite matchups for validation and analysis.

+++

## 1. Setup

+++

Begin by importing all of the packages used in this notebook. If you followed the guidance on the [Getting-Started](/getting-started) page, then the imports will be successful.

```{code-cell} ipython3
from pathlib import Path

import earthaccess
import matplotlib.pyplot as plt
import pandas as pd
```

Set your Earthdata Login credentials. You can add persist=True to save your credentials in a .netrc file, allowing you to authenticate automatically in the future sessions without re-entering your Earthdata credentials.

```{code-cell} ipython3
auth = earthaccess.login()
```

## 2. Import SeaBASS software tools

Now, we'll import the [SeaBASS Utilities python package][seabass_software]. The `sb_utilities` package is a collection of Python functions developed to assist with SeaBASS data processing, file manipulation, and mapping tasks, originally developed at NASA Goddard Space Flight Center (GSFC). We will use a `pip install` to install the Python package. You will need to resart the kernel after you run this, but you don't need to `!pip install` again.

[seabass_software]: https://seabass.gsfc.nasa.gov/wiki/seabass_tools#SeaBASS%20Utilities%20python%20package

+++

<div class="alert alert-warning" role="alert">

**Note:** If you encounter an installation error, the package version in the URL may no longer be available. Check the [SeaBASS website](https://seabass.gsfc.nasa.gov/wiki/seabass_tools#SeaBASS%20Utilities%20python%20package) for the latest release, then update the version number in the URL accordingly.

</div>

```{code-cell} ipython3
---
collapsed: true
jupyter:
  outputs_hidden: true
---
!pip install https://seabass.gsfc.nasa.gov/wiki/seabass_tools/sb_utilities-0.0.4.tar.gz
```

```{code-cell} ipython3
import sys
sys.path.append("/oceandata-notebooks/notebooks/sb_utilities")
```

```{code-cell} ipython3
!pip install timezonefinder geopandas
```

```{code-cell} ipython3
import sb_utilities as sb
```

# 3. Explore SeaBASS functions 

Let's take a look at all the functions that are in the `sb_utilities` Python library.

```{code-cell} ipython3
dir(sb)
```

You can also use `help(sb)` to get more info on each function.

```{code-cell} ipython3
---
collapsed: true
jupyter:
  outputs_hidden: true
---
help(sb)
```

We can view the docstring of a particular function by running:

```{code-cell} ipython3
?sb.sb_read
```

## 3. Access SeaBASS data

+++

The `earthaccess` Python library can be used to search for and download SeaBASS files through NASA's Common Metadata Repository (CMR). However, the CMR metadata is occasionally out of sync with the SeaBASS archive. For example, newly added files in the Ocean Data Processing System (ODPS) may not yet be indexed in CMR, while files that have been removed from ODPS may still have corresponding metadata records in CMR. As a result, searches performed with `earthaccess` may not always reflect the current contents of the SeaBASS archive.

Let's search for SeaBASS data using the `short_name` "PVST_PSST" which stands for PACE Validation Science Team (PVST) PACE Sargasso Sea Team (PSST). 

You can search for other SeaBASS data hosted by 'OB_DAAC' on Earthdata CMR Search: https://cmr.earthdata.nasa.gov/search/site/collections/directory/OB_DAAC/gov.nasa.eosdis

```{code-cell} ipython3
results = earthaccess.search_data(
    provider="ob_daac",
    short_name="PVST_PSST",  
    temporal=("2026-04-01", "2026-05-01"),
)

len(results)
```

You can see there are 66 corresponding files. Let's open them

```{code-cell} ipython3
paths = earthaccess.open(results, "seabass_data")
print(len(paths))
```

This opens both `.sb` and compressed `.tgz.sb` files. Some of the functions used later in this notebook require only uncompressed `.sb` files, so we'll filter out the compressed `.tgz.sb` files.

```{code-cell} ipython3
sb_files = [
    p for p in paths
    if ".tgz.sb" not in str(p)
]

print(len(sb_files))
```

```{code-cell} ipython3
sb_files
```

We can see from the filenames that some have "HPRO" and "DALEC" in the filename. Let's open the first file with "Rrs" and "HPRO" in the filename using `sb_read()`:

```{code-cell} ipython3
sb_rrs_hpro = sb.sb_read(next(p for p in sb_files if "HPRO" in str(p) and "Rrs" in str(p)))
df_rrs_hpro = pd.DataFrame(sb_rrs_hpro.data)
df_rrs_hpro.head
```

This `.sb` file contains a variety of useful in situ measurements from a single location. Before exploring the data itself, let's examine the metadata that describes how and where the observations were collected.

The `.headers` attribute returns a dictionary of header entries and their corresponding values, keyed by the header name. These metadata provide information such as who collected the data, the cruise or field campaign, the instruments used, sampling location and time, and other important details about the dataset.

The `.variables` attribute returns a dictionary of data field names and their associated units, keyed by the field name. This helps us interpret the measurements contained in the .data attribute by describing each variable and its units.

```{code-cell} ipython3
sb_rrs_hpro.headers
```

```{code-cell} ipython3
sb_rrs_hpro.variables
```

From these metadata, we can learn that this particular .sb file contains radiometric measurements collected with a Sea-Bird Scientific HyperPro II profiler during the AE2611 cruise at 32.1875° N, 64.5083° W. The measurements were collected on 2026-04-26, beginning at 17:09:41 GMT and ending at 17:13:13 GMT. The dataset was submitted to SeaBASS by Eric Hochberg (ASU BIOS) on 2026-06-17.

+++

Let's plot the Rrs spectrum with the associated uncertainty shown as shaded regions. The shaded area represents the range of possible values given the reported rrs_unc uncertainty.

```{code-cell} ipython3
fig, ax = plt.subplots(figsize=(8, 4))

ax.plot(df_rrs_hpro["wavelength"], df_rrs_hpro["rrs"], label="Rrs", linewidth=2)

ax.fill_between(
    df_rrs_hpro["wavelength"],
    df_rrs_hpro["rrs"] - df_rrs_hpro["rrs_unc"],
    df_rrs_hpro["rrs"] + df_rrs_hpro["rrs_unc"],
    alpha=0.3,
    label="Rrs uncertainty",
)

ax.set_xlabel("Wavelength (nm)")
ax.set_ylabel(r"$R_{rs}$ (sr$^{-1}$)")
ax.legend()
ax.grid(True, alpha=0.3)

plt.tight_layout()
plt.show()
```

In situ radiometry data can be collected using a variety of measurement approaches. The previous `.sb` file contained radiometric observations collected at a single location. However, some `.sb` files contain continuous measurements collected across both time and space, such as observations collected from moving platforms. These datasets provide a record of how optical properties change along a transect or throughout a sampling period.

Let's explore a `.sb` file containing radiometric measurements collected using a DALEC (Dynamic Above-water Radiance and Irradiance Collector) instrument:

```{code-cell} ipython3
sb_rrs_dalec = sb.sb_read(next(p for p in sb_files if "DALEC" in str(p) and "Rrs" in str(p)))
df_rrs_dalec = pd.DataFrame(sb_rrs_dalec.data)
print("Number of measurements:", len(df_rrs_dalec))
df_rrs_dalec.head()
```

Let's look at the metadata:

```{code-cell} ipython3
sb_rrs_dalec.headers
```

From these metadata, we can learn that this particular .sb file contains radiometric measurements collected with a DALEC instrument during the AE2608 cruise starting at 32.18° N, -64.48° W. These measurements were collected on 2026-04-01, beginning at 16:02:10 GMT and ending at 17:13:13 GMT. The dataset was submitted to SeaBASS by Eric Hochberg (ASU BIOS) on 05-20-2026. 

Let's plot the 11 Rrs spectra:

```{code-cell} ipython3
rrs_cols = [c for c in df_rrs_dalec.columns if c.startswith("rrs") and not c.endswith("_unc")]
unc_cols = [c for c in df_rrs_dalec.columns if c.endswith("_unc")]
wavelengths = [float(c.replace("rrs", "")) for c in rrs_cols]

cmap = plt.colormaps["viridis"]

fig, ax = plt.subplots(figsize=(8, 4))

for i, (_, row) in enumerate(df_rrs_dalec.iterrows()):
    rrs = row[rrs_cols].values.astype(float)
    rrs_unc = row[unc_cols].values.astype(float)

    color = cmap(i / (len(df_rrs_dalec) - 1))  # scale colors from 0-1

    ax.plot(
        wavelengths,
        rrs,
        lw=1.5,
        color=color,
        label=f"{row['time']}"
    )

    ax.fill_between(
        wavelengths,
        rrs - rrs_unc,
        rrs + rrs_unc,
        color=color,
        alpha=0.05
    )

ax.set_xlabel("Wavelength (nm)")
ax.set_ylabel(r"$R_{rs}$ (sr$^{-1}$)")
ax.set_xlim(350, 750)
ax.grid(alpha=0.3)

ax.legend(
    title="GMT Time",
    fontsize=8,
    bbox_to_anchor=(1.05, 1),
    loc="upper left"
)

plt.tight_layout()
plt.show()
```

```{code-cell} ipython3
df = sb.sb_to_coord_df(sb_files)
df
```

```{code-cell} ipython3
sb.read_combine_sb_files(sb_files)
```

## X. Investigate data collection locations

The `sb_mapper` function reads lat/lon data from the SeaBASS files and creates basic geospatial plots.

```{code-cell} ipython3
dir(sb)
```

```{code-cell} ipython3
?sb.plot_coords
```

```{code-cell} ipython3
df_rrs_dalec
```

```{code-cell} ipython3
sb.plot_coords(df_rrs_dalec,
            title="Rrs DALEC data",
            isGlobal=False,
            station_col='time')
```

# 4. Investigate data collection times

+++

We can also use the functions provided in `sb_utilities` to examine additional characteristics of the SeaBASS archive.

The `sb.sb_histotime` function extracts date and time information from SeaBASS files and creates histograms comparing the distribution of observations in local time and UTC. This is useful for quickly assessing the timing of data collection across a set of in situ measurements.

```{code-cell} ipython3
:scrolled: true

help(sb.sb_histotime)
```

TODO: can this function be edited to not spit out every df? And could it ignore the df's that don't have proper time

```{code-cell} ipython3
---
collapsed: true
jupyter:
  outputs_hidden: true
---
from sb_utilities.sb_histotime import sb_TZ

TZ_object = sb.sb_TZ(Path("seabass_data"))[0:10]

TZ_object.plt_out.show()
```

You can see from these histrograms that most of the data were collected between hours 15:00-19:00 GMT, or hour 11:00-16:00 local time.

+++

<div class="alert alert-info" role="alert">

You have completed the notebook on ... suggest what's next. And don't add an empty cell after this one.

</div>

+++

# X. Search for satellite matchups from SeaBASS file

There are functions within the Ocean Color Science SoftWare (OCSSW) that can find and output satellite matchups from a given .sb file. Let's take a look:

```{code-cell} ipython3
import os

ocsswroot = os.environ.setdefault("OCSSWROOT", "/tmp/ocssw")
env = Path(ocsswroot, "OCSSW_bash.env")
env.exists()
```

```{code-cell} ipython3
!source {env}; install_ocssw --installed_tag
```

```{code-cell} ipython3
!ls $OCSSWROOT/bin
```

We are interested in the `find_matchup` function.

```{code-cell} ipython3
!source {env}; find_matchup --help
```

Let's find matching PACE OCI granules to the first .sb file. We will select a maximum time difference between satellite and in situ point of +/- 4 hours and will select to get the ocean color (oc) data product suite. 

TODO: Change this from VIIRS to OCI when tools are updated

```{code-cell} ipython3
import fd_matchup as find_matchup
import sb_utilities as sb
```

```{code-cell} ipython3
import sys
import fd_matchup

for f in paths:
    print(f)

    sys.argv = [
        "fd_matchup.py",
        "--sat=oci",
        "--max_time_diff=4",
        "--data_type=oc",
        f"--seabass_file={f}",
    ]

    fd_matchup.main()
```

```{code-cell} ipython3
for f in paths:
    find_matchup --sat=oci --max_time_diff=4 --data_type=oc --seabass_file=f
```

```{code-cell} ipython3
:scrolled: true

for f in paths:
    !source {env}; find_matchup --sat=viirsn --max_time_diff=4 --data_type=oc --seabass_file="{f}"
```

```{code-cell} ipython3

```

```{code-cell} ipython3
!source {env}; make_matchup --help
```

```{code-cell} ipython3
!source {env}; make_matchup --sat_file='seabass_data/SNPP_VIIRS.20260407T171200.L2.SST.NRT.nc' --seabass_file='seabass_data/66cd7a5e5e_PVST_PSST_AE2609_RVAE_DALEC_20260407_180522_L2_Rrs_V1.sb'
```

```{code-cell} ipython3
df = sb.sb_read(
    "seabass_data/66cd7a5e5e_PVST_PSST_AE2609_RVAE_DALEC_20260407_180522_L2_Rrs_V1.sb"
)
pd.DataFrame(df.data)
```

```{code-cell} ipython3

```
