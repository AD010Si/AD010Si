# Hi, I'm Aditya 👋

ML engineer in training: **computer vision (detection, tracking, edge deployment, SAR / satellite imagery), NLP/RAG and time-series**.
Dual degree: **BS in Data Science, IIT Madras** + **B.Sc. (H) Mathematics, Delhi University** (both 2028).
Looking for **ML / computer vision internships**.

## Projects

| Project | What it does | Result |
|---|---|---|
| [**Thermal UAV Detection & Tracking**](https://github.com/AD010Si/thermal-uav-tracking) | Drone thermal video: YOLO11 detector, ByteTrack + camera motion compensation from scratch, INT8 ONNX Runtime, C++ port | **8.1 FPS** real time on a laptop CPU; tracker IDF1 0.46 → 0.81 |
| [**SAR Satellite Vision**](https://github.com/AD010Si/sar-vision) | Radar satellite images: YOLO11 ship detection with rotated boxes, SAR vs optical vs fused building U-Nets on SpaceNet 6 (41 GB streamed from S3), whole-scene GeoTIFF → GeoJSON inference | Ships **AP50 0.986**, heading to 2.1°; buildings F1 SAR 0.23 / optical 0.44 |
| [Semantic Segmentation](https://github.com/AD010Si/semantic-segmentation) | From-scratch U-Net for pixel-level segmentation of mechanical parts; TTA, ONNX export, latency benchmark | **0.974** mean Dice |
| [Smart MCQ Solver](https://github.com/AD010Si/Smart-MCQ-Solver) | 8 approaches compared: BM25/FAISS retrieval, DistilBERT, BiLSTM, RAG + Qwen2.5-3B letter likelihood | **0.80** MAP@3 |
| [ECG Arrhythmia Classification](https://github.com/AD010Si/ECG-Arrhythmia-Classification) | 1D CNN + RR-feature fusion under severe class imbalance; 5-fold CV ensemble | **0.811** CV Macro F1 |
| [Heavy Equipment Price Prediction](https://github.com/AD010Si/heavy-equipment-price-prediction) | Leak-free pipeline, time-aware validation, CatBoost + LightGBM blend tuned with Optuna | **0.240** RMSLE |

## Tools

Python · C++ · PyTorch · Ultralytics YOLO · segmentation-models-pytorch · rasterio (GeoTIFF / GeoJSON) · scikit-learn · Hugging Face Transformers · Sentence-Transformers · FAISS · OpenCV · ONNX Runtime (INT8 quantisation) · XGBoost / LightGBM / CatBoost · SQL · Git

## Contact

[LinkedIn](https://www.linkedin.com/in/aditya-singh-79b633331)
