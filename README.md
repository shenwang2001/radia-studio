# Radia Studio 2.1.1

[Open the web studio](https://shenwang2001.github.io/radia-studio/)

Watch a radio signal cross Hong Kong Polytechnic University, follow a forklift between warehouse racks, or ride along with a drone. Open **Camera** for two views specific to each world. Select **What-If** above the command bar to compare a change, then select it again to restore the original.

## Explore the four worlds

- **PolyU 4D** opens over South Campus. Choose **Courtyard RIS + Glass** to compare a rooftop panel, glazing and a reoriented sector against the original site. Across 1,968 courtyard samples the 10th percentile rises by 10.4 dB. The bus and square views use the modified site's moving receivers.
- **Indoor Sensing 4D** follows a walker, a cat and an oscillating fan. Open **Signal Probe** for the resolved paths in delay and Doppler, then move the access point.
- **Smart Factory 4D** tracks a forklift through pallet racks beneath a moving gantry. Compare the received signal before and after elevating the antenna.
- **Outdoor UAV 4D** follows one flight at 2.4, 3.5, 28 and 60 GHz. Pause motion to compare the same instant across bands and antenna positions.

## Inspect one instant

Every world opens in **Split** with a shared camera and clock. Drag the divider or select **Vision** for daylight and **RF** for radio illumination. Jet runs from blue for weaker reception through cyan and yellow to red for stronger reception. Lit wedges appear in gold. Moving points follow the relative arrival times of the recorded paths. **Deploy** lets you read surveyed ground power in dBm.

Open **Layers → EM Materials** to inspect physical surfaces. This hides the power field, paths and diffraction highlights. Choose normal-incidence reflection amplitude, relative permittivity or conductivity on the color bar and hover over a face to read its five properties. Frequency changes use the recorded response at that carrier.

**Layers** also lets you show the field or rays in Vision and control motion, illumination, rays or traveling pulses. With motion paused, the left and right arrow keys step through the recording. **Camera** offers Orbit, Follow UE and Walk. In Walk, drag to look around and move with WASD or the arrows. Press Escape for Orbit and Home for the opening view.

**Foundry** aligns the scene, material response, surveyed power and receiver data. Each recording has 48 channel frames. Illuminated paths show a selection of solved rays with relative delay preserved.

- South Campus includes 48 ground surveys per configuration and moving-receiver channels for the retrofit.
- Indoor and Factory have complete opening surveys. Wherever moving geometry changes a direct path to a survey point, a fresh five-bounce calculation updates that point. Other points retain the opening measurement. **Deploy** compares measurements from the same instant and identifies the survey frame.
- Outdoor UAV uses one ground survey and three measured building faces per band and antenna position. The moving channel follows the drone throughout its flight.

Wall, rack and roof surveys use the opening pose of each configuration. The campus uses a transmitted direct path plus five-bounce forward flux collected at surfaces. The other three worlds evaluate five-bounce receivers at the surface. The three UAV elevation grids take precedence on their measured facades. Glass opacity, canopy tint, chrome highlights and glints are visual cues. Read numerical values in the probe or Deploy.

The mobile readings and the camera follow different things. A camera move changes your view. The receiver values belong to the recorded trajectory. In Walk, the separate signal readout samples the ground survey.

The gallery runs entirely in your browser. Use **⋯** to attach a trusted engine for custom worlds and live edits. Keep private connection links to yourself. On mobile, use your browser's **Add to Home Screen**.

[Third-party notices](assets/third-party-notices.txt)
