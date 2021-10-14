```bash
cd ~
APPVER=v1.13.2
PACK=${PWD}/packages/tflite2tensorflow

cd git/tflite2tensorflow
gh release create ${APPVER} \
--title "tflite2tensorflow ${APPVER}" \
--notes \
'- Adding the **`--rigorous_optimization_for_myriad`** option.
  - Replace operations that are not supported by myriad with operations that are as feasible as possible.
    - **`Abs`** -> **`Square`**, **`Sqrt`**
    - **`FloorDiv`** -> **`Divide`**, **`Cast`**, **`Floor`**
    - **`Tile`** -> **`Cast`**, **`Tile`**' \
${PACK}/calibration_data_img_sample.npy \
${PACK}/flatc.tar.gz \
${PACK}/l_openvino_toolkit_p_2021.4.582.tgz \
${PACK}/nv-tensorrt-repo-ubuntu2004-cuda11.3-trt8.0.1.6-ga-20210626_1-1_amd64.deb \
${PACK}/tensorflow-2.6.0-cp38-none-linux_x86_64.whl \
${PACK}/tflite_runtime-2.6.0-cp38-none-linux_x86_64.whl \
${PACK}/sclblonnx-0.1.9_nvc-py3-none-any.whl
```