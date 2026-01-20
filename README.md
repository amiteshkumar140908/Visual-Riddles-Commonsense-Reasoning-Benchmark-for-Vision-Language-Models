# Visual-Riddles-Commonsense-Reasoning-Benchmark-for-Vision-Language-Models
Visual Riddles evaluates commonsense reasoning in vision-language models beyond object recognition. The project benchmarks AI performance on synthetic images requiring cause–effect and contextual understanding, revealing gaps between human and model reasoning.

Key Contributions

Implemented open-ended and multiple-choice VQA tasks

Built an evaluation pipeline comparing human vs AI performance

Demonstrated performance gaps and the potential of lightweight models

Analyzed the impact of prompting strategies and hints on model accuracy

Installation & Setup

Clone the repository:

git clone https://github.com/username/visual-riddles.git
cd visual-riddles


Create a virtual environment (optional):

python -m venv venv
source venv/bin/activate  # Linux/Mac
venv\Scripts\activate     # Windows


Install dependencies:

pip install -r requirements.txt


Run Jupyter notebooks:

jupyter notebook

Usage / Examples

Open notebooks/Visual_Riddles_Experiments.ipynb to explore the evaluation pipeline

Example outputs include open-ended VQA results and human vs AI performance comparisons

Results / Output
Task	Human Accuracy	Best Model Accuracy
Open-ended VQA	82%	40%
Multiple-choice VQA	85%	60%

Observations:

Significant reasoning gap between humans and AI

Contextual hints improve model accuracy

Lightweight models can perform competitively with proper prompting

Future Work

Improve automatic evaluation without ground-truth hints

Experiment with additional lightweight VLMs

Extend the benchmark to real-world images

References

Visual Riddles Paper (https://proceedings.neurips.cc/paper_files/paper/2024/hash/fbf5efe979e6754dc06a0869233f2510-Abstract-Datasets_and_Benchmarks_Track.html)

Vision-Language Models Overview (link placeholder)
