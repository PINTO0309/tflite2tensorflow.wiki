```bash
cd ~
APPVER=v1.16.2
PACK=${PWD}/packages/tflite2tensorflow

cd git/tflite2tensorflow
gh release create ${APPVER} \
--title "tflite2tensorflow ${APPVER}" \
--notes \
'- **`PReLU`** bug fixes
  - [Convert palm_detection_lite.tflite : ValueError: Tensor data is null. Run allocate_tensors() first](https://github.com/PINTO0309/tflite2tensorflow/issues/19)' \
${PACK}/calibration_data_img_sample.npy \
${PACK}/flatc.tar.gz \
${PACK}/l_openvino_toolkit_p_2021.4.582.tgz \
${PACK}/nv-tensorrt-repo-ubuntu2004-cuda11.4-trt8.2.1.8-ga-20211117_1-1_amd64.deb \
${PACK}/tensorflow-2.7.0-cp38-none-linux_x86_64.whl \
${PACK}/tflite_runtime-2.7.0-cp38-none-linux_x86_64.whl \
${PACK}/sclblonnx-0.1.9_nvc-py3-none-any.whl
```