Note for discussion on Cal Readout for Run3, 2017-8-30, Fan.Zhang

Understood notes taken from refer:

Trigger and readout procedure:

1. SOT and EOT commands initiate and terminate Detector trigger mode.

2. Receive L0 at 1.2 us, L1 at 6.1 us.

3. No need to receive LM
4. ALTRO data recording starts at L0
5. FEC read ALTRO at L1, transfer data to SRU while reading ALTRO
6. SRU pack FEC data after all 40/28 FEC data received

HB trigger, identifier and event
1. No need to receive TF markers, cause EMC/PHOS BUSY is less than 100 us
2. For non-upgrade EMC/PHOS, HB arrives when TF starts with 22 ms intervals
3. Due to long control loop, additional triggers might have been issued before the busy signal has arrived at the CTP. Thus, all detectors need to be able to process triggers and maintain the counter and state machine integrity even when they receive a trigger once they are busy. The reaction when receiving a trigger, although being full, is the transmission of an empty data packet (header/trailer), confirming the reception of the trigger and the busy state (HBF or trigger status = 1)
4. Should not interrupt physics event processing when the HB trigger arrives, should schedule shipping HB event right after sending the physics event to DDL.

Schedule:
First prototype of SRU and FEC firmware (Wuhan-HBUT) - mid 2018, Agree
Test SRU/FEC firmware at CERN in , two weeks, need use PHOS setup and your help locally or remotely.

Discuss and problem:
1. PAR is still exist to clear BUSY globally?
2. Need design a BUSY handling scheme to make sure software BUSY could be cleared by PAR
3. Check whether SRU need DDL2 (5.325 Gb/s).