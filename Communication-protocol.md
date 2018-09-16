Format of data, which client **send** to the platform:

- Command "To go":
"0.0 0.0 0.0 ..." - byte string, 3 parameters consecutive for each wheel with one decimal digit.

  Parameters:
  1. Angle of rotation of the wheel in degrees (from -120 to 120 degrees, wheel home position - 0.0 degrees);
  2. Wheel rotation speed in millimeters per sec (from -200 to 200 mm/s, sign of speed means rotate direction: positive is forward, negative is backward);
  3. The distance the wheel must travel;

- Command "Stop":
Not implemented.

Format of data, which client **receive** from platform:
- "done" - 4 bytes string, which client receive after travelling each wheel the required distance.
- "0.00 ..." - byte string with forces from each strain gauge with two decimal digits.
- "0.0 ..." - byte string with distances which every wheel have traveled at the moment of receiving stopping command.

All parameters send and receive with "spaces" between them and without any line breaks at the end of strings.
Examples of command:
- "30.0 200.0 500.0 -30.0 200.0 500.0 90.0 200.0 500.0" - stand wheels with angles 30.0, -30.0, 90.0 and spin each wheel at distance 500.0 mm with speeds 200.0 mm/s;
- "0.0 0.0 0.0 -30.0 200.0 500.0 90.0 200.0 500.0"  - stand wheels with angles 30.0, -30.0, 90.0 and spin two wheels at distances 500.0 mm with speeds 200.0 mm/s;

Scheme of numbering of motors (inside) and strain gauges (outside):
![](https://lh3.googleusercontent.com/wHtINxrLSRLcThe18C6ji0y04dmQId_BZXCQr6KRIWnrcmeJ0Y78apFSxZII5oVXWK0Gd7zOOKqcUpsEEDzjtzMurblN90opzMv2usppu9zohoG_YXlEM563XLGl0LbVdkHK88lq7lS6JgEknDvoiOibHNAf3oJk5GVksTF0Rt6Nf4dBnun5Pkxeu94MQtJrN-EFj45U0cwDShlkFBTmGwz4AzekiArz6_9wEDDrec16oyw3wLYS7xNW1FTloCgf3ATb9qZFIR6g2M-uphYXvEtuuXVjpzhFJNbym8reGHffqltfqXWPPUvnh-QrvB2-nR5YY9j13HaJNyewAZ06I-cFOC32EsyUjdCzWYTSS99FiKvabMPLvV-MBooYJUXzdyWOL6UvhJjFgTn-mATLXLBBmVV22A7MEBEfoXgpGGGiDoxJ7HaJih72L991_1J3_Afy4F8DraKIE2HbrKfY9tbX1YCxBQVmxybD96Gs2Y_OpnlpFncM82igGs7rl9jucZ8N2Itykeg8NFONl7SyejrwoMtvYl2uBOD-bakLBS8HOxYVXhE89k7IGmipdLeeu8IqGF1KTrn1kCNG4C3R_DVP1NGPKJ0aEP2rCiIBYIlyY70i703YghSHc_la26Vo=w916-h908-no)