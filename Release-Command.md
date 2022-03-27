```bash
cd ~
APPVER=v1.20.3
PACK=${PWD}/packages/tflite2tensorflow

cd git/tflite2tensorflow
gh release create ${APPVER} \
--title "tflite2tensorflow ${APPVER}" \
--notes \
'- Support for **`transform_landmarks`**, **`transform_tensor_bilinear`**, **`landmarks_to_transform_matrix`**
  - tensorflow-2.8.0-cp38-none-linux_x86_64.whl
  - tflite_runtime-2.8.0-cp38-none-linux_x86_64.whl' \
${PACK}/calibration_data_img_sample.npy \
${PACK}/flatc.tar.gz \
${PACK}/l_openvino_toolkit_p_2021.4.582.tgz \
${PACK}/nv-tensorrt-repo-ubuntu2004-cuda11.4-trt8.2.3.0-ga-20220113_1-1_amd64.deb \
${PACK}/tensorflow-2.8.0-cp38-none-linux_x86_64.whl \
${PACK}/tflite_runtime-2.8.0-cp38-none-linux_x86_64.whl \
${PACK}/sclblonnx-0.1.9_nvc-py3-none-any.whl \
${PACK}/onnxruntime_gpu-1.11.0-cp38-none-linux_x86_64.whl
```