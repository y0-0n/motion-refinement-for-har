# Motion refinement for human activity recognition

[Project page](https://y0-0n.github.io/motion-refinement-for-har/) · [Watch the demo](https://y0-0n.github.io/motion-refinement-for-har/#demo) · [Compare results](https://y0-0n.github.io/motion-refinement-for-har/#results)

**Toward realistic data synthesis for human activity recognition through motion refinement and adversarial calibration**

Yoonbyung Chai, Taemoon Jeong, Lala Shakti Swarup Ray, Paul Lukowicz, Sungjoon Choi, and Sungho Suh

Korea University · German Research Center for Artificial Intelligence (DFKI) · RPTU Kaiserslautern-Landau

## How it works

When a simulated foot slides on the ground or floats above a step, the error can carry over into virtual accelerometer readings. We refine text-generated motion to account for terrain and body size, simulate accelerometer signals, and calibrate the resulting sequences against real recordings from training subjects.

![Motion refinement corrects foot contact before virtual sensing. Adversarial calibration aligns simulated signals with real accelerometer data for activity recognition.](overview.png)

## Evaluation

We evaluated TinyHAR, DeepConvLSTM, and SAHAR on PAMAP2, RealWorld, USC-HAD, HAD-AW, and MyoGym. After pretraining, our method achieved higher mean Macro F1 than IMUGPT in all 15 model–dataset combinations. Results varied after finetuning on real data. The interactive table on the project page reports both stages alongside real-only training.

## Code and data

This repository currently contains the project website and demonstration video. We plan to release the implementation and generated virtual sensor data upon publication.

## Local preview

Download the repository and open `index.html` in a browser. Keep `demo.mp4`, `poster.jpg`, and `overview.png` in the same directory. No build step is required.
