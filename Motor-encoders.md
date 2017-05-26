# Motor encoders
Datasheet can be found here: [https://github.com/TobiasWeis/pypibot/blob/master/docs/Motor_VT-E_Encoder_N20_14Pole.pdf](https://github.com/TobiasWeis/pypibot/blob/master/docs/Motor_VT-E_Encoder_N20_14Pole.pdf)

According to this datasheet, the magnet has 14 Poles, and outputs 7 PPR (does that mean 7 pulses per Rotation?), which does not really make sense to me.

In practice, I measure something like 1.5k Pulses per wheel rotation. Bear in mind that there is a 35:1-gear ratio between motor-rotations and wheel rotations. If I expect 7 pulses per rotation, that would equal 7*35=245 per wheel-rotation.