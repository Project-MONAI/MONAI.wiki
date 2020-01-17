# Telemetry Design

## Targets

_**BenM** Others please ratify / correct this list_

We have identified the following telemetry sinks as priorities for implementation
 * Tensorboard
 * Jupyter notebook/lab

Additionally, we have identified the following telemetry sinks as nice to have
 * D3


### Tensorboard

The two most popular ways to write to tensorboard from torch are `tensorboard.utils` and `tensorboardX`
