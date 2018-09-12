Format of data, which user **send** to the platform:
- Command "To go":
"0.0 0.0 0.0 ..." - byte string, 3 parameters consecutive for each wheel with one decimal digit.
Parameters:
1. Angle of rotation of the wheel in degrees (from -120 to 120 degrees, wheel home position - 0.0 degrees);
2. Wheel rotation speed in millimeters per sec (from -200 to 200 mm/s, sign of speed means rotate direction: positive is forward, negative is backward);
3. The distance the wheel must travel;

- Command "Stop":
Not realized.

Format of data, which user **receive** from platform:


Формат принимаемых данных:
“done” - байтовая 4х байтовая строка, принимается после проезда каждым колесом телеги заданного расстояния.
(не реализовано) “0.00 0.00 0.00 0.00 0.00 0.00 0.00 0.00 0.00” - байтовая строка, 9 сил (с каждого тензодатчика) с двумя цифрами после запятой, подключенному клиенту спамятся этим данные с максимально возможной частотой.
(не реализовано) “0.0 0.0 0.0” - байтовая строка, 3 расстояния с одной цифрой после запятой, которые проехали каждое из 3х колес на момент присылания команды остановки телеги.
