# Robot soccer referee | Webots and Python

A Webots Supervisor watches the position of the ball and distinguishes goals from other boundary crossings. It resets the ball’s position and physics so play can resume.

## Explore the simulation

- [World](worlds/soccer_refree.wbt)
- [Supervisor controller](controllers/soccer_refree/soccer_refree.py)
- [Recorded demonstration](media/soccer.mp4)

Compare two crossings of the same end line, one inside the goal opening and one outside it. The controller uses the ball’s lateral coordinate to decide where play should resume.
