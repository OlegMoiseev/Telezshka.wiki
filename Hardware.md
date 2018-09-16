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

![](https://lh3.googleusercontent.com/n4siJ1rgjjqTRfSRL8XF3XvuI63Tdhjm5f4jjbPq8crUIIdgWxJIrpJuCh7oY-dg3Uc0DEfEk2v30ex_zuXoOM92nSzS794Jo5q8xOEYpxznvCWZIusCZ_3-W7JlJV9XHAxCvOholSae37zsPXUHX7juYUwNc0nlxwWEu8Tkz0Eau314FLq7h2wQTRnhP-h0t-QM3MvoICUHPmaqVwEFG3xo4dWdv1nzEIQP55kfvlVIwhmjRzUz8G7pkWHXnukMf-IbYhacAbeZ5kKQY7xYz-FqO5XI7QSc9REI8t5iX5Z6XFtiE-L6pn3KEGgq4HgCeRhsRIKgFhZOYpECezwVxUtYzjoim9j5-ZiHouLvTeTnqYzEcG7AHRIQVOjlJQ5uCJiMrcCBfv_t6c_RP86HZxrXjfldKyQ7x8U7E510oAud78r2bqjf8BprsY7JJdLKdzWZ59NkSQ0KjfwHSRBeMyyXMJOEdyoPUEReVFtrE1teLiDtBg0GAHomgWWwEfytSqXmgjU8Emdbvcb--RQopejj5e0ihQucVh0T6iNmAYEsuOjaRYJ2sl3Ta40m962sY7dN3l6MB8sP170nlr-H1jD9VUc3lFE=s1119-w1119-h643-no)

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