# UHS_Deagg

A Fortran program for computing **Uniform Hazard Spectra (UHS)** and **seismic hazard deaggregation** results from Probabilistic Seismic Hazard Analysis (PSHA) runs.

## Overview

`UHS_Deagg` processes output from the HAZ45 PSHA code to produce:

- **Uniform Hazard Spectra (UHS)** — response spectra with a consistent annual probability of exceedance across all spectral periods.
- **Deaggregation results** — breakdown of hazard contributions by magnitude, distance, and epsilon (ε) for selected probability levels.

This version (45.2) is compatible with HAZ45.2 output files, which report mean hazard combined over all attenuation models.

## Requirements

- A Fortran compiler (e.g., `gfortran`, Intel `ifort`)
- HAZ45.2 output files as input

## Repository Structure

```
UHS_Deagg Files/
├── UHS_main.f       # Main Fortran source file
└── max_dims.H       # Header file defining array dimension parameters

Reference_Test/
├── Readme.txt       # Notes on test compatibility
├── Hazard/
│   ├── Input/       # Sample hazard run input files for HAZ45
│   └── Output/      # Expected hazard output files
└── UHS/
    ├── Input/       # Sample UHS_Deagg run files and hazard output
    └── Output/      # Expected UHS and deaggregation output
```

## Compilation

```bash
gfortran -o UHS_Deagg "UHS_Deagg Files/UHS_main.f"
```

## Usage

Run the compiled executable and provide a run file when prompted:

```
./UHS_Deagg
Enter run file
> Run_UHS.txt
Enter the output filename.
```

The run file specifies the output filename, input hazard curve files, probability levels, and other configuration parameters.

## Reference Test

The `Reference_Test/` directory contains a complete test case compatible with HAZ45.2:

1. Run HAZ45 with the files in `Reference_Test/Hazard/Input/` to generate hazard output.
2. Run `UHS_Deagg` with the files in `Reference_Test/UHS/Input/` (which reference the hazard output).
3. Compare results against the expected output in `Reference_Test/UHS/Output/`.

## Version History

| Version | Date         | Notes                                      |
|---------|--------------|--------------------------------------------|
| 45.2    | Jan 3, 2017  | Compatible with HAZ45.2; uses mean hazard combined over all attenuation models |

## License

See [LICENSE](LICENSE) for details.
