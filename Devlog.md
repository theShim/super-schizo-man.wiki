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

# 10/03/24 | Water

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

The first function generated a random point at the maximum "Z_DISTANCE" away from the "camera" and move() simply moved it by some velocity vector and rotated it to give a spinning effect around the z axis. If it moves "beyond the camera" a new position was generated. The get_pos_2d() function converted the 3D coordinate vector into normalised device vectors by producing a 2D coordinate of (x/z, y/z) and offsetting it to the window's centre.

For the constellation in the centre, I concentrated the points closer to the camera and didn't apply any velocity to them. I used pretty much the same maths for projection, but needed to use rotation matrices to... rotate it. 

# 23/03/24 | Orbiting stars
Next I wanted stars to orbit around the line segments connecting the constellation stars. This was far easier said than done and the math was surprisingly complicated at least for me and took various iterations of ideas.

1) Differentiating a 3D line.
- My first thought was to effectively find the normal to a line, and in 2D geometry that would just be finding the derivative of the curve and finding its negative reciprocal. However this was quickly found to be pretty much impossible or at least too stupid.
- Firstly due to the existence of a third dimension (the z axis), differentiating 3D lines required something called "partial derivatives" which is some calculus I would rather not delve into.
- Secondly, while a line in 2D can only have 2 normal vectors, or at least 1 normal line, there are infinite rotations for that normal in 3D, creating almost a circle around the line at every point along it, which led me to my next idea.

2) Finding the equation of a cylinder.
- Every possible point the orbiting point could land on is essentially on the curved surface area of a cylinder, of which axis is the line segment the star is orbiting around. Something like this (i need to access a point on the blue arrow):

![image](https://github.com/theShim/super-schizo-man/assets/116192010/20ae523f-0988-471c-8549-c8baaef623d4)

- This proved to be very difficult to do with standard equatios, the closet I got was this but it was impossible to rotate it at all or centre the cylinder along the line segment, at least to my understanding:

![image](https://github.com/theShim/super-schizo-man/assets/116192010/5255f58f-6a24-4752-aaf6-204f3115b9ef)

- However this led to my final solution, in the similar vain of finding points on the surface of this cylinder.

3) Parametric Vectors
- This time I parametrically represented the line segment as a vector defined by t, a variable between 0 and 1 along the line and something called Rodrigues Formula to find the normal vector along the axis (the line itself).
- This took a few days of math and work but I condensed it into these notes:

![image](https://github.com/theShim/super-schizo-man/assets/116192010/d5082700-7c61-4fcb-9fa2-34074701b5ce)
![image](https://github.com/theShim/super-schizo-man/assets/116192010/f7e24c64-1a4f-4f78-8d44-dee65acefba3)

https://github.com/theShim/super-schizo-man/assets/116192010/a5b4c97d-81f7-4ad6-987b-1eb6ef669ff7

```
    def current_vector(self):
        pos = self.current_pos()

        v = self.end.rotate_3d(self.end.angle_offset) - self.start.rotate_3d(self.start.angle_offset)
        normal_vectors = [
            (0, v[2], -v[1]),  # (0, z, -y)
            (v[2], 0, -v[0]),  # (z, 0, -x)
            (v[1], -v[0], 0)   # (y, -x, 0)
        ]
        for v_norm in normal_vectors:
            if any(v_norm):
                break
        
        angle = np.radians(self.a%360)
        axis = v / np.linalg.norm(v)
        cos_theta = np.cos(angle)
        sin_theta = np.sin(angle)
        cross = np.cross(axis, v_norm)
        dot = np.dot(axis, v_norm)
        v_rotted = np.array(v_norm) * cos_theta + cross * sin_theta + axis * dot * (1 - cos_theta)
        pos += vec3(v_rotted.tolist()).normalize() * self.orbit_radius

        return pos
```

Then I gave these particle effects that faded out to give the illusion of it moving around the line and that was it. I was chuffed to bits. This and the rest of the star code can be found [here](https://github.com/theShim/super-schizo-man/blob/master/scripts/gui/star_waypoint_thing.py).

***