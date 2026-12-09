# Runtime libraries

Download the runtime archive from the Releases page of this repository and extract it so the files sit **directly** in `cpu\`, not in a subfolder.

Expected files (CPU only; there is no `gpu\` package):

- `FaceEngine.dll`
- `facerec.dll`
- `onnxruntime.dll`, `onnxruntime_providers_shared.dll`
- `facesdk_models.dat`
- the OpenCV, OpenSSL and VC++ runtime DLLs that ship with the export

Then `run.bat`. It puts `lib\cpu` on `PATH` for you.
