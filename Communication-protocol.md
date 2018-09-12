Format of data, which client **send** to the platform:

- Command "To go":
"0.0 0.0 0.0 ..." - byte string, 3 parameters consecutive for each wheel with one decimal digit.

  Parameters:
  1. Angle of rotation of the wheel in degrees (from -120 to 120 degrees, wheel home position - 0.0 degrees);
  2. Wheel rotation speed in millimeters per sec (from -200 to 200 mm/s, sign of speed means rotate direction: positive is forward, negative is backward);
  3. The distance the wheel must travel;

- Command "Stop":
Not realized.

Format of data, which client **receive** from platform:
- "done" - 4 bytes string, which client receive after travelling each wheel the required distance.
- "0.00 ..." - byte string with forces from each strain gauge with two decimal digits.
- "0.0 ..." - byte string with distances which every wheel have traveled at the moment of receiving stopping command.

All parameters send and receive with "spaces" between them and without any line breaks at the end of strings.

Scheme of numbering of motors (inside) and strain gauges (outside):
![](https://lh3.googleusercontent.com/3WMREsS1VZtE9ZCDwlBLv77ZYdEc0ZSpdG2ZI0gIajZu1GAYfHDnI_swwm8ZoaT0E_ubKn1TU9NFDNsYlG6RT9ttfGbDyCVhjq7JI6jmEUrE8BBM5qjNSSV1bNQ6d4M-wfuFIMiAL6WO3Xk7x-uDH2a6fvqqP4ef86JYCAe4Ul3l-wtUw8HdUcydIcd-n8j_1ad2OO9JQCAMwh0CmiygbA1wzSn21eCWVG5TIIEAzkOuDQb2G59-WSmREACr5Aw0uTC3pf77uuyclei706V4_MqqhRVXAQ_htzXgMFShoDt-dP7R1bbDmSmVBs1-fToEy_10_lbKLRPzLoc68A4_NBlPcgVEqr2ti2RwhXWWO6sCPrm62xXe-Mnf9TMmbCwwhNChcF7P4-_J6og8gpv95mUjrgKWGsOQQbE3O7SjghnNRslU_BVEirG6ubErwdOjsyvOjjBFtw0zzPNZRjyetc5_z-oySaYzvhHh17FfzhHX842566SivtQ_ChKL64KdS44bMIisHVAl9zHnjvv5wPRjMRGn5byRu0dFEFr7Njhy3pvSxmvNgHKw4aCG8SsU5vj_j5uTb7hJK_tnchnc2pWB78FuEuKL-fTmJrW5N-7PHMBHgzda9LeWNnx6ar8d=w916-h908-no)