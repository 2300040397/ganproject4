🫀 WGAN-Based Synthetic ECG Generator
Privacy-Preserving Cardiac AI & Data Augmentation
📌 Project Overview

This project develops a synthetic ECG waveform generator using a Wasserstein Generative Adversarial Network with Gradient Penalty (WGAN-GP).

The system learns the statistical distribution of ECG signals and generates realistic synthetic ECG segments that preserve cardiac waveform characteristics while maintaining patient privacy.

Synthetic ECG signals can be used for:

Medical AI model training

Data augmentation for rare arrhythmias

Privacy-preserving data sharing

ECG education and research

📂 Project Modules

The project is organized into six major modules:

Data Pipeline & Preprocessing

GAN Architecture

Training Engine

Evaluation & Quality Assessment

Deployment Layer

Monitoring & Continuous Improvement

1️⃣ Module 1 — Data Pipeline & Preprocessing
Objective

To transform raw ECG signals into clean, normalized, fixed-length segments suitable for GAN training.

Data Sources

The system can use publicly available ECG datasets such as:

MIT-BIH Arrhythmia Database

PhysioNet

PTB-XL ECG Dataset

For demonstration purposes, the current implementation uses synthetically generated ECG-like signals.

Data Processing Pipeline
Raw ECG Signals
       ↓
Signal Filtering
       ↓
Resampling
       ↓
Segmentation
       ↓
Normalization
       ↓
Train / Validation / Test Split
Signal Preprocessing Steps
Lead Selection

Single-lead ECG (Lead II) is used for initial implementation.

Resampling

Signals are standardized to:

Sampling Rate = 250 Hz
Segmentation

ECG signals are split into fixed-length windows.

Example:

Segment length = 5 seconds
Samples = 1250
Filtering

Noise removal techniques include:

Band-pass filter (0.5 – 40 Hz)

Baseline wander removal

Powerline interference filtering

Normalization

Each ECG segment is normalized using:

Z-score normalization

or

Amplitude scaling to [-1,1]
2️⃣ Module 2 — GAN Architecture
Overview

The system uses Wasserstein GAN with Gradient Penalty (WGAN-GP) for stable training of time-series signals.

The architecture consists of:

Noise Vector
     ↓
Generator
     ↓
Synthetic ECG Signal
     ↓
Critic
     ↓
Realness Score
Generator Network

The generator produces synthetic ECG waveforms from random noise.

Input
Latent noise vector (z)
Dimension = 100
Output
Synthetic ECG segment
Shape = (1250 samples)
Generator Layers

Example architecture:

Dense Layer
     ↓
ReLU
     ↓
Dense Layer
     ↓
ReLU
     ↓
Dense Layer
     ↓
Tanh Activation

The final output represents an ECG waveform.

Critic Network

The critic evaluates whether an ECG signal is real or generated.

Unlike traditional GANs, WGAN uses a critic instead of a discriminator.

Input
ECG segment (1250 samples)
Output
Scalar realness score
Critic Layers

Typical structure:

Linear Layer
     ↓
LeakyReLU
     ↓
Linear Layer
     ↓
LeakyReLU
     ↓
Linear Layer

No sigmoid activation is used in WGAN.

3️⃣ Module 3 — Training Engine
Training Strategy

Training follows the WGAN-GP optimization procedure.

Training Workflow

For each training iteration:

1. Sample real ECG segments
2. Generate fake ECG signals
3. Train critic multiple times
4. Apply gradient penalty
5. Update generator
Loss Functions
Critic Loss
𝐿
𝐶
=
𝐸
[
𝐶
(
𝑓
𝑎
𝑘
𝑒
)
]
−
𝐸
[
𝐶
(
𝑟
𝑒
𝑎
𝑙
)
]
+
𝜆
⋅
𝐺
𝑃
L
C
	​

=E[C(fake)]−E[C(real)]+λ⋅GP

Where:

λ = 10 (gradient penalty coefficient)
Generator Loss
𝐿
𝐺
=
−
𝐸
[
𝐶
(
𝑓
𝑎
𝑘
𝑒
)
]
L
G
	​

=−E[C(fake)]
Hyperparameters
Parameter	Value
Latent Dimension	100
Batch Size	32
Epochs	50–300
Learning Rate	0.0001
Critic Updates	5 per generator step
Training Outputs

During training, the system generates:

Synthetic ECG plots

Generator loss

Critic loss

These are saved as external files for analysis.

4️⃣ Module 4 — Evaluation & Quality Assessment

The generated ECG signals must be evaluated using visual, statistical, and clinical methods.

Visual Evaluation

Synthetic ECG signals are plotted and compared with real ECG signals.

Key waveform components examined:

P wave

QRS complex

T wave

Visual inspection ensures the generated signals resemble real cardiac rhythms.

Signal-Level Metrics

Statistical comparisons include:

Mean amplitude

Variance

Signal distribution

Frequency domain analysis is performed using:

Power Spectral Density (PSD)
Similarity Metrics

Signal similarity can be evaluated using:

Dynamic Time Warping (DTW)

Cross-correlation

Maximum Mean Discrepancy (MMD)

Downstream Model Evaluation

Synthetic ECG signals are used to augment training data for ECG classification models.

Performance metrics include:

Accuracy

Precision

Recall

F1-Score

ROC-AUC

5️⃣ Module 5 — Deployment Layer

To make the system usable, a web API and user interface are provided.

REST API

The project exposes endpoints using FastAPI.

Example endpoints:

GET /health
POST /generate_ecg
GET /model/info
Example API Request
POST /generate_ecg

Input parameters:

{
  "segment_length": 1250,
  "n_samples": 5
}
Output
Synthetic ECG signals
(JSON / CSV / NumPy format)
Web Interface

A Streamlit web dashboard allows users to generate ECG signals interactively.

Features:

Select number of samples

Generate ECG signals

Visualize waveform plots

Download generated data

6️⃣ Module 6 — Monitoring & Continuous Improvement

To maintain model reliability, the system includes monitoring and versioning mechanisms.

Model Versioning

Each trained model is stored with metadata:

Example versions:

WGAN-ECG v1.0
WGAN-ECG v1.1
WGAN-ECG v2.0

Metadata includes:

training dataset

hyperparameters

evaluation metrics

System Monitoring

The system tracks:

number of generated ECG samples

API usage

generation latency

signal quality metrics

Retraining Triggers

Model retraining is triggered when:

new ECG datasets become available

new arrhythmia classes are added

synthetic signal quality degrades

performance metrics drop

📊 Project Outputs

The project produces the following artifacts:

generated_ecg_samples/
    ecg_epoch_0.png
    ecg_epoch_10.png
    ecg_epoch_20.png

figures/
    training_losses.png

checkpoints/
    G_ecg_final.pt
🧰 Technologies Used

Python

PyTorch

NumPy

Matplotlib

FastAPI

Streamlit

Scikit-learn

🚀 Future Enhancements

Future improvements include:

Conditional GAN for arrhythmia-specific ECG generation

Multi-lead ECG synthesis

Integration with clinical ECG analysis systems

Real-time ECG generation APIs
