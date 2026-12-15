# SBE project: Railroad Network

Group 9: Md Sohail Baig (s1166922), Rutger Broekhoff (s1083777), Faycell Harrathi (?)

To run the simulation, the controlled system must first be synthesized.
Run `synthesize.tooldef` to do this. Then, the simulation and the controlled
system can be merged, and the simulation can be started. To perform these two
steps, run `simulation.tooldef`.

Some notes about the simulation:

- It is quite memory-intensive. ESCET may require more than 7 GB of memory to
  run the simulation.
- By clicking on a signal, a menu pops up that allows you to inject faults for
  that signal (break certain lamps). You have to close this menu before you can
  select another signal to inject faults for.
- In manual mode:
  + You can set turnout positions manually. To do this, ensure
    ensure that there is no station route that locks the turnout in place. Then
    you can press the yellow circle of the turnout to release the turnout itself,
    and click on one of the legs to set a new position.
    **Blue** indicates the direction that the turnout is locked in.
  + Such a turnout position must be set before you can lock a route again.
  + Station routes can only be locked if the neighboring direction lock is
    first set in the appropriate direction.
  + Open line direction locks may only be released if there is no station route
    lock that depends on it.
  + The yellow buttons are routes that you may be able to lock (or unlock).
    They are not always usable, since the supervisor may be disabling the event
    due to some set requirements. Buttons that are gray will never do anything.
    For the direction and route locking mechanisms, green buttons indicate the
    currently locked direction / route.
