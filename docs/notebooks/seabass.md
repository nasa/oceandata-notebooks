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

Last updated: September 15, 2026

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
import os
from pathlib import Path

import earthaccess
import matplotlib.pyplot as plt
import numpy as np
import pandas as pd

plt.rcdefaults()
pd.set_option("display.max_columns", None)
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
!pip install "sb_utilities[all] @ https://oceandata.sci.gsfc.nasa.gov/fileshare/oceanpy/sb_utilities/sb_utilities-0.0.6-py3-none-any.whl"
```

```{code-cell} ipython3
import sb_utilities as sb
from sb_utilities import fd_matchup as fd
from sb_utilities import mk_matchup as mk
```

# 3. Explore SeaBASS functions 

Let's take a look at all the functions that are in the `sb_utilities` Python library.

```{code-cell} ipython3
dir(sb)
```

You can see there are a lot of tools that can be used. For this tutorial, we will be focusing on `sb_read()`. You can view the docstring of a particular function by running:

```{code-cell} ipython3
?sb.sb_read
```

## 3. Access SeaBASS data

+++

The `earthaccess` Python library can be used to search for and download SeaBASS files through NASA's Common Metadata Repository (CMR). Let's search for SeaBASS data using the `short_name` "PVST_PSST" which stands for PACE Validation Science Team (PVST) PACE Sargasso Sea Team (PSST). 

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
paths = earthaccess.open(results)
print(len(paths))
```

This opens both `.sb` and compressed `.tgz.sb` files, which equates to 78 files. Some of the functions used later in this notebook require only uncompressed `.sb` files, so let's filter out the compressed `.tgz.sb` files.

```{code-cell} ipython3
sb_files = [p for p in paths if ".tgz.sb" not in str(p)]

print(len(sb_files))
```

If you print the filenames, you'll see that some have "HPRO" and "DALEC" in the filename. These are two different instruments that measure in situ radiometry. 

Let's open the first file with "Rrs" and "HPRO" in the filename using `sb_read()`:

```{code-cell} ipython3
sb_rrs_hpro = sb.sb_read(
    next(p for p in sb_files if "HPRO" in str(p) and "Rrs" in str(p)), no_warn=True
)
df_rrs_hpro = pd.DataFrame(sb_rrs_hpro.data)
df_rrs_hpro.head()
```

This `.sb` file contains a variety of useful in situ measurements collected at a single location. It includes measurements of remote sensing reflectance (rrs), upwelling radiance (lu), downwelling irradiance (es), and the diffuse coefficient of downwelling irradiance (kd), along with associated uncertainities. These measurements can all be collected using the HyperPro instrument.

Let's examine the metadata that describes how and where the observations were collected:

* The `.headers` attribute returns a dictionary of header entries and their corresponding values, keyed by the header name. These metadata provide information such as who collected the data, the cruise or field campaign, the instruments used, sampling location and time, and other important details about the dataset.

* The `.variables` attribute returns a dictionary of data field names and their associated units, keyed by the field name. This helps us interpret the measurements contained in the `.data` attribute by describing each variable and its units.

```{code-cell} ipython3
sb_rrs_hpro.headers
```

```{code-cell} ipython3
sb_rrs_hpro.variables
```

From these metadata, we can learn that this particular SeaBASS file contains radiometric measurements collected with a Sea-Bird Scientific HyperPro II profiler during the AE2611 cruise at 32.1875° N, 64.5083° W. The measurements were collected on 2026-04-26, beginning at 17:09:41 GMT and ending at 17:13:13 GMT. The dataset was submitted to SeaBASS by Eric Hochberg (ASU BIOS) on 2026-06-17.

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

TODO: Figure out why the fonts are so large?

+++

In situ radiometry data can be collected using a variety of measurement approaches. The previous SeaBASS file contained radiometric observations collected at a single location. However, some SeaBASS files contain continuous measurements collected across both time and space, such as observations collected from moving platforms. These datasets provide a record of how optical properties change along a transect or throughout a sampling period.

Let's explore a SeaBASS file containing radiometric measurements collected using a DALEC (Dynamic Above-water Radiance and Irradiance Collector) instrument:

```{code-cell} ipython3
sb_rrs_dalec = sb.sb_read(
    next(p for p in sb_files if "DALEC" in str(p) and "Rrs" in str(p)), no_warn=True
)
df_rrs_dalec = pd.DataFrame(sb_rrs_dalec.data)
print("Number of measurements:", len(df_rrs_dalec))
df_rrs_dalec.head()
```

You can see that this dataframe is structured a bit differently than the first one. Every row represents a new in situ measurement collected at a different time and location. Each measurement includes both remote sensing reflectance (rrs) and its associated uncertainty (rrs_unc).  

Let's take a look at the metadata:

```{code-cell} ipython3
sb_rrs_dalec.headers
```

From these metadata, we can learn that this particular SeaBASS file contains radiometric measurements collected with a DALEC instrument during the AE2608 cruise starting at 32.18° N, -64.48° W. These measurements were collected on 2026-04-01, beginning at 16:02:10 GMT and ending at 17:13:13 GMT. The dataset was submitted to SeaBASS by Eric Hochberg (ASU BIOS) on 05-20-2026. 

Let's plot the Rrs spectra and calculated uncertainity that was collected over time:

```{code-cell} ipython3
rrs_cols = [
    c for c in df_rrs_dalec.columns if c.startswith("rrs") and not c.endswith("_unc")
]
unc_cols = [c for c in df_rrs_dalec.columns if c.endswith("_unc")]
wavelengths = [float(c.replace("rrs", "")) for c in rrs_cols]

cmap = plt.colormaps["viridis"]

fig, ax = plt.subplots(figsize=(8, 4))

for i, (_, row) in enumerate(df_rrs_dalec.iterrows()):
    rrs = row[rrs_cols].values.astype(float)
    rrs_unc = row[unc_cols].values.astype(float)

    color = cmap(i / (len(df_rrs_dalec) - 1))  # scale colors from 0-1

    ax.plot(wavelengths, rrs, lw=1.5, color=color, label=f"{row['time']}")

    ax.fill_between(wavelengths, rrs - rrs_unc, rrs + rrs_unc, color=color, alpha=0.05)

ax.set_xlabel("Wavelength (nm)")
ax.set_ylabel(r"$R_{rs}$ (sr$^{-1}$)")
ax.set_xlim(350, 750)
ax.grid(alpha=0.3)

ax.legend(title="GMT Time", fontsize=8, bbox_to_anchor=(1.05, 1), loc="upper left")

plt.tight_layout()
plt.show()
```

# 4. Investigate data collection locations

If you want to take a look at where the in situ measurements were collected on a map, you can explore the `plot_coords` function. This funciton reads lat/lon data from the SeaBASS files and creates basic geospatial plots.

```{code-cell} ipython3
?sb.plot_coords
```

```{code-cell} ipython3
sb.plot_coords(df_rrs_dalec, title="DALEC data", 
               isGlobal=True, station_col="time")
```

# 5. Investigate data collection times

+++

The `sb.compare_gmt_local` function extracts date and time information from SeaBASS files and creates histograms comparing the distribution of observations in local time and UTC. This is useful for quickly assessing the timing of data collection across a set of in situ measurements.

```{code-cell} ipython3
?sb.compare_gmt_local
```

```{code-cell} ipython3
gmt, local, fig = sb.compare_gmt_local(df_rrs_dalec, verbose=False)
```

You can see from these histrograms that all of the data were collected between hours 15:00-16:00 GMT, or hour 12:00-13:00 local time.

+++

# 6. Open in situ phytoplankton data 

There are lots of different types of in situ data archived in SeaBASS. Let's open up some files that contain in situ phytoplankton measurements. The `PVST_CALCOFI` is data collected from the PACE Validation Science Team collaborating with the California Cooperative Oceanic Fisheries Investigations (CalCOFI) Program. 

Let's search for 'HPLC' and 'IFCB' in the granule names. HPLC stands for High Performance Liquid Chromotography and provides pigment concentrations from collected samples, which can be used to infer phytoplankton groups and composition. The Imaging Flow CytoBot (IFCB) uses flow imaging microscopy to capture images of microscopic particles, including phytoplankton, which can then be used to characterize and quantify phytoplankton communities.

```{code-cell} ipython3
results = earthaccess.search_data(
    provider="ob_daac",
    short_name="PVST_CALCOFI",
    temporal=("2025-03-20", "2025-03-21"),
    granule_name=["*HPLC*", "*IFCB*"],
)

len(results)
```

```{code-cell} ipython3
calcofi_paths = earthaccess.open(results)
print(len(calcofi_paths))
```

```{code-cell} ipython3
calcofi_files = [p for p in calcofi_paths if ".tgz.sb" not in str(p)]
print(len(calcofi_files))
```

Let's open up the first HPLC file:

```{code-cell} ipython3
sb_hplc = sb.sb_read(next(p for p in calcofi_files if "HPLC" in str(p)))
df_hplc = pd.DataFrame(sb_hplc.data)
print("Number of measurements:", len(df_hplc))
df_hplc.head()
```

Let's rearrange some of the columns in this DataFrame to make it more readable:

```{code-cell} ipython3
df_hplc["date"] = pd.to_datetime(df_hplc[["year", "month", "day"]])
df_hplc["datetime"] = pd.to_datetime(df_hplc["date"].dt.strftime("%Y-%m-%d") + " " + df_hplc["time"].astype(str))

front_columns = [
    "datetime",
    "year",
    "month",
    "day",
    "time",
    "station",
    "sample",
    "lat",
    "lon",
    "hplc_gsfc_id",
    "depth",
    "bottle",
]

df_hplc = df_hplc[
    front_columns + [col for col in df_hplc.columns if col not in front_columns]
]
df_hplc.head()
```

This `.sb` file shows 33 measurements collected at different times and locations, with each measurement containing concentrations of phyoplankton pigments. Let's take a look at the metadata:

```{code-cell} ipython3
sb_hplc.headers
```

This HPLC data was collected during the 2504SH cruise that took place from 2025-03-20 to 2025-04-18. The dataset was submitted to SeaBASS by Clarissa Anderson (UCSD-SIO) on 2025-09-18. Let's take a quick look at a map of the sampling stations:

```{code-cell} ipython3
sb.plot_coords(df_hplc, title="CalCOFI HPLC data", isGlobal=False, station_col="station")
```

Now, let's plot concentrations of a select group of pigments from the first sample:

```{code-cell} ipython3
pigments_to_plot = [
    "tchl",
    "hex-fuco",
    "but-fuco",
    "allo",
    "fuco",
    "perid",
    "zea",
]

sample = df_hplc.iloc[0]

sample[pigments_to_plot].plot(kind="bar", figsize=(10, 5))

plt.xlabel("Pigment")
plt.ylabel("Concentration")
plt.xticks(rotation=45, ha="right")
plt.tight_layout()
plt.show()
```

After total chlorophyll a, fucoxanthin appears to have the highest concentration.

Next, let's open an IFCB file. IFCB data submitted to SeaBASS must follow specific [guidelines](https://seabass.gsfc.nasa.gov/wiki/plankton_and_particles_imagery).

```{code-cell} ipython3
sb_ifcb = sb.sb_read(next(p for p in calcofi_files if "IFCB" in str(p)), no_warn=True)
df_ifcb = pd.DataFrame(sb_ifcb.data)
print("Number of measurements:", len(df_ifcb))
df_ifcb.head()
```

```{code-cell} ipython3
sb_ifcb.headers
```

This is a much larger dataset, containing 2,197 records with information about individual particles identified in images taken by the IFCB from a 5 mL volume water sample. This data was collected on the 2504SH cruise on 2025-03-20 at 32.86, -117.37 and submitted to SeaBASS by Clarissa Anderson (UCSD-SIO) on 2025-10-14. 


Let's examine both the particle categories and particle size distribution from the equivalent spherical diameter measurement.

```{code-cell} ipython3
fig, (ax1, ax2) = plt.subplots(1, 2, figsize=(10, 5))

categories = df_ifcb["scientificname_automated"].dropna()

categories.value_counts().sort_values().plot(kind="barh", ax=ax1)

ax1.set_xlabel("Number of particles (log scale)")
ax1.set_ylabel("Particle category")
ax1.set_xscale("log")

esd = df_ifcb["equivalent_spherical_diameter"].dropna()
esd = esd[esd > 0]

bins = np.logspace(np.log10(esd.min()), np.log10(esd.max()), 30)

counts, edges = np.histogram(esd, bins=bins)
bin_centers = (edges[:-1] + edges[1:]) / 2

ax2.plot(bin_centers, counts, marker="o")

ax2.set_xscale("log")
ax2.set_xlabel("Equivalent Spherical Diameter (µm) (log scale)")
ax2.set_ylabel("Number of particles")

plt.tight_layout()
plt.show()
```

# 7. Find satellite matchups to SeaBASS file

The Ocean Color Science Software (OCSSW) includes utilities for identifying satellite matchups for in situ observations provided in a SeaBASS (`.sb`) file. The find_matchup utility searches the NASA Common Metadata Repository (CMR) for satellite granules that correspond to a specified OB.DAAC satellite/instrument, latitude, longitude, and time or time range.

Let's take a look at the OCSSW `find_matchup` function and explore its available options using the help documentation:

```{code-cell} ipython3
ocsswroot = os.environ.setdefault("OCSSWROOT", "/tmp/ocssw")
env = Path(ocsswroot, "OCSSW_bash.env")
env.exists()
```

Let's find matching PACE OCI granules to the HPLC data we opened above. We will select a maximum time difference between satellite and in situ point of +/- 4 hours and will select to get the apparent optical properties (aop) data product suite.

```{code-cell} ipython3
df_hplc.head()
```

```{code-cell} ipython3
len(df_hplc)
```

```{code-cell} ipython3
?fd.search_matchup_df
```

```{code-cell} ipython3
fd_results = fd.search_matchup_df(
    df=df_hplc,
    sat="oci",
    data_type="aop",
    max_time_diff=3,
    source_col="hplc_gsfc_id",
    verbose=False
)
len(fd_results)
```

```{code-cell} ipython3
fd_results.head()
```

```{code-cell} ipython3
?mk.run_matchup
```

```{code-cell} ipython3
os.makedirs("matchup_results", exist_ok=True)

mk_results = mk.run_matchup(
    dataframe=fd_results,
    dir_sat_files="matchup_results",
    add_failed_matchups=True,
    add_qc_columns=True
)
```

```{code-cell} ipython3
mk_results[0]["df"]
```

<div class="alert alert-info" role="alert">

You have completed the notebook on Exploring SeaBASS Tools!

</div>
