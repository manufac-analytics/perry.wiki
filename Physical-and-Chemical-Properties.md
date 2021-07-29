### Important Physical & Chemical Properties, Models and Concepts

#### Critical Temperature, Pressure and Volume

- Gases can be converted to liquids by compressing the gas at a suitable temperature.
- They become more difficult to liquefy as the temperature increases because the kinetic energies of the particles that make up the gas also increase.
- **Critical Temperature** of a substance is the least temperature **above** which vapor of the substance cannot be liquefied, no matter how much pressure is applied. [Ref.](https://www.chem.purdue.edu/gchelp/liquids/critical.html)
- **Critical Pressure** is the least pressure that will suffice to reduce that substance from the gaseous to the liquid state when **at** its critical temperature. [Ref.](https://www.nature.com/articles/060412e0)
- **Critical Volume** is the volume of a fixed mass of a fluid in its critical state, i.e., when it is at its critical temperature and pressure. [Ref.](https://www.oxfordreference.com/view/10.1093/oi/authority.20110803095648592)

---

- The Purdue resource mentions that **at** critical temperature, the substance cannot be liquefied but also goes on saying that critical pressure is the pressure at which a gas at critical temperature can be liquefied. So, to resolve the contradiction, we defined critical temperature as the temperature **above** which the gas cannot be liquefied.
- [This](https://www.sciencedirect.com/science/article/pii/B9780128125724000035) resource also agrees well with our conclusion. It says that:
  > The critical temperature for a pure substance is the temperature above which the gas cannot become liquid, regardless of the applied pressure.

---

#### Critical Compressibility Factor

- The **compressibility factor** measures the deviation of a real gas from ideal behavior. [Ref.](https://books.google.co.in/books/about/A_Textbook_of_Chemical_Engineering_Therm.html?id=hE3haLe0HRMC)
- It is the ratio of the volume of a real gas at a set of specified temperature and pressure to the volume occupied by the gas at the same temperature and pressure if it were an ideal gas.
- The compressibility factor of a perfect gas has a value of unity at all conditions.
- Since a real gas behave ideally as pressure is reduced, the compressibility factor of a real gas approached unity as the pressure is reduced to zero.
- The compressibility factor of a real gas can be less or more than unity depending on the temperature and pressure of the gas.
- **Critical Compressibility Factor** is the compressibility factor of a gas at critical temperature and critical pressure.

---

#### Principle of Corresponding States

- **Principle of Corresponding States** states that all gases when compared at the same reduced temperature and the reduced pressure, have **approximately** the same compressibility factor and all deviate from the ideal behavior to the same extent. [Ref.](https://books.google.co.in/books/about/A_Textbook_of_Chemical_Engineering_Therm.html?id=hE3haLe0HRMC)
- The reduced variables are obtained by dividing the actual variables by the corresponding critical constants.
- The compressibility factor of any single component substance is thus a function of only two properties, usually the reduced temperature and reduced pressure.
- It is to be noted that this principle is only an approximation and works the best for gases composed of spherical molecules; for non-spherical or polar molecules it fails.
- Its significance is that it enables one to coordinate the properties of a range of gases to a single diagram, viz., generalized compressibility chart.
- The generalized compressibility charts provide one of the best means of expressing the deviation from ideal behavior. When precise EOS is not available, these charts provide a convenient method for the evaluation of compressibility factor. The average deviation of the values from the experimental results is within `5%`.

---

#### Acentric factor

- The **Acentric Factor** was first proposed by Pitzer as a measure of the amount by which the thermodynamic properties of a particular substance differ from those predicted by the Principle of Corresponding States. [Ref.](https://www.thermopedia.com/content/287/)
- As mentioned above, the principle strictly applies to a fluid comprised of spherical molecules. Non-spherical or polar molecules show systematic deviations in their thermodynamic properties.
- It is these deviations which are correlated with the acentric factor.
- For spherical molecules, acentric factor is **almost exactly** zero. Nonspherical molecules have values above zero, but only the most severely non-spherical ones have values approaching unity.
- If the value is small, say less than `0.2`, the departures from corresponding states are approximately linear in acentric factor:

> > <img src="https://render.githubusercontent.com/render/math?math=Z(P_r, T_r) = Z_0(P_r, T_r) %2B w*Z_1(P_r, T_r)">

---

#### Rackett equation

- **Rackett Equation** is a simple generalized equation for predicting saturated liquid density or volume as a function of reduced temperature and critical compressibility factor ([Ref.](https://pubs.acs.org/doi/pdf/10.1021/je60047a012)):

> > <img src="https://render.githubusercontent.com/render/math?math=log(V_f/V_c) = (1-T_r)^{2/7} log(Z_c)">

- `V_f`: Saturated liquid volume; `V_c`: Critical volume; `T_r`: Reduced temperature; `Z_c`: Critical compressibility factor
- It is to be noted that both the critical volume and the critical compressibility factor are subject to large experimental errors which can severely hamper the predictive accuracy of the Rackett Equation. Average deviations of `2.4%` have been reported between the calculated and experimental liquid volumes in the past. [Ref.](https://pubs.acs.org/doi/pdf/10.1021/je60057a006)

#### Conformance with Rackett Equation

- Several of the conforming liquids are polar: hydrogen cyanide, ammonia, and acetone.
- This correlation fails with certain classes of polar compounds, viz., alcohols, carboxylic acids, and nitriles. [Ref.](https://pubs.acs.org/doi/pdf/10.1021/je60047a012)
- Molecules of carboxylic acids and of nitriles tend to dimerize in their liquid phases, and that of alcohol combine to form larger groups, possibly tetramers.
- The attraction between the molecules of a cyclic group will be much stronger that the attraction between molecules in different groups. The rapid volume decrease in the critical region for these compounds is brought about by the strong intergroup forces, while the less-than-predicted rate of decrease at lower temperatures is brought about by the weaker intergroup forces.
- Nitrogen dioxide, whose molecules dimerize, also does not conform.
- At least one additional parameter would be needed to correlate these departure from predicted behavior.
- The correlation also fails for those 2 liquids that exhibit the largest quantum effects, helium and hydrogen. Water conforms at reduced temperatures above ~0.82 only. Except for water (and deuterium oxide), the applicable range for all the conforming substances is from the triple point to the critical point.

---

#### Density

- **Density** is defined as mass per unit volume. [Ref.](https://g.co/kgs/ukgjNS)
- The density of a substance, in general, depends on temperature and pressure. The density of most gases is proportional to pressure and inversely proportional to temperature. Liquids and solids, on the other hand, are essentially incompressible substances and the variation of their density with pressure is usually negligible. The density of liquids and solids depends more strongly on temperature than it does on pressure.

#### Vapor Pressure

- Temperature and pressure are dependent properties for pure substances during phase-change processes, and there is one-to-one correspondence between temperature and pressure. At a given pressure, the temperature at which a pure substance changes phase is called the saturation temperature. At a given pressure, the temperature at which a pure substance changes phase is called the _saturation temperature_. Likewise, at a given temperature, the pressure at which a pure substance changes phase is called the _saturation pressure_.
- The **vapor pressure** of a pure substance is defined as the pressure exerted by its vapor in phase equilibrium with its liquid at a given temperature. Vapor pressure is a property of the pure substance, and turns out to be identical to the saturation pressure of the liquid.
- **Partial pressure**, on the other hand, is defined as the pressure of a gas or vapor in a mixture with other gases. For example, atmospheric air is a mixture of dry air and water vapor, and atmospheric air is the sum of the partial pressure of dry air and the partial pressure of water vapor. The partial pressure of water vapor constitutes a small fraction (usually under `3%`) of the atmospheric pressure since air is mostly nitrogen and oxygen.
- The partial pressure of a vapor must be less than or equal to the vapor pressure if there is no liquid present. However, when both vapor and liquid are present and the system is in phase equilibrium, the partial pressure of the vapor must equal the vapor pressure, and the system is said to be saturated.
- The rate of evaporation from open water bodies is controlled by the difference between the vapor pressure and the partial pressure. For example, the vapor pressure of water at `20 deg. C` is `2.34 kPa`. Therefore, a bucket of water at `20 deg. C` left in a room with dry air at `1 atm` will continue evaporating until one of two things happens: the water evaporates away (there is not enough water to establish phase equilibrium in the room), or the evaporation stops when the partial pressure of the water vapor in the room rises to `2.34 kPa` at which point phase equilibrium is established.
- For phase-change processes between the liquid and vapor phases of a pure substance, the saturation pressure and the vapor pressure are equivalent since the vapor is pure. Vapor pressure increases with temperature. Thus, a substance at higher pressure boils at higher temperature. For example, water boils at `134 deg. C` in a pressure cooker operating at `3 atm` absolute pressure, but it boils at `93 deg. C` in an ordinary pan at a `2000-m` elevation, where the atmospheric pressure is `0.8 atm`.

#### Vapor Pressure and Cavitation

- There is a possibility of the liquid pressure in liquid-flow systems dropping below the vapor pressure at some locations, and the resulting unplanned vaporization. For example, water at `10 deg. C` may vaporize and form bubbles at locations where the pressure drops below `1.23 kPa` (such as tip regions of impeller blades or suction sides of pumps).
- The vapor bubbles collapse as they are swept away from the low-pressure regions, generating highly destructive, extremely high pressure waves.
- This phenomenon, which is a common cause for drop in performance and even the erosion of impeller blades, is called **cavitation**, and is an important consideration in the design of hydraulic turbines and pumps.
- Cavitation must be avoided (or at least minimized) in most flow systems since it reduces performance, generates annoying vibrations and noise, and causes damage to equipment. The presence of cavitation in a flow system can be sensed by its characteristic tumbling sound.

#### Viscosity

- When 2 solid bodies in contact move relative to each other, a friction force develops at the contact surface in the direction opposite to motion. To move a table on the floor, for example, we have to apply a force to the table in the horizontal direction large enough to overcome the friction force. The magnitude of the force needed to move the table depends on the friction coefficient between the table legs and the floor. [Ref.](https://g.co/kgs/ukgjNS)
- The situation is similar when a fluid moves relative to solid or when 2 fluids move relative to each other. We move with relative ease in air, but not so in water. Moving in oil would be even more difficult, as can be observed by the slower downward motion of a glass ball dropped in a tube filled with oil. It appears that there is a property that represents the internal resistance of fluid to motion and that property is called **Viscosity**.
- Fluids for which the rate of deformation is linearly proportional to the shear stress are called Newtonian fluids. E.g., water, air, gasoline, oils, etc.
- The constant of proportionality is called dynamic viscosity of the fluid, whose unit is `kg/m.s` or `N.s/m^2`. A common unit of viscosity is `Poise`, which is equivalent to `0.1 Pa.s`. The viscosity of water at `20 deg. C` is `1.002 centipoise`, and thus, the unit `centipoise` serves as a useful reference.
- For non-Newtonian fluids, the relationship between shear stress and rate of deformation is not linear. The slope of the curve is referred to as the _apparent viscosity_ of the fluid.
- Fluids for which the apparent viscosity increases with the rate of deformation (such as solutions with suspended starch or sand) are referred to as _dilatant_ or shear thickening fluids, and those that exhibit the opposite behavior (such as some paints, polymer solutions, and fluid with suspended particles) are referred to as _pseudoplastic_ or shear thinning fluids.
- Some materials such as toothpaste can resist a finite shear and thus behave as a solid, but deform continuously when the shear stress exceeds the yield stress and behave as a fluid. Such materials are referred to as _Bingham plastics_.
- In fluid mechanics, the ratio of dynamic viscosity to density appears frequently. For convenience, this ratio is given the name _kinematic viscosity_. Two common units of kinematic viscosity are: `m^2/s` and `stoke` (`1 stoke = 0.0001 m^2/s`).

#### Viscosity Dependence on Temperature and Pressure

- In general, the viscosity of fluid depends on both temperature and pressure, although the dependence on pressure is weak. For liquids, both dynamic and kinematic viscosities are practically independent of pressure, and any small variation with pressure is usually disregarded, except at extremely high pressures. [Ref.](https://g.co/kgs/ukgjNS)
- For gases, this is also the case for dynamic viscosity (at low to moderate pressure), but not for kinematic viscosity since the density of a gas is proportional to its pressure.
- Viscosity is due to the internal frictional force that develops between different layers of fluids as they are forced to move relative to each other. The viscosity of a fluid is directly related to the pumping power needed to transport a fluid in a pipe or to move a body through a fluid. Viscosity is caused by the cohesive forces between the molecules in liquids and by the molecular collisions in gases, and it varies greatly with temperature. The viscosity of liquids decreases with temperature, whereas the viscosity of gases increases with temperature. This is because in a liquid the molecules possess more energy at higher temperatures, and they can oppose the large cohesive intermolecular forces more strongly. As a result, the energized liquid molecules can move more freely.
- In a gas, the intermolecular forces are negligible, and the gas molecules at high temperatures move randomly at higher velocities. This results in more molecular collisions per unit volume per unit time and therefore in greater resistance to flow. The kinetic theory of gases predicts the viscosity of gases to be proportional to the square root of temperature.
- Note that the viscosities of different fluids can differ by several orders of magnitude. Liquids, in general, are much more viscous than gases.

#### Surface Tension

- It is observed that a drop of blood forms a hump on a horizontal glass; a drop of mercury forms a near-perfect sphere and can be rolled just like a steel ball over a smooth surface; water droplets from rain or dew hand fro branches or leaves of trees; a liquid fuel injected into an engine forms a mist of spherical droplets; water dripping from a leaky faucet falls as nearly spherical droplets; a soap bubble released ito the air forms a nearly spherical shape; and water beads up into small drops on flower petals. [Ref.](https://g.co/kgs/ukgjNS)
- In these and other observances, liquid droplets behave like small balloons filled with the liquid, and the surface of the liquid acts like a stretched elastic membrane under tension. The pulling force that causes this tension acts parallel to the surface and is due to the attractive forces between the molecules of the liquid. The magnitude of this force per unit length is called **surface tension** and is usually expressed in `N/m`. This effect is also called _surface energy_ and is expressed in the equivalent unit of `N.m/m^2` or `J/m^2`. In this case, the value represents the stretching work that needs to be done to increase the surface area of the liquid by a unit amount.
- To visualize how surface tension arises, we present a microscopic view by considering 2 liquid molecules, one at the surface and one deep within the liquid body. The attractive forces applied on the interior molecule by the surrounding molecules balance each other because of symmetry. But the attractive forces acting on the surface molecule are not symmetric, and the attractive forces applied by the gas molecules above are usually very small. Therefore, this a net attractive force acting on the molecule at the surface of the liquid, which tends to pull the molecules on the surface toward the interior of the liquid. This force is balanced by the repulsive forces from the molecules below the surface that are getting compressed. The result is that _the liquid minimizes its surface area_. This is the reason for the tendency of liquid droplets to attain a spherical shape, which has the minimum surface area for a given volume.

#### Surface Tension Dependence on Temperature and Pressure

- The surface tension varies greatly from substance to substance, and with temperature for a given substance. At `20 deg. C`, for example, the surface tension is `0.073 N/m` for water and `0.440 N/m` for mercury surrounded by atmospheric air. The surface tension of mercury is large enough that mercury droplets form nearly spherical balls that can be rolled like a solid ball on a smooth surface.
- The surface tension of a liquid, in general, decreases with temperature and becomes zero at the critical point (and thus there is no distinct liquid-vapor interface at temperatures above the critical point).
- The effect of pressure on surface tension is usually negligible.
- The surface tension of a substance can be changed considerably by adding _impurities_. Therefore, certain chemicals, called surfactants, can be added to a liquid to decrease its surface tension. For example, soaps and detergents lower the surface tension of water and enable it to penetrate the small openings between fibers for more effective washing. But this also means that devices whose operation depends on surface tension (such as heat pipes) can be destroyed by the presence of impurities due to poor workmanship.
- We speak of surface tension for liquids only at liquid-liquid or liquid-gas interfaces. Therefore, it is imperatives that the adjacent liquid or gas be specified when specifying surface tension.
- Surface tension determines the size of the liquid droplets that form, and so a droplet that keeps growing by the addition of more mass breaks down when the surface tension can no longer hold it together. This is like a ballon that bursts while being inflated when the pressure inside rises above the strength of the balloon material.

---

#### Heat and other forms of Energy

Energy can exist in numerous forms such a thermal, mechanical, kinetic, potential, electrical, magnetic, chemical, and nuclear, and their sum constitutes the total energy of a system. The forms of energy related to the molecular structure of a system and the degree of molecular activity are referred to as the _microscopic energy_. The sum of all microscopic forms of energy is called the _internal energy_ of a system. [Ref.](https://www.goodreads.com/book/show/28902.Heat_and_Mass_Transfer)

Internal energy may be viewed as the sum of the kinetic and potential energies of the molecules. The portion of the internal energy of a system associated with the kinetic energy of the molecules is called _sensible energy_ or _sensible heat_. The average velocity and the degree of activity of the molecules are proportional to the temperature. Thus, at higher temperatures the molecules possess higher kinetic energy, and as a result, the system has a higher internal energy.

The internal energy is also associated with the intermolecular forces between the molecules of a system. These are the forces that bind the molecules to each other, and, as one would expect, they are strongest in solids and weakest in gases. If sufficient energy is added to the molecules of a solid or liquid, they will overcome these molecular forces and simply break away, turning the system to a gas. This is a phase change process, and because of this added energy, a system in the gas phase is at higher internal energy level that it is in the solid or the liquid phase colour. The internal energy associated with the phase is called _latent energy_ or _latent heat_.

The changes mentioned above can occur without a change in the chemical composition of a system. Most heat transfer problems fall into this category, and one does not need to pay any attention to the forces binding the atoms in a molecule together. The internal energy associated with the atomic bonds in a molecule is called _chemical (or bond) energy_, whereas the internal energy associated with the bonds within the nucleus of the atom itself is called _nuclear energy_. The chemical and nuclear energies are absorbed or released during chemical and nuclear reactions, respectively.

In the analysis of systems that involve fluid flow, we often encounter the combination of internal energy and _flow energy_. For the sake of simplicity and convenience, this combination is defined as _enthalpy_. Flow energy is the energy needed to push a fluid and to maintain flow. In the energy analysis of flowing fluids, it is convenient to treat the flow energy as part of the energy of the fluid and to represent the microscopic energy of a fluid stream by enthalpy.

#### Specific Heat

**Specific heat** is defined as the energy required to raise the temperature of a unit mass of a substance by `1 deg.`. In general, this energy depends on how the process is executed. We are usually interested in 2 kinds of specific heats: specific heat at constant volume and specific heat at constant pressure. The _specific heat at constant volume_ can be viewed as the energy required to raise the temperature of a unit mass of a substance by `1 deg.` as the volume is held constant. The energy required to do the same as the pressure is held constant is the _specific heat at constant pressure_. [Ref.](https://www.goodreads.com/book/show/28902.Heat_and_Mass_Transfer)

The specific heat at constant pressure is greater than specific heat at constant volume because at constant pressure the system is allowed to expand, and the energy for this expansion work must also be supplied to the system. For ideal gases, these 2 specific heats are related to each other by:

> > <img src="https://render.githubusercontent.com/render/math?math=c_P = R %2B c_V">

A common unit for specific heat is `kJ/kg.K`.

The specific heats of a substance, in general, depend on 2 independent properties such as temperature and pressure. For an ideal gas, however, they depend on temperature only. At low pressures, all real gases approach ideal gas behavior, and therefore their specific heats depend on temperature only. The specific heat of incompressible substances also depend on temperature only.

#### Thermal Conductivity

We have seen that different materials store heat differently, and we have defined the property specific heat as a measure of a material's ability to store thermal energy. For example, specific heat of water is `4.18 kJ/kg-C` and of iron is `0.45 kJ/kg.C` at room temperature, which indicates that water can store 10 times the energy that iron can per unit mass. [Ref.](https://www.goodreads.com/book/show/28902.Heat_and_Mass_Transfer)

Likewise, the **thermal conductivity** is a measure of a material's ability to conduct heat. For example, the thermal conductivities of water and iron, at room temperature, are `0.607 W/m.K` and `80.2 W/m.K`, which indicates that iron conducts heat more than 100 times faster than water can.

Thus we say that water is a poor heat conductor relative to iron, although water is an excellent medium for storing thermal energy.

Thermal conductivity of a material can be defined as the rate of heat transfer through a unit thickness of the material per unit area per unit temperature difference. The thermal conductivity of a material is a measure of the ability of the material to conduct. Materials such as copper and silver are good heat conductors and materials such as rubber, wood, and Styrofoam are poor conductors of heat.

The thermal conductivities of materials vary over a wide range. The thermal conductivities of gases such as air vary by a factor of `10^4` from those of pure metals such as copper. Note that pure crystals and metals have the highest thermal conductivities, and gases and insulating materials have the lowest. One of the best solid insulators compared to the conventional insulators is _aerogel_.

#### Thermal Conductivity Dependence on Temperature and Pressure

Temperature is a measure of the kinetic energies of the particles such as the molecules or atoms of a substance. In a liquid or gas, the kinetic energy of the molecules is due to their random translational motion as well as their vibrational and rotational motions. When 2 molecules possessing different kinetic energies collide, part of the kinetic energy of the more energetic (higher-temperature) molecule is transferred to the less energetic (lower-temperature) molecule, much the same as when 2 elastic balls of the same at different velocities collide and part of the kinetic energy of the faster ball is transferred to the slower one. The higher the temperature, the faster the molecules move, and the higher the number of such collisions, the better the heat transfer. [Ref.](https://www.goodreads.com/book/show/28902.Heat_and_Mass_Transfer)

##### Gases

The kinetic theory of gases predicts, and the experiments confirm, that the thermal conductivity of gases is proportional to the square root of the thermodynamic temperature and inversely proportional to the square root of the molar mass.

The thermal conductivity of gases is independent of pressure in a wide range of pressures encountered in practice.

##### Liquids

The mechanism of heat conduction in a liquid is complicated by the fact that the molecules are more closely spaced, and they exert a stronger intermolecular force field. The thermal conductivity of liquids usually lie between those of solids and gases. The thermal conductivity of a substance is normally highest in the solid phase and lowest in the gas phase.

The thermal conductivity of liquids is generally insensitive to pressure except near the thermodynamic critical point. Unlike gases, the thermal conductivities of most liquids decrease with increasing temperature, with water being a notable exception.

Like gases, the conductivity of liquids decreases with increasing molar mass. Liquid metals such as mercury and sodium have high thermal conductivities and are very suitable for use in applications where a high heat transfer rate to a liquid is desired, as in nuclear power plants.

##### Solids

In _solids_, heat conduction is due to 2 effects: (1) the lattice vibrational waves induced by the vibrational motions of the molecules positioned at relatively fixed positions in a periodic manner called a lattice and (2) the energy transported via the free flow of electrons in the solid. The thermal conductivity of a solid is obtained by adding the lattice and electronic components. The relatively high thermal conductivities of pure metals are primarily due to the electronic component. The lattice component of thermal conductivity strongly depends on the way the molecules are arranged. For example, diamond, which is a highly ordered crystalline solid, has the highest known thermal conductivity at room temperature.

Unlike metals, which are good electrical and heat conductors, crystalline solids such as diamond and semiconductors such as silicon are good heat conductors but poor electrical conductors. As a result, such materials find wide-spread use in the electronics industry. Despite their high price, diamond heat sins are used in cooling of sensitive electronic components because of the excellent thermal conductivity of diamond. Silicon oil and gaskets are commonly used in the packaging of electronic components because they provide both good thermal contact and good electrical insulation.

The thermal conductivity of an alloy of 2 metals is usually much lower than that of either metal. Even small amounts of foreign molecules in a pure metal seriously disrupt the transfer of heat in that metal. For example, the thermal conductivity of steel containing just `1%` of chrome is `62 W/m.K` while the thermal conductivities of iron and chromium are `83 W/m.K` and `95 W/m.K`, respectively.

The variation of thermal conductivity over certain temperature ranges is negligible for some materials but significant for others. The thermal conductivities of certain solids exhibit dramatic increase at temperatures near absolute `0`, when these solids become superconductors. For example, the conductivity of copper reaches a maximum value of about `20000 W/m.K` which is about `50` times the conductivity at room temperature.

Most liquids have relatively low thermal conductivities when compared to the thermal conductivity of solids. The thermal conductivity of commonly used heat transfer fluids (such as water or oil) can be considerably increased by adding small solid particles to the fluid. The name nanofluid refers to the suspension of nanometer-sized particles (with typical length scales of 1 to 100 nm), called nanoparticles, in conventional fluids. Nanofluids have been shown to enhance the thermal conductivity and convective heat transfer performance of the working (base) liquids.

The temperature dependence of thermal conductivity causes considerable complexity in conduction analysis. Therefore, it is common practice to evaluate the thermal conductivity at the average temperature and treat it is as _constant_ in calculations.

In heat transfer analysis, a material is normally assumed to be _isotropic_; that is, to have uniform properties in all directions. This assumption is realistic for most materials, except those that exhibit different structural characteristics in different directions, such as laminated composite materials and wood. The thermal conductivity of wood across the grain, for example, is different that that parallel to the grain.

#### Heat Capacity

The product of density and specific heat is often encountered in heat transfer analysis, and is called **heat capacity**. Both the specific heat and heat capacity represent the heat storage capability of a material. But specific heat is on _per unit mass_ basis (`J/kg.K`), whereas heat capacity is on _per unit volume_ basis (`J/m^3.K`).

#### Thermal Diffusivity

In the transient heat conduction analysis, **thermal diffusivity** represent how fast heat diffuses through a material and is defined as the ratio of _thermal conductivity_ (heat conducted through the material) and _heat capacity_ (heat stored per unit volume).

The larger the thermal diffusivity, the faster the propagation of heat into the medium. A small value of thermal diffusivity means that heat is mostly absorbed by the material and a small amount of heat is conducted further.

At `20 deg. C`, the thermal diffusivity ranges from `0.14e-6 m^2/s` for water to `149e-6 m^2/s` for silver, which is a difference of more than a thousand times. Also note that the thermal diffusivities of beef and water are the same. This is not surprising, since meat as well as fresh vegetables and fruits are mostly water, and thus they possess the thermal properties of water.

---

#### Equations of States

- Equations of state represent the cornerstone of thermodynamic models. [Ref.](https://www.sciencedirect.com/science/article/pii/S259014002030006X)
- The thermodynamic state of a single homogeneous fluid may be specified by properties such as pressure, temperature, and volume. An **Equation of State** is a functional relationship between these 3 variables. [Ref.](https://books.google.co.in/books/about/A_Textbook_of_Chemical_Engineering_Therm.html?id=hE3haLe0HRMC)
- The most simple EOS is the one applicable for ideal gases.
- On a molecular level, an ideal gas may be treated as the one for which:

1. the size of the molecules is very small compared to the distance between them so that the volume of the molecules is negligible in comparison with the total volume of the gas, and
1. the intermolecular forces are negligibly small.

---

7. Peng Robinson (VTPR)
8. Soave Redlich Kwong EOS
9. Corresponding States (CS) methods
10. Ideal gas enthalpy of formation
11. Ideal gas Gibbs energy of formation
12. Normal boiling point
13. UNIQUAC
14. Temperature of fusion
15. Enthalpy of fusion
16. PC-SAFT EOS
17. Black Oil
18. PVT Properties
19. Gas Oil Ratio
20. Basic sediments and water
21. Paraffin, napthenes, and aromatics
22. Stoichiometric coefficients
