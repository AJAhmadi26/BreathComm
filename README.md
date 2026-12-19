# BreathComm

**Turning deliberate breathing patterns into words, using wearable sensors instead of a mouthpiece.**

*BMED 3110 project at Georgia Tech, built with Fatih B. Inan, Zain Ali, Hayden Lewis and Shannen Wang.*

---

## Why breathing

A stroke or brainstem injury can take away someone's speech and limb movement while leaving them fully conscious. Breathing is different from most muscle control because it runs on two pathways: an automatic one in the brainstem and a voluntary one from the motor cortex. Some patients who can no longer speak or point can still choose how deeply they breathe, how long they inhale, and when they take the next breath. If a system could recognize those choices, breath could become a way to say YES, NO, HELP, PAIN or WATER.

The obvious instrument for measuring breathing is a spirometer, but a spirometer needs a mouthpiece and a tight lip seal, which is exactly what people with facial muscle weakness struggle to hold. So we turned to wearable sensors: a **respiratory belt** around the lower chest that tracks how far the chest expands, and **surface EMG** over the diaphragm region that picks up the electrical activity of the breathing muscles. That gave the project two questions.

The first was whether the wearable sensors carry enough of the breathing signal to **reconstruct the spirometer waveform** itself. If they could, everything a spirometer measures would be available without the mouthpiece.

The second, and the one that mattered most for the patient, was whether the sensors could **tell words apart from breathing patterns** directly, whether or not they could rebuild the exact waveform.

For both, we compared three setups (belt alone, EMG alone, and belt and EMG together), because our hypothesis going in was that the two sensors see different parts of a breath and would do better combined.

## Designing a language made of breaths

Before anything could be predicted, we needed a vocabulary. Each of eight words (YES, NO, HELP, WATER, STOP, PAIN, MORE, BATHROOM) became a sequence of three breaths, and each breath was built from three things a person can deliberately control and a chest belt can actually see. **Depth** sets the height of each peak, **inspiration duration** sets its width, and the **gap between breaths** sets the spacing. We used two unequal gaps per word so that every word also has a rhythm, not just a shape.

We didn't pick the levels on paper. A preliminary study on five volunteers (our own team) tried depths from half to three times normal breathing, breath holds, different numbers of breaths and different timings. Breath holds were dropped, and the final levels were the ones that were comfortable to produce and still felt clearly different: depths of 0.75×, 1.25× and 1.75× normal, inspiration times of 0.5×, 1.0× and 1.5× normal, and gaps drawn from 0.6, 1.2, 1.8 and 2.4 seconds. No word was allowed to run longer than 12 seconds, so that a command never becomes tiring.

Two more choices made the code fair across people. First, "normal" is measured per person: each session starts with 60 seconds of relaxed breathing on the spirometer, and every template is rescaled to that baseline, so a deep breath means deep *for you* regardless of lung size. Second, the word-to-pattern mapping is randomized for every participant, so no word always gets the easiest pattern and accuracy reflects the decoder rather than a lucky assignment.

## Building the instrument

Participants sat upright and followed a scrolling gray target on screen, three rounds of all eight words in a randomized order. The software is a PyQt5 app, and the way it was built shaped the data we got. An Arduino UNO R4 running hardware-timer firmware samples the belt, EMG and spirometer at about 1,200 samples per second with 14-bit resolution and streams them with device timestamps. Values stay in raw ADC counts, so no calibration step can quietly distort them. On the computer, acquisition runs on its own thread and writes into a ring buffer; the display reads that buffer at about 60 fps and only smooths its own drawing copy, so the recorded data is never touched by the UI. Every event (trial start, countdown, each of the three breaths) is stamped at its scheduled time on the same clock as the samples, which is what later made it possible to cut each trial out of the stream exactly. A simulated participant, with built-in lag, gain error and noise, let us test the whole pipeline before anyone was wired up.

The spirometer ran throughout, but it had only two jobs: calibrating each person's templates and serving as the ground truth for reconstruction. It was never an input to the word decoder, since the whole point was a system that works without it.

## Reconstructing the spirometer

Reconstruction is a regression problem: given the belt and EMG signals, predict the spirometer trace sample by sample. We downsampled to about 20 Hz and described each moment with the belt's level, slope, local variability and recent history, adding EMG RMS (a measure of muscle activity) when EMG was in the setup. Rather than committing to one model, each training split chose between ridge regression and a histogram-based gradient-boosted regressor by whichever had lower error on the training data. We also tested two acquisition delays, 0 ms and 500 ms, to see whether giving the model half a second of signal after each point helped it follow the breath.

It didn't get there. At 500 ms the belt reached an R² of 0.263, belt plus EMG 0.202, and EMG alone slightly below zero, meaning EMG did worse than just predicting the average. The belt tracks the timing and relative size of breaths, but not an accurate volume.

## Predicting words

The early plan was an LSTM. With only 16 training words per person in each split, though, there wasn't nearly enough data for a deep sequence model, so we used template matching instead: build a template for each word, compare the new trial against all eight, and predict the closest. It trains per person almost instantly, needs no large dataset, and every prediction can be checked by eye.

For the **belt**, the signal was low-pass filtered at 3 Hz (breathing sits well under 1 Hz, so this strips noise without touching the breath), averaged down to 50 Hz, and correlated against the eight templates. Two settings were learned from the training rounds only: which version of the signal to compare (the raw level, its smoothed rate of change, or only the inhaling part of that rate of change) and how far to shift the template in time, to absorb how late people tend to follow the target.

**EMG** needed far more work because its raw signal is noise-like. It was band-passed to 20–450 Hz, the range where surface muscle activity lives, and turned into a smooth envelope of how active the muscle was. The envelope used the median absolute amplitude in 20 ms blocks, divided by 0.6745, which turns a median into a standard deviation estimate that occasional spikes can't drag around. It was then smoothed, the resting floor (10th percentile) was subtracted, large bursts were compressed with a log, and it was standardized and resampled to a fixed length. Each word's EMG template was the average envelope of its training trials.

To **combine the two**, we used late fusion: each sensor scores all eight words on its own, the scores are standardized, and the final score is a weighted blend, (1 − w) × belt score + w × EMG score, where w is the share of the decision given to EMG. Rather than choosing w ourselves, a second, inner cross-validation inside the training rounds picked it from 0, 0.10, 0.25, 0.50, 0.75 and 1.00, with ties going to the smaller value so that EMG only got a say when it earned one. Keeping the sensors separate until the last step also meant we could see exactly how much each one contributed, and that turned out to be the most telling result of the project: training set w to zero in 40 of 51 splits. Left to decide for itself, the model mostly ignored EMG.

## Testing it honestly

Every number above comes from leave-one-round-out cross-validation, run separately for each participant. The model trains on two rounds and is tested on the third, and this rotates so that each round is held out once. Holding out a whole round means the words being tested were never seen in training, and every choice described above (signal version, time shift, fusion weight, regression model) was made inside the training rounds only. Randomizing the word order within each round kept the model from learning the sequence instead of the breathing. Across 17 participants that came to 408 held-out words for each sensor setup.

For statistics, repeat recordings from the same person were averaged first, leaving 15 independent groups, so that one person wasn't counted twice. Setups were compared with exact paired permutation tests over all 2¹⁵ sign assignments and corrected for running nine comparisons. One participant's belt was strapped so tight that 97.2% of its samples sat at the bottom of the sensor's range, with no breathing visible, so that recording was excluded. We then reran every test with all 18 recordings included, and all nine conclusions held.

## What we found

| Setup | Words correct (of 408) | Reconstruction R² (500 ms) |
|---|---|---|
| Belt + EMG | 85.8% | 0.202 |
| Belt alone | 83.8% | 0.263 |
| EMG alone | 23.3% | −0.023 |
| Chance | 12.5% | — |

The belt alone recognized words at 6.7 times chance. Adding EMG gained 2 points, which wasn't statistically significant, so the hypothesis that combining sensors helps wasn't supported under this setup. The more interesting finding is the gap between the two aims: the belt couldn't rebuild the spirometer waveform well, yet it decoded most words, because telling words apart only needs distinct shapes, not accurate volumes. The next steps are standardizing belt fit and posture (accuracy ranged from 33% to 100% across recordings), and testing with stroke survivors, since everyone here was healthy, tested in one session, with known start times for each word.

## My part

I focused on understanding the system end to end, from how data moves from the Arduino to a prediction, to how the decoding models work and why they fit the problem, and I explained them during our poster presentation. I tracked down latency as the reason our live demo was failing, helped wire the sensors and troubleshoot the hardware, and wrote the Discussion of our final report.
