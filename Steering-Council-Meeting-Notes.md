## 2025-12-10 18:30 UTC [Steering Council Meeting 1]

### Participants

- Abhro R (FIT)
- Chris Garling (UVa)
- Fergus Baker (Newcastle)
- Ian Weaver (SETI)
- Paul Barrett (GWU)
- Stefan de Lange

> [!NOTE]
>
> The goal of the Steering Council is to manage the development of JuliaAstro on a monthly timescale.
>
> The goal of this first, short 30 minute meeting is to focus on discussing the Steering Council's mission. Further technical discussions will be organized and planned for future meetings.

### Project Organization and Consolidation (All)

#### The reason for organizing packages.

- **To encourage the use of Julia for astronomy,** by making it obvious to new users which package should be used for each purpose. Good organization of packages will make it easier for new users, particularly those migrating from AstroPy to identify packages with similar features to those in AstroPy and begin useing them as soon as possible. 
- **To help identify packages and features that need to be implemented,** to ensure that JuliaAstro is as complete and full featured as possible, and to help prioritize those packages and features that need implementing.

#### The reason for consolidating packages.

- **To encourage the use of Julia for astronomy,** by making it obvious to new users which package should be used for each purpose. Multiple packages with similar features and purposes are likely to confuse new users, which is likely to discourage them from using Julia for astronomy. A goal of the steering council should be to organize and consolidate packages to make it obvious to new users which package should be used for each purpose.
- **To ease the management of JuliaAstro,** by reducing the number of packages that need to be maintained. Fewer packages will make it easier for the Steering Council and Board to perform their duties overseeing and guiding JuliaAstro. Many similar packages are likely to increase the burden on the Steering Council and Board and discourage members from volunteering for these positions in the future.
- **To encourage developers to coordinate efforts** to reduce duplication, increase productivity, and improve the software. AstroPy has a big lead when it comes to the number of packages, but Julia has higher performance and productivity. By having developers coordinate efforts, instead of developing software alone and in a piecemeal approach, JuliaAstro can catch up to AstroPy and surpass it in a modest amount of time. In addition the software is likely to be more generally applicable, more performant, and easier to use.

#### Astrometry and time-keeping coordination (Paul, Stefan)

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
    
#### Spectroscopy (Ian, Chris, Fergus)

- Recent discussion came up on using [Spectra.jl](https://github.com/JuliaAstro/Spectra.jl) (to be renamed) with [PhotometricFilters.jl](https://github.com/JuliaAstro/PhotometricFilters.jl) and [SpectralFitting.jl](https://github.com/JuliaAstro/SpectralFitting.jl).
- Could Spectra.jl be streamlined and serve as a "base" package for containing wavelength and flux data? Essentially serving as a [`Spectrum` object](https://specutils.readthedocs.io/en/stable/types_of_spectra.html) in astropy. We have a [PR for this here](https://github.com/JuliaAstro/Spectra.jl/pull/24).
- A base spectrum package is a go. Ian will follow up.

### Funding (Paul, Ian)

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

### learn.JuliaAstro (Ian)

- Astropy recently [refreshed their learn.astropy site](https://numfocus.medium.com/explore-the-redesigned-learn-astropy-org-75e55384a62b), which inspired me to start experimenting with a site of our own: [learn.JuliaAstro](https://learn.juliaastro.org)
- It is still very (_very_) much early days and not currently ready for community feedback.
- Once a few more things are in place (listed below), I plan to open a community announcement next year™ to solicit more examples to add to the site. Does this sounds reasonsable to folks?
    - [Contribution guidelines](https://learn.astropy.org/contributing/)
    - One, and only one way, to plot things. Makie.jl (Modern, pure Julia)
    - One, and only one way, to handle units (Exploring [Unitful vs. DynamicQuantities.jl](https://github.com/JuliaAstro/JuliaAstro.github.io/issues/187))
- These requirements are opinionated by design. The goal is to provide an approachable, uniform interface for newcomers that uses widespread, modern tools. We can of course link out to the myriad other methods we have to accomplish the same thing, but the ideal is to keep things focused for beginners.

### Meta (All)

- Where should these notes live? Ideally, these notes should be easily accessible, discoverable, and transparent to the wider community.