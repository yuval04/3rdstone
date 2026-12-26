EfficientViT-Seg B2 trained on ADE20K, by MIT HAN Lab. Licensed under Apache-2.0 (see LICENSE).

- Source: https://github.com/mit-han-lab/efficientvit at de7d7733cc0329f391b33f1f459271562ec27bd5
- Checkpoint: https://huggingface.co/han-cai/efficientvit-seg/resolve/cf3ccaf9cbaf670a2cb283612773546824ca0aa1/efficientvit_seg_b2_ade20k.pt
- Changes: exported to ONNX, weights stored as float16. See src/engine/model/export_model.py.
- Training images: the ADE20K dataset's own terms allow its images only for non-commercial research and education. No image is included here, and the authors released these weights under Apache-2.0. Whether those terms reach the weights is not settled; ask a lawyer before a large commercial launch.
