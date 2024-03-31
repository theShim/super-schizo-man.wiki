# 13/11/23 | Bezier Curves and Sword Slashes
### 

***

# 04/03/24 | Grass
###
https://github.com/theShim/super-schizo-man/assets/116192010/a590b30e-4b28-4e60-8456-fc1843d74c4d

The grass is looking pretty janky, moving through it just changes the state of it which doesn't really give the effect of running through blades of grass.
To circumvent this, I employed the strategy of plagiarism and made an implementation of DaFluffyPotato's grass manager.
This can be found in the nature folder [here](https://github.com/theShim/super-schizo-man/blob/master/scripts/nature_tiles/grass.py).

https://github.com/theShim/super-schizo-man/assets/116192010/a119c341-efa4-4470-9102-3ccd8373c8f6

It does need a bit of work still, perhaps making the hitbox that the grass spreads wider or making the delay for the grass coming back to its original position longer, however it already looks far better.

***

# 18/03/24 | Stars and the Universe

https://github.com/theShim/super-schizo-man/assets/116192010/2ec9be37-34be-4510-90be-4f02e009c242

(Apologies for the laggy) recording, I hadn't optimised anything at the time.

For the waypoint system, I wanted to avoid a dreary menu with every point in a list on a black background. So instead, I made it into a bunch of stars, with constellations being the world maps and at some point you will be able to zoom into them and access individual stars representing a waypoint.

All of this was done with some standard 3D projection code, with the main code relying in these functions:

```    
    def get_pos_3d(self, scale=35):
        angle = math.radians(random.uniform(0, 360))
        radius = random.uniform(HEIGHT//scale, HEIGHT) * scale

        x = radius * math.sin(angle)
        y = radius * math.cos(angle)
        return pygame.math.Vector3(x, y, Star.Z_DISTANCE)
    
    def get_pos_2d(self):
        SCREEN_CENTER = vec((WIDTH, HEIGHT)) / 2
        return vec(SCREEN_CENTER) + vec(self.pos_3d.x, self.pos_3d.y) / self.pos_3d.z
    
    def move(self):
        self.pos_3d.z -= self.vel
        self.pos_3d = self.get_pos_3d() if self.pos_3d.z < 1  or not pygame.Rect(0, 0, WIDTH, HEIGHT).collidepoint(self.get_pos_2d()) else self.pos_3d

        self.pos_3d.xy = self.pos_3d.xy.rotate(self.rot_speed)
```

The first function generated a random point at the maximum "Z_DISTANCE" away from the "camera" and move() simply moved it by some velocity vector and rotated it to give a spinning effect around the z axis. If it moves "beyond the camera" a new position was generated. The get_pos_2d() function converted the 3D coordinate vector into normalised device vectors by producing a 2D coordinate of (x/z, y/z) and offsetting it to the window's centre. The rest of the code can be found [here]().