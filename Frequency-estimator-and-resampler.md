## Preface

If you are going to roll your own media cast software you'll face few non-obvious pitfalls. This paper contains description of this obstacles and measures Roc took to avoid them. 

Frequency generators are not created equal. 44100 Hz generated on different sound cards (even if the cards are similar) are slightly differ in few tens of Hertz. This gives us difference in speed of samples transfer that leads to buffers overrun/underrun.

Let's imagine an experiment: assume two hosts, first one sends sound via network to second one. First host generates samples with 44090 Hz (every 22.681 us)   and the second one transfers received samples to sound card with 44110 Hz (22.671 us). First one is slower in 10 ns for every sample. Every second incoming queue of the receiver diminishes for 0.441 ms of sound. Sooner or later it would dry up and user would hear scratches. If sender is faster than receiver the user would feel delay between picture on the screen and sound if she or he is watching something. Both situations are not acceptable and Roc is designed to avoid them.

We must mention that samples comes in packets and incoming queue consists of the received packets. However it changes nothing and we still have to care about [under|over]runs.

## Solution

So Roc needs to adjust somehow receiver's frequency to sender's frequency. In order to do so Roc converts sample rate of input samples on the receiver's side with factor equals to SenderFrequence / ReceiverFrequency. 

This task is broken into two parts:

1. acquire frequencies factor — The Frequency Estimator;
2. resample — The Resampler.

Frequency estimator is on duty of reporting more or less credible frequencies factor to the resampler. There is an explanation of its method below. Resampler is continuously taking input samples and producing output samples a slightly faster or slower depending on its setting. So from the top view frequency estimator talks to resampler how this host is faster or slower than sender and resampler compensates this bias in speeds.

## Frequency estimator

Receiver has to accumulate some amount of samples before starting
 playing them to eliminate scratches caused by network jitter. So the incoming packet queue consists of the preserved packets that have not been requested to be played yet. Before receiver starts playing it accumulates few packets in that queue. The frequency estimator is fed with actual length of incoming queue measured in samples. Soon the incoming queue begins to grow or diminish according to frequencies ratio. Frequency estimator detects that changes in queue length and tunes its output so the resampler begins to read samples at a higher/slower rate from the incoming queue.

This is a chain of consequences:
* the more the incoming queue length differs from its starting value
* the more frequency estimator output differs from 1.0
* the resampler reads faster or slower from incoming queue
* the length of incoming queue decreases its grow/diminish.

Frequency estimator directly affects sound quality. It must operate very smoothly thus frequency estimator downsamples its input value by 100 times and its internal regulator is also very inertial.

## Resampler

The main idea of current resampler's implementation was taken from [this paper](https://ccrma.stanford.edu/~jos/resample/resample.pdf). It's pretty hard to compete with this paper in clarity so if you're fond of DSP and such kind of things I'll refer to this paper. It'd be better to describe architectures stuff here.

First of all every resampler's instance processes only one sound channel thus Roc runs two resamplers per conventional stereo session (it doens't support multi-channel audio for now).

Readers convention is assumed across Roc's architecture and resampler is designed with this implication in mind. Its interface is just like conventional interface in packets pipeline (which is IPacketReader) but for bunch of samples — IStreamReader.
