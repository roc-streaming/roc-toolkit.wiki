##### Description

Here is a log of `roc-recv` running without resampler and timing. Receiver and sender were started on two computers in one LAN.

##### Results

Queue size was constantly decreasing and finally playback became disrupted after an hour of running.

##### Commands

```
roc-recv -vv :12345 --resampling=no --timing=no
```

##### Logs

* [`roc_recv.log`](https://github.com/roc-project/samples/blob/master/no_resampler_no_timing/roc_recv.log)

##### Queue size

[![](https://raw.githubusercontent.com/roc-project/samples/master/no_resampler_no_timing/queue_size.png)](https://github.com/roc-project/samples/blob/master/no_resampler_no_timing/queue_size.png)

##### Freq. coeff.

[![](https://raw.githubusercontent.com/roc-project/samples/master/no_resampler_no_timing/freq_coeff.png)](https://github.com/roc-project/samples/blob/master/no_resampler_no_timing/freq_coeff.png)