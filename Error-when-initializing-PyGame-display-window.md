For PyGame to read data from a controller it must first initialize a window on the display.

If you are running a headless operating system, it is possible that the environment variables that PyGame needs will not exist in your OS by default.

This can lead to the data collection script hanging on the init window line, or an error stating that there was no display driver found.

To fix this issue, a line can be added to the start of the script [initializing a dummy display driver environment variable](https://www.pygame.org/wiki/DummyVideoDriver).

This line does the trick:

`os.environ['SDL_VIDEODRIVER'] = 'dummy'`

Example:
```python
import os

os.environ['SDL_VIDEODRIVER'] = 'dummy'
import pygame
pygame.init()
pygame.display.set_mode((1,1))

while 1:
    events = pygame.event.get()
    for e in events:
        pass
```