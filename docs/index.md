# SpadeCGH

SpadeCGH is a simple hologram generator for work in spatial-mode demultiplexing (SPADE).
Choose the modes for your calculation, set their width and carriers, and save a computer-generated hologram (CGH) as a grayscale image.

The project is developed by the Quantum Metrology Laboratory at Hangzhou Dianzi University.

You can use the app for individual holograms or write Python code to generate a series of them.
Both support Hermite-Gaussian (HG) and Laguerre-Gaussian (LG) modes, plus superposition modes formed with addition and subtraction.

*Other uses: these holograms may also be useful for mode generation, but results for that use are not guaranteed.*

## Choose where to start

| What you want to do | Start here |
| --- | --- |
| Make a hologram without writing code | [App guide](app-guide.md) |
| Generate images from a script or notebook | [Python guide](usage.md) |
| Understand how a CGH measures spatial-mode occupancies | [Appendix: How it works](appendix.md) |

## Try the app

[Open the web app](https://hducgh.researchi.group/web-app/), or download the offline app from [GitHub Releases](https://github.com/huchaoning/spadecgh/releases).
Keep the default settings and click **RUN** to make an HG(0, 0) hologram.
Enter a file name and click **Save** to download a BMP file.

The default image is 1920 × 1080 pixels.
Before using it with your SLM (spatial light modulator), set the resolution and pixel size to match your device.
The [app guide](app-guide.md) explains the controls and gives a complete example.

## Try Python

Install the package:

```sh
python -m pip install spadecgh
```

This example makes an LG(1, 0) hologram:

```python
from spadecgh import CGH, LG

cgh = CGH(sigma=100)
cgh.add_modes(LG(l=1, p=0), nx_list=500, ny_list=0)
cgh.cal(algorithm="arrizon")
cgh.save("lg_1_0.bmp")
```

The file is saved in the current working folder.
If it already exists, choose a new name or pass `override=True` to `save()`.

Here, `sigma=100` sets the mode's width parameter in micrometers.
`nx_list=500` sets the horizontal carrier; `ny_list=0` adds no vertical carrier.
See [Appendix: How it works](appendix.md) for their exact meaning.

## AI usage

Documentation and the front-end code were written with the assistance of AI tools.
The author has reviewed and revised the text and the code, checked the front-end behavior, and verified the example holograms generated with SpadeCGH.
