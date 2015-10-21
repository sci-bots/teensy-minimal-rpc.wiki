# ADC #

## Simplified RPC method for ADC configuration ##

 - Use Protocol Buffer message type?
     * Set default values for ADC settings.
     * Allow overriding for, e.g., sampling speed, conversion speed, averaging, etc.

## Configure DMA using RPC method(s) ##

The basic idea is to add the following methods:

### `enable_dma(ADC, buffer_size)` ###

 1. Create a `RingBufferDMA` instance with a specified buffer size.
 2. Enable DMA on `ADC` instance for specified channel (i.e., `adc->enableDMA(ADC_0)`).

### `disable_dma(ADC)` ###

 1. Destroy/delete `RingBufferDMA` instance associated with ADC channel.
 2. Disable DMA on `ADC` instance (i.e., `adc->enableDMA(ADC_0)`).