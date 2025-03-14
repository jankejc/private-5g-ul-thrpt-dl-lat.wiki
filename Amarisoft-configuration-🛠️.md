# Configs
## First configs
These are configs that we will test only to evaluate parameters that are making the biggest difference. That's why test is shortened because it would take 50 days to perform full test. Configs are self-explained through the filename. Most of them are variations of one base cfg. The base ideas were taken from [Amarisoft tutorial](https://tech-academy.amarisoft.com/NR_TDD_Pattern.html#Test_4).
* pb-178-tdd-low-latency-20.cfg
* pb-178-tdd-low-latency.cfg
* pb-178-tdd-low-latency-no-rx-to-tx-lat.cfg
* pb-178-tdd-low-latency-prach-160.cfg
* pb-178-tdd-low-latency-rx-to-tx-lat-1.cfg
* pb-178-tdd-low-latency-rx-to-tx-lat-2.cfg
* pb-178-tdd-low-latency-rx-to-tx-lat-4.cfg
* pb-178-tdd-low-latency-sr-per-1.cfg
* pb-178-ul-highTp-autoCSI-noTRS-20.cfg
* pb-178-ul-highTp-autoCSI-noTRS.cfg
* pb-178-ul-highTp-autoCSI-noTRS-prach-128.cfg
* pb-178-ul-highTp-autoCSI-noTRS-sr-per-1.cfg
* pb-178-ul-highTp-autoCSI-TRSonSSB-20.cfg
* pb-178-ul-highTp-autoCSI-TRSonSSB.cfg
* pb-178-ul-highTp-autoCSI-TRSonSSB-sr-per-1.cfg
* pb-178-ul-highTp-defCSI-20.cfg
* pb-178-ul-highTp-defCSI.cfg
* pb-178-ul-highTp-defCSI-no-trs.cfg
* pb-178-ul-highTp-defCSI-prach-128.cfg
* pb-178-ul-highTp-defCSI-rx-to-tx-lat-2.cfg
* pb-178-ul-highTp-defCSI-rx-to-tx-lat-4.cfg
* pb-178-ul-highTp-defCSI-sr-per-1.cfg

# Troubleshooting
## Multiple incrementation of ue device
When encounter this kind of problem:
![image](https://github.com/user-attachments/assets/8cec5e52-03be-4e41-979e-850f5028b865)
<br>
you could try to set:
<br>
![image](https://github.com/user-attachments/assets/87df161b-7fc6-4f88-9f4e-2329d01f69d2)
![image](https://github.com/user-attachments/assets/8a84aa76-a93f-438b-9994-f6af352150b8)
<br>
in configuration.