# App guide

Use the app to prepare a hologram for SPADE without writing code.
Set the grid, choose a mode, calculate, and save a BMP image.
The web and offline versions have the same controls.

[Open the web app](https://hducgh.researchi.group/web-app/), or download the offline app from [GitHub Releases](https://github.com/huchaoning/spadecgh/releases).

The demos pause after each step; a small ripple marks each click.

## Make a hologram

This example makes an LG(1, 0) hologram on a 640 × 480 grid.
The default grid is 1920 × 1080; the smaller grid makes the pattern easier to see.
Use your SLM settings for an experiment.

![Continuous demo: set the grid, choose LG, enter its indices, calculate, name the file, and click Save.](img/web-app/first-hologram.webp)

1. In **Global settings**, set **Characteristic width** to 100, **Resolution X** to 640, **Resolution Y** to 480, and **Pixel size** to 8.
   Keep **Arrizón** as the algorithm.
   Enter `lg_1_0` in **Save file name**.
2. In **Target modes**, click **LG**.
   Set **Azimuthal index L** to 1 and **Radial index P** to 0.
3. Set **Carrier X** to 80, **Carrier Y** to 0, and both shifts to 0.
4. Click **RUN**.
5. Click **Save**.

The preview shows the encoded hologram, not the intensity of an optical beam.
[Appendix: How it works](appendix.md) explains the calculation.

## Match the grid to your SLM

Before using a hologram with an SLM, set the resolution and pixel size to the device values.
Resolution X is the number of columns; Resolution Y is the number of rows.
Pixel size and characteristic width are in micrometers (μm).

| Control | Meaning | Default |
| --- | --- | --- |
| Characteristic width | Mode width parameter, sigma; the code uses `w0 = 2 × sigma` | 100 μm |
| Resolution X | Image width in pixels | 1920 |
| Resolution Y | Image height in pixels | 1080 |
| Pixel size | Spacing between samples in the grid | 8 μm |

Use positive whole numbers for the resolution and positive values for pixel size and sigma.
Sigma, shifts, and pixel size can include decimal values.

## Edit a mode

Each main mode has a card.
Click **Add** to create another card, then choose **HG**, **LG**, or **PM**.

For HG, enter horizontal index N and vertical index M.
Both are integers, zero or greater.
For LG, enter azimuthal index L and radial index P.
L can be negative; P must be zero or greater.

Set **Carrier X** and **Carrier Y** for each main mode.
A carrier is the number of phase cycles across the grid in that direction.
The values can be positive, zero, or negative.

**Shift X** and **Shift Y** move the mode field, in μm.
A positive X shift moves the mode left; a positive Y shift moves it down.

Click a card header to fold or unfold its controls.
**Delete** removes the card.

## Superposition mode

A PM mode adds or subtracts member fields under one shared carrier.
Choose **PM** on a main card, then add members under **Plus modes (+)** and **Minus modes (-)**.
Choosing PM clears both groups, so add the members after selecting PM.

![Continuous demo: choose PM, add a plus and a minus HG member, and run.](img/web-app/superposition-mode.webp)

The minus group is subtracted from the plus group.
The result is divided by the square root of the member count.
Set the main card's carrier, then click **RUN**.

## Preview controls

Scroll to zoom, drag to move, and double-click to reset the view.
These controls affect only the preview; the saved image keeps its full size.

![Preview demo: scroll to zoom, drag the image, and double-click to reset.](img/web-app/preview-controls.webp)

## Calculate and save

Click **RUN**, or press Enter while working in the sidebar, to calculate with the current settings.
Finish typing all numbers first.

**Save** uses the most recently calculated pixels.
It does not recalculate from the current settings.
Click **RUN** after changing a mode or a setting.
After changing the resolution, run again before saving so the image size matches.

Enter the file name without `.bmp`; the app adds the extension.
A blank name uses `untitled.bmp`.
Saving before the first calculation has no effect.

The app remembers settings on the same browser or installation, not the calculated image.
Click **RUN** after reopening the app.
