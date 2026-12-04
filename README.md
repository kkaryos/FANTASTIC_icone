# FANTASTIC for ICONE

FANTASTIC is an indirect-geometry neutron time-of-flight (TOF) spectrometer designed for the ICONE compact neutron source. It uses a polychromatic incident beam and 30 graphite analysers to select the final neutron wavelength after scattering at the sample. This repository provides a **simplified McStas model** to accompany the publication on the design of the instrument.

Explore the instrument in 3D, follow neutron trajectories, and see how detector events map to momentum and energy transfer. [Interactive FANTASTIC website](https://fantastic.karyos.eu/)

## Spectrometer design

![FANTASTIC beamline design with the choppers, guide, shielding, sample station and detector assembly labelled](figures/fantastic-beamline-design.png)

*Annotated CAD view of the FANTASTIC beamline and sample station.*

![Plan view of the sample, beryllium filter arc and pyrolytic graphite analyser bank](figures/secondary-spectrometer.png)

*Plan view of the secondary spectrometer.*

![Side view of the neutron path from the sample through a beryllium filter to a curved analyser and the time-of-flight monitor below](figures/analyser-side-view.png)

*Side view of one analyser channel and its time-of-flight monitor.*

The design drawings give a sample-to-analyser distance of 0.868 m. The simplified McStas model uses 0.858 m and represents the beryllium filter with an artificial long-pass wavelength filter.

## What this repository contains

| File | Contents |
| --- | --- |
| [FANTASTIC_ICONE.instr](FANTASTIC_ICONE.instr) | The runnable McStas instrument definition, including the beamline geometry, sample, analyser bank and 60 detector monitors |
| [icone_moderator_brightness.dat](icone_moderator_brightness.dat) | The ICONE moderator brightness tabulated by wavelength, used by the source component |

## Model scope

```mermaid
flowchart LR
    A[Pulsed ICONE source] --> B[Elliptic guide]
    B --> C[Cylindrical sample]
    C --> D[Artificial wavelength filter]
    D --> E[30 PG 002 analysers]
    E --> F[Slits and paired detector tubes]
```

The model uses a tabulated source spectrum, a rectangular pulse and a single incoherent scattering line. The artificial filter applies a sharp wavelength cutoff after the sample. The detector tubes record ideal hits in position and arrival-time histograms. They have no gas-efficiency or electronics model. The simulation also omits chopper transmission, shielding, background and event-data reduction. The example runs demonstrate the beamline and analyser geometry.

## Run the model

Install McStas with a C compiler and make sure `mcrun` is on your PATH. The commands below were tested with McStas 3.9.2 on Linux. [McStas installation instructions](https://github.com/mccode-dev/McCode/blob/main/INSTALL-McStas/README.md)

Run from the repository root so McStas can find the brightness table.

```sh
mkdir -p results
mcrun --no-mpi -y -n 1000000 -s 2026 -d results/default FANTASTIC_ICONE.instr
```

`-y` accepts parameter defaults, `-n` sets the number of source rays, and `-s` sets the random seed. The first run compiles the instrument. Use a fresh output directory for each run.

For example, set the upper incident wavelength to 3.8 Å, select a final wavelength of 4.2 Å, and rotate the analyser bank by 8°.

```sh
mcrun --no-mpi -y -n 1000000 -s 2026 -d results/tuned \
  FANTASTIC_ICONE.instr lambda_max=3.8 lambda_f=4.2 offset=8
```

## Instrument parameters

| Parameter | Default | Unit | Meaning |
| --- | ---: | --- | --- |
| `linx` | 0.611423 | m | Horizontal focal point to guide entrance |
| `liny` | 1.04627 | m | Vertical focal point to guide entrance |
| `loutx` | 1.68246 | m | Guide exit to horizontal focal point |
| `louty` | 1.94531 | m | Guide exit to vertical focal point |
| `lambda_f` | 4 | Å | Nominal final wavelength selected by first-order PG(002) diffraction |
| `offset` | 0 | ° | Azimuth of analyser 0, measured from the incident beam towards +x |
| `lambda_min` | 1.8 | Å | Lower wavelength sampled at the source |
| `lambda_max` | 0 (automatic) | Å | Upper wavelength sampled at the source. A positive value overrides the automatic limit. |
| `radius_` | 0.005 | m | Radius of the cylindrical sample |
| `height` | 0.02 | m | Height of the cylindrical sample |
| `sample_energy_transfer` | 6 | meV | Energy lost by the neutron at the sample. Set to 0 for elastic scattering. |
| `filter_cutoff` | 4 | Å | Minimum transmitted wavelength after the sample. Set to 0 to disable the cutoff. |
| `tof_min` | 0.019 | s | Lower detector TOF histogram bound |
| `tof_max` | 0.041 | s | Upper detector TOF histogram bound |

The source aperture is 30 mm wide and 42 mm high. The primary flight path is 37 m, including the 35 m elliptic guide. At 50 Hz, the automatic wavelength bandwidth is approximately 2.138 Å, giving a default incident band of 1.800–3.938 Å. Both bounds must lie within the tabulated range of 0.1–19.9 Å. The model samples one 400 µs pulse. The bandwidth calculation uses the nominal primary path and pulse period.

The 30 analyser centres are separated by 4° at a radius of 0.858 m. The analyser tilt follows Bragg's law for a d-spacing of 3.357 Å. The 19.05 mm diameter, 558.8 mm long detector tubes sit 0.50 m below the analysers, with the slits halfway down. The tubes stay fixed as the tilt changes, so some final wavelength settings can direct rays outside the detector acceptance. A run also needs incident wavelengths that can scatter into the selected final band and pass the cutoff.

## Read the output

McStas writes `mccode.sim` and the monitor files to the output directory.

| File | Contents |
| --- | --- |
| `l_guide_out.dat` | Incident wavelength spectrum just after the guide |
| `l_filter.dat` | Outgoing wavelength spectrum after the cutoff, up to 6.714 Å |
| `tube1_det0.dat` through `tube2_det29.dat` | Two tube monitors per channel, each with 2 position bins along the tube and 1,000 TOF bins in seconds |

Use `mcplot results/default` to view the histograms. The default example gives detector signal around 27 ms. Individual tube files can have zero counts in a short run. Intensities are Monte Carlo weights and depend on the source spectrum and the simplifications above.

## Citation

When using this model in research, cite the accompanying FANTASTIC instrument-design paper and report the repository revision and run parameters. The instrument concept and digital twin are described in the ICANS XXV conference contribution. [Kyriakos Karyos and Xavier Fabrèges, ICANS XXV (2026)](https://indico.ess.eu/event/3811/contributions/24475/)
