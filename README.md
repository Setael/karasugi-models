# Karasugi models

Optional models for [Karasugi](https://github.com/Setael/croquis), downloaded from inside the app (Settings → Copy pose).

## SAM 3D Body (body pass, ONNX)

`sam3d_body.onnx` + `sam3d_body.onnx.data` (about 1.98 GB together) are an ONNX export of the body pass of
[SAM 3D Body](https://github.com/facebookresearch/sam-3d-body) by Meta, made from Meta's official checkpoint
[facebook/sam-3d-body-dinov3](https://huggingface.co/facebook/sam-3d-body-dinov3). The export contains:

- the image backbone (DINOv3 ViT-H+), stored in float16;
- the body decoder and Meta's MHR body rig, in float32. The rig is limited to the vertices that feed the 70 keypoints.

**Input:** a 512 × 512 crop around a person, prepared as SAM 3D Body's own code does.
**Output:** the 70 keypoints in 3D and 2D, the camera translation and the focal length. The hand-refinement pass and the full mesh are not included.

On 50 test crops, run with ONNX Runtime on CPU, these files differ from Meta's PyTorch model by 0.6 mm at most (0.14 mm typical).

These files are SAM Materials: they are distributed under the **SAM License** in [LICENSE](LICENSE), and you must follow its terms to use them.

| File | Bytes | SHA-256 |
|---|---|---|
| sam3d_body.onnx | 4,859,196 | `c38fc835bd66921e2f598814c15ae3a03a8d41f2fd783e8d9b94ea93af5d9194` |
| sam3d_body.onnx.data | 1,974,273,536 | `4d6ab034e454649e58c004665804239cda1b646bc1c5c2aa21a8a27b50336bc6` |
