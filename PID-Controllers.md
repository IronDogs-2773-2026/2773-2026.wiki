Here's a plain-English description of what the P, I, and D in PID control theory stand for:

P: the further you are from where you want to be, the harder you should try to get there.

I: the longer you haven’t been where you want to be, the harder you should try to get there.

D: if you’re quickly getting close to where you want to be, slow down.

In PID control, each of these methods of correction would have its influence be scaled by a parameter that you can tune to optimize the control.

Controlling with P alone can lead to oscillations around your set point. D helps counteract that by slowing down as you get close to the set point so you don't overshoot.

Controlling with P alone can lead to equilibrium at some point that is close to but not quite at the set point, without enough of a correcting force to actually hit the set point. I corrects for that.