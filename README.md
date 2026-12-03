# Sine Squad | Guitar Headphone Amplifier

A battery-powered analog amplifier for practicing electric guitar through headphones. A 6.35 mm mono jack accepts the guitar signal, a gain control sets the amplification, and a 3.5 mm stereo jack carries the mono output. The custom PCB and batteries fit inside a 3D-printed enclosure.

**EN2091 · Laboratory Practice and Projects · Team Sine Squad**

| Finished amplifier | Inside the enclosure | Exploded CAD view |
|:---:|:---:|:---:|
| <img src="docs/images/build/finished-amplifier.png" alt="Assembled amplifier with gain knob and illuminated power switch" width="210"> | <img src="docs/images/build/mounted-pcb.png" alt="Open enclosure showing the mounted PCB and wiring" width="210"> | <img src="docs/images/cad/exploded-view-with-pcb.jpg" alt="Exploded enclosure showing the lid, PCB and side flap" width="270"> |

## Circuit

The NE5532P dual op-amp buffers the guitar signal and provides adjustable gain. A pair of 1N4148 diodes biases the complementary BD139/BD140 output stage, which supplies current to the headphones. The project presentation specifies a gain range of **21× to 71×**.

The [LTspice model](electronics/simulation/circuit_3.asc) captures an earlier design with generic op-amps and 2N3904/2N3906 output transistors. Open it in LTspice and select **Run** for a 5 ms transient simulation with a 1 kHz sine input and a 32 Ω load. For the built circuit, use the [PCB schematic](docs/images/pcb/schematic.png).

## Project files

| Resource | Contents |
|---|---|
| [PCB fabrication package](electronics/pcb/GerberX2.zip) | Original Gerber X2 export, board profile, NC drill files and fabrication reports. |
| [PCB top layer](docs/images/pcb/top-layer.png) · [Bottom layer](docs/images/pcb/bottom-layer.png) | Routing views from the project presentation. |
| [SOLIDWORKS assembly and parts](enclosure/solidworks/) | Native enclosure assembly, four enclosure parts and a PCB model for checking fit. |
| [3D-print files](enclosure/stl/) | Four STL exports corresponding to the enclosure parts. |
| [Prototype photos](docs/images/build/) · [CAD views](docs/images/cad/) | Finished enclosure, mounted PCB and exploded views. |
| [Project presentation (PDF)](docs/project-presentation.pdf) | Circuit architecture, output-stage revision, PCB design, enclosure and team contributions. |

## Working with the hardware files

**PCB fabrication.** Open the Gerber ZIP in a viewer that supports NC drill data. The `.GTL` and `.GBL` files are the copper layers, `.GM` is the board profile, and the `NC Drill` folder contains the drill data. The editable PCB layout project was not included in the supplied files.

**Enclosure assembly.** Open the `.SLDASM` file in SOLIDWORKS with the five supplied `.SLDPRT` files in the same folder. If SOLIDWORKS asks for a missing component, browse to the corresponding part. The supplied filenames have a `Copy of ` prefix. The PCB model belongs in the assembly and has no corresponding print file.
