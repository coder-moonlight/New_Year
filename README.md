# New_Year

"""Happy New Year 2027, wide screen  (keys: 1 = fireworks, 2 = wish path)
Install: pip install pygame numpy     Run: python happy_new_year_2027_final.py     (F = full screen)"""
import numpy as np
import pygame

W, H, FPS, LOOP = 1100, 650, 30, 22.0
CENTER = np.array([W / 2, 230.0])
WHITE, GOLD, SILVER = (255, 240, 210), (255, 180, 70), (200, 215, 255)
rng = np.random.default_rng()


class Sky:
    def __init__(self):
        self.data = np.zeros((0, 10), np.float32)  # x y vx vy r g b age life gravity
        self.light = np.zeros((W, H, 3), np.float32)

    def add(self, pos, vel, color, life, gravity=40, delay=0.0):
        n = len(vel)
        new = np.zeros((n, 10), np.float32)
        new[:, 0:2], new[:, 2:4], new[:, 4:7] = pos, vel, color
        new[:, 7] = -delay
        new[:, 8] = life * rng.uniform(0.7, 1.2, n)
        new[:, 9] = gravity
        self.data = np.vstack([self.data, new])

    def sphere(self, pos, n, radius, color, life, gravity=30):
        """A 3D ball of stars seen from the front."""
        v = rng.normal(size=(n, 3))
        v /= np.linalg.norm(v, axis=1)[:, None]
        v = v[:, :2] * radius * 1.8 * rng.uniform(0.75, 1.05, (n, 1))
        self.add(pos, v, color, life, gravity)

    def update(self, dt):
        d = self.data
        d[:, 7] += dt
        live = d[:, 7] > 0
        d[live, 0:2] += d[live, 2:4] * dt
        d[live, 2:4] *= 0.945            # air drag
        d[live, 3] += d[live, 9] * dt    # gravity
        self.data = d = d[d[:, 7] < d[:, 8]]
        self.light *= 0.78               # fading trails
        p = d[d[:, 7] > 0]
        x, y = p[:, 0].astype(int), p[:, 1].astype(int)
        ok = (x >= 0) & (x < W - 1) & (y >= 0) & (y < H - 1)
        p, x, y = p[ok], x[ok], y[ok]
        fade = np.clip(1.3 * (1 - p[:, 7] / p[:, 8]), 0, 1)
        twinkle = rng.uniform(0.35, 1.0, len(p))
        col = p[:, 4:7] * (fade * twinkle)[:, None]
        for dx, dy, k in ((0, 0, 1.0), (1, 0, 0.45), (0, 1, 0.45)):
            np.add.at(self.light, (x + dx, y + dy), col * k)


def text_points(lines, size):
    """Pixel positions of the words, so sparks can draw them."""
    font = pygame.font.Font(None, size)
    pts = []
    for i, line in enumerate(lines):
        img = font.render(line, False, (255, 255, 255), (0, 0, 0))
        xy = np.argwhere(pygame.surfarray.array3d(img)[:, :, 0] > 128)[::4]
        pts.append(xy + [(W - img.get_width()) // 2, 120 + i * size * 0.85])
    return np.vstack(pts).astype(np.float32)


def rocket(sky, t):
    y = 530 - 300 * min(t / 2.0, 1) ** 0.7
    pos = np.array([W / 2 + 3 * np.sin(t * 9), y])
    sky.add(pos, rng.normal(0, 7, (14, 2)), WHITE, 0.4)


def launch_events(sky, words):
    colors = [(90, 255, 130), (255, 70, 90), (90, 150, 255), (210, 90, 255), (60, 230, 230)]

    def satellites():
        for i in range(14):
            pos = CENTER + rng.uniform((-330, -130), (330, 130))
            sky.sphere(pos, 260, rng.uniform(30, 65), colors[i % 5] if i % 3 else WHITE, 1.6)

    def golden_bloom():
        sky.sphere(CENTER, 5000, 250, GOLD, 3.2, 25)
        sky.sphere(CENTER, 2000, 160, WHITE, 2.2, 25)

    def golden_rain():
        n = 1600
        pos = CENTER + rng.uniform([-470, -130], [470, 60], (n, 2))
        vel = rng.uniform([-4, 40], [4, 110], (n, 2))
        sky.add(pos, vel, GOLD, 3.0, 90, rng.uniform(0, 1.2, n))

    def wish():
        n = len(words)
        sky.add(words, rng.normal(0, 1.5, (n, 2)), GOLD, 4.2, 1.5, rng.uniform(0, 0.8, n))
        for x in (120, W - 120):
            sky.sphere(np.array([x, 180]), 500, 90, SILVER, 2.0)

    finale = [(13.0 + i * 0.4, lambda: cracker(sky)) for i in range(20)]
    return [(2.0, lambda: sky.sphere(CENTER, 1800, 150, WHITE, 2.4)),
            (3.4, satellites), (5.0, golden_bloom), (7.4, golden_rain), (11.0, wish)] + finale


def cracker(sky, low=80, high=390):
    """One colourful firecracker at a random spot."""
    colors = [(90, 255, 130), (255, 70, 90), (90, 150, 255), (210, 90, 255), GOLD, WHITE]
    pos = rng.uniform((60, low), (W - 60, high))
    sky.sphere(pos, 600, rng.uniform(60, 110), colors[rng.integers(len(colors))], 1.8)


def halo_dot(s, x, y, radius, color, strength=60):
    """A soft round glow."""
    g = pygame.Surface((radius * 2, radius * 2), pygame.SRCALPHA)
    for k in range(8, 0, -1):
        pygame.draw.circle(g, (*color, strength // k), (radius, radius), radius * k / 8)
    s.blit(g, (x - radius, y - radius))


def make_garden():
    s = pygame.Surface((W, H), pygame.SRCALPHA)
    for base, height, color in ((470, 70, (28, 36, 78)), (500, 45, (18, 26, 58))):
        xs = np.arange(0, W + 1, 6)                       # misty mountains
        ys = base - height * np.abs(np.sin(xs / 83 + base) + 0.4 * np.sin(xs / 31)) / 1.4
        pygame.draw.polygon(s, color, [(0, 530), *zip(xs, ys), (W, 530)])
    pygame.draw.ellipse(s, (8, 16, 34), (-80, 500, W + 160, 70))

    def branch(x, y, angle, length, depth):               # cherry blossom tree
        end = (x + np.cos(angle) * length, y + np.sin(angle) * length)
        pygame.draw.line(s, (150, 100, 115), (x, y), end, depth * 3)
        if depth <= 2:
            for dx, dy in rng.normal(0, 11, (16, 2)):
                color = [(255, 170, 210), (230, 140, 220), (255, 220, 240)][rng.integers(3)]
                pygame.draw.circle(s, color, (end[0] + dx, end[1] + dy), rng.uniform(1.5, 3))
        if depth > 1:
            for turn in (-0.55, 0.45):
                branch(*end, angle + turn + rng.uniform(-0.15, 0.15), length * 0.76, depth - 1)

    branch(W - 45, 520, -1.75, 82, 6)
    for _ in range(180):                                   # glowing flowers
        x, y = int(rng.integers(0, W)), int(rng.integers(498, 528))
        color = [(90, 200, 255), (170, 130, 255), (120, 255, 220)][rng.integers(3)]
        pygame.draw.line(s, (20, 70, 70), (x, y), (x, 530), 1)
        halo_dot(s, x, y, 9, color, 110)
        pygame.draw.circle(s, (235, 250, 255), (x, y), 1.5)
    return s


def draw_moon(screen, t):
    x, y = 100, 90
    halo_dot(screen, x, y, 70, (170, 190, 255), 70)
    pygame.draw.circle(screen, (250, 244, 220), (x, y), 27)
    for dx, dy, r in ((-9, -6, 6), (8, 7, 8), (6, -12, 3)):
        pygame.draw.circle(screen, (226, 220, 200), (x + dx, y + dy), r)


def draw_night_life(screen, t):
    for i in range(14):                                   # moon on the water
        y = 536 + i * 8
        half = 20 - i + 4 * np.sin(t * 3 + i)
        x = 100 + np.sin(t * 2 + i * 1.7) * 4
        pygame.draw.line(screen, (190, 190, 180), (x - half, y), (x + half, y), 2)
    for x, y in ((250, 580), (560, 615), (880, 570)):     # floating lotuses
        y += np.sin(t * 1.5 + x) * 2
        halo_dot(screen, x, y - 6, 30, (255, 140, 200), 90)
        pygame.draw.ellipse(screen, (25, 90, 80), (x - 22, y - 3, 44, 10))
        for dx, h in ((-12, 10), (12, 10), (-6, 15), (6, 15), (0, 19)):
            pygame.draw.polygon(screen, (255, 170 + h * 3, 225),
                                [(x, y), (x + dx - 5, y - h * 0.6), (x + dx, y - h),
                                 (x + dx + 5, y - h * 0.6)])
    for i in range(30):                                   # fireflies
        x = (i * 97 + 25 * np.sin(t * 0.7 + i)) % W
        y = 410 + (i * 53) % 130 + 14 * np.sin(t + i * 2)
        halo_dot(screen, x, y, 8, (220, 255, 120), int(90 + 80 * np.sin(t * 3 + i)))


def draw_river(screen, t):
    """Mirror everything above y=720, with moving ripples."""
    top = screen.subsurface((0, 370, W, 160)).copy()
    mirror = pygame.transform.flip(top, False, True)
    pygame.draw.rect(screen, (8, 18, 40), (0, 530, W, H - 530))
    mirror.set_alpha(150)
    for y in range(0, H - 530, 3):
        shift = int(np.sin(y * 0.25 + t * 4) * (1 + y / 30))
        screen.blit(mirror, (shift, 530 + y), (0, y, W, 2))


WISHES = ["Joy and happiness", "Good health and strength", "Success in all you do",
          "Love and true friends", "Peace and dreams come true"]


LAMPS = (565, 470, 395, 340, 305)
TEXT = "joyhopelovepeacedreamshinegracelightwonderblessingsmagic"
ART = {}


def path_x(y):
    return W / 2 + np.sin((y - 250) / 70) * (y - 250) * 0.3


def serif(size, italic=False):
    return pygame.font.SysFont("georgia,dejavuserif", size, italic=italic)


def word_sheet():
    """The whole screen packed with words, small far away and larger nearby."""
    sheet = pygame.Surface((W, H))
    y, i = 0.0, 0
    while y < H:
        size = int(8 + 11 * max(y - 250, 0) / 400)
        line = (TEXT * 20)[i % len(TEXT):]
        sheet.blit(serif(size).render(line[:600], True, (255, 255, 255)), (-(i % 9), int(y)))
        y += size * 0.78
        i += 13
    return sheet


def path_shape(color):
    """The path's outline, from the far bank to your feet."""
    p = pygame.Surface((W, H))
    for y in range(275, H):
        half = 3 + (y - 275) * 0.55
        pygame.draw.line(p, color, (path_x(y) - half, y), (path_x(y) + half, y))
    return p


def painting(stars):
    """Light on the path: bright centre, soft edges."""
    p = pygame.Surface((W, H))
    for y in range(275, H):
        half = 3 + (y - 275) * 0.55
        for k in range(10, 0, -1):
            v = 1 - k / 12
            color = (int(70 + 185 * v), int(60 + 160 * v), int(85 + 60 * v))
            w = half * k / 10
            pygame.draw.line(p, color, (path_x(y) - w, y), (path_x(y) + w, y))
    return p


def same_world(screen, t, garden, stars):
    """The first scene's sky, moon, mountains, blossom tree and river."""
    for y in range(0, 280, 4):
        k = y / 280
        screen.fill((int(3 + 22 * k), int(4 + 18 * k), int(16 + 46 * k)), (0, y, W, 4))
    for x, y in stars:
        screen.set_at((int(x), int(y)), (220, 220, 255))
    screen.blit(garden, (0, -250))
    mirror = pygame.transform.flip(screen.subsurface((0, 0, W, 280)).copy(), False, True)
    screen.fill((8, 18, 40), (0, 280, W, H - 280))
    mirror.set_alpha(120)
    for y in range(0, 280, 3):
        shift = int(np.sin(y * 0.2 + t * 3) * (1 + y / 40))
        screen.blit(mirror, (shift, 280 + y), (0, y, W, 2))
    draw_moon(screen, t)
    for i in range(12):                                    # moon on the water
        half = 20 - i + 4 * np.sin(t * 3 + i)
        pygame.draw.line(screen, (170, 170, 165), (100 - half, 300 + i * 11), (100 + half, 300 + i * 11), 2)
    for x, y in ((170, 520), (930, 470), (880, 600)):      # lotuses
        halo_dot(screen, x, y, 26, (255, 140, 200), 110)
        pygame.draw.ellipse(screen, (25, 90, 80), (x - 20, y - 2, 40, 9))
        pygame.draw.polygon(screen, (255, 200, 225), [(x - 14, y - 4), (x - 5, y - 6), (x, y - 17),
                                                      (x + 5, y - 6), (x + 14, y - 4), (x, y + 2)])
    for i in range(24):                                    # fireflies
        x = (i * 97 + 25 * np.sin(t * 0.7 + i)) % W
        y = 220 + (i * 53) % 330 + 14 * np.sin(t + i * 2)
        halo_dot(screen, x, y, 8, (220, 255, 120), int(90 + 80 * np.sin(t * 3 + i)))


def lamp_art(on):
    """An ornate lantern post, drawn large and scaled down for smooth edges."""
    g = pygame.Surface((200, 500), pygame.SRCALPHA)
    metal, edge = (34, 28, 34), (196, 160, 96)
    pygame.draw.polygon(g, metal, [(55, 500), (68, 462), (92, 462), (105, 500)])
    pygame.draw.rect(g, metal, (73, 90, 14, 375))
    pygame.draw.line(g, edge, (84, 95), (84, 460), 3)
    for y in (460, 380, 130):
        pygame.draw.ellipse(g, edge, (66, y, 28, 10))
    pygame.draw.arc(g, edge, (78, 45, 66, 90), 0, np.pi, 7)         # curved arm
    pygame.draw.arc(g, edge, (86, 96, 34, 34), 1.6, 6.0, 4)          # scroll
    pygame.draw.line(g, edge, (142, 88), (142, 112), 4)
    pygame.draw.circle(g, edge, (80, 82), 9)
    glass = (255, 214, 130) if on else (66, 70, 96)
    body = [(112, 135), (172, 135), (160, 215), (124, 215)]
    pygame.draw.polygon(g, glass, body)
    if on:
        pygame.draw.ellipse(g, (255, 248, 215), (131, 150, 22, 48))
    pygame.draw.polygon(g, edge, body, 4)
    pygame.draw.line(g, edge, (142, 135), (142, 215), 2)
    pygame.draw.polygon(g, metal, [(102, 137), (142, 108), (182, 137)])
    pygame.draw.lines(g, edge, True, [(102, 137), (142, 108), (182, 137)], 4)
    pygame.draw.polygon(g, edge, [(126, 215), (158, 215), (142, 238)])
    return g


def draw_lamp(screen, x, y, height, on, flip):
    w, h = int(height * 0.4), int(height)
    img = pygame.transform.smoothscale(lamp_art(on), (w, h))
    img = pygame.transform.flip(img, flip, False)
    left = x - int(w * (0.6 if flip else 0.4))
    if on:
        lx = left + int(w * (0.29 if flip else 0.71))
        halo_dot(screen, lx, int(y - h * 0.65), int(h * 0.45), (255, 185, 90), 150)
        pool = pygame.Surface((w * 2, max(h // 6, 4)), pygame.SRCALPHA)
        pygame.draw.ellipse(pool, (255, 195, 100, 55), pool.get_rect())
        screen.blit(pool, (x - w, y - h // 12))
    screen.blit(img, (left, int(y - h)))


def smooth(points, n=8):
    """Turn a few corner points into one soft, curved outline."""
    out, m = [], len(points)
    for i in range(m):
        p0, p1, p2, p3 = (np.array(points[(i + k - 1) % m], float) for k in range(4))
        for u in np.linspace(0, 1, n, endpoint=False):
            out.append(0.5 * (2 * p1 + (p2 - p0) * u + (2 * p0 - 5 * p1 + 4 * p2 - p3) * u * u
                              + (3 * p1 - p0 - 3 * p2 + p3) * u ** 3))
    return out


def limb(g, pts, widths, color):
    """A tapered, rounded arm or leg."""
    for (p, q), (w1, w2) in zip(zip(pts, pts[1:]), zip(widths, widths[1:])):
        for u in np.linspace(0, 1, 22):
            pygame.draw.circle(g, color, (p[0] + (q[0] - p[0]) * u, p[1] + (q[1] - p[1]) * u),
                               (w1 + (w2 - w1) * u) / 2)


def draw_person(screen, x, y, t, walking):
    """A grown woman seen from behind, walking in a long coat."""
    g = pygame.Surface((300, 620), pygame.SRCALPHA)
    ph = t * 4.6 if walking else 0.0
    step, sway = np.sin(ph), np.sin(ph) * 5 if walking else 0.0
    wind = np.sin(t * 2.2) * 9
    for side in (-1, 1):                                   # legs and boots
        lift = max(step * side, 0) if walking else 0
        hip, knee = (150 + side * 17 + sway, 340), (150 + side * 20, 455 - lift * 18)
        ankle = (150 + side * 17, 565 - lift * 48)
        limb(g, [hip, knee, ankle], [38, 25, 15], (24, 20, 34))
        limb(g, [(ankle[0], ankle[1] - 34), (ankle[0], ankle[1] + 10)], [23, 20], (52, 30, 28))
    for side in (-1, 1):                                   # arms
        swing = -step * side if walking else 0
        hand = (150 + side * (66 + swing * 4), 330 - swing * 22)
        limb(g, [(150 + side * 45, 150), (150 + side * 61, 240), hand], [34, 24, 17], (104, 30, 54))
        pygame.draw.circle(g, (224, 170, 145), (hand[0], hand[1] + 11), 9)
    coat = [(132, 112), (100, 138), (103, 185), (118, 255), (100, 330), (78 + wind, 440),
            (150 + sway, 455), (222 + wind, 440), (200, 330), (182, 255), (197, 185),
            (200, 138), (168, 112)]
    outline = smooth(coat)
    pygame.draw.polygon(g, (128, 38, 64), outline)
    for dx, end in ((-22, -48), (0, 4), (24, 50)):          # folds in the cloth
        pygame.draw.aaline(g, (78, 20, 42), (150 + dx * 0.6, 270), (150 + end + wind, 442))
        pygame.draw.line(g, (92, 26, 50), (150 + dx * 0.6, 290), (150 + end + wind, 438), 5)
    pygame.draw.lines(g, (255, 190, 130), False, outline[8:44], 4)     # lamp light on edges
    pygame.draw.lines(g, (170, 190, 255), False, outline[-44:-8], 3)   # moonlight
    pygame.draw.line(g, (62, 16, 34), (119, 256), (181, 256), 11)      # belt
    limb(g, [(150, 118), (150, 92)], [25, 22], (224, 170, 145))
    pygame.draw.ellipse(g, (44, 26, 28), (116, 30, 68, 82))            # head
    scarf = smooth([(122, 108), (178, 108), (174, 132), (126, 132)], 5)
    pygame.draw.polygon(g, (236, 205, 170), scarf)
    tail = [(170, 122), (200 + wind, 150), (236 + wind * 2, 160 + wind), (228 + wind * 2, 184 + wind),
            (196 + wind, 168), (166, 136)]
    pygame.draw.polygon(g, (236, 205, 170), smooth(tail, 5))
    hair = smooth([(150, 32), (119, 50), (114, 95), (100 + wind, 160), (112 + wind * 2, 218),
                   (150 + wind * 1.6, 200), (188 + wind * 2, 214), (192 + wind, 150),
                   (186, 92), (181, 50)])
    pygame.draw.polygon(g, (48, 28, 30), hair)
    for k in range(-24, 30, 8):                             # strands
        pygame.draw.aalines(g, (118, 70, 56), False,
                            [(150 + k * 0.4, 42), (150 + k, 105), (150 + k * 1.3 + wind * 1.4, 195)])
    pygame.draw.arc(g, (255, 205, 150), (117, 31, 66, 80), 0.3, 1.9, 3)
    h = (y - 255) * 0.62 + 30
    shade = pygame.Surface((int(h * 0.6), max(int(h * 0.09), 3)), pygame.SRCALPHA)
    pygame.draw.ellipse(shade, (0, 0, 0, 120), shade.get_rect())
    screen.blit(shade, shade.get_rect(center=(int(x), int(y))))
    img = pygame.transform.smoothscale(g, (max(int(h * 0.5), 2), max(int(h * 1.03), 4)))
    bob = abs(np.cos(ph)) * h * 0.012 if walking else 0
    screen.blit(img, (int(x - h * 0.25), int(y - h * 0.97 - bob)))


def magic_air(screen, t):
    """Aurora ribbons, a shooting star, sky lanterns and falling petals."""
    veil = pygame.Surface((W, H))
    for band, color in enumerate(((20, 90, 80), (60, 40, 110), (100, 30, 80))):
        for x in range(0, W, 7):
            y = 95 + band * 32 + 34 * np.sin(x / 150 + t * 0.5 + band * 2)
            length = 45 + 30 * np.sin(x / 47 + t + band)
            for k in range(6):
                fade = (6 - k) / 12
                pygame.draw.rect(veil, [int(c * fade) for c in color],
                                 (x, y - k * length / 6, 7, length / 6 + 1))
    soft = pygame.transform.smoothscale(veil, (W // 10, H // 10))
    screen.blit(pygame.transform.smoothscale(soft, (W, H)), (0, 0), special_flags=pygame.BLEND_ADD)
    p = (t % 7) / 1.2
    if p < 1:
        sx, sy = 780 - 420 * p, 30 + 130 * p
        pygame.draw.aaline(screen, (255, 250, 230), (sx, sy), (sx + 70, sy - 22))
        halo_dot(screen, int(sx), int(sy), 9, (255, 250, 230), 220)
    for i in range(9):
        x = (i * 137 + 40) % W + 14 * np.sin(t * 0.6 + i)
        y = 250 - (t * (7 + i % 4 * 3) + i * 61) % 270
        r = 4 + i % 3 * 2
        halo_dot(screen, int(x), int(y), r * 4, (255, 160, 80), 120)
        pygame.draw.ellipse(screen, (255, 200, 120), (x - r, y - r * 1.3, r * 2, r * 2.6))
    for i in range(60):
        y = (i * 71 + t * (22 + i % 5 * 9)) % H
        x = (i * 193 - t * 18 + 30 * np.sin(t * 1.4 + i)) % W
        size = 3 + i % 4
        pygame.draw.ellipse(screen, ((255, 175, 205), (255, 215, 230))[i % 2],
                            (x, y, size * (0.5 + abs(np.sin(t * 2 + i))), size * 0.7))


def draw_path(screen, t, garden, stars):
    if not ART:
        ART["words"], ART["paint"] = word_sheet(), painting(stars)
    light = ART["paint"].copy()
    for k in range(5):                              # ripples of light walking towards you
        d = (t * 0.12 + k / 5) % 1
        y = int(255 + 395 * d * d)
        halo_dot(light, int(path_x(y)), y, int(15 + 130 * d), (255, 225, 170), 70)
    lit = min(int(t // 2.5) + 1, 5)
    for i, y in enumerate(LAMPS):
        x = path_x(y) + (-1 if i % 2 == 0 else 1) * ((y - 255) * 0.55 + 30)
        x, size = int(min(max(x, 35), W - 35)), (y - 255) / 310
        if i < lit:
            pulse = 1 + 0.06 * np.sin(t * 3 + i)
            halo_dot(light, x, int(y - 40 * size), int((30 + 80 * size) * pulse),
                     (255, 190, 100), 200)
    light.blit(path_shape((255, 255, 255)), (0, 0), special_flags=pygame.BLEND_MULT)
    words = ART["words"].copy()
    words.blit(light, (0, 0), special_flags=pygame.BLEND_MULT)
    same_world(screen, t, garden, stars)
    screen.blit(path_shape((110, 110, 110)), (0, 0), special_flags=pygame.BLEND_SUB)
    screen.blit(words, (0, 0), special_flags=pygame.BLEND_ADD)
    light.fill((70, 70, 70), special_flags=pygame.BLEND_MULT)
    screen.blit(light, (0, 0), special_flags=pygame.BLEND_ADD)

    magic_air(screen, t)
    walk_y = float(np.interp(t, [0, 2.5, 5, 7.5, 10, 13], [600, 505, 430, 370, 325, 300]))
    things = [(y, i) for i, y in enumerate(LAMPS)] + [(walk_y, -1)]
    for y, i in sorted(things):                     # far things first
        if i < 0:
            draw_person(screen, path_x(y) + 8 * (y - 255) / 310, y, t, t < 13)
            continue
        side = -1 if i % 2 == 0 else 1
        x = path_x(y) + side * ((y - 255) * 0.55 + 30)
        draw_lamp(screen, int(min(max(x, 45), W - 45)), y, 40 + 210 * (y - 255) / 310,
                  i < lit, side > 0)

    title = serif(27, True).render("This new year brings you", True, (240, 232, 215))
    OVERLAY.append((title, title.get_rect(center=(W / 2, 35))))
    for i in range(lit):
        text = serif(21, True).render(WISHES[i], True, (255, 218, 150))
        text.set_alpha(int(255 * min((t - i * 2.5) / 1.5, 1)))
        OVERLAY.append((text, text.get_rect(center=(W / 2, 78 + i * 29))))


OVERLAY = []          # wishes, drawn on top of the scene


def draw_wishes(screen):
    for img, rect in OVERLAY:
        screen.blit(img, rect)
    OVERLAY.clear()


def scene_one(screen, garden, stars, total):
    """The moonlit river, without fireworks."""
    for y in range(0, 530, 8):
        k = y / 530
        screen.fill((int(3 + 22 * k), int(4 + 18 * k), int(16 + 46 * k)), (0, y, W, 8))
    for x, y in stars:
        screen.set_at((int(x), int(y)), (220, 220, 255))
    draw_moon(screen, total)
    screen.blit(garden, (0, 0))
    draw_river(screen, total)
    draw_night_life(screen, total)


class Swirl:
    """Pixel blocks circle down from the sky and settle into a picture."""
    CELL, TIME = 5, 3.8

    def __init__(self, target, source=None):
        c = self.CELL
        x, y = np.meshgrid(np.arange(0, W, c), np.arange(0, H, c), indexing="ij")
        self.end = np.stack([x.ravel(), y.ravel()], 1).astype(np.float32)
        n = len(self.end)
        self.new = pygame.surfarray.array3d(target)[::c, ::c].reshape(n, 3).astype(np.float32)
        self.angle = rng.uniform(0, 2 * np.pi, n)
        self.radius = rng.normal(190, 28, n)
        self.delay = 0.9 * (1 - self.end[:, 1] / H) + rng.uniform(0, 0.3, n)
        self.target, self.t = target, 0.0
        if source is None:                      # first time: everything starts above
            self.old = self.new
            self.start = np.stack([W / 2 + self.radius * np.cos(self.angle),
                                   -260 + self.radius * np.sin(self.angle)], 1)
        else:                                   # the old scene becomes the new one
            self.old = pygame.surfarray.array3d(source)[::c, ::c].reshape(n, 3).astype(np.float32)
            self.start = self.end

    def draw(self, screen, dt):
        self.t += dt
        a = self.angle + self.t * 3.2
        ring = np.stack([W / 2 + self.radius * 1.3 * np.cos(a),
                         230 + self.radius * 0.8 * np.sin(a)], 1)
        ease = lambda p: p * p * (3 - 2 * p)
        rise = ease(np.clip((self.t - self.delay * 0.5) / 1.1, 0, 1))[:, None]
        land = ease(np.clip((self.t - 1.4 - self.delay) / 1.2, 0, 1))[:, None]
        pos = self.start + (ring - self.start) * rise
        pos = pos + (self.end - pos) * land
        colour = self.old + (self.new - self.old) * land
        colour = np.clip(colour + 90 * rise * (1 - land), 0, 255).astype(np.uint8)
        buf = np.zeros((W, H, 3), np.uint8)
        buf[:] = (3, 4, 16)
        x, y = pos[:, 0].astype(int), pos[:, 1].astype(int)
        size = np.where(land[:, 0] > 0.97, self.CELL, 3)
        for dx in range(self.CELL):
            for dy in range(self.CELL):
                ok = (x >= 0) & (x < W - 5) & (y >= 0) & (y < H - 5) & (dx < size) & (dy < size)
                buf[x[ok] + dx, y[ok] + dy] = colour[ok]
        pygame.surfarray.blit_array(screen, buf)
        fade = (self.t - (self.TIME - 0.5)) / 0.5
        if fade > 0:                            # sharpen into the real picture
            self.target.set_alpha(int(255 * min(fade, 1)))
            screen.blit(self.target, (0, 0))
        return self.t < self.TIME


class Rain(Swirl):
    """Columns of pixels pour down from the sky and stack into the scene."""
    TIME = 3.8

    def draw(self, screen, dt):
        self.t += dt
        c = self.CELL
        if not hasattr(self, "wait"):
            column = rng.uniform(0, 1.3, W // c)[(self.end[:, 0] // c).astype(int)]
            self.wait = column + 1.3 * (1 - self.end[:, 1] / H)
        p = np.clip((self.t - self.wait) / 0.9, 0, 1)
        x = self.end[:, 0].astype(int)
        y = (self.end[:, 1] - (1 - p * p) * (H + 40)).astype(int)
        colour = np.clip(self.new + 150 * (1 - p)[:, None], 0, 255).astype(np.uint8)
        buf = np.zeros((W, H, 3), np.uint8)
        ok = (p > 0) & (y >= 0) & (y <= H - c)
        for dx in range(c):
            for dy in range(c):
                buf[x[ok] + dx, y[ok] + dy] = colour[ok]
        pygame.surfarray.blit_array(screen, buf)
        return self.t < self.TIME


def main():
    pygame.init()
    screen = pygame.display.set_mode((W, H), pygame.SCALED | pygame.RESIZABLE)
    pygame.display.set_caption("Happy New Year 2027")
    clock = pygame.time.Clock()
    words = text_points(["HAPPY NEW YEAR", "2027"], 160)
    garden = make_garden()
    stars = rng.uniform((0, 0), (W, 260), (160, 2))
    scene, t, total, done, sky = 1, 0.0, 0.0, 0, Sky()
    events = launch_events(sky, words)
    picture = pygame.Surface((W, H))
    scene_one(picture, garden, stars, 0)
    swirl = Swirl(picture)
    while True:
        for e in pygame.event.get():
            if e.type == pygame.QUIT:
                return
            if e.type == pygame.KEYDOWN and e.key in (pygame.K_f, pygame.K_F11):
                pygame.display.toggle_fullscreen()
            if e.type == pygame.KEYDOWN and e.key in (pygame.K_1, pygame.K_KP1,
                                                      pygame.K_2, pygame.K_KP2):
                scene = 1 if e.key in (pygame.K_1, pygame.K_KP1) else 2
                t, done, sky = 0.0, 0, Sky()
                events = launch_events(sky, words)
                picture = pygame.Surface((W, H))
                if scene == 1:
                    scene_one(picture, garden, stars, total)
                else:
                    draw_path(picture, 0.01, garden, stars)
                swirl = Swirl(picture) if scene == 1 else Rain(picture)
        dt = 1 / FPS
        if swirl:
            if not swirl.draw(screen, dt):
                swirl = None
            draw_wishes(screen)
            pygame.display.flip()
            clock.tick(FPS)
            continue
        t += dt
        total += dt
        if scene == 2:
            draw_path(screen, t, garden, stars)
            if t > 13 and int(t * FPS) % 12 == 0:      # after the fifth wish
                cracker(sky, 220, 330)
            sky.update(dt)
            glow = pygame.surfarray.make_surface(np.clip(sky.light, 0, 255).astype(np.uint8))
            screen.blit(glow, (0, 0), special_flags=pygame.BLEND_ADD)
        else:
            if t >= LOOP:
                t, done, sky = 0.0, 0, Sky()
                events = launch_events(sky, words)
            if t < 2.0:
                rocket(sky, t)
            while done < len(events) and t >= events[done][0]:
                events[done][1]()
                done += 1
            sky.update(dt)
            glow = pygame.surfarray.make_surface(np.clip(sky.light, 0, 255).astype(np.uint8))
            halo = pygame.transform.smoothscale(glow, (W // 8, H // 8))
            halo = pygame.transform.smoothscale(halo, (W, H))
            for y in range(0, 530, 8):                # night gradient
                k = y / 530
                screen.fill((int(3 + 22 * k), int(4 + 18 * k), int(16 + 46 * k)), (0, y, W, 8))
            for i, (x, y) in enumerate(stars):
                c = int(150 + 90 * np.sin(total * 2 + i))
                screen.set_at((int(x), int(y)), (c, c, 255))
            draw_moon(screen, total)
            screen.blit(glow, (0, 0), special_flags=pygame.BLEND_ADD)
            screen.blit(halo, (0, 0), special_flags=pygame.BLEND_ADD)
            screen.blit(garden, (0, 0))
            draw_river(screen, total)
            draw_night_life(screen, total)
        draw_wishes(screen)
        pygame.display.flip()
        clock.tick(FPS)


if __name__ == "__main__":
    main()
