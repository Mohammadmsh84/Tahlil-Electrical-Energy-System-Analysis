# Electrical Energy System Analysis

**Repository owner:** Mohammad Mahdi Shamsaei  
**Student ID:** 402101996

This repository collects PowerWorld simulation cases, analytical coursework, spreadsheets, and a transmission/distribution project. It follows the supplied progression from simple power-flow cases to line modeling, iterative solution methods, economic dispatch, contingency analysis, and distribution planning.

## Coursework

| Folder | Main subject | Evidence |
| --- | --- | --- |
| `coursework/HW02` | Basic two-bus power-flow setup and line configurations | PWB/PWD pairs, analytical calculations, and report previews |
| `coursework/HW03` | Equivalent circuits and line-parameter comparisons | Case files, calculations, and simulation screenshots |
| `coursework/HW04` | Additional transmission-line calculations and simulation | Analytical and simulation PDFs plus editable case |
| `coursework/HW05` | Lossy/lossless line behavior and load/voltage study | PowerWorld case, spreadsheet, plots, and derivations |
| `coursework/HW06` | Iterative load-flow calculations | Case, report, and hand calculations |
| `coursework/HW07` | Generator dispatch and operating constraints | Case and illustrated analysis |

Distinct HW02 case revisions are kept together with their matching display files in the `alternate/` subfolder. Open a PWB case with its intended PWD display rather than mixing revisions.

## Transmission and distribution project

The transmission part models a seven-bus network with five generators, loads, and constrained lines. The supplied configuration uses the numerical design parameters `x1 = x2 = x3 = 6`. It examines economic dispatch, voltage profiles, thermal loading, and N-1 contingencies. The project image set records individual line-outage scenarios as well as the base and modified networks.

The distribution part studies radial operation of an underlying looped network, compares distributed-generation locations, and extends the network with additional buses and lines. The figures include base configurations, candidate DG placements, and the final reinforced arrangement.

These are saved PowerWorld results. The preserved images show both stressed and improved cases, including overloaded lines; an overload screenshot is a scenario result, not evidence that every operating point satisfies the constraints. Read the report for the assumptions associated with each image.

## Running the simulations

1. Install a compatible PowerWorld Simulator edition.
2. Open the selected `.PWB` file and its companion `.pwd` display from the same directory.
3. Review base quantities, bus types, generator limits, loads, line ratings, and control settings before solving.
4. Solve the base case and compare it with the saved screenshots.
5. For contingencies or reinforcement studies, change one documented scenario at a time and compare the resulting voltages and line loadings.

The `project/SectionOne.PWB` and `project/Sectiontwo.PWB` cases represent the transmission and distribution workstreams. The accompanying `.tex` file preserves editable report content; building it requires a Unicode-capable LaTeX setup and its referenced figures/fonts. The sanitized PDF is available without rebuilding.

The spreadsheet preserves the numerical table/plot work supplied with HW05. Native PowerWorld and spreadsheet application execution was not available during preparation. Case-file integrity, document readability, image links, and the publication inventory were checked.

## Visual overview

![Electrical Energy System Analysis project evidence](project/SolvedCircuit.png)

## Browse the collection

- [coursework](coursework/README.md)
- [project](project/README.md)

Every directory has an English index and relevant image links. Figure directories provide complete inline galleries. Existing source reports retain their original technical language; the added repository documentation is English.

See [publication notes](PUBLICATION_NOTES.md) for source handling and validation.
