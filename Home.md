## High-Level Overview

Adaptive Tanks is a procedural tank mod for KSP(1) based on the principle of stacking multiple pre-modeled and pre-textured 'segments' to construct a tank of some user-requested dimension.

### Adaptive Tanks _vs._ $OtherMod

Adaptive Tanks is distinct from the venerable [ProceduralParts](https://github.com/KSP-RO/ProceduralParts), which generates meshes entirely from code. This approach limits the available geometries to 'simple' solids such as cylinders, cones, polygonal prisms, and so forth. Textures are applied _via_ tiling, limiting the amount of detail that is possible.

Rather, Adaptive Tanks may be considered a spiritual successor to [SSTU](https://github.com/shadowmage45/SSTULabs), which implements a three-component model stacking system wherein the user selects a 'nose', a 'core', and a 'mount'. Dimension configuration is achieved by swapping between core models of different lengths. While able to offer parts of higher artistic fidelity than ProceduralParts, the artist must still model every length of tank individually. Unfortunately, SSTU suffers from a significant amount of technical debt and is difficult to iterate upon.

### The Anatomy of an Adaptive Tank

#### Layers

First, a tank is dissected into two _layers_: the **skin** and the **core**. The core represents the container(s) for propellant, while the skin represents the outside appearance of the tank as well as any structural members (intertanks, thrust structures, nosecones, &c.).

> [!NOTE]
> This dissection is not fully congruent with the real-life construction of rocket tankage. In particular, the sidewalls of a tank are constructed from a single piece of material. Nevertheless, artifically plastering a skin layer over the sidewall of the core tank allows the modder to reason about the appearance the tank and the geometry of the container separately.

#### Regions

Each layer is further dissected into a collection of _proto-segments_ (or **regions**), which are high-level designations reflecting functionality.

There are three types of _fueled_ regions, or **roles**:

- The **body**, which contains a single propellant and must connect to other fueled regions on both ends.
- The **tank cap**, which caps off a fueled region. It connects to a fueled region on one end, and may connect to an unfueled region (or another part) on the other.
- The **intertank**, which bridges between two _different_ fueled regions.

In the core layer, these roles have straightforward visual interpretations: cylindrical barrels, hemispherical domes, and pairs of domes (or no outward indication in the case of 'common bulkhead' designs _à la_ S-II or Centaur), respectively.

In the skin layer, as previously mentioned, the visual interpretation is more nebulous. The body region reflects the paint/appearance of the tank barrel, while the tank cap and intertank reflect the structural elements that transmit thrust loads between the adjacent regions.

Thus, for each layer, the propellant containers are broken down into the following sequence of regions: bottom cap | at least one body, separated by intertanks | top cap. A standard bipropellant container would be: bottom cap | body | intertank | body | top cap.

Sometimes, there is structure that extends beyond the boundaries of the propellant containers, such as an unfueled aerodynamic nose cone. For this use, there is an additional role, the unfueled **accessory**. It is only permitted for the skin layer.

#### Segments

A tank is constructed by elaborating semantic regions into a **stack** of concrete **segments**; a single segment-_item_ in the stack corresponds to the placement of a single **asset** (_i.e._, `.mu` file). However, a single **segment definition** may contain multiple asset definitions, which are available as choices to the stacking algorithm (_vide infra_).

Each segment definition may designate as many roles as its asset supports, with the exception that they must all be fueled or unfueled. That is, an accessory segment must only be an accessory.

The **tank cap**, **intertank**, and **accessory** regions map straightforwardly to segment roles of the same name: one region is represented by one segment. They are called **fixed** segments.

Some tank cap models may be designed to directly face the outer terminus of the part (_e.g._ the fueled Shuttle External Tank nosecone), while others may be designed to interface with an accessory. Thus, the tank cap role is further split into **internal** and **terminal** variants. A terminal cap may not be used with an accessory (that is, it is the last segment in the stack), while an internal cap must have an accessory. Most cap models will tolerate both roles; some specialized models require a terminal-only role. It is difficult to imagine a model that calls for an internal-cap-only role.

The ability to resize the tank comes from the **body** segment, which is **flexible**: a single body _region_ may be elaborated into an arbitrary number of body _segments_. The stacking algorithm will choose assets from the ones declared in the segment definition that best fit the requested dimensions.
