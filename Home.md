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

* The dataset we trained our model on can be found [here](https://huggingface.co/datasets/morj/renaissance_portraits/tree/main).
We used 11 Renaissance portraits to train the model and created a .csv file with two columns, one for image path and the other for textual description.
* When launching training, a diffusion model checkpoint is generated epoch-wise only if the current loss is lower than the previous one. 
To avoid OOM and faster training, we used an A100 GPU in Google Colab.
* We fine-tuned the model on two different resolutions: 256x256 and 512x512. We only varied the batch size and number of epochs for fine-tuning with these two different resolutions. The best results were obtained with 512 x 512 pixels, 72 epochs, batch size of 1 and mixed precision set to True.

## Results
The images below showcase the outcomes of our fine-tuned Stable Diffusion model, each captioned with the prompt provided to the model during generation. The images are arranged from left to right, where:

* The leftmost images are produced by the base Stable Diffusion model without fine-tuning.
* The middle images are fine-tuned on a resolution of 256x256 pixels with a batch size of 4, for 577 epochs.
* The rightmost images are fine-tuned on a resolution of 512x512 pixels, using a batch size of 1, and continuing for 72 epochs. Additionally, mixed precision is enabled, enhancing the precision and efficiency of the training process.
<br>

1.  **Prompt:** "A young man."



<center>

| <img src="https://github.com/martingasparyan/Fine-Tune-Stable-Diffusion/blob/main/Images/young_man_base.png" width="256" height="256"> | <img src="https://github.com/martingasparyan/Fine-Tune-Stable-Diffusion/blob/main/Images/young_man_256.png" width="256" height="256"> | <img src="https://github.com/martingasparyan/Fine-Tune-Stable-Diffusion/blob/main/Images/young_man_512.png" width="256" height="256"> |
| --- | --- | --- |
| Baseline Stable Diffusion Model on a 256x256 pixel resolution | Finetuned on 256x256 with a batch size of 4, for 577 epochs  | Finetuned on 512x512, with a batch size of 1, for 72 epochs |

</center>




2. **Prompt:** "A young woman with blue eyes against a dark background."



| <img src="https://github.com/martingasparyan/Fine-Tune-Stable-Diffusion/blob/main/Images/woman_blue_eyes_base.png" width="256" height="256"> | <img src="https://github.com/martingasparyan/Fine-Tune-Stable-Diffusion/blob/main/Images/woman_with_blue_eyes_256.png" width="256" height="256"> | <img src="https://github.com/martingasparyan/Fine-Tune-Stable-Diffusion/blob/main/Images/woman_blue_eyes_512.png" width="256" height="256"> |
| --- | --- | --- |
| Baseline Stable Diffusion Model on a 256x256 pixel resolution | Finetuned on 256x256 with a batch size of 4, for 577 epochs  | Finetuned on 512x512, with a batch size of 1, for 72 epochs |



<br>

3. **Prompt:** "A woman against a dark background looking mysterious."



| <img src="https://github.com/martingasparyan/Fine-Tune-Stable-Diffusion/blob/main/Images/woman_dark_background_base.png" width="256" height="256"> | <img src="https://github.com/martingasparyan/Fine-Tune-Stable-Diffusion/blob/main/Images/woman_mysterious_dark_background_256.png" width="256" height="256"> | <img src="https://github.com/martingasparyan/Fine-Tune-Stable-Diffusion/blob/main/Images/woman_dark_background512.png" width="256" height="256"> |
| --- | --- | --- |
| Baseline Stable Diffusion Model on a 256x256 pixel resolution | Finetuned on 256x256 with a batch size of 4, for 577 epochs  | Finetuned on 512x512, with a batch size of 1, for 72 epochs |



<br>

4. To test the spectrum of our model's complexity, we also prompted with an untrained text prompt. 
   
   **Prompt:** "A beautiful horse running through a field"

<div align="center">

| <img src="https://github.com/martingasparyan/Fine-Tune-Stable-Diffusion/blob/main/Images/base_dziuk.png" width="256" height="256"> | <img src="https://github.com/martingasparyan/Fine-Tune-Stable-Diffusion/blob/main/Images/horse_512.png" width="256" height="256"> |
| --- | --- |
| Baseline Stable Diffusion | Finetuned on a resolution of 512x512 |

</div>



### Conclusion
* Initially, we fine-tuned the model on a resolution of 256x256 with a Batch Size of 4 and 577 epochs. We can clearly see that the fine-tuned model had more stable outputs than the base model. Although the results can be aesthetically improved much more, the fine-tuning effects are visible in that the model adopts the desired Renaissance style.
* With further fine-tuning, the Batch Size and the epochs were set to 4 and 577 respectively. The resulting model demonstrated increased stability and a refined aesthetic that outshone the initial 256x256 resolution. Additionally, we experimented with the unconditional_guidance_scale parameter and noticed that when it's set to 40 (while keeping the other arguments fixed), the results came out better. Ultimately, the outputs showcased a closer alignment to the dataset and a more authentic embodiment of the Renaissance style.



## Contributing
We welcome contributions from the community! If you would like to contribute to the project, please contact us.

## License
This project is licensed under creativeml-openrail-m.