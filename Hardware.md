List of used hardware:
- Arduino Mega 2560
- Arduino Uno
- Gain board HX711
- Strain gauge modules
- Potentiometers "ПТП-1" 6.3 kOhm
- Optocouplers
- Mosfets (**Clarify!**)
- Relays [RTE24024](https://www.alldatasheet.com/datasheet-pdf/pdf/90305/SIEMENS/RTE24024.html)
- Brush motors ["ДПР-62-Н1-07А"](https://eandc.ru/catalog/detail.php?ID=20222)

![](https://lh3.googleusercontent.com/52r17jxPGm0CddWUWTm3k4yf59OVP2XFF7Zis6yWONgTxgaybTofvwsdES7jJNeilygy79dHr5arjHkuhEAegCI4PLsPEFFz1cvYlP4JdDGb2CjDcfkHfzE84hwegQPJmwkI810NuJw6DpLea-QyTiLbf3D1WdIfZZgeZwm46vjmOkhaUMA-9t9BhnVTEWXyjXEfef_4hVRGx0S6SFop1nP8vN3j24UEaW_81s5hhFnBmqOfDp_0HtWd0NB7kM0x7rT4HeXlXwyRtIPu6Rsj8kEvITC-vYrLnYm3kGS2-Ke_ZTR7wrOb3HUvU_exHTEnqJB12V-hNAOdD0wsvS0uJxS7mouA3FesxqoSR69yykiBbH5cTVSVrr8ZswLyyqM-mxQeTIPUhmrEK3Jp5DHK-PW7U2oSchpqkTOe9vNHUbLk_5NVHJ-EPA4l5GRtVDk_DtX8bwoko_Q2mwnTrfG2p33OCUfDmrhK6ndpa4AfUYR28GkBCvEcHN4kutFTiw9c3GlbFFI8nV_s-mpDUyDBZmWmKcHct5k5z4Do3mVAoDfX7s0svtJOCQne-rb6ffRHZOQ4VqtvWCxNAqndAtBQGVu2cJO7cwG_M_1vH_-sRRx4RgH4eZl-u1a3pNXECmNc=w1119-h643-no)

| Block |      Pins     |      Appointment     |
|:-----:|:-------------:|:--------------------:|
|   1   |   28, 29, 30  |      Optocouples     |
|   2   |   25, 26, 27  | Reverse roll motors  |
|   3   |   22, 23, 24  |  Reverse turn motors |
|   4   |   A1, A2, A3  |    Potentiometers    |
|   5   | Gnd, Gnd, +5v |         Power        |
|   6   |    2, 3, 4    | Rotation turn motors |
|   7   |    5, 6, 7    | Rotation roll motors |

Power:
- 14v for motors;
- 24v for relays;