Overview
--------

When a datagram is arrived to receiver, it is stored in the datagram queue. Later, a higher level packet is constructed from it, and this packet subsequently passes through packet processing pipeline. Then, samples are extracted from packet to fill sample buffers, and again these buffers subsequently pass through sample processing pipeline. Finally, sample buffers are sent to sound card or output file.

Clocking
--------

In receiver, packet and sample buffer pipelines are "reading" pipelines, "clocked" by pipeline consumer. When consumer needs next sample buffer, it reads it from sample buffer pipeline. In turn, when one more packet is needed to fill next sample buffer at the beginning of sample buffer pipeline, next packet is read from packets pipeline.

Pipeline components may perform some sort of buffering, delaying, transforming or adding new objects. As a result, when next object is read from a component, the component may read zero, one, or multiple objects from next pipeline component.

Examples
--------

* FEC decoder implements packet reader interface. When next object is requested from decoder, it reads all packets for current FEC block from next pipeline component, tries to repair lost packets, stores them in internal buffer and returns next available packet in current block.
* Resampler implements sample buffer reader interface. When next sample buffer is requested from resampler, it performs scaling on input samples. E.g., if current scaling ratio is 2x, and N samples are requested from resampler, it reads N/2 samples from next pipeline component and expands them to N output samples.

  In other words, the higher is scaling ratio, the rarely samples are read from sample buffer pipeline. In turn, the rarely packets are read from packet pipeline.

  *Note:* in practice, scaling ratio is always very close to 1.0 and can never be as much as 2x.

Pipeline
--------

**TODO**: add diagram with detailed receiver pipeline