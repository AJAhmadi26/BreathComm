# BreathComm

**Turning deliberate breathing patterns into words, using wearable sensors instead of a mouthpiece.**

*Built with Fatih B. Inan, Zain Ali, Hayden Lewis and Shannen Wang.*

## Overview

Some people who lose speech and movement after a stroke can still control their breathing. BreathComm turns that control into a way to communicate. Each of eight words (YES, NO, HELP, WATER, STOP, PAIN, MORE, BATHROOM) is a three-breath pattern, and the system recognizes which one a person is breathing from a respiratory belt and surface EMG, with no mouthpiece. We also tested whether those wearable sensors could reconstruct the spirometer waveform itself.

## How it works

**Breath codes.** Each breath varies in depth, inspiration time and the gap before the next breath, three things a person can control and a chest belt can see. The levels were chosen in pilot testing for comfort and distinctness, and every template is scaled to the user's own 60-second breathing baseline, so a deep breath means deep for that person.

**Acquisition.** An Arduino UNO R4 samples the belt, EMG and spirometer at about 1,200 Hz and streams them to a PyQt5 app that guides the user with a scrolling target. Acquisition runs on its own thread, separate from the display, and every event is timestamped on the sample clock so each word can be cut out of the stream exactly.

**Word decoding.** With only 16 training words per person, a deep model like an LSTM wasn't realistic, so the decoder uses template matching: each attempt is correlated against the eight word templates and the closest match wins. The belt and EMG are processed separately, with low-pass filtering for the belt and a robust muscle-activity envelope for EMG, then combined by late fusion, with the EMG weight chosen automatically by cross-validation.

**Spirometer reconstruction.** Ridge regression and gradient-boosted regression predict the spirometer trace from belt and EMG features, with the model chosen per split by training error.

**Testing.** Tested on 17 people with leave-one-round-out cross-validation: each model trains on two rounds of words and is tested on a third it has never seen.

## Results

| Setup | Word accuracy | Reconstruction R² |
|---|---|---|
| Belt + EMG | 85.8% | 0.202 |
| Belt alone | 83.8% | 0.263 |
| EMG alone | 23.3% | −0.023 |
| Chance | 12.5% | — |

The belt alone decodes words at 6.7 times chance. Adding EMG didn't significantly help, and cross-validation gave EMG zero weight in 40 of 51 splits. Reconstruction was weak, which shows that decoding words doesn't need an accurate volume signal, only distinct breath shapes.

## My part

I focused on understanding the AI models we used and why they fit the constraints of the problem: very little training data per person, a system that has to work without the spirometer, and predictions that need to be explainable. That meant working through why template matching, late fusion and per-person cross-validation were the right choices over heavier models.
