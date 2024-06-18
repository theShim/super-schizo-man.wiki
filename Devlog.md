# 13/11/23 | Sword Slashes
My first weapon was this sword(?) and for the attack itself I wanted to create a wave slash effect. Initially I used pygame's inbuilt gfxdraw.bezier() function to form the curve for this, which did technically work but I couldn't make the line any thicker nor access points on the line. I tried stacking more bezier lines behind it, but it just didn't look right.

https://github.com/theShim/super-schizo-man/assets/116192010/adfc9f41-a239-4da3-a40a-6cb88838733f

Further experimentation (the second attempt was better but it was impossible to efficiently fill the inside of it:

![image](https://github.com/theShim/super-schizo-man/assets/116192010/8644a8ad-2386-42f9-9861-b23c4dd5cd20)
![image](https://github.com/theShim/super-schizo-man/assets/116192010/8b42cbf4-75af-4c1a-bda0-f72845b3cca8)

## 18/11/23 | The Bezier Saga

The next idea was to simply make the bezier line myself, then realised I had no idea how they actually worked. For the next few hours I messed around in Desmos to figure out how these actually work.

The basic premise relies on "linear interpolation" or lerping, basically just finding a point between 2 other points. Some pseudocode would be something like:

```
def lerp(A, B, t):
   # A = Point 1
   # B = Point 2
   # t = Lerp factor, the proportion or factor along the line between A and B as a float between 0 and 1.
   return A + (B - A) * t
```

https://github.com/theShim/super-schizo-man/assets/116192010/b5b6375f-1ddc-402f-8f0e-471177f34ad0

Now get another point C and connect it to these points, with another "lerping point" on line BC. Then connect these 2 lerped points on AB and BC to form a line segment between these linked by the same lerping factor.

https://github.com/theShim/super-schizo-man/assets/116192010/c6cc55aa-6300-4759-9ad8-81640b7295c9

Now we can get ANOTHER lerping point on this new line, DE. What you'll see is that the path of this new point is a curve controlled by the positions of the points: a quadratic bezier. Adding more control points makes it a cubic bezier for finer control of the shape of the spline.

https://github.com/theShim/super-schizo-man/assets/116192010/bb679b4e-c3a5-460d-ad3e-8be9d81d15e5

All that was left was implementing it into python code. So I found these functions on Stack Overflow to do it for me and with some testing got it working.

```python
def ptOnCurve(b, t):
    q = b.copy()
    for k in range(1, len(b)):
        for i in range(len(b) - k):
            q[i] = (1-t) * q[i][0] + t * q[i+1][0], (1-t) * q[i][1] + t * q[i+1][1]
    return round(q[0][0]), round(q[0][1])

def bezierfy(points, samples): #no idea how this works just does, i think it's just recursive lerping though
    pts = [ptOnCurve(points, i/samples) for i in range(samples+1)]
    return pts
```

![image](https://github.com/theShim/super-schizo-man/assets/116192010/42058837-6de8-4e96-a68d-6d4b52b7da82)

https://github.com/theShim/super-schizo-man/assets/116192010/a49b586d-7f55-470a-8180-b039c05b0b56

https://github.com/theShim/super-schizo-man/assets/116192010/34b36f4b-bc88-4c5f-8671-680b35b35a12

Filling in the polygon points and letting the curve fade away gave me the final result. The code can be found [here](https://github.com/theShim/super-schizo-man/blob/master/scripts/particles/sword_slash.py).

https://github.com/theShim/super-schizo-man/assets/116192010/1b85b490-c039-442e-8d0a-51ebe949b332

***

# 04/03/24 | Grass
https://github.com/theShim/super-schizo-man/assets/116192010/a590b30e-4b28-4e60-8456-fc1843d74c4d

The grass is looking pretty janky, moving through it just changes the state of it which doesn't really give the effect of running through blades of grass.
To circumvent this, I employed the strategy of plagiarism and made an implementation of DaFluffyPotato's grass manager.
This can be found in the nature folder [here](https://github.com/theShim/super-schizo-man/blob/master/scripts/nature_tiles/grass.py).

https://github.com/theShim/super-schizo-man/assets/116192010/a119c341-efa4-4470-9102-3ccd8373c8f6

It does need a bit of work still, perhaps making the hitbox that the grass spreads wider or making the delay for the grass coming back to its original position longer, however it already looks far better.

***

# 10/03/24 | Water

To make the bodies of water, I first converted the water tiles in the tilemap to grouped areas of water with a bounding box. This helped ensure only the top layer of the water was affected and is generally a more efficient way than handling all of the tiles seperately.

![image](https://github.com/theShim/super-schizo-man/assets/116192010/77a54536-9c62-4753-8ca1-61c0c2780d29)

```python
    def clump_water(self):
        groups = segment_water(self.water_tiles)
        self.water_tiles = []
        for g in groups:
            positions = list(map(lambda t:t[0], g))
            xs, ys = list(zip(*positions))

            x = min(xs)
            y = min(ys)
            width = max(xs) - min(xs) + 1
            height = max(ys) - min(ys) + 1
            variant = g[0][1]
            self.water_tiles.append(Water(self.game, [x, y], [width, height], variant))

    def segment_water(water_tiles):
        groups = []
        visited = set()
        for pos in water_tiles:
            if pos not in visited:
                group = []
                dfs(pos, water_tiles, visited, group)
                groups.append(group)
        return groups

    def get_adjacent_tiles(pos, tiles):
        x, y = pos
        adjacent_tiles = []
        for dx in [-1, 0, 1]:
            for dy in [-1, 0, 1]:
                if (dx != dy) and (x + dx, y + dy) in tiles:
                    adjacent_tiles.append((x + dx, y + dy))
        return adjacent_tiles

    def dfs(start_pos, tiles, visited, group):
        visited.add(start_pos)
        group.append([start_pos, tiles[start_pos]])
        adjacent_tiles = get_adjacent_tiles(start_pos, tiles)
        for tile in adjacent_tiles:
            if tile not in visited:
                dfs(tile, tiles, visited, group)
```

The next step was simuating the wave itself on the surface of the water. To achieve this I used a pretty common method of having springs at the surface of the water that get offset by a certain y value (in this case by using the y value of the mouse position). Each frame, I iterate through each spring and apply the offset to its adjacent springs with some dampening factor.


https://github.com/theShim/super-schizo-man/assets/116192010/42a5146e-c0a7-439c-af98-edd613bcd4d8

Currently, the surface looks very disconnected but to avoid simulating many more springs, I used scipy's interpolation function to lerp a curve between the existing spring points for a much smoother surface.


https://github.com/theShim/super-schizo-man/assets/116192010/d664b09a-2ce7-4b1f-b836-fc3513263342

```python
class Spring(pygame.sprite.Sprite):
    ...

    def move(self):
        dh = self.target_height - self.pos.y #delta height from resting position
        if abs(dh) < 0.01:
            self.pos.y = self.target_height
        
        self.vel += self.tension * dh - self.vel * self.dampening
        self.pos.y += self.vel

class Wave(pygame.sprite.Sprite):
    ...

    def spread_wave(self):
        spread = 0.02
        for i in range(len(self.springs)):
            springs = self.springs.sprites().copy()
            if i > 0:
                springs[i - 1].vel += spread * (springs[i].pos.y - springs[i - 1].pos.y)
            try:
                springs[i + 1].vel += spread * (springs[i].pos.y - springs[i + 1].pos.y)
            except IndexError:
                pass

    def update(self, screen):
        self.draw(screen)

        self.springs.update(screen)
        self.spread_wave()

    def draw(self, screen):
        springs = self.springs.sprites().copy()
        points = get_curve(list(map(lambda s: s.pos, springs)))
        #draw the curve

def get_curve(points):
    x_new = np.arange(points[0].x, points[-1].x, 1)
    x = np.array([i.x for i in points[:-1]])
    y = np.array([i.y for i in points[:-1]])
    f = interp1d(x, y, kind='cubic', fill_value='extrapolate')
    y_new = f(x_new)
    x1 = list(x_new)
    y1 = list(y_new)
    points = [vec(x1[i], y1[i]) for i in range(len(x1))]
    return points
```

In the final product, obviously the mouse had to be replaced with the player itself and that was done. The rest of the code for this can be found [here](https://github.com/theShim/super-schizo-man/blob/master/scripts/nature_tiles/water.py).

```python
    def player_collision(self, player):
        if player.vel.y <= 0:
            return
        
        for spring in self.springs.sprites():
            if spring.pinned: continue
            if player.hitbox.collidepoint(spring.pos):
                spring.pos.y += min(10, 1.2 ** player.vel.y)
```

https://github.com/theShim/super-schizo-man/assets/116192010/c7be7606-19c8-4ffa-af07-08b7e02eb8af


***

# 18/03/24 | Stars and the Universe

https://github.com/theShim/super-schizo-man/assets/116192010/2ec9be37-34be-4510-90be-4f02e009c242

(Apologies for the laggy recording, I hadn't optimised anything at the time.)

For the waypoint system, I wanted to avoid a dreary menu with every point in a list on a black background. So instead, I made it into a bunch of stars, with constellations being the world maps and at some point you will be able to zoom into them and access individual stars representing a waypoint.

All of this was done with some standard 3D projection code, with the main code relying in these functions:

```python   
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
- Every possible point the orbiting point could land on is essentially on the curved surface area of a cylinder, of which axis is the line segment the star is orbiting around. Something like this (I need to access a point on the blue arrow):

![image](https://github.com/theShim/super-schizo-man/assets/116192010/20ae523f-0988-471c-8549-c8baaef623d4)

- This proved to be very difficult to do with standard equations; the closest I got was this but it was impossible to rotate it at all or centre the cylinder along the line segment, at least to my understanding:

![image](https://github.com/theShim/super-schizo-man/assets/116192010/5255f58f-6a24-4752-aaf6-204f3115b9ef)

- However this led to my final solution, in the similar vain of finding points on the surface of this cylinder.

3) Parametric Vectors
- This time I parametrically represented the line segment as a vector defined by t, a variable between 0 and 1 along the line and something called Rodrigues Formula to find the normal vector along the axis (the line itself).
- This took a few days of math and work but I condensed it into these notes:

![image](https://github.com/theShim/super-schizo-man/assets/116192010/d5082700-7c61-4fcb-9fa2-34074701b5ce)
![image](https://github.com/theShim/super-schizo-man/assets/116192010/f7e24c64-1a4f-4f78-8d44-dee65acefba3)

```python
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
        
        axis = v / np.linalg.norm(v)
        angle = np.radians(self.a%360)
        cos_theta = np.cos(angle)
        sin_theta = np.sin(angle)

        cross = np.cross(axis, v_norm)
        dot = np.dot(axis, v_norm)

        v_rotted = np.array(v_norm) * cos_theta + cross * sin_theta + axis * dot * (1 - cos_theta)
        pos += vec3(v_rotted.tolist()).normalize() * self.orbit_radius

        return pos
```

## 31/03/24
Then I gave these particle effects that faded out to give the illusion of it moving around the line and that was it. I was chuffed to bits. This and the rest of the star code can be found [here](https://github.com/theShim/super-schizo-man/blob/master/scripts/gui/star_waypoint_thing.py).

https://github.com/theShim/super-schizo-man/assets/116192010/93e459cc-3923-4ce1-b4cf-a2b0cd60dbc8

***

# 04/04/24 | Dash
This would be my first actual move, hopefully of many, so I decided to make a robust move manager to help in the long term.

![image](https://github.com/theShim/super-schizo-man/assets/116192010/94fed328-a002-4704-99d7-3dc0ba6fbee0)

I began with the manager itself, creating a dictionary for the moves with their own individual key sequences.

```python
class Move_Manager:
    def __init__(self, player):
        self.player = player
        self.moves = {}

        for move in [
            Move(self.player, "dash", [CONTROLS["dash"]], FPS),
        ]:
            self.add_move(move)
            
        ###################################################################################### 

    def add_move(self, move: Move):
        self.moves[move.name] = move

    def execute_move(self, keys, particle_manager):
        for move_name, move in self.moves.items():
            if move.check_sequence(keys):
                print("Executing:", move_name)
                move.execute(particle_manager)
                return True
        return False
            
        ###################################################################################### 

    def update(self, keys, particle_manager):
        self.execute_move(keys, particle_manager)
```

```python
class Move:
    def __init__(self, player, name: str, sequence: list, cooldown=None):
        self.player = player

        self.name = name
        self.sequence = sequence # can be one key
        self.cooldown = cooldown
            
        ###################################################################################### 

    def check_sequence(self, keys) -> bool:
        seq = self.sequence[:]
        for key in seq:
            if keys[key]:
                seq.pop(0)
                if len(seq) == 0:
                    return True
            else:
                return False
        return False
    
    def execute(self, particle_manager):
        if self.name == "dash":
            self.dash(particle_manager)
            
        ###################################################################################### 

    def dash(self, particle_manager):
        self.player.acc.y = self.player.vel.y = 0
        self.player.vel.x = self.player.run_speed * 20
        self.player.vel.x *= -1 if self.player.direction == "left" else 1
```
Then I worked on the "Move" object. This indeed worked, but had some critical flaws.
1. Moves could be held down which meant in this case infinite dashes. In the long term this would completely break any form of combo attack needing multiple moves back to back.
2. There was no cooldown, i.e. moves could be spammed, including alongside one another.
3. It couldn't REALLY handle back to back inputs, rather requiring the user to press them all the same time.

## 05/04/24
This was my next iteration. The manager itself generally stayed the same just that I split the dash move into the 4 directiona components. This could now handle back-to-back combo inputs which will be ideal for long attack strings if I ever implemented them. If I don't I will still ensure to use this base class for other projects. The next hurdle was allowing for leeway between attacks and perhaps I will use my Timer to do so.

```python
class Move:
    def __init__(self, parent, name: str, sequence: list, duration=None, between_delay=FPS/4):
        self.parent = parent
        self.game = self.parent.game
        self.player = self.parent.player

        self.name = name
        self.between_delay = int(between_delay)

        self.sequence = sequence
        self.key_map = {key : False for key in self.sequence}
        self.stack = []

        self.move_timer = Timer(duration, 1)
        self.move_timer.switch(False)
            
        ###################################################################################### 

    def check_sequence(self, keys) -> bool:
        #if the move has already been entered then keep updating it for its duration
        if self.move_timer.run and not self.move_timer.finished:
            self.move_timer.update()
            return True
        
        current_key_map = {to_press : keys[to_press] for to_press in self.sequence}
        if current_key_map != self.key_map:
            #new changes of key states this frame compared to the last, specifically pressing not releasing keys
            new = [key for key in self.sequence if current_key_map[key] and current_key_map[key] != self.key_map[key]]
            self.key_map = current_key_map.copy()

            if new:
                #if its the right move add it to the stack
                to_add = new[0]
                if self.sequence[len(self.stack)] == to_add:
                    self.stack.append(to_add)

                #if the stack is complete, and should now be ordered, then the move itself can be run.
                if self.stack == self.sequence:
                    self.move_timer.run = True
                    self.move_timer.reset()
                    self.stack = []
                    return True
        
        #if no key is entered or the incorrect sequeunce is entered, nothing should happen
        return False
    
    def execute(self, keys, particle_manager):
        if self.name.endswith("_dash"):
            self.dash(keys, particle_manager, self.name)

        else:
            print(self.name)
            
        ###################################################################################### 

    def dash(self, keys, particle_manager, dash_dir):
        self.player.acc.x = self.player.vel.x = 0
        self.player.acc.y = self.player.vel.y = 0

        if dash_dir == "l_dash":
            self.player.vel.x = self.player.run_speed * -20
        elif dash_dir == "r_dash":
            self.player.vel.x = self.player.run_speed * 20

        elif dash_dir == "u_dash":
            self.player.vel.y = self.player.run_speed * -10
        elif dash_dir == "d_dash":
            self.player.vel.y = self.player.run_speed * 10

        self.player.change_status("dash")
```

## 07/04/24
I added functionality for holding keys together, especially for the dash. I still need to add functionality for the leeway.

```python
class Move:
    def __init__(self, parent, name: str, sequence: list, duration: float, simultaneous=False, between_delay=FPS/4):
        self.parent = parent
        self.game = self.parent.game
        self.player = self.parent.player

        self.name = name
        self._simultaneous = simultaneous

        if not self._simultaneous:
            self.between_delay = int(between_delay)
            self.leeway = Timer(between_delay, 1)
        else:
            self.held = False

        self.sequence = sequence 
        self.key_map = {key : False for key in self.sequence}
        self.stack = []

        self.move_timer = Timer(duration, 1)
        self.move_timer.switch(False)
            
        ###################################################################################### 

    def check_sequence(self, keys: pygame.key.ScancodeWrapper) -> bool:
        if self._simultaneous == False:
            current_key_map = {to_press : keys[to_press] for to_press in self.sequence}
            if current_key_map != self.key_map:
                #new changes of key states this frame compared to the last, specifically pressing not releasing keys
                new = [key for key in self.sequence if current_key_map[key] and current_key_map[key] != self.key_map[key]]
                self.key_map = current_key_map.copy()

                if new:
                    #if its the right move add it to the stack
                    to_add = new[0]
                    if self.sequence[len(self.stack)] == to_add:
                        self.stack.append(to_add)
                    else:
                        self.stack = []
                        return False

                    #if the stack is complete, and should now be ordered, then the move itself can be run.
                    if self.stack == self.sequence:
                        self.move_timer.run = True
                        self.move_timer.reset()
                        self.stack = []
                        return True
        else:
            #for keys that need to be pressed at the same time
            current_key_pressed = set([key for key in self.sequence if keys[key]])
            if current_key_pressed == set(self.sequence) and not self.held:
                self.move_timer.run = True
                self.move_timer.reset()
                self.held = True
                return True
            else:
                self.held = False
        
        #if no key is entered or the incorrect sequeunce is entered, nothing should happen
        return False
    
    def execute(self, keys, particle_manager):
        #if the move has already been entered then keep updating it for its duration
        if self.move_timer.run and not self.move_timer.finished:
            self.move_timer.update()
        elif self.move_timer.finished:
            self.parent.triggered_move = None
        
        if self.name.endswith("_dash"):
            self.dash(keys, particle_manager, self.name)

        else:
            print(self.name)
            
        ###################################################################################### 

    def dash(self, keys, particle_manager, dash_dir):
        self.player.acc.x = self.player.vel.x = 0
        self.player.acc.y = self.player.vel.y = 0
        diag = math.sqrt(16**2 + 10**2) / 2

        #dashing in the 8 cardinal directions
        if dash_dir == "l_dash":
            self.player.vel.x = self.player.run_speed * -16
            self.player.change_status("run")
        elif dash_dir == "r_dash":
            self.player.vel.x = self.player.run_speed * 16
            self.player.change_status("run")

        elif dash_dir == "u_dash":
            self.player.vel.y = self.player.run_speed * -10
            self.player.change_status("jump")
        elif dash_dir == "d_dash":
            self.player.vel.y = self.player.run_speed * 10
            self.player.change_status("fall")

        elif dash_dir == "ul_dash":
            self.player.vel.x = self.player.run_speed * -diag
            self.player.vel.y = self.player.run_speed * -diag
            self.player.change_status("jump")
        elif dash_dir == "ur_dash":
            self.player.vel.x = self.player.run_speed * diag
            self.player.vel.y = self.player.run_speed * -diag
            self.player.change_status("jump")

        elif dash_dir == "dl_dash":
            self.player.vel.x = self.player.run_speed * -diag
            self.player.vel.y = self.player.run_speed * diag
            self.player.change_status("fall")
        elif dash_dir == "dr_dash":
            self.player.vel.x = self.player.run_speed * diag
            self.player.vel.y = self.player.run_speed * diag
            self.player.change_status("fall")

        #lil bug fix
        if "l" in dash_dir:
            pos = self.player.rect.topleft + self.player.vel
        else:
            pos = self.player.rect.topleft
        
        #adding the after effects of the dash as particles that fade out
        particle_manager.add_particle("background", "dash_effect", pos=pos, spr=self.player.image.copy())
```

```python
class Move:
    def __init__(self ... ):
        ...

        self.moves: dict[str:Move] = {}
        for move in [
            Move(self,   "ul_dash",   [CONTROLS["up"],   CONTROLS["left"],   CONTROLS["dash"]],   duration=20,   simultaneous=True),
            Move(self,   "ur_dash",   [CONTROLS["up"],   CONTROLS["right"],  CONTROLS["dash"]],   duration=20,   simultaneous=True),
            Move(self,   "dl_dash",   [CONTROLS["down"], CONTROLS["left"],   CONTROLS["dash"]],   duration=20,   simultaneous=True),
            Move(self,   "dr_dash",   [CONTROLS["down"], CONTROLS["right"],  CONTROLS["dash"]],   duration=20,   simultaneous=True),

            Move(self,   "l_dash",   [CONTROLS["left"],   CONTROLS["dash"]],   duration=20,   simultaneous=True),
            Move(self,   "r_dash",   [CONTROLS["right"],  CONTROLS["dash"]],   duration=20,   simultaneous=True),
            Move(self,   "u_dash",   [CONTROLS["up"],     CONTROLS["dash"]],   duration=20,   simultaneous=True),
            Move(self,   "d_dash",   [CONTROLS["down"],   CONTROLS["dash"]],   duration=20,   simultaneous=True),

            Move(self, "combo test",   [pygame.K_i, pygame.K_o, pygame.K_i],       duration=FPS)
        ]:
            self.add_move(move)
        self.triggered_move = None

    def execute_move(self, keys, particle_manager):
        if self.triggered_move:
            self.triggered_move.execute(keys, particle_manager)
            return 
        
        for move_name, move in self.moves.items():
            if move.check_sequence(keys):
                self.triggered_move = move
                break
```

https://github.com/theShim/super-schizo-man/assets/116192010/73b04958-078f-4d6c-82aa-5352be4ad992

***

# 08/04/24 | Minimap
First I used a simple flood fill algorithm to make a map of every tile. This is technically more efficient than just going through every coordinate in the tilemap since I can find neighbours and disregard tiles I've already been to much faster, especially when looking for outlined tiles.

![image](https://github.com/theShim/super-schizo-man/assets/116192010/b22d7124-fcbf-48ad-85e1-6690e1e1164e)

```python
def find_outline(tilemap, start_x, start_y):
    outline_tiles = set()
    stack = [(start_x, start_y)]
    
    while stack:
        x, y = stack.pop()
        if (x, y) not in outline_tiles:
            outline_tiles.add((x, y))
            # Check neighbors
            neighbors = [(x+1, y), (x-1, y), (x, y+1), (x, y-1)]
            for nx, ny in neighbors:
                if (nx, ny) not in outline_tiles and tilemap.get(f"{nx};{ny}"):
                    stack.append((nx, ny))
    
    return outline_tiles

def find_tile_outlines(tilemap):
    outlines = []
    visited = set()
    for key in tilemap:
        x, y = map(int, key.split(';'))
        if (x, y) not in visited:
            outline = find_outline(tilemap, x, y)
            outlines.append(outline)
            visited.update(outline)
    return outlines
```

The next step was finding the outlined tiles from the clumps. For this, I got some help from [@dozing-off](https://github.com/dozing-off).

![image](https://github.com/theShim/super-schizo-man/assets/116192010/c505654d-53fc-49a4-bc82-969799b6c1e1)

And so that's what I did.

![image](https://github.com/theShim/super-schizo-man/assets/116192010/98347f6d-7936-4a62-8337-c04af14ab9e8)

```python
    def find_tiles_outline(self):
        outlines = []
        visited = set()

        for key in self.tilemap.tile_map:
            tile = self.tilemap.tile_map[key]
            x, y = tile.pos
            if (x, y) not in visited:
                outline = self.find_outline(visited, x, y)
                outlines.append(outline)

        return set().union(*outlines)
    
    def find_outline(self, visited: set, start_x, start_y):
        outline_tiles = set()
        stack = [(start_x, start_y)]

        while stack:
            x, y = stack.pop()
            if (x, y) not in visited:
                visited.add((x, y))
                
                if (tile:=self.tilemap.tile_map.get(f"{x};{y}")) and tile.type not in INVISIBLE_TILES:
                    neighbours = [(x+1, y), (x-1, y), (x, y+1), (x, y-1)]

                    valid_neighbours = [(nx, ny) for nx, ny in neighbours if (tile:=self.tilemap.tile_map.get(f"{nx};{ny}")) and tile.type not in INVISIBLE_TILES]
                    if len(valid_neighbours) != 4:
                        outline_tiles.add((x, y))

                    unvisited_neighbours = [(nx, ny) for nx, ny in valid_neighbours if (nx, ny) not in visited]
                    stack.extend(unvisited_neighbours)

        return outline_tiles
```

I slapped together a border, and added the existing offset to the tiles and we have a rough minimap system. I also plan to add icons or indicators (prolly just coloured squares) for players, entities etc.

https://github.com/theShim/super-schizo-man/assets/116192010/507714aa-c359-4616-80e1-164677a2fb30

```python
class Minimap:
     ...

    def __init__(self, game, tiles):
        super().__init__()
        self.game = game
        self.z = Z_LAYERS["in-game gui"]

        self.tiles = tiles
        self.map_size = vec(self.BORDER.get_size()) - vec(15, 15)

        self.border = self.BORDER.copy()
        self.border_rect = self.border.get_rect(topright=(WIDTH-3, 3))

    def update(self, screen, offset):
        map_ = pygame.Surface((WIDTH/TILE_SIZE, HEIGHT/TILE_SIZE), pygame.SRCALPHA)
        map_.fill((0, 0, 0))
        for tile in self.game.stage_loader.tilemap.render_tiles(offset):
            if tuple(tile.pos) in self.tiles:
                map_pos = (vec(tile.pos) - vec(offset) / TILE_SIZE)
                map_.set_at((math.floor(map_pos.x), math.floor(map_pos.y)), (92, 95, 112))
        map_ = pygame.transform.scale(map_, self.map_size)

        screen.blit(map_, map_.get_rect(topright=self.border_rect.topright))
        screen.blit(self.border, self.border_rect)
```

The next issue was the fact that the minimap is completely useless. Right now, it only shows tiles that are currently on screen which is only useful for my blind audience. To solve this, I need to figure out a way to scale the map up to show the surrounding area as well, with smaller pixels for each tile in the map itself. Hopefully, this will just be a case of making a bigger array and iterating through a larger area.

## 16/04/24
I added some functionality for this to several parts of the code. Firstly I added a "buffer" variable representing the number of extra tiles to add on each side of the screen in the map. Then I added this buffer thing to the tilemap's tile rendering generator.

```python
class Minimap(pygame.sprite.Sprite):
    ...
    
    def __init__(self, game, tiles):
        ...

        self.buffer = [16*1.25, 10*1.25] # the buffersize for the surrounding area beyond the current screen (in no. of tiles) (ratio=8:5)

    def update(self, screen, offset):
        map_ = pygame.Surface((WIDTH/TILE_SIZE + self.buffer[0], HEIGHT/TILE_SIZE + self.buffer[1]), pygame.SRCALPHA)
        map_.fill((0, 0, 0))
        for tile in self.game.stage_loader.tilemap.render_tiles(offset, self.buffer):
            if tuple(tile.pos) in self.tiles:
                map_pos = (vec(tile.pos) - vec(offset) / TILE_SIZE)
                map_.set_at((math.floor(map_pos.x + self.buffer[0]/2), math.floor(map_pos.y + self.buffer[1]/2)), (92, 95, 112))

        player_pos = (vec(self.game.player.hitbox.midtop) - vec(offset)) / TILE_SIZE
        player_pos = (math.floor(player_pos.x), math.floor(player_pos.y))
        map_.set_at((player_pos[0] + int(self.buffer[0]/2), player_pos[1]+int(self.buffer[1]/2)),   (189, 17, 17))
        map_.set_at((player_pos[0] + int(self.buffer[0]/2), player_pos[1]+int(self.buffer[1]/2)+1), (189, 17, 17))
        map_ = pygame.transform.scale(map_, self.map_size)

        screen.blit(map_, map_.get_rect(topright=self.border_rect.topright))
        screen.blit(self.border, self.border_rect)
```

```python
    def render_tiles(self, offset, buffer=[0, 0]):
        start_x = int(offset.x // (self.tile_size) - buffer[0])
        end_x = int((offset.x + self.game.screen.get_width()) // self.tile_size  + buffer[0]) + 1
        start_y = int(offset.y // (self.tile_size) - buffer[1])
        end_y = int((offset.y + self.game.screen.get_height()) // self.tile_size + buffer[1]) + 1

        for x in range(start_x, end_x):
            for y in range(start_y, end_y):
                loc = f"{x};{y}"
                if loc in self.tile_map:
                    tile: Tile = self.tile_map[loc]

                    if tile.type not in INVISIBLE_TILES or self.editor_flag == True:
                        yield tile
```

Once all that was done, I got this which I'm happy with for now. I'll need to figure out a smart way to display enemies and items/entities eventually but  this is enough for the meantime. The code can be found [here]().

https://github.com/theShim/super-schizo-man/assets/116192010/3e50c715-0d09-4384-bf72-17d736d7006a

***

# 10/04/24 | Bridges
Other than the water, there weren't many other very interactive tiles thus far in the game, so I decided the next task should be a physics simulated bridges. To do this, I immediately had 2 ideas:

1) Use verlet integration like my swaying vines but just as a long string connected by joints (in reality being planks).
2) Pseudo-simulate it, i.e. just don't bother with any physics and just offset the planks y values depending the player-position.

Verlet integration, while looking cool, tend to have a few drawbacks at least in my experience. It was somewhat inefficient at large scales with many points (without optimising it with something like numpy and numba) and very difficult to do collisions with especially with this task I'm using it for. The second was clearly the smarter, more efficient and rational decision that anyone would do. So here's how I did verlet integration.


The first step was getting the actual Bridge object in game, so I just made a custom Offgrid_Tile - similar to my Torch class - and shoved it into the level editor.

![image](https://github.com/theShim/super-schizo-man/assets/116192010/2cf80a86-9755-43d1-b91a-e434491b8ae4)

```python
class Bridge(pygame.sprite.Sprite):
    def __init__(self, pos, variant):
        super().__init__()
        self.type = "bridge"
        self.variant = variant
        self.z = Z_LAYERS["foreground offgrid"]

        self.pos = pos
        self.end_pos = None

    @property
    def dict(self):
        return {'type':self.type, "pos":self.pos, "end_pos":self.end_pos, "variant":self.variant}

    def update(self, screen, offset):
        #temporary showing joints
        pygame.draw.line(screen, (201, 201, 201), vec(self.pos) - offset + vec(5, 5), vec(self.end_pos) - offset + vec(5, 5), 1)
```

There was a small bug related to how tiles were rendered based off their self.pos, since most tiles only have one position. This meant the bridge wouldn't render if the first part of it wasn't on screen but an if statement quickly dealt with that.

```python
    def render_offgrid(self, offset):
        for tile in self.offgrid_tiles:
            if (offset.x - TILE_SIZE < tile.pos[0] < offset.x + WIDTH and
                offset.y - TILE_SIZE < tile.pos[1] < offset.y + HEIGHT):
                # tile.draw(screen, offset)
                yield tile
            elif tile.type == "bridge" and (offset.x - TILE_SIZE < tile.end_pos[0] < offset.x + WIDTH and
                                            offset.y - TILE_SIZE < tile.end_pos[1] < offset.y + HEIGHT):
                yield tile
```

Now for the fun stuff. I imported by old verlet module and took apart my cloth simulation code.

There were a FEW bugs though.

https://github.com/theShim/super-schizo-man/assets/116192010/a26313f2-e89d-4500-bdec-83f6e1fff6d7

https://github.com/theShim/super-schizo-man/assets/116192010/1585e158-dac2-4084-8c1f-af76ca2d1929

```python
class Bridge(pygame.sprite.Sprite):
    def __init__(self, pos, variant, end_pos):
        super().__init__()
        self.type = "bridge"
        self.variant = variant
        self.z = Z_LAYERS["foreground offgrid"]

        self.pos = [pos[0] + 5, pos[1] + 5]
        self.end_pos = [end_pos[0] + 5, end_pos[1] + 5]

        self.points = np.linspace(self.pos, self.end_pos, 12)
        self.old_points = self.points.copy()
        self.pinned = [0, len(self.points)-1]
        self.joints = [(i, i+1) for i in range(len(self.points)-1)]
        self.lengths = []
        for j in self.joints:
            p1 = self.points[j[0]].tolist()
            p2 = self.points[j[1]].tolist()
            length = math.sqrt((p2[0] - p1[0])**2 + (p2[1] - p1[1])**2) - 5
            self.lengths.append(length)

    @property
    def dict(self):
        return {'type':self.type, "pos":self.pos, "end_pos":self.end_pos, "variant":self.variant}
    
    def move(self):
        temp = self.points.copy()

        delta = (self.points - self.old_points)
        delta[:, 1] += GRAV / 4
        immovable_mask = np.zeros_like(self.points, dtype=bool)
        immovable_mask[self.pinned] = True
        delta[immovable_mask] = 0

        self.points += delta
        self.old_points = temp

    def constrain(self):
        for joint, length in zip(self.joints, self.lengths):
            p1, p2 = self.points[joint[0]], self.points[joint[1]]
            diff = p1 - p2
            dist = math.sqrt((p2[0] - p1[0])**2 + (p2[1] - p1[1])**2)

            try:
                update = 0.5 * diff * (length - dist) / dist
                update[np.isnan(update)] = 0  
            except ZeroDivisionError:
                update = np.zeros_like(diff)

            if not (joint[0] in self.pinned or joint[1] in self.pinned):
                self.points[joint[0]] += update
                self.points[joint[1]] -= update
            elif joint[0] not in self.pinned and joint[1] in self.pinned:
                self.points[joint[0]] += 2 * update
            elif joint[0] in self.pinned and joint[1] not in self.pinned:
                self.points[joint[1]] -= 2 * update

    def update(self, screen, offset):
        self.move()
        self.constrain()

        for j in self.joints:
            p1 = self.points[j[0]].tolist()
            p2 = self.points[j[1]].tolist()
            pygame.draw.line(screen, (201, 201, 201), vec(p1) - offset, vec(p2) - offset, 1)

        #temporarily showing joints
        # for p in self.points:
        #     pygame.draw.circle(screen, (255, 255, 255), vec(p.tolist()) - offset, 5)
```

## 14/04/24
After a bit of a break, I finally got the initial skeleton working.

![image](https://github.com/theShim/super-schizo-man/assets/116192010/0ff4675d-6c50-466e-9099-110f4febd40d)

Then using some geometry I inflated the line segments. This probably won't be the final design for it, but as a rough base this will be enough.

![image](https://github.com/theShim/super-schizo-man/assets/116192010/9341e1da-bfd7-4e37-90e3-ccfbdc0c1979)

![image](https://github.com/theShim/super-schizo-man/assets/116192010/3cd43700-e3b1-4acf-bebd-14243b77d818)

```python
    def draw_segment(self, screen, offset, joint):
        a = vec(self.points[joint[0]].tolist())
        b = vec(self.points[joint[1]].tolist())
        p1 = a.lerp(b, 0.1)
        p2 = b.lerp(a, 0.1)

        delta_y = p2[1] - p1[1]
        delta_x = p2[0] - p1[0]
        angle = math.atan2(delta_y, delta_x)

        cos = math.cos
        sin = math.sin
        points = [
            p1 + vec(cos(angle-90), sin(angle-90)) * 5 - offset,
            p1 + vec(cos(angle+90), sin(angle+90)) * 5 - offset,
            p2 + vec(cos(angle+90), sin(angle+90)) * 5 - offset,
            p2 + vec(cos(angle-90), sin(angle-90)) * 5 - offset,
        ]

        pygame.draw.polygon(screen, (154, 57, 28), points)
        pygame.draw.polygon(screen, (125, 38, 12), points, 1)
```

## 16/04/24

Couple bugs later and I got collisions working. It was a pretty scuffed algorithm and not really optimised at all but works so eh. Problem for future me.

![16 04 2024_16 36 28_REC](https://github.com/theShim/super-schizo-man/assets/116192010/b741b647-916f-4d18-b6c6-5fbeb50b3952)

https://github.com/theShim/super-schizo-man/assets/116192010/c4442288-cb12-4d76-a0cf-6ebc3515ce53

```python
    def player_collisions(self, joint, player):
        p1 = vec(self.points[joint[0]].tolist())
        p2 = vec(self.points[joint[1]].tolist())
        rect: pygame.Rect = player.hitbox

        if pygame.Rect(p1.x, p1.y, p2.x - p1.x, p2.y - p1.y).colliderect(rect):
            player.rect.bottom = p2.y - 3
            player.vel.y = 0 #reset y velocity
            player.jumps = 2 #reset jumps
            player.landed = True
            self.touching = True
            self.points[joint[0]] += 1 if self.points[joint[0]] not in self.points[self.pinned] else 0 
            self.points[joint[1]] += 1 if self.points[joint[1]] not in self.points[self.pinned] else 0  
            return True
        
        self.touching = False
        return False
```

The rest from now on is just design wise. I was considering making the sprite art for it but realised it would be difficult to rotate them all into position especially with the wacky movement verlet tends to have.

I added a arm-holding string thingy and some connections to it for now. I changed up the planks as well.

![16 04 2024_18 09 41_REC](https://github.com/theShim/super-schizo-man/assets/116192010/ed9e0e63-540b-497c-ada3-882bd81658fb)

![image](https://github.com/theShim/super-schizo-man/assets/116192010/242c01fa-81df-4e46-bde4-f6137dbdc91f)

I might use actual sprites and rotate them at some point but that might get messy, and I think this looks fine as is.

***

# 28/04/24 | New Sky Background

For this one, I wanted to make another parallax-scrolling background, similar to one of my old foresty backgrounds that can still be found in the scripts/world_loading/backgrounds.py file. The basic premise of parallax scrolling is having multiple elements on screen moving at different rates, proportionally to the player's movement.

For example, I have this background I found off itch.io by @tokenslol:

![test](https://github.com/theShim/super-schizo-man/assets/116192010/49ff6ca9-cb40-466c-bc1a-97d9b6befde6)

This can be split into several layers, blitted on top of each other at different "speeds" depending on how close to the screen it is.

![bg-0](https://github.com/theShim/super-schizo-man/assets/116192010/c2449529-6cbd-45a7-bd2b-8ee64f028ec8)
![bg-1](https://github.com/theShim/super-schizo-man/assets/116192010/69296259-445e-4115-8d86-b3bd995a1418)
![bg-2](https://github.com/theShim/super-schizo-man/assets/116192010/c675d2ac-1f75-432b-971f-f986c7a98a7e)
![bg-3](https://github.com/theShim/super-schizo-man/assets/116192010/06aa2a05-797b-44c4-a934-2d121ff4f3cf)
![bg-4](https://github.com/theShim/super-schizo-man/assets/116192010/e784e7f3-1a5e-4605-9abc-884f9e741f99)

```python
        bg = pygame.Surface((WIDTH*2, HEIGHT*2))
        bg.fill((144, 202, 183))

        speed = 0
        x = 0
        for spr in Sky_Background.SPRITES[:5]:
            bg.blit(spr, (int(offsetx - WIDTH) * (x*speed) - 100, -spr.get_height()/2.5))
            speed -= 0.005
            x += 1
            
        Sky_Background.CACHED_BACKGROUNDS[offsetx] = bg
```

This can be time-intensive, so as with most things, caching can provide a quick access to previously made backgrounds depending on the offset. I just have a dictionary storing this but the LRUCache from the cachetools package is definitely an option, although I have little experience with it.

Following the background itself, it still felt a bit empty so I decided to add some clouds.

![cloud-0](https://github.com/theShim/super-schizo-man/assets/116192010/9d65efa9-71f5-4381-acdb-3d6ed2717d27)
![cloud-1](https://github.com/theShim/super-schizo-man/assets/116192010/fbd689f2-31d1-4a50-8b3b-f08ea42882aa)
![cloud-2](https://github.com/theShim/super-schizo-man/assets/116192010/e6d0e513-6b1f-43fc-924e-b41f2017bfa9)
![cloud-3](https://github.com/theShim/super-schizo-man/assets/116192010/33a5df5e-2e17-459c-a1b7-966236fba5a4)

I couldn't really be bothered to make them their own class, and it might even be inefficient so I decided to just stick with a list containing the information of each cloud, and updating them accordingly each timestep.

```python
        self.clouds = []
        for i in range(10):
            if i % 3 == 0: continue
            z = random.uniform(5, 8)
            x = random.uniform(0, WIDTH)
            y = (((i/10)*HEIGHT + random.uniform(-1, 1) * 20))
            self.clouds += [{"z":int(z), "pos":[x, y], "speed":(z-4)/2}]
        self.clouds = sorted(self.clouds, key=lambda c: c["z"]) #allows blitting from back to front for depth

    def update(self):
        ...

        for cloud in self.clouds:
            self.screen.blit((spr:=self.SPRITES[int(cloud["z"])]), cloud["pos"])
            cloud["pos"][0] -= cloud["speed"]
            
            if cloud["pos"][0] + spr.get_width() < 0:
                cloud["pos"][0] = WIDTH
```

https://github.com/theShim/super-schizo-man/assets/116192010/02ed1893-4bbd-429e-b607-d13d5d6bdee4

I'll probably work on more art related things soon such as more tile sets, which should allow me to do more world-building and make actual story related stuff.

***

# 04/05/24 | Grabbable Vines

***

# 24/05/24 | Explosions and VFX

Decided to do some graphics based stuff for a bit, so here's an explosion effect.

![pixil-gif-drawing](https://github.com/theShim/super-schizo-man/assets/116192010/3a0452b9-2ae7-4fb8-a082-2712a3f7384a)

I worked with a couple different palettes as well, these being some of my favourite probably.

![pixil-gif-drawing (2)](https://github.com/theShim/super-schizo-man/assets/116192010/66b4f47f-85f6-4d91-a17b-a32d34ab5cf4)

# 17/06/24 | States and Stages

A bit of a boring devlog, but nonetheless an important one. The current stage loading setup is pretty crap, and isn't robust at all for the long term. So as an alternative the next task will be to make a finite state machine to handle the current state.

The basic premise is as follows:

![image](https://github.com/theShim/super-schizo-man/assets/116192010/9b38e5b0-1ad6-4049-bded-2a5fd3c16bfe)

```python
class State_Loader:
    def __init__(self, game):
        self.game = game
        self.states: list[State] = []

        self.last_state = None

        #############################################################################
    
    @property
    def current_state(self):
        return self.states[-1]

    @property
    def tilemap(self) -> Tilemap:
        if (t := self.current_state.tilemap): return t
        else:
            for i in range(len(self.states)-2, -1, -1):
                if (t := self.states[i].tilemap): 
                    break
            else:
                t = "No Tilemap".lower()
            return t

    @property
    def player_spawn_pos(self):
        return self.tilemap.get_player_spawn_pos()

        #############################################################################

    def add_state(self, state):
        self.states.append(state)

    def pop_state(self):
        self.last_state = self.states.pop(-1)

        #############################################################################

    def update(self):
        self.states[-1].update()


class State:
    def __init__(self, game, prev=None, tilemap=None):
        self.game = game
        self.prev_state = prev
        self.tilemap = tilemap
        self.screen = pygame.display.get_surface()

    def update(self): #custom for each state
        self.render(self.game.player)

    def render(self, player):
        items = pygame.sprite.Group()
        for spr in sorted(
                (
                    [player] + 
                    [t for t in self.tilemap.render_offgrid(self.game.offset)] +
                    [t for t in self.tilemap.render_tiles(  self.game.offset)] +
                    [t for t in self.tilemap.nature_manager.render_tiles(self.game.offset)] +
                    self.particle_manager.sprites() +
                    self.game.entities.sprites() +
                    [self.minimap]
                ), 
                key=lambda spr:spr.z
            ):

            if isinstance(spr, (Player, Butterfly, Torch)): #emit particles
                spr.update(self.screen, self.game.offset, self.particle_manager)
            elif isinstance(spr, Rain_Particle): #collide with tiles
                spr.update(self.screen, self.game.offset, self.tilemap.render_tiles(self.game.offset))
            elif isinstance(spr, Item): #items
                spr.update(self.screen, self.game.offset)
                items.add(spr)
            else: #everything else
                spr.update(self.screen, self.game.offset)

        [item.player_collisions(self.screen, self.game.offset) for item in items]
        items.empty()
```

This was fine, but the main problem was actually integrating it into the old code. I had some difficulties in terms of organising the states as well and kept runing into circular import errors.

The woes of coding truly are a great sight. Honestly I have no idea what's happening.
![image](https://github.com/theShim/super-schizo-man/assets/116192010/d325f00f-f21b-4f83-905f-1d7e1401676b)

Ended up getting it fixed though. Sorta. Note to self: fixed that damn flying wheat already.
![image](https://github.com/theShim/super-schizo-man/assets/116192010/d999eff1-e7aa-4923-a6da-502f57d125ed)

I've organised my states like so, which allows me to section the states of different worlds together.

![image](https://github.com/theShim/super-schizo-man/assets/116192010/b0f049dc-53f2-494e-b78f-648985d0f03e)

e.g. 

```python
class Grass_1_1(State):
    def __init__(self, game, prev):
        super().__init__(game, prev, "grass_1-1")
        self.name = "grass_1-1"
        self.tilemap.load("data/stage_data/1-Grass/area_1.json")
        self.bg = Sky_Background(self.game)

class Grass_1_2(State):
    ...

```
