---
jupytext:
  text_representation:
    extension: .md
    format_name: myst
    format_version: 0.13
kernelspec:
  display_name: Python 3 (ipykernel)
  language: python
  name: python3
---

# Ocean Net Primary Production from PACE OCI with the Absorption-based Productivity Model (AbPM)

**Author(s):** Jinghui Wu (Lamont-Doherty Earth Observatory at Columbia University)

Last updated: December 17, 2026

<div class="alert alert-success" role="alert">

The following notebooks are **prerequisites** for this tutorial.

- Learn with OCI: [Data Access][oci-data-access]

</div>

<div class="alert alert-info" role="alert">

An [Earthdata Login][edl] account is required to access data from the NASA Earthdata system, including NASA ocean color data.

</div>

[edl]: https://urs.earthdata.nasa.gov/
[oci-data-access]: /notebooks/oci/oci_data_access

## Summary

This notebook applies the **Absorption-based Productivity Model (AbPM)** of Wu et al. (in revision) to PACE OCI Level-3 mapped (L3M) data to estimate daily depth-integrated ocean net primary production (NPP, mg C m⁻² d⁻¹). AbPM computes the carbon fixed by phytoplankton from the light they absorb:

$$\mathrm{NPP} = \int_0^{Z_{eu}} \int_{400}^{700} \phi(z)\, a_{ph}(\lambda)\, E(z,\lambda)\, d\lambda\, dz,
\qquad \phi(z) = \phi_m(z)\, f\!\left(\frac{\mathrm{PAR}(z)}{K_\phi(z)}\right) e^{-\nu\,\mathrm{PAR}(z)}$$

* $a_{ph}(\lambda)$: phytoplankton absorption from the PACE OCI GIOP product ($a_{ph}(442)$ with the HOPE spectral shape),
* $E(z,\lambda)$: underwater light from the PACE OCI daily PAR and $K_d(\lambda)$ (Lee et al., 2005) computed from the GIOP absorption and backscattering, down to the euphotic depth $Z_{eu}$ (Lee et al., 2007),
* $\phi_m$: the maximum quantum yield of carbon fixation, predicted from 8 264 in situ measurements by a hierarchical model (season × dynamic biogeochemical province "BIOME" × ocean basin, plus SST, blended across basin boundaries), increasing with depth as $\phi_m(z) = \phi_{m0}\, e^{\,b \min(z/Z_{eu},\,1)}$,
* $K_\phi$: the light-saturation parameter ($E_k$ × day length) from in situ P–E experiments: a surface value $K_{\phi0}$ for each BIOME and season, decreasing with depth as $K_\phi(z) = K_{\phi0}\, e^{\,c \min(z/Z_{eu},\,1)}$ (low-light acclimation, $c = -0.83$), with an exponential light response integrated over a half-sine day.

The model files (fitted $\phi_m$ model, $K_\phi$ table and the seasonal BIOMES map) are packaged with the code, so the only inputs are three NASA L3M granules: PACE OCI IOP, PACE OCI PAR and SST.

## Learning Objectives

At the end of this notebook you will know:

- Which PACE OCI and SST products AbPM needs and how to find them with `earthaccess`
- How to run AbPM on PACE OCI L3M data for a region, at 4 km and at 0.25° with a Monte-Carlo uncertainty
- What the output layers (NPP, $\phi_m$, $K_\phi$, $Z_{eu}$, absorbed light, BIOMES) are

+++

## 1. Setup

+++

The AbPM Python code has been packaged to allow it to be easily installed, imported, and reused.
While the package is not on PyPI or conda-forge, it can be installed directly from the [source repository][abpm] on GitHub.
If you have followed the setup instructions, then `abpm` is available to import along with the other packages needed for this notebook.

[abpm]: https://github.com/JinghuiWU/abpm-npp

```{code-cell}
import abpm
import cartopy.crs as ccrs
import cartopy.feature as cfeature
import earthaccess
import matplotlib.pyplot as plt
import numpy as np
import xarray as xr
from abpm import L3_utils
from matplotlib.colors import LogNorm
```

Set (and persist to your home directory on the host, if needed) your Earthdata Login credentials.

```{code-cell}
auth = earthaccess.login()
```

Assign "global" variables, which could be anything you want to define once and use consistently.

```{code-cell}
crs = ccrs.PlateCarree()
```

This tutorial was written for version 2.3 of `abpm`.

```{code-cell}
abpm.__version__
```

## 2. Search and Access Data

+++

We need the following data to run AbPM, all from the same period (here the monthly composite of July 2026; daily `DAY` and 8-day `8D` granules work the same way):

* IOP: PACE OCI L3M IOP (GIOP) — `aph_442`, `adg_442`, `adg_s`, `bbp_442`, `bbp_s`
* PAR: PACE OCI L3M PAR — `par_day_planar_above`
* Sea surface temperature: MODIS-Aqua L3M SST (as in the AbPM product; any regular lat/lon SST such as GHRSST MUR L4 can be used instead)

We can use `earthaccess` to find this data.

```{code-cell}
tspan = ("2026-07-01", "2026-07-31")

results = earthaccess.search_data(
    short_name="PACE_OCI_L3M_IOP",
    temporal=tspan,
    granule_name="*.MO.IOP.*.4km.nc",
)
iop_paths = earthaccess.open(results)
```

```{code-cell}
results = earthaccess.search_data(
    short_name="PACE_OCI_L3M_PAR",
    temporal=tspan,
    granule_name="*.MO.PAR.*.4km.nc",
)
par_paths = earthaccess.open(results)
```

```{code-cell}
results = earthaccess.search_data(
    short_name="MODISA_L3m_SST",
    temporal=tspan,
    granule_name="*.MO.SST.sst.4km.nc",
)
sst_paths = earthaccess.open(results)
```

Let's take a look at the phytoplankton absorption at 442 nm in the IOP granule:

```{code-cell}
iop = xr.open_dataset(iop_paths[0])
iop["aph_442"]
```

```{code-cell}
fig, ax = plt.subplots(figsize=(10, 6), subplot_kw={"projection": crs})
da = np.log10(iop["aph_442"].sel(lat=slice(70, -70)).where(iop["aph_442"] > 0))
da.plot.imshow(
    x="lon",
    y="lat",
    vmin=-2.5,
    vmax=-0.5,
    cmap="viridis",
    ax=ax,
    cbar_kwargs={
        "label": r"$\mathrm{log_{10}\ a_{ph}(442)\ [m^{-1}]}$",
        "fraction": 0.025,
    },
)
ax.coastlines(resolution="110m")
ax.gridlines(
    draw_labels=["left", "bottom"],
    linewidth=0.5,
    color="gray",
    alpha=0.5,
    linestyle="--",
)
plt.show()
```

## 3. Run AbPM on L3M Data

+++

Now, we can use `L3_utils.estimate_npp` to calculate NPP for this data. Let's take a look at the docstring for this function:

```{code-cell}
?L3_utils.estimate_npp
```

You can see that this function accepts a bounding box (`bbox`) as a parameter. The default is `None`, which runs the model on every ocean pixel of the globe (about 16 million pixels at 4 km; use `n_workers` and expect several minutes). Only the part of each file around the bounding box is read. We will supply the `bbox` parameter for the U.S. East Coast and the Gulf Stream: 32 N to 44 N, 76 W to 62 W.

Let's first see what this bounding box covers:

```{code-cell}
bbox = (-76, 32, -62, 44)
lon_min, lat_min, lon_max, lat_max = bbox
rect_lon = [lon_min, lon_max, lon_max, lon_min, lon_min]
rect_lat = [lat_min, lat_min, lat_max, lat_max, lat_min]
ax.plot(rect_lon, rect_lat, color="red", linewidth=2)
fig
```

Let's run it. This can take a minute depending on the bounding box size.

```{code-cell}
npp = L3_utils.estimate_npp(iop_paths, par_paths, sst_paths, bbox)
npp
```

The output contains NPP and the quantities AbPM used: the surface maximum quantum yield $\phi_{m0}$ (`phi_m`), the surface light-saturation parameter $K_{\phi0}$ (`k_phi`), the euphotic depth (`zeu`), the light absorbed by phytoplankton between the surface and $Z_{eu}$ (`eabs`) and the BIOME of the season. Let's plot four of them:

```{code-cell}
layers = {
    "npp": (
        "NPP [mg C m$^{-2}$ d$^{-1}$]",
        dict(norm=LogNorm(50, 3000), cmap="viridis"),
    ),
    "phi_m": (
        r"$\phi_{m0}$ [mol C (mol photons)$^{-1}$]",
        dict(vmin=0.01, vmax=0.06, cmap="turbo"),
    ),
    "zeu": (r"$Z_{eu}$ [m]", dict(vmin=10, vmax=120, cmap="cividis_r")),
    "biome": ("BIOME", dict(vmin=0.5, vmax=16.5, cmap="tab20")),
}
fig, axs = plt.subplots(2, 2, figsize=(10, 8), subplot_kw={"projection": crs})
for ax, (var, (label, kw)) in zip(axs.flat, layers.items()):
    npp[var].plot.imshow(
        x="lon", y="lat", ax=ax, cbar_kwargs={"label": label, "shrink": 0.8}, **kw
    )
    ax.coastlines(resolution="50m")
    ax.add_feature(cfeature.LAND, color="0.85")
    ax.gridlines(
        draw_labels=["left", "bottom"],
        linewidth=0.5,
        color="gray",
        alpha=0.5,
        linestyle="--",
    )
    ax.set_title("")
plt.tight_layout()
plt.show()
```

`L3_utils.integrate` gives the area integral over the valid pixels (here for the 31 days of July):

```{code-cell}
L3_utils.integrate(npp, days=31)
```

## 4. AbPM at 0.25° with Uncertainty

+++

The AbPM product of the paper is computed on a 0.25° grid (the grid of the BIOMES and of the $\phi_m$ model) from the 6 × 6 block mean of the 4 km inputs, with a 500-member Monte-Carlo uncertainty (log-normal perturbations of $\phi_m$ by its predictive error, $K_\phi$ by 30 %, PAR by 10 % and $a_{ph}$ by 35 %). `coarsen=6` gives this grid; we use `n_mc=30` to keep the run short. Let's do this for the North Atlantic:

```{code-cell}
bbox = (-80, 20, -5, 66)

npp025 = L3_utils.estimate_npp(
    iop_paths, par_paths, sst_paths, bbox, coarsen=6, n_mc=30
)
```

```{code-cell}
fig, axs = plt.subplots(1, 2, figsize=(13, 5), subplot_kw={"projection": crs})
npp025["npp"].plot.imshow(
    x="lon",
    y="lat",
    ax=axs[0],
    norm=LogNorm(50, 3000),
    cmap="viridis",
    cbar_kwargs={"label": "NPP [mg C m$^{-2}$ d$^{-1}$]", "shrink": 0.7},
)
(npp025["npp_unc"] / npp025["npp"]).plot.imshow(
    x="lon",
    y="lat",
    ax=axs[1],
    vmin=0.3,
    vmax=1.0,
    cmap="magma_r",
    cbar_kwargs={"label": "relative 1σ uncertainty", "shrink": 0.7},
)
for ax in axs:
    ax.coastlines(resolution="50m")
    ax.add_feature(cfeature.LAND, color="0.85")
    ax.gridlines(
        draw_labels=["left", "bottom"],
        linewidth=0.5,
        color="gray",
        alpha=0.5,
        linestyle="--",
    )
    ax.set_title("")
plt.tight_layout()
plt.show()
```

With 30 members the uncertainty of a single pixel is itself uncertain by about ±13 % (hence the speckle); its regional pattern and its area integrals are robust. For budgets, the uncertainty of the area integral is dominated by the φm-model coefficients, which are correlated across pixels (see the paper).

+++

## 5. Save the Output

+++

The result is an `xarray.Dataset`, so it can be written to NetCDF with its metadata:

```{code-cell}
output_file = (
    iop_paths[0]
    .full_name.split("/")[-1]
    .replace(".IOP.", ".NPP.")
    .replace(".nc", "_AbPM_subset.nc")
)
npp.to_netcdf(output_file, encoding={v: {"zlib": True} for v in npp.data_vars})
output_file
```

<div class="alert alert-info" role="alert">

You have completed the notebook on the AbPM net primary production algorithm! We suggest reviewing the notebooks on the [Gaussian Pigments (GPig)](/notebooks/oci/oci_gpig) and [Spectral Derivative Pigments (SDP)](/notebooks/oci/oci_sdp) algorithms.

</div>
