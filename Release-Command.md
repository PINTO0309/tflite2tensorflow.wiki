```bash
cd ~
APPVER=v1.16.3
PACK=${PWD}/packages/tflite2tensorflow

cd git/tflite2tensorflow
gh release create ${APPVER} \
--title "tflite2tensorflow ${APPVER}" \
--notes \
'- Fixes a problem where the TensorFlow optimizer automatically assigns a sequential number **`_n`** to the end of output names.
  - #21 Error on converting of face_landmark.tflite' \
${PACK}/calibration_data_img_sample.npy \
${PACK}/flatc.tar.gz \
${PACK}/l_openvino_toolkit_p_2021.4.582.tgz \
${PACK}/nv-tensorrt-repo-ubuntu2004-cuda11.4-trt8.2.1.8-ga-20211117_1-1_amd64.deb \
${PACK}/tensorflow-2.7.0-cp38-none-linux_x86_64.whl \
${PACK}/tflite_runtime-2.7.0-cp38-none-linux_x86_64.whl \
${PACK}/sclblonnx-0.1.9_nvc-py3-none-any.whl
```