# Abdurakhmon Kuchkorov

Final-year Electrical Engineering BSc student at the University of Debrecen, Hungary,
specialising in Industrial Process Control (IPC), graduating in January 2027. I'm heading for
automation, control and robotics hardware: sensors on microcontrollers, control loops on PLCs,
and the measurements that show they work.

## Now: a wearable capture rig

**[mini-capture-rig](https://github.com/justkuchkorov/mini-capture-rig)**: two IMUs (MPU-6050)
on an ESP32, worn on the forearm and the hand, recorded together with a phone video. Both IMUs
at 200 Hz with no lost samples. An LED flash, found by my code in the video and in the data,
syncs the two clocks with no drift within one video frame. Each accelerometer is calibrated per
axis, a complementary filter gives roll and pitch, and the run plays with its video in Foxglove.

<p>
  <img src="https://raw.githubusercontent.com/justkuchkorov/mini-capture-rig/main/docs/clip_pour.gif" width="51%" alt="Three pours with the rig on: the video beside the IMU graphs">
  <img src="https://raw.githubusercontent.com/justkuchkorov/mini-capture-rig/main/docs/pour_angles.png" width="46%" alt="Roll and pitch of the hand during the three pours: accelerometer, gyro only, and the filter">
</p>

## BSc thesis

**[tcs](https://github.com/justkuchkorov/tcs)**: traction control for an electric car.
A Python model of the car (with the values of a VW ID.3) and a PI controller in Structured
Text on a CODESYS SoftPLC, linked over Modbus TCP. When the road suddenly turns from dry to ice,
the controller brings the wheel slip back under control in 1.38 s; without it, the wheel spins
to the end. Submitted in November 2026; faculty TDK talk; nominated for OTDK 2027, the national
round.

## Hackathon

**[loadproof](https://github.com/justkuchkorov/loadproof)**: 1st place at the GDG Agentic AI
Hackathon, Debrecen, November 2026 (team Eustathia). An AI agent plans a pallet and proves in a
physics test that it survives the truck, before anyone stacks it.

## Lab work and projects

- **[onewire-long-cable](https://github.com/justkuchkorov/onewire-long-cable)**: how large can a
  1-Wire pull-up resistor be on a 5 m cable? A DS18B20 read by an ESP32, the data line measured
  on an oscilloscope. Every reading worked up to 13.99 kΩ and every one failed at 14.94 kΩ.
- **[transformer-point](https://github.com/justkuchkorov/transformer-point)**: switch to backup
  power when the main supply fails, but not when only a sensor wire breaks. ESP32 field level,
  CODESYS ladder, IEC 60870-5-104 gateway. 3 of 4 parts done.
- **[balancing-robot](https://github.com/justkuchkorov/balancing-robot)**: a two-wheeled
  self-balancing robot on an ESP32. Schematic done in KiCad, body design in Fusion in progress.

## Earlier projects

- [HIL-Drive-By-Wire-Sim](https://github.com/justkuchkorov/HIL-Drive-By-Wire-Sim): drive-by-wire simulation, Python + CODESYS
- [active-suspension-hil](https://github.com/justkuchkorov/active-suspension-hil): active suspension simulation
- [transformer_digital_twin](https://github.com/justkuchkorov/transformer_digital_twin): transformer thermal model
- [bms](https://github.com/justkuchkorov/bms): battery management system
- [sensor-timestamp-sync](https://github.com/justkuchkorov/sensor-timestamp-sync): aligning sensor streams that arrive at different rates

## Tools

`Python` (NumPy, SciPy, OpenCV, matplotlib) · `ESP32 / Arduino C++` · `I²C sensors` · `CODESYS / Structured Text` · `Modbus TCP` · `KiCad` · `Fusion` · `Foxglove` · `oscilloscope` · `Git`

## Languages

Uzbek, English, Russian, Kyrgyz. Learning German.

## Contact

- Telegram: [@justkuchkorov](https://t.me/justkuchkorov)
- LinkedIn: [justkuchkorov](https://www.linkedin.com/in/justkuchkorov)
- Debrecen, Hungary
