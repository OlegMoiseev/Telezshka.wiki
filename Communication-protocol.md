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
![](https://lh3.googleusercontent.com/kP8KGY6nlxq94EEdGycFd5jmBiwLT8Ym9KnklcAKbSFM0NetDBouMCZO1si2p7X_4DUyxgZ1UATQClKlkdViq18DcZGRurFX9rwOPIb447zZE9rxAdPO57KFeIZNYACg7aupuKrwCj-sfChQ3NLfcYnE5aiiqQ_fLd-wUwlTdVG2Myz-HA7Xm2nBLEHVu-sDMRNTUlHZOxVSuYlakyGF6UMsBsvaXA3_IanR2j3OQ40ED2tay-uF4ggNnqVCg5Ny1WFDG22k247b9sa3Ld6gDjMAxtMvp_TprqG91Lra2NC3LLXjAeTQBQdA3WT2KeDELAPSRox6Ome6dWhI4FviVAKSnCGtngoswcC_nBIJrRnYyXMXtVFYiwWtKc0e390yrMnMKT8xa5ML6-MDRqR7U_Vv2-DY20DvAgMg0Mllg6eonaowWuKwXo9UJvlCDe9LSTAaPDOikKgTiElbXRruFUelQ1vLpd4yzC8MB1G9IKyXKY2ToWNkcgNTcWZhraEz3ThTnHxhnOYUXrdf4cOCl2LB4wSD0eEO_x1tjzySAJooF50YJcWo9-aH_xlkp-NL5zbpnuLPRgkVswrpUPtfYQo5SPGQcfE=s916-w916-h908-no)