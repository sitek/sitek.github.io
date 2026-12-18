My [personal website](https://sitek.github.io), generated using Jekyll's [minimal](https://github.com/pages-themes/minimal) theme.

## Updating the CV

The CV content lives in `cv.yaml` and is built with [RenderCV](https://github.com/rendercv/rendercv), which needs Python 3.12 or newer.

One-time setup:

```bash
conda create -n rendercv python=3.12 -y
conda activate rendercv
pip install -r requirements.txt
```

After editing `cv.yaml`, rebuild and commit `cv.yaml` together with `rendercv_output/`:

```bash
conda activate rendercv
rendercv render cv.yaml
```
