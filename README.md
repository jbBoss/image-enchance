# SimSwap Super-Resolution Demo

A minimal script that upsamples `source.png` using the Real-ESRGAN model (x4 scale) through the `py_real_esrgan` wrapper.

## Quick start

```powershell
# inside the project root
python -m venv venv
.\venv\Scripts\activate
pip install -r requirements.txt
python .\main.py
```

The script will download Real-ESRGAN weights on the first run and write the super-resolved image to `output.png`.
