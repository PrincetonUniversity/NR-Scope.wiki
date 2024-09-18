# Hardware


We have verified NRScope works on the following USRPs (any supporting [UHD APIs](https://www.ettus.com/sdr-software/uhd-usrp-hardware-driver/) should work):

### [USRP B210 (B*00)](https://files.ettus.com/manual/page_usrp_b200.html)

### [USRP X310 (X3x0)](https://files.ettus.com/manual/page_usrp_x3x0.html)

**NOTE**: For the popular USRP X310 Software Defined Radio, there are two main categories of daughter board: CBX and TwinRX, where the latter can provide better signal fidelity with is superheterodyne radio design. However, the TwinRX and the native srsRAN physical layer do not inter-operate, as srsRAN expects a sampling rate in the 184.32MHz group (i.e., 184.32MHz or any of its integer multiples).

The CBX supports the 184.32MHz group natively, yet the TwinRX only supports the 200MHz counterpart. The reason for this is that the common 30KHz subcarrier spacing (SCS) in 5G can perfectly divide the 184.32 group (e.g., 23.04MHz / 30KHz = 768) and make signal processing easy. However, enumerating the 200MHz group, there is no candidate sampling rate divisible by 30KHz. To resolve this dilemma and thus unleash the TwinRX’s signal quality for NR-Scope, we have written a resampling mid-layer between the USRP receive API and the signal processing. In particular, we adopt an arbitrary resampler library from [liquid-dsp](https://liquidsdr.org/), where the conversion ratio can be arbitrary to meet the complex 5G scenarios and open doors for any daughterboard. On the other hand, such “fine” resampling takes non-trivial computational time. We therefore also parallelize the resampling to avoid it being any bottleneck in compute performance.

Now the TwinRX interoperates with NR-Scope just like any other daughterboard: NR-Scope can hear cells from much further places based on preliminary experiments. Of course, if the USRP is in the 184,32MHz family, the resampling will be skipped. In this way, NR-Scope’s capability is enhanced and available for across different USRP daughterboards.

# USRP Selection and Usage
 
The `config.yaml` will indicate the USRP to be used and its setup for NRScope. Also the resampling functions should be available for any USRP supporting [UHD APIs](https://www.ettus.com/sdr-software/uhd-usrp-hardware-driver/) (i.e., from Ettus Research, not only X310). For all details, please see [README](https://github.com/PrincetonUniversity/NG-Scope-5G?tab=readme-ov-file#ng-scope-5g).
