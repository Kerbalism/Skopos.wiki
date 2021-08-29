This document is a design proposal. Σκοπός (translit. _Skopos_; formerly known as KerbalismContracts) was created by SirMortimer to fulfil the technical requirements for its implementation.

#### Rationale

The overall goal is to leave mission design (orbit choice, constellation design) to the player, instead of forcing a particular solution (such as a specific orbit specified by the contract).

To the extent possible, the idea is for the constraints to be true mission requirements (e.g., a required imaging resolution), rather than proxies for physical constraints arising from them (e.g., a maximum observation distance). Properties of instruments, combined with mission requirements, naturally lead to similar constraints (observing from further away requires a larger telescope, which is generally impractical, especially as it needs to be sent further), while remaining flexible and allowing for creative solutions (if you have a base on another planet, installing a large telescope there may be feasible).

# Overview

In the [*Orbits and missions*](#orbits-and-missions) section, we survey real-life missions, focusing on the varied mission profiles that can fulfill their objectives.

We then focus on spacecraft, and specifically on instrumentation, in the [*Instruments*](#instruments) section.
The goal here is threefold:
- to allow for reuse of spacecraft designs (or even actual spacecraft) across very different missions: where the *Orbits and missions* section was about the various orbits that can be used for a mission, this one is about the various missions that a spacecraft can perform;
- to reduce part spam, since a plethora of mission-specific parts clutters parts lists and tech trees without bringing much;
- to define the constraints on mission design that arise from a combination mission requirements and instrument characteristics.

# Orbits and missions

In this section, we propose some contracts mirroring real-life mission objectives, highlighting relevant mission constraints and providing examples of the ways in which the objectives have been met in various missions.

This section is heavily inspired by Capderou’s 2012 book [*Satellites : de Kepler au GPS*](https://twitter.com/eggleroy/status/1123556005042970624); the title of the section is drawn from Capderou’s [earlier book](https://insu.cnrs.fr/fr/satellites-orbites-et-missions)).

Where a particular approach requires 𝑛-body or extended-body gravitation, we make a note of this; however, there are always alternative approaches, so that none of these contracts are Principia-specific.

We group the missions in three main categories:
- [space observatories](#space-observatories);
- [Earth observation](#earth-observation);
- [infrastructure](#infrastructure).

A [fourth section](#miscellaneous) contains miscellaneous missions that did not really fit into that classification.

## Space observatories

### Solar observation

The primary constraint for a solar observatory is, obviously, that the spacecraft have a direct line of sight to the Sun.

A spacecraft which spends a significant amount of time in the dark can perform solar observation (e.g., the [SOLAR](https://en.wikipedia.org/wiki/SOLAR_(ISS)) experiment on the ISS), but this is less efficient.
Note however that even some dedicated solar observatories (especially older ones) have used such orbits: [OSO](https://en.wikipedia.org/wiki/Orbiting_Solar_Observatory)-1 through -8 were in low-Earth orbits inclined 33°, [SOLRAD](https://en.wikipedia.org/wiki/SOLRAD)-8 through -10 were inclined between 50° and 60° (Capderou 2012).

Further, solar observatories can also have a space weather monitoring mission: the goal is then that the Sun be observed *at all times*, or at least most of the time.

For better monitoring, it may be required that the Sun be observed *from multiple angles* at all times.

the [STEREO-A and STEREO-B spacecraft](https://en.wikipedia.org/wiki/STEREO) achieve that by being on heliocentric orbits below and above the Earth respectively. Combined with L<sub>1</sub> or Earth orbit satellites, they can sometimes achieve [a nearly complete view of the Sun](https://upload.wikimedia.org/wikipedia/commons/b/b6/STEREO_EUV_Feb10_rotating.gif).

One constraint can be continuity with previous missions.

To quote the [PROBA2/SWAP & LYRA Science Management Plan](http://www.issibern.ch/teams/SCSL/Documentation/SMP.html):
> Continuity. The EUV corona has been continuously imaged by EIT onboard SOHO since the beginning of the present solar cycle. SDO will be launched at the beginning of the next solar cycle. The risk is non-negligible that the SOHO or EIT operations fail before the launch of SDO. Without a temporal overlap between the two EUV imaging missions it will be hard to compare two solar cycles. This is the same problem as the measurement of the Solar Constant over several solar cycles. PROBA2/SWAP will provide an extra chance for continuously overlapping EUV observations from SOHO to SDO.

Many orbits are used for dedicated solar observatories.

Some orbit choices minimize or eliminate eclipse.
- Sun-synchronous crepuscular orbit; requires the least Δv, but, because of the axial tilt of the Earth, the spacecraft will still experience (short, up to 20 min per revolution) eclipse near the solstices. *Requires extended-body gravity.*

  Examples:
  - [TRACE](https://en.wikipedia.org/wiki/TRACE);
  - [ACRIMSAT](https://en.wikipedia.org/wiki/ACRIMSAT);
  - [IRIS](https://en.wikipedia.org/wiki/Interface_Region_Imaging_Spectrograph);
  - [ひので](https://en.wikipedia.org/wiki/Hinode_(satellite));
  - [Picard](https://en.wikipedia.org/wiki/Picard_(satellite));
  - [PROBA-2](https://en.wikipedia.org/wiki/PROBA-2);
- Earth-Sun L<sub>1</sub>; no eclipse, requires less Δv than going to a heliocentric orbit; however at this distance, the DSN is required for the downlink. *Requires* 𝑛-*body gravity.*
  
  Examples:
  - [SOHO](https://en.wikipedia.org/wiki/Solar_and_Heliospheric_Observatory);
  - [ACE](https://en.wikipedia.org/wiki/Advanced_Composition_Explorer);
  - [DSCOVR](https://en.wikipedia.org/wiki/Deep_Space_Climate_Observatory) (also does Earth observation);
  - [Wind](https://en.wikipedia.org/wiki/Wind_(spacecraft));
  - [Aditya](https://en.wikipedia.org/wiki/Aditya-L1) (planned).

- Heliocentric orbit; requires lots of Δv, can observe the sun from places other than Earth. The main example is [STEREO](https://en.wikipedia.org/wiki/STEREO).
  Note that probes such as [Helios](https://en.wikipedia.org/wiki/Helios_(spacecraft)), [Ulysses](https://en.wikipedia.org/wiki/Ulysses_(spacecraft)), or [Parker Solar Probe](https://en.wikipedia.org/wiki/Parker_Solar_Probe) are in heliocentric orbits, but are designed for altitude (and, for Ulysses, latitude coverage) constraints that are more akin to planetary science missions than to sustained solar observation missions.

- Earth-Sun L4/L5: An early plan for STEREO; see also [LUCI aboard Lagrange](https://arxiv.org/abs/2009.04788). TODO(egg): elaborate.

- Inclined geosynchronous orbit; eclipse season (up to 72 min per revolution) twice a year. Example: [SDO](https://en.wikipedia.org/wiki/Solar_Dynamics_Observatory).

Other solar observatories are in miscellaneous low-Earth orbits that do not seek to minimize eclipse. Examples:
- [OSO](https://en.wikipedia.org/wiki/Orbiting_Solar_Observatory) missions, inclined 33°;
- [SOLRAD](https://en.wikipedia.org/wiki/SOLRAD), inclined between 50° and 60°;
- [Коронас-Фотон](https://en.wikipedia.org/wiki/Koronas-Foton), inclined 82°;
- [ようこう](https://en.wikipedia.org/wiki/Yohkoh), inclined 31°;
- [SORCE](https://en.wikipedia.org/wiki/Solar_Radiation_and_Climate_Experiment), inclined 40°.

TODO(egg): mention high latitudes and things like Ulysses.

#### Example contracts:

All these contracts should be renewable, with better rewards for renewal, to encourage continuity.

> The Sun must be observed with an X-ray photometer for a total of six months over one year.

> The Sun must be observed with an extreme ultraviolet telescope 95 % of the time over one year.

> The Sun must be observed with an ultraviolet spectrometer 100 % of the time over one year.

> 70 % of the surface of the Sun must be observed with a white-light coronagraph 95 % of the time over one year.



### Solar system observation

### Deep sky observation

#### Survey telescopes
The most important features of a survey telescope are field of view and exposure duration. Orbits are chosen based off of a balance of availability of portions of the sky and ease of bringing data back down.

- TESS's 13.7 day Lunar Resonant Orbit (P/2) is a good exotic orbit case study:
  - Extended observations
  - Thermal stability (lack of eclipses, theoretically convenient earth and moon positions)
  - Low Earth/Moon stray light level compared with LEO(!)
  - Low radiation (never gets low enough to be inside the Van Allen belts)
  - Excellent pointing stability (lack of atmospheric drag or gravity gradient, much like an earth leading/trailing orbit)
  - Kozai mechanism induced stability(!?) here, meaning no need for stationkeeping
  - High downlink rates (apogee is not much farther than the Moon, perigee is slightly closer than GEO, so very easy with 34 m dishes on the DSN)
Notable slide: https://photos.app.goo.gl/4K8g8HG32cGENk8z9
sourced from an STScI talk: https://cloudproject.hosted.panopto.com/Panopto/Pages/Viewer.aspx?id=768b2761-a534-4026-b644-a9e40150ccd2

TODO(egg): look at https://www.iau.org/static/science/scientific_bodies/working_groups/267/report-uva-wg-20200730.pdf.

#### Special considerations for infrared astronomy
Compared with optical telescopes, the primary problem is cooling. Aside perhaps from [Hubble](https://en.wikipedia.org/wiki/Hubble_Space_Telescope) (which only goes out to 1.6 μm, and only gained that ability after the second servicing mission) and early iterations of [SIRTF](https://en.wikipedia.org/wiki/Spitzer_Space_Telescope) (which would have been brought back to earth for maintenance and refilling coolant every few weeks), infrared instruments make extensive use of passive cooling, and are exclusively placed in orbits to mitigate heating from the Earth and Sun. Several orbits are used to this end.

- Sun-Synchronous orbit; Requires the least ΔV, and keeps the sun in a consistent location (if somewhat away from the earth). *Requires extended-body gravity.*
  Examples:
  - [IRAS](https://en.wikipedia.org/wiki/IRAS);
  - [COBE](https://en.wikipedia.org/wiki/Cosmic_Background_Explorer);
  - [明かり](https://en.wikipedia.org/wiki/Akari_(satellite));
  - [WISE](https://en.wikipedia.org/wiki/Wide-field_Infrared_Survey_Explorer);
- Earth-Sun L<sub>2</sub>; Keeps the Earth and Sun (and Moon!) all in one direction, so that they can be easily blocked with a sunshield. Earth is also always in the same direction, making pointing and antenna design easier. The greater distance requires using the DSN for downlink. *Requires 𝑛-body gravity.*

  Examples:
  - [Herschel](https://en.wikipedia.org/wiki/Herschel_Space_Observatory);
  - [JWST](https://en.wikipedia.org/wiki/James_Webb_Space_Telescope);
- Earth-Trailing orbit; At sufficiently large distances from Earth, it can be ignored as a thermal source, so the spacecraft merely has to deal with the Sun. Requires less station-keeping than a Lagrange point and less ΔV than HEO, but requires using the DSN, and regularly repointing the spacecraft to downlink. Long duration missions present problems of increasing distances (reduced data rates in real life, probably just DSN upgrades here), and increasingly unfavorable pointings. (Sun angle presents both heating and power issues in the case of Spitzer's Beyond Phase)

  Examples:
  - [Spitzer](https://en.wikipedia.org/wiki/Spitzer_Space_Telescope);

TODO: discuss misc orbits (ISO's highly eccentric 24 hour orbit, [the high earth orbit planned at one point for Spitzer](https://appel.nasa.gov/2006/10/01/finding-a-way-the-spitzer-space-telescope-story/)), better research sun-synchronous ones. (These seem to also be crepuscular?), radiation effects on sensors (both IR and X-ray sats have periods of uselessness from passing through the van Allen belts)

TODO: the constraints for CoRoT are well documented, e.g., https://corot.cnes.fr/fr/COROT/Fr/contraintes_mission.htm; mention that.

## Earth observation

### General considerations

Many kinds of instruments are involved in Earth observation, and some of the constraints that affect the choice of orbit come from intrinsic properties of the instruments.

#### Altitude

High resolution imaging, as well as most non-imaging Earth observation instruments (radars, scatterometers, lidars, etc.) require that the satellite be at LEO altitudes; while some sets of constraints (especially in meteorology) are better satisfied by GEO, most solutions are LEO.

#### Power

Some instruments are power-hungry (radars, [scatterometers](https://en.wikipedia.org/wiki/Scatterometer)), and require that eclipse (where the solar panels cannot provide power) be rare and brief.  For low orbits, this favours a crepuscular sun-synchronous orbit.

#### Instrument swath

Together with considerations of cycle and sub-cycle length, this is one of the main constraints on phasing: one generally requires that most of the Earth be observed at regular interval, so that the interval between neighbouring ground tracks should be less than the swath.

#### Altimetric oceanography

For some satellites, the orbit should *not* be sun-synchronous: in particular oceanographic satellites that perform altimetry, such as TOPEX/Poséidon, Jason-1 and -2, or SWOT (planned), need to observe the oceans under varied solar angles so as not to be biased by tides.

#### Illumination of the observed area

This is one of the main reason for non-crepuscular sun-synchronous orbits: imaging requires sunlight at a reasonably high angle (minimal solar elevations considered usable range from 10° to 30° depending on the application).

At latitudes far from the equator, there is a narrower window of mean solar time around noon that is suitable to observation, so the satellite should pass there at local noon to observe these latitudes.

When the observation targets are in the northern hemisphere, this favours either of two choices for the (local) mean solar time of the ascending node—see figure:
- around 22:30, with a descending node around 10:30, going *down* the northern latitudes between 11:30 and 10:30, with good *morning* illuminations towards the *descending* node;
- around 13:30, with a descending node around 01:30, going *up* the northern latitudes between 13:30 and 12:30, with good *afternoon* illuminations towards the *ascending* node.

These have sunlit imaging passes crossing the equator either side of noon, and closer to noon in the north.

![](https://i.imgur.com/e3FsydK.png)

The morning option (ascending node around 22:30) is the one most often chosen, to avoid afternoon clouds.

Note that solar elevation not only depends on latitude and mean solar time, but also varies with the seasons; observation is possible at higher latitudes during northern summer (but images will be more affected by glint; see the next section).

![](https://i.imgur.com/T3L1cTp.png)

See also https://www.researchgate.net/post/How_to_choose_the_range_of_sun_elevation_angles_of_remote_sensing_satellite_collection.

#### Night-time imaging

Some (but not all) instruments can be used for imaging at night as well as in sunlight.

Thermal infrared on MODIS or the day/night panchromatic band on VIIRS are examples.

Note that night-time imaging is also subject to nontrivial solar elevation constraints; it is not enough for the sun to be below the horizon, twilight has to be over, which means that there is a (negative) maximum solar elevation. See the figure below for the civil (-6°), nautical (-12°) and astronomical (-18°) twilights along the orbit of EROS B on the equinoxes and solstices.

![](https://i.imgur.com/uww5g7k.png)

Night-time imagery from EROS B is commercially available. [This chart](https://apollomapping.com/wp-content/user_uploads/2012/10/EROSB_nighttime_imaging_periods.pdf) lists the availability of this product by latitude over the year; comparing the solstices with the figure above hints to a maximum solar elevation of about -15°.

Night-time imaging should probably be considered a separate experiment from the KSP point of view: even if done in the same band, the products of nighttime observation generally have distinct uses, and are not substitutes for daytime imaging; daytime imaging has broader uses, and should probably be worth more in contracts and science all other things being equal.

#### Sun glint

### Monitoring

#### Meteorology

### Targeted observation

### Applicability to planetary science

## Infrastructure

### Navigation satellite systems

#### Exotic systems (TRANSIT, 北斗一号)

### TRANSIT

See https://www.ion.org/museum/files/TransitBooklet.pdf.
> A usable satellite pass will be above the horizon between 10 and 18 minutes, which determines the number of Doppler counts acquired. Typically 20 to 40 counts will be collected by modern equipment.

The requirement is roughly "At latitudes lower than φ (or perhaps within some geographic region), within any Δt period (max time between fixes), be able to see a satellite for at least δt (pass duration), and during that time its radial velocity should change by Δv".
There is a complication induced by the requirement of known altitude for positioning: passes at higher elevations will lead to a higher position error from the same error in altitude, so there is some sort of DOP thingy going on here. TODO(egg): derive a formula for that.

#### Systems based on timing and ranging

https://en.wikipedia.org/wiki/Dilution_of_precision_(navigation)

https://gssc.esa.int/navipedia/index.php/Positioning_Error
HPDOP, VPDOP can be used to estimate the horizontal and vertical position error from the pseudorange error, where G is the matrix from https://gssc.esa.int/navipedia/index.php/Code_Based_Positioning_(SPS) (or equivalently the matrix A from the Wikipedia article).
We will ignore pseudorange error correlations, but the errors may differ in magnitude if the satellites are meaningfully different (clock accuracy, ability to correct for the ionosphere with dual-frequency signals, etc.). For that, see equation (8) of https://gssc.esa.int/navipedia/index.php/Parameters_adjustment, with a diagonal R whose entries are the squared pseudorange errors (the error is then the square root of the trace of the relevant submatrix).

TODO(egg): I am not completely sure how to compute reasonable pseudorange errors; we should probably add several contributions together, and reduce some under some conditions; e.g., if the satellite broadcasts in two frequencies, the ionospheric error vanishes; in the presence of WAD SBAS, it should be somewhat reduced. See https://gssc.esa.int/navipedia/index.php/Ionospheric_Delay, https://gssc.esa.int/navipedia/index.php/SBAS_Fundamentals.

TODO(egg): Note in particular the difference in stationkeeping strategies between GPS, whose orbits are heavily perturbed by resonances with the geopotential, and whose planes are not kept (variation in Ω by a couple of degrees within satellites that are nominally part of the same plane, irregular spacing along-plane), and the more tightly-controlled ГЛОНАСС and Galileo (which have longer recurrence cycles). This makes it clear that a contract ought not require closely adhering to specific orbits (lest the real GPS fail such a contract). 

### Telecommunications

Telecommunication missions require providing some bandwidth (possibly under some latency constraint) between points on the surface, generally with high availability (with the exception of very early systems, e.g. Telstar).
These points may be predefined ground stations (Telstar 1, Early Bird, Молния) or arbitrary individual customers in the serviced area (TVRO and then DTH TV, Iridium, etc.).
Individual customers equipped with a dish—rather than an omnidirectional antenna—may require fixed pointing.

For intermittent links (Telstar 1 and 2, Relay 1 and 2) the requirements are likely on pass length and frequency, i.e., x minutes of uninterrupted signal at the requisite bandwidth in any y-hour period.

For continuous links (be that via one or multiple satellites, with ground stations that are tracking or not) the requirement should instead be availability percentage (signal at the requisite bandwidth and latency at least x% of the time).

## Miscellaneous

### Microgravity

### Gravitational wave observatories (?)

### Satellite geodesy (?)

# Instruments

The structure of this section does *not* mirror that of the preceding one. This is because instruments are similar across very different mission types: Earth observation telescopes and space observatories are [not fundamentally different](https://what-if.xkcd.com/32/), aside from being pointed in different directions; likewise radio is radio, and the same antenna can be used for communications as well as SAR (example: Magellan high gain).

## Imagers

Imaging tasks require, among other things:
- that enough light from the target make it to the sensor;
- that the image have sufficient resolution;
- that the target lie within the field of view (for extended targets, i.e., planetary surfaces or sky surveys, this requirement becomes one of coverage of the target).

The primary characteristics that are relevant to those requirements are aperture and field of view.
Greater aperture grants more light, and a greater maximal resolution; however, a larger aperture directly leads to a bulkier and heavier part.

A narrower field of view allows for higher resolution (within the diffraction limit), but leads to lower coverage of extended targets.

We first split the electromagnetic spectrum in three regions that require a fundamentally different optical train, in such a way that hardware that observes in one region cannot observe far in the others:
- Optical: infrared through ultraviolet, with conventional optics: various classic reflectors, refractors at small apertures, the occasional catadioptric design;
- X-ray & EUV: grazing incidence optics, i.e., [Wolter telescopes](https://en.wikipedia.org/wiki/Wolter_telescope), or normal incidence multilayer coated optics;
- Microwave: the land of antennæ, with feed horns and other radio magic.

Most instruments fall squarely in one category or the other, and spacecraft that need to image across those boundaries carry multiple optical trains: DIRBE (IR) and DMR (microwave) on COBE, OM (visible & UV) and the main telescope (X-ray) on XMM-Newton.

### Optical imagers

Within the optical range, a characteristic that influences mission constraints and repurposability is the set of wavelengths imaged by the instruments. For the sake of simplicity, we can discretize that in a few bands:

- UV;
- Visible;
- NIR;
- MIR;
- FIR.

TODO(egg): define the wavelength ranges; can we get away with just NIR & FIR?

#### Game mechanics for optical imagers

The modeling of the instruments has to be oversimplified. KSP’s part-based approach means that we cannot do anything really in-depth when it comes to instrument design, and the goal here is not to make the player play a game of tweakables.
As a result, the only things that we model are those that materially affect mission design and cross-mission reusability, with a focus on orbit design.

Support for some set of bands can be a VAB tweakable.
The tradeoffs that discourage giving every telescope instruments for FIR to UV are:
- instruments add mass, so you should not bring an instrument that will not be usable;
- IR bands come with thermal constraints;
- supporting few bands makes it possible use mirror coatings that are more performant in those bands (but catastrophic in the others), e.g., Ag for visible, or Au for NIR & MIR, instead of Al.

The FoV should be a VAB tweakable as well; since we are not modelling the effects on weight of silly optics (a 2.4 m fisheye lens would be heavy), we should set a smaller upper limit on large apertures (2′.5 to 12° covers the HST-to-Kepler range), and a larger one for smaller instruments (see the survey below; up to at least 25° at 10 cm to cover TESS, 60° at 5 cm for solar imagers, and all the way to 180° on the tiny MARCI).

What remains is apertures; we need a selection of parts to cover the different apertures, from the webcam-sized MARCI to the HST which is the size of a Rockomax Jumbo-64.

Quoth the raptor:
> <@𒀯 𒄷 𒄈𒀭𒁇> example telescope sizes: 0.1 m (probe), 0.3 m (large probe, small telescope), 0.9 m (Spitzerish), 2.7 m (better HST), ~~5.4 m (smol JWST)~~ 8.1 m (chonk LUVOIR-B)

To that we must add at least a 30 mm camera, and a 10 mm one wouldn’t hurt.
In terms of looks, the 30 cm through 2.7 m ones can look like a classic space telescope (Spitzer, HST, Kepler, etc.), the real life looks of the smaller ones vary, from long cylinders to something more akin to a video camera.
A camera seems like a nice distinct look (since the telescopes already look like cylinders).
The 8.1 m telescope should ideally have a JWSTesque look (at those sizes, you typically don’t have an optical tube assembly).

Scanning instruments look different, have extra mass from the mechanical components; they must have dedicated parts, as they can have a much broader field of view at similar apertures. The range of apertures here is smaller (nobody is going to fly the Mount Palomar Hale Telescope on its mount, and at smaller aperture wide pushbrooms can be constructed with optics), so we can probably get away with only a couple of parts.

We ignore asymmetric fields of views, both from fixed and scanning imagers. The main reason for that is that handling that would require attitude control (including in timewarp), which does not exist in stock (nor in Principia at the moment).
The swath of a cone is similar to that of a cross-track pushbroom, so this is close enough for low-orbit imaging; for high-orbit (e.g., GEO) imaging, spinning the satellite can be used to create a swath, see, e.g. COBE, MSG, etc.
Note that this spin-induced scan can be combined with a scanning instrument for a two-dimensional scan (e.g., SEVIRI on MSG).

We should also model the occultation of solar Lyot coronagraph.  A Lyot coronagraph has a minimum usable distance (and the same coronagraph looks at higher levels of the corona if it is used further away), so modeling that seems interesting for mission constraints. 
A tweakable toggle for Lyot coronagraph seems OK, a slider for its field seems messy; we should probably make the occlusion a fixed fraction of the field, i.e., constant IWA/OWA.

#### Formulæ

TODO(egg): maybe we should use spectral quantities, and give formulæ integrated over a band.

Let 𝑑 be the aperture of the instrument ([𝑑] = m).

If the irradiance from the target is 𝐼 ([𝐼] = W/m<sup>2</sup>), the radiant flux from the target to the instrument is
> 𝛷 = 𝐼 π𝑑<sup>2</sup>/4 ([𝛷] = W).

In particular, for a target with an apparent bolometric magnitude 𝑚<sub>Bol</sub>:
> 𝛷 =  10<sup>-𝑚<sub>Bol</sub>/2.5</sup> 𝑓<sub>0</sub> π𝑑<sup>2</sup>/4.

where
> 𝑓<sub>0</sub> = 2,518 021 002 … × 10<sup>-8</sup> W/m<sup>2</sup>

is the zero point of apparent bolometric magnitudes (see [Résolution B2 *Sur la recommandation du "point zéro" des échelles de magnitude bolométrique absolue et apparente* adopted at the XXIXth General Assembly of the IAU in 2015](https://www.iau.org/static/resolutions/IAU2015_French.pdf)).


TODO(egg): Sensitivity as a function of temperature: what energy needs to be transferred to the sensor for the target to be observed? At what powers do we get into « fry the sensor » range ?

If the observation wavelength is 𝜆 ([𝜆] = m), the diffraction limit (highest possible angular resolution) is
> 𝜃 = arc sin 1.22 𝜆 / 𝑑 ([𝜃] = rad).

Note that, outside of radio which is treated separately, 𝜆 ≪ 𝑑, so 𝜃 = 1.22 𝜆 / 𝑑 is usable for all practical purposes.
In particular, when observing a planetary surface from a distance ℎ ([ℎ] = m), the best achievable spatial resolution is
> 1.22 ℎ 𝜆 / 𝑑.

TODO(egg): FoV and resolution: we should probably not model sensor characteristics, but for the sake of sanity in computing thresholds we should probably use some fixed reference sensor

#### Survey of optical imagers

##### Fixed

<!-- Please keep this list sorted by increasing aperture -->
| Telescope| Aperture | FoV | Bands |
|---|---|---|---|
| [MARCI / MRO](https://mars.nasa.gov/mro/mission/instruments/marci/) | < 1 mm | 180° | Visible, UV |
| [JCM / Juno](https://www.missionjuno.swri.edu/pub/e/downloads/JunoCam_Junos_Outreach_Camera.pdf) | ~3.5 mm (11 mm focal T/3.2) | 58° | NIR, Visible |
| [Mariner 6 & 7 WAC](https://ntrs.nasa.gov/archive/nasa/casi.ntrs.nasa.gov/19700009038.pdf) | 10 mm | 11° x 14° | Visible (red/green/blue) |
| [Mariner 9 VIS (WAC)](https://sci-hub.tw/https://doi.org/10.1364/AO.12.001775) | 13 mm | 13°.47 x 10°.45 | ~Visible |
| [Mariner 10 (WAC)](https://sci-hub.tw/https://agupubs.onlinelibrary.wiley.com/doi/abs/10.1029/JB080i017p02357) | 13 mm? (50 mm fl) | 11° x 14° | ~Visible |
| [HI1 / SECCHI / STEREO](https://earth.esa.int/web/eoportal/satellite-missions/s/stereo)* | 16 mm | ~19° (12 to 84 solar radii) | Visible |
| [HI2 / SECCHI / STEREO](https://earth.esa.int/web/eoportal/satellite-missions/s/stereo)* | 21 mm | ~60° (66 to 318 solar radii) | Visible |
| [Cor2 / SECCHI / STEREO](https://earth.esa.int/web/eoportal/satellite-missions/s/stereo)* | 30.5 mm | ~8° (15 solar radii - occultation at 1.25) | Visible |
| [Cor1 / SECCHI / STEREO](https://earth.esa.int/web/eoportal/satellite-missions/s/stereo)* | 36 mm | ~2°.1 (4 solar radii - occultation at 2) | Visible |
| [WISPR inner/ PSP](https://en.wikipedia.org/wiki/WISPR) | 42 mm | 40° | Visible |
| [WISPR outer / PSP](https://en.wikipedia.org/wiki/WISPR) | 51 mm |  58° | Visible |
| [Voyager ISS (wide angle camera)](https://sci-hub.tw/10.1117/12.7972560) | 57 mm? | 3°.2 | ~Visible (some NUV) |
| [Mariner 4 Television Experiment](http://hdl.handle.net/2060/19680019996) | 60 mm | 1°.05 x 1°.05 | Visible (red/green) |
| [TESS](https://en.wikipedia.org/wiki/Transiting_Exoplanet_Survey_Satellite) individual camera | [10.5 cm](https://heasarc.gsfc.nasa.gov/docs/tess/the-tess-space-telescope.html) | 24° | NIR |
| [CTX / MRO](https://mars.nasa.gov/mro/mission/instruments/ctx/) | 10.8 cm | 6° | Visible |
| [Voyager ISS (narrow angle camera)](https://sci-hub.tw/10.1117/12.957423) | 177 mm? | 0°.4 | ~Visible (some NUV) |
| [Mariner 10 (NAC)](https://sci-hub.tw/https://doi.org/10.1117/12.953923) | 178 mm | 0°.36 x 0°.48 | ~Visible |
| [Mariner 6 & 7 NAC](https://ntrs.nasa.gov/archive/nasa/casi.ntrs.nasa.gov/19700009038.pdf) | 203.2 mm | 1°.1 x 1°.4 | Visible (green) |
| [LoRRI / NH](https://en.wikipedia.org/wiki/Long_Range_Reconnaissance_Imager) | 20.8 cm | 0°.29 | Visible |
| [Mariner 9 VIS (NAC)](https://sci-hub.tw/https://doi.org/10.1364/AO.12.001775) | 213 mm | 1°.41 x 1°.09 | ~Visible (green) |
| CoRoT | [27 cm](https://arxiv.org/pdf/2005.14155.pdf) | [2°.8](http://www.esa.int/Science_Exploration/Space_Science/COROT_overview) | Visible |
| [OM / XMM-Newton](https://en.wikipedia.org/wiki/XMM-Newton#Optical_Monitor) | 30 cm | 17′ | Visible, UV |
| [EPIC / DSCOVR](https://en.wikipedia.org/wiki/Deep_Space_Climate_Observatory#EPIC) | 30.5 cm | 0°.61 | Visible |
| WISE | 40 cm | 47′ | MIR, NIR |
| [HiRISE / MRO](https://www.uahirise.org/specs/) | 50 cm | 1°.14 | NIR, Visible |
| GALEX | 50 cm | 1°.2 | UV |
| IRAS | 57 cm | [~5′](https://irsa.ipac.caltech.edu/IRASdocs/iras_mission.html) | MIR, FIR |
| [ISO](https://en.wikipedia.org/wiki/Infrared_Space_Observatory) | 60 cm | 3′ per instrument | FIR, MIR, NIR |
| [SST](https://en.wikipedia.org/wiki/Spitzer_Space_Telescope) | 85 cm | ~5′ ([IRAC](https://irsa.ipac.caltech.edu/data/SPITZER/docs/irac/highleveloverview/), [MIPS](https://irsa.ipac.caltech.edu/data/SPITZER/docs/mips/highleveloverview/)) | FIR, MIR, NIR |
| [Kepler](https://en.wikipedia.org/wiki/Kepler_space_telescope) | 95 cm | ~11° (115 deg<sup>2</sup>) | Visible |
| [HST](https://en.wikipedia.org/wiki/Hubble_Space_Telescope) | 2.4 m | [160″ for WFC3 UVIS](https://spacetelescope.org/about/general/instruments/wfc3/) ([complicated](https://hubblesite.org/image/4522/spacecraft)) | NIR, Visible, UV |
| [Herschel](https://en.wikipedia.org/wiki/Herschel_Space_Observatory) | 3.5 m | [~5′](https://www.herschel.caltech.edu/page/instruments) | FIR |
| JWST | 6.5 m | [3′](https://www.cosmos.esa.int/web/jwst-nirspec/home-old) | MIR, NIR |

* For the layout of the STEREO FoVs, see https://stereo.gsfc.nasa.gov/img/secchi_fov_labels.jpg, https://stereo.gsfc.nasa.gov/img/euvi_cor1_2_STEREO_fov_lab.jpg.

##### Scanning 

| Telescope| Aperture | FoV | Bands |
|---|---|---|---|
| [VIIRS / Suomi NPP, NOAA-20](https://en.wikipedia.org/wiki/Visible_Infrared_Imaging_Radiometer_Suite) | 19.1 cm | ~120° | MIR, NIR, Visible |
| [SEVIRI / MSG](https://www.eumetsat.int/website/home/Satellites/CurrentSatellites/Meteosat/MeteosatDesign/index.html) | [50 cm](http://www.esa.int/esapub/bulletin/bullet111/chapter4_bul111.pdf) | 22° | MIR, NIR, Visible |

### X-ray telescopes

| Telescope| Aperture | FoV | Bands |
|---|---|---|---|
| [EUVI / SECCHI / STEREO](https://earth.esa.int/web/eoportal/satellite-missions/s/stereo)* | 98 mm | ~0°.9 (1.7 solar radii) | UV |

TODO: add WFC / ROSAT, EIT / SOHO, ALEXIS, XMM-Newton, CXO

### Imaging radiometers

## Radio

The infrastructure for radar and telecommunications will be primarily based on RA.

In the absence of RA it may be possible to fall back to a degraded version of the telecommunications logic; radar will not be an option in the absence of RA.

Bands must be added beyond what RA already supports (most notably C-band), and it may be necessary to duplicate them for various bandwidths; the default channels are quite narrow, since they are built with DSN comms in mind rather than TV broadcast or synthetic aperture radar.

## Clocks

See _Performance of new GNSS satellite clocks_, http://dx.doi.org/10.5445/KSP/1000036610, table 4.1, for masses and power draws of various clocks.

