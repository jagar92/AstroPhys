# Stellar spectroscopy | Atomic lines and the field around Vega

Which atomic transitions could explain a feature in a stellar spectrum? This collection brings together candidate wavelengths and stellar catalog queries for that comparison. It contains reference tables and target lists. Matching lines to an observed spectrum is the next step.

## Two searches around Vega

| SIMBAD export | Search region | Use |
| --- | --- | --- |
| [Narrow field](AstroData/simbad.csv) | 30 arcminutes | Inspect objects close to Vega on the sky. |
| [Wide field](AstroData/simbad_Vega.csv) | 5 degrees, stars with V < 7 | Compare 42 catalog entries using magnitudes and spectral types. |

Both reports begin with query metadata and contain semicolon-separated fields. The queries select different populations.

## Reading the wavelength tables

The [data directory](AstroData) contains several formats under the same CSV extension.

- [Atomic transitions](AstroData/370_374.csv) list observed air wavelengths in nanometers. Some entries use spreadsheet-style quoting.
- [Intensity tables](AstroData/420_425.csv) use whitespace and ångströms. Divide by ten for nanometers and retain flags next to intensities. The first wavelength is 4000.173 Å, so use the data to determine coverage.
- [Lower](AstroData/LowerRange.csv), [middle](AstroData/midrange.csv), and [upper](AstroData/upperrange.csv) ranges distinguish observed wavelengths from Ritz wavelengths derived from energy levels. Preserve both columns and their uncertainties.

Before matching features, check wavelength units, air versus vacuum convention, and the resolving power of the observing instrument.
