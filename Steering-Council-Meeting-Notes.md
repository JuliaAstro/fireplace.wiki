# 2026-10-12 17:30 UTC

Participants: Fergus, Ian, Paul

## Pulsars / FRBs (Ian)

- <https://github.com/JuliaAstro/fireplace/issues/7>
- Scott Ransom now in the loop: <https://github.com/JuliaAstro/JuliaAstro.github.io/pull/224>

## WorldCoordinates.jl (Paul)

- Now implemented
- Superset of WCSLib (implements spline interp)
- Next steps:
    1. integrate into FITSFiles.jl
    1. make public
    1. check in with Chris about comparison to FITSWCS.jl

## FITSFiles.jl (Paul, Fergus)

- <https://github.com/JuliaAstro/FITSFiles.jl/pull/46>: Paul will follow up after WorldCoordinates.jl/FITSFiles.jl integration work

## SOFA.jl (Ian, Paul)

- <https://github.com/JuliaAstro/SOFA.jl/pull/47>: Ian following up
- [MeasurementSets.jl](https://github.com/JuliaAstro/MeasurementSets.jl) has a SOFA extension now

## AURIS.jl (Paul)

- MeasurementSets.jl getting close to a release
- XRadio.jl dev underway
- ScienceDataModel.jl dev underway
- Holding bi-weekly RAG meetings

## ASDF.jl (Ian)

- <https://github.com/JuliaAstro/ASDF.jl/pulls>

## SkyCoords.jl (Ian)

- <https://github.com/JuliaAstro/SkyCoords.jl/pull/101>: More coordinate types coming down the pipeline
- To consider: unifying space and time coords, see Jacob's recent Dates.jl comms

## Website (Ian)

To-do:
- [x] Add <https://github.com/astrozot/VirtualObservatorySAMP.jl>. Context: <https://github.com/JuliaAstro/SAOImageDS9.jl/issues/13#issuecomment-3217432269> (<https://github.com/JuliaAstro/JuliaAstro.github.io/pull/228>)
- [x] Add astroquery to roadmap (<https://github.com/JuliaAstro/JuliaAstro.github.io/pull/226>)

# 2026-09-16 17:30 UTC

**Participants**
Paul, Chris, Ian

## GWCS, Roman
- Chris working on initial implementation and feature list, will share with JuliaAstro when design starts to settle
- WorldCoords.jl - Paul working on a different design too
- Prior art in astropy's design. Essentially a container of astropy units.

## Radio

- [AURIS.jl](https://github.com/JuliaAstro/AURIS.jl) - Has been Paul B. and Paul T.'s primary focus these past few months with the RAG (Radio Astronomy Group). Focus on performance compared to Python implementations of common radio astro utilitly packages.
    - Uses [MeasurementSets.jl](https://github.com/JuliaAstro/MeasurementSets.jl) for data I/O
    - Uses [ScienceDataModel.jl](https://github.com/JuliaAstro/ScienceDataModel.jl) for archiving

## SOFA.jl

- v1 released, almost ready to announce
- may try to address remaining two issues  first (#46, #51) if feasible -Ian 

# 2026-07-08 17:30 UTC

**Participants**
Paul, Chris, Ian

- [FITSWCS.jl](https://github.com/JuliaAstro/FITSWCS.jl) (Chris)
  - Pure Julia implementation of WCS standard
  - Paul's WIP WorldCoords.jl package would do something similar, be integrated inside of [FITSFiles.jl](https://github.com/JuliaAstro/FITSFiles.jl)

# 2026-05-13 16:00 UTC

**Participants**
Paul, Chris, Fergus, Ian

## ASDF.jl (Ian)

- Ready for review, Brett taking a look later this month.

## SOFA.jl (Ian, Paul)

- jll registered
- Paul getting in touch about migrating sub-package from Astrometry.jl

## ConsensusFitting.jl (Chris)

- Moving to JuliaImages

## GSOC

- Next meeting Friday, May 22nd

## NumFOCUS

- Expecting announcement end of next month about status of accepting applications again
- Original [application here](https://hackmd.io/@icweaver/JuliaAstro-NumFOCUS)

# 2026-04-08 17:30 UTC [Steering Council Meeting 4]

**Participants**
Paul Barrett (GWU), Chris Garling (UVA), Ian Weaver (SETI), Fergus Baker (Newcastle)

* GSoC applications are in. Reviews due by 17 Apr. (Fergus)
* FITSFiles.jl v0.4 release in the works (Paul)
* ASDF.jl almost ready to tag for v2. Remaining to-dos [here](https://github.com/JuliaAstro/ASDF.jl/issues/13). (Ian)
* Astroalign.jl: RANSAC implemented (Chris)
* [New dust map](https://github.com/JuliaAstro/DustExtinction.jl/pull/92) for DustExtinction.jl (Chris)

# 2026-03-11 18:30 UTC [Steering Council Meeting 3]

**Participants**
Paul Barrett (GWU), Chris Garling (UVA), Ian Weaver (SETI), Fergus Baker (Newcastle)

## Status Update

* Migration of ASDF2.jl to ASDF.jl
* Need release to ASDF.jl
* [2.0 release to-dos](https://github.com/JuliaAstro/ASDF.jl/issues/13)
* Ian making a quickstart example and opening an issue if anything breaks

## FITSFiles.jl (Paul)

* RICE compression working now
* Ian updating learn.juliaastro section as needed

## SOFA Package (Paul)

* Make SOFA subpackage independent of Astrometry.jl
* Move to SOFA.jl
* Aim is for Astrometry.jl to be a simplified version of SOFA
* Paul reaching out to SOFA maintainers to discuss

## GSoC (Fergus)

[Timeline here](https://summerofcode.withgoogle.com/organizations/openastronomy/programs/2026/timeline) (must be logged in as mentor)
* March 31, 2026 11:00 AM: Proposal Deadline
* April 21, 2026 11:00 AM: Proposal Ranking Deadline 
* Can direct interested people to the [tracking issue here](https://github.com/JuliaAstro/Spectra.jl/issues/47) until applicants are selected

## Package maintenance (Chris)

* General to-do: Start testing out new dependabot workflow, look for rough edges like tests not triggering

## Advisory Council (Paul)

* Get advisor council going. Paul following up.

# 2026-01-14 18:30 UTC [Steering Council Meeting 2]

**Participants:** Fergus Baker (Newcastle), Ian Weaver (SETI), Paul Barrett (GWU)

## NumFOCUS (Ian, Paul)

- Received notice today that they are no longer able to review applications due to an internal leadership and strategic planning process transition on their end.
- They encourage us to re-apply when their application window opens again (estimated window is sometime in Q2 on their website)

## ASDF.jl / ASDF2.jl (Ian, Fergus)

- Discuss how we can signal [ASDF2.jl](https://github.com/JuliaAstro/ASDF2.jl) as being the main asdf package to use in our ecosystem. [Tracking issue here](https://github.com/JuliaAstro/ASDF2.jl/issues/5).
- Renaming packages is difficult. Potential alternative: move contents of ASDF2.jl to ASDF.jl, cut a breaking release.
- Are there other packages we can look to that had similar goals / migration processes?
- Update: Try asking Erik about swapping the codebases. If not, just make a breaking release in ASDF.jl and copy codebase of ASDF2.jl over.
- To condider: preserving git history, git blame. A purge commit may the be way forward. Ian will connect Fergus with Erik to discuss next steps.

## SolarPosition.jl (Paul)

- Sees it as a subset of Astrometry.jl, Stefan does not. Perhaps can discuss more over a hackathon
- Refraction effects issue: innacurate in majority of models that we use, we just don't have the local information necessary

## SpectralFitting.jl (Fergus)

- Working on moving out the OGIP parser
- Could then use Spectra.jl as base package

## Fireplace (Fergus)

- Planning a hackathon, will put more info on the fireplace

## AAS workshop (Paul)

- Schedule format worked well
- 1st day is pretty good already, day 2 could use another pass
- Would be good to codify this in the wiki
- Drop Dr. Watson usage
- Fergus shared these fantastic resources from their workshop: <https://cosroe.com/talks.html#2025-04-28---2025-04-30--Julia-Introduction-Lectures--Online-to-Sardinia>

---

# 2025-12-10 18:30 UTC [Steering Council Meeting 1]

**Participants:** Abhro R (FIT), Chris Garling (UVa), Fergus Baker (Newcastle), Ian Weaver (SETI), Paul Barrett (GWU), Stefan de Lange

> [!NOTE]
>
> The goal of the Steering Council is to manage the development of JuliaAstro on a monthly timescale.
>
> The goal of this first, short 30 minute meeting is to focus on discussing the Steering Council's mission. Further technical discussions will be organized and planned for future meetings.

## Project Organization and Consolidation (All)

### The reason for organizing packages.

- **To encourage the use of Julia for astronomy,** by making it obvious to new users which package should be used for each purpose. Good organization of packages will make it easier for new users, particularly those migrating from AstroPy to identify packages with similar features to those in AstroPy and begin useing them as soon as possible. 
- **To help identify packages and features that need to be implemented,** to ensure that JuliaAstro is as complete and full featured as possible, and to help prioritize those packages and features that need implementing.

### The reason for consolidating packages.

- **To encourage the use of Julia for astronomy,** by making it obvious to new users which package should be used for each purpose. Multiple packages with similar features and purposes are likely to confuse new users, which is likely to discourage them from using Julia for astronomy. A goal of the steering council should be to organize and consolidate packages to make it obvious to new users which package should be used for each purpose.
- **To ease the management of JuliaAstro,** by reducing the number of packages that need to be maintained. Fewer packages will make it easier for the Steering Council and Board to perform their duties overseeing and guiding JuliaAstro. Many similar packages are likely to increase the burden on the Steering Council and Board and discourage members from volunteering for these positions in the future.
- **To encourage developers to coordinate efforts** to reduce duplication, increase productivity, and improve the software. AstroPy has a big lead when it comes to the number of packages, but Julia has higher performance and productivity. By having developers coordinate efforts, instead of developing software alone and in a piecemeal approach, JuliaAstro can catch up to AstroPy and surpass it in a modest amount of time. In addition the software is likely to be more generally applicable, more performant, and easier to use.

### Astrometry and time-keeping coordination (Paul, Stefan)

- How do the following packages all fit together? Would a write-up on our main page/roadmap be useful?

> [!WARNING]
>
> Note: I do not have domain knowledge for these packages, and just threw this list together. Apologies if some of the packages on here are unrelated to the current discussion. - Ian

<details><summary>Packages</summary>

  - [Astrometry.jl](https://github.com/barrettp/Astrometry.jl)
  - [AstroTime.jl](https://github.com/JuliaAstro/AstroTime.jl)
  - [CALCEPH.jl](https://github.com/JuliaAstro/CALCEPH.jl)
  - [EarthOrientation.jl](https://github.com/JuliaAstro/EarthOrientation.jl)
  - [ERFA.jl](https://github.com/JuliaAstro/ERFA.jl)
  - [EphemerisSources.jl](https://github.com/JuliaAstro/EphemerisSources.jl)
  - [GeneralAstroDynamics.jl](https://github.com/JuliaAstro/GeneralAstrodynamics.jl)
  - [HORIZONS.jl](https://github.com/PerezHz/HORIZONS.jl)
  - [SolarPosition.jl](https://github.com/JuliaAstro/SolarPosition.jl) - Congrats on the [newsletter](https://discourse.julialang.org/t/this-month-in-julia-world-2025-11/134433) shoutout!
  - [SPICE.jl](https://github.com/JuliaAstro/SPICE.jl)

</details>
    
- Fergus:
    - Could potentially have a core dev hackathon.
    - Meta package for novices 
    
### Spectroscopy (Ian, Chris, Fergus)

- Recent discussion came up on using [Spectra.jl](https://github.com/JuliaAstro/Spectra.jl) (to be renamed) with [PhotometricFilters.jl](https://github.com/JuliaAstro/PhotometricFilters.jl) and [SpectralFitting.jl](https://github.com/JuliaAstro/SpectralFitting.jl).
- Could Spectra.jl be streamlined and serve as a "base" package for containing wavelength and flux data? Essentially serving as a [`Spectrum` object](https://specutils.readthedocs.io/en/stable/types_of_spectra.html) in astropy. We have a [PR for this here](https://github.com/JuliaAstro/Spectra.jl/pull/24).
- A base spectrum package is a go. Ian will follow up.

## Funding (Paul, Ian)

- We are adding JuliaAstro to the [FLOSS/fund](https://floss.fund/) directory.
- Our understanding is that it serves as a "Europass" for grant applications that are reviewed at the end of each quarter and funded from an annual $1 million annual pool. Can add a new project for funding anytime.
- Currently funded projects / organizations can be publically [viewed here](https://floss.fund/projects/2025/), and entire directory can be [viewed here](https://dir.floss.fund/)
- Steps to add a project:
    - Add an entry to our [`funding.json` file here](https://github.com/JuliaAstro/JuliaAstro.github.io/blob/main/docs/src/funding.json). We have used [FITSFiles.jl](https://github.com/JuliaAstro/FITSFiles.jl) as an example.
    - Add a `.well-known/funding-manifest-urls` file to the toplevel of your repo with the following contents:
        
        ```
        https://juliaastro.org/funding.json
        ```
        This establishes provenance and links all projects requesting funding back to JuliaAstro
- Todos:
    - Add JuliaAstro to FLOSS/fund directory after our `funding.json` is filled in a bit more
    - Sign up for GitHub Sponsors to collect funds. Does anyone have experience with this? Are there other avenues that should be explored?
    - If (big IF) our organization is accepted as a fiscally sponsored NumFOCUS project, we can use them to sign up for both GitHub Sponsors and Every.org (see [this article](https://ziglang.org/news/migrating-from-github-to-codeberg/) for Zig's transition to this platform over Github Sponsors).
    - ASDF2.jl: Ian adding floss fund file stub

## learn.JuliaAstro (Ian)

- Astropy recently [refreshed their learn.astropy site](https://numfocus.medium.com/explore-the-redesigned-learn-astropy-org-75e55384a62b), which inspired me to start experimenting with a site of our own: [learn.JuliaAstro](https://learn.juliaastro.org)
- It is still very (_very_) much early days and not currently ready for community feedback.
- Once a few more things are in place (listed below), I plan to open a community announcement next year™ to solicit more examples to add to the site. Does this sounds reasonsable to folks?
    - [Contribution guidelines](https://learn.astropy.org/contributing/)
    - One, and only one way, to plot things. Makie.jl (Modern, pure Julia)
    - One, and only one way, to handle units (Exploring [Unitful vs. DynamicQuantities.jl](https://github.com/JuliaAstro/JuliaAstro.github.io/issues/187))
- These requirements are opinionated by design. The goal is to provide an approachable, uniform interface for newcomers that uses widespread, modern tools. We can of course link out to the myriad other methods we have to accomplish the same thing, but the ideal is to keep things focused for beginners.

## Meta (All)

- Where should these notes live? Ideally, these notes should be easily accessible, discoverable, and transparent to the wider community.