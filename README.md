# DSCI 552 — Final Project: Transfer Learning for Image Classification

Vaidik Danda

- `notebook/Danda_Vaidik_Final_Project.ipynb` — seven-scene image classifier using frozen ResNet50, ResNet101, EfficientNetB0 and VGG16 feature extractors with trained classification layers
- `seg_train/`, `seg_test/` — the images, one folder per class
- `requirements.txt` — libraries used (Keras 3 on the PyTorch backend)

To run: `pip install -r requirements.txt`, open the notebook from the `notebook/` folder, and use Run All.
All paths are relative (`../seg_train`, `../seg_test`). Extracted features are cached in `features/` (not committed).
