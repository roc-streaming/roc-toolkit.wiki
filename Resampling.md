## Preface

If you are going to roll your own media cast software you'll face few unevident pitfails. This paper consists description of this obstacles and measures roc took to avoid them. 

Frequency generators are not created equal. 44100 Hz generated on different sound cards (even if the cards are similar) are slightly differ in few tens of Hertz. This gives us difference in speed of samples transfer that leads to buffers overrun/underrun.

Let's imagine an experiment: assume two hosts, first one sends sound via network to second one. First host generates samples with 44090 Hz (every 22.681 us)   and the second one transfers received samples to sound card with 44110 Hz (22.671 us). First one is slow in 10 ns for every sample. Every second income queue of the receiver diminishes for 0.441 ms of sound. Sooner or later it would dry up and user would hear scratches. If sender is faster than receiver the user would feel delay between picture on the screen and sound if she or he is watching something. Both situations are not acceptable and roc is designed to avoid them.

We must mention that samples comes in packets and income queue consists of the received packets. However it changes nothing and we still have to care about [under|over]runs.

## Solution

So roc needs to adjust somehow receivers frequency to sender. In order to do so roc converts sample rate of input samples on the receivers side with factor equals to SenderFrequence / ReceiverFrequency. 

This task is broken onto two parts:

1. acquire frequencies factor — The Frequency Estimator;
2. resample — The Resampler.

Frequency estimator is on duty for reporting more or less credible frequencies factor to the resampler. There is an explanation of its method below. Resampler is continuously taking input samples and producing output samples a slightly faster or slower depending on its setting. So from the top view frequency estimator talks to resampler how this host is faster or slower than sender and resampler compensates this bias in speeds.

## Frequency estimator

Receiver has to **preserve | accumulate | adds** some amount of samples in order to protect itself from long packets delays in network ([\[1\]](https://en.wikipedia.org/wiki/Packet_delay_variation), [\[2\]](https://en.wikipedia.org/wiki/Jitter)). So the income packet queue consists of the preserved packets that have not been requested to be played yet. Before start to play receiver accumulates few packets in that queue. The frequency estimator is fed with actual length of income queue measured in samples. Afterwhile the income queue begins to grow or diminish according to frequencies ratio. Frequency estimator detects that changes in queues length and tunes its output so the resampler begins to read samples more often/rare from the input queue.

This is a chain of consequences:
* the more the income queue length differs from its starting value
* the more frequency estimator output differs from 1.0
* the resampler reads faster or slower from income queue
* the length of income queue decreases its grow/diminish.

Frequency estimator directly affects sound quality. It must operate very smoothly that's why frequency estimator downsamples its input value by 100 times and its internal regulator is also very inertial.

## Resampler

The main idea of current resamplers realization was taken from [this paper](https://ccrma.stanford.edu/~jos/resample/resample.pdf). It's pretty hard to compete with this paper in clarity so if you're fond of DSP and such kind of things I refer to this paper.