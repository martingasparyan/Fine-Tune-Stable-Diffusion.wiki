# Welcome to the Fine-Tuned-Stable-Diffusion wiki!

## Overview
Welcome to the wiki page for the Renaissance Fine-Tuned Stable Diffusion model. This project aimed to enhance the performance and applicability of the stable diffusion model by incorporating specific adjustments and optimizations, particularly to generate Renaissance-style portraits from textual descriptions. Leveraging the power of AI and computer vision, this fine-tuned model aims to merge classical art aesthetics with modern artificial intelligence techniques.

## Table of Contents
1. [Introduction](#introduction)
2. [Goals](#goals)
3. [Getting Started](#getting-started)
4. [Fine-Tuning Process](#fine-tuning-process)
5. [Results](#results)
6. [Contributing](#contributing)
7. [License](#license)



## Introduction
This Stable Diffusion Fine-Tuning project is an extension of the original Stable Diffusion model, tailored specifically for generating Renaissance-style portraits based on textual descriptions. By integrating AI with classical art aesthetics, this project explores the intersection of technology and artistic expression.

## Project Goals
The primary goals of this project include:

* Fine-tuning the Stable Diffusion model for generating high-quality Renaissance-style portraits.
* Creating a seamless integration between AI art generation and classical art aesthetics.
* Providing a tool for artists and enthusiasts to explore and experiment with AI-assisted art creation.

## Getting Started
To generate Renaissance Style Portraits using our Fine-Tuned model, follow the steps listed in the [README](https://github.com/martingasparyan/Fine-Tune-Stable-Diffusion/blob/main/README.md). 

**NOTE We highly recommended that you use a GPU with at least 33 GB of memory to execute the code**


## Fine-Tuning Process
**Note:**
**Only the diffusion model is fine-tuned. The VAE and the text encoder are kept frozen.**

**Training details:**
The fine-tuning process involves adapting the Stable Diffusion model to the specific task of generating Renaissance-style portraits from textual descriptions.

* The dataset we trained our model on can be found [here](https://huggingface.co/datasets/morj/renaissance_portraits/tree/main)
* When you launch training, a diffusion model checkpoint will be generated epoch-wise only if the current loss is lower than the previous one. 
For avoiding OOM and faster training, it's recommended to use a V100 GPU at least. We used an A100.
* We fine-tuned the model on two different resolutions: 256x256 and 512x512. We only varied the batch size and number of epochs for fine-tuning with these two different resolutions.

## Results
Explore and analyze the results of the fine-tuned model in the Results section.

## Contributing
We welcome contributions from the community! If you would like to contribute to the project, please contact us.

## License
This project is licensed under the MIT License.